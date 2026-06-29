---
title: 生命周期管理与高级配置
---

## 第八节：生命周期管理与高级配置

### 1. Lifespan 概述

Lifespan 是 FastMCP 中管理服务器启动和关闭钩子的核心机制。与每次请求都执行的中间件不同，lifespan 在服务器生命周期中**只执行一次**：启动时运行 setup 代码，关闭时运行 teardown 代码。

**典型用途：**
- 初始化数据库连接池
- 加载机器学习模型
- 建立外部 API 连接
- 注册/注销外部服务
- 清理临时文件

### 2. 基本用法：@lifespan 装饰器

FastMCP v3 推荐使用 `@lifespan` 装饰器定义生命周期函数：

```python
from fastmcp import FastMCP
from fastmcp.server.lifespan import lifespan

@lifespan
async def app_lifespan(server):
    # Setup：服务器启动时执行一次
    print("服务器启动中...")
    db_pool = await create_db_pool()

    try:
        yield {"db_pool": db_pool, "started_at": "2024-01-01"}
    finally:
        # Teardown：服务器关闭时执行一次
        print("服务器关闭中...")
        await db_pool.close()

mcp = FastMCP("MyServer", lifespan=app_lifespan)
```

**关键规则：**
- `yield` 之前的代码在启动时执行
- `yield` 之后的代码在关闭时执行
- `yield` 返回的字典成为 **lifespan context**，可在工具中访问
- 始终使用 `try/finally` 确保清理代码即使服务器被取消也能执行

### 3. 在工具中访问 Lifespan Context

通过 `Context` 对象在工具函数中访问 lifespan 上下文：

```python
from fastmcp import FastMCP, Context
from fastmcp.server.lifespan import lifespan

@lifespan
async def app_lifespan(server):
    # 初始化共享状态
    data = {"users": ["alice", "bob"], "counter": 0}
    yield {"data": data}

mcp = FastMCP("MyServer", lifespan=app_lifespan)

@mcp.tool()
def list_users(ctx: Context) -> list[str]:
    """列出所有用户"""
    data = ctx.lifespan_context["data"]
    return data["users"]

@mcp.tool()
def add_user(ctx: Context, name: str) -> str:
    """添加用户"""
    data = ctx.lifespan_context["data"]
    data["users"].append(name)
    data["counter"] += 1
    return f"已添加 {name}，当前共 {data['counter']} 个用户"
```

**注意：** 在旧版 FastMCP（v2.x）中，存在 lifespan 在每次请求时都被调用的 bug，这会导致严重的性能问题和资源泄漏。该问题在 v3.x 中已修复， lifespan 现在只在服务器启动和关闭时执行。

### 4. 组合多个 Lifespan

使用 `|` 运算符组合多个 lifespan，实现模块化配置：

```python
from fastmcp import FastMCP
from fastmcp.server.lifespan import lifespan

@lifespan
async def config_lifespan(server):
    """配置 lifespan"""
    config = {"debug": True, "version": "1.0", "max_connections": 100}
    yield {"config": config}

@lifespan
async def db_lifespan(server):
    """数据库 lifespan"""
    pool = await create_db_pool()
    try:
        yield {"db_pool": pool}
    finally:
        await pool.close()

@lifespan
async def cache_lifespan(server):
    """缓存 lifespan"""
    cache = await create_redis_client()
    try:
        yield {"cache": cache}
    finally:
        await cache.close()

# 组合：按顺序执行，上下文合并
mcp = FastMCP("MyServer", lifespan=config_lifespan | db_lifespan | cache_lifespan)
```

**组合规则：**
- 进入顺序：从左到右（config → db → cache）
- 退出顺序：从右到左（cache → db → config）
- 上下文合并：后面的值会覆盖前面的同名键

### 5. 向后兼容：@asynccontextmanager

现有的 `@asynccontextmanager` lifespan 仍然可以直接使用：

```python
from contextlib import asynccontextmanager
from fastmcp import FastMCP

@asynccontextmanager
async def legacy_lifespan(server):
    # 旧版写法
    db = await connect_db()
    try:
        yield {"db": db}
    finally:
        await db.disconnect()

mcp = FastMCP("MyServer", lifespan=legacy_lifespan)
```

如果需要将旧版 lifespan 与新版 `@lifespan` 组合，使用 `ContextManagerLifespan` 包装：

```python
from contextlib import asynccontextmanager
from fastmcp.server.lifespan import lifespan, ContextManagerLifespan

@asynccontextmanager
async def legacy_lifespan(server):
    yield {"legacy": True}

@lifespan
async def new_lifespan(server):
    yield {"new": True}

# 包装旧版 lifespan 后组合
combined = ContextManagerLifespan(legacy_lifespan) | new_lifespan
mcp = FastMCP("MyServer", lifespan=combined)
```

### 6. 与 FastAPI 集成

将 FastMCP 挂载到 FastAPI 时，需要合并两者的 lifespan：

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastmcp import FastMCP
from fastmcp.utilities.lifespan import combine_lifespans

@asynccontextmanager
async def app_lifespan(app):
    """FastAPI 的 lifespan"""
    print("FastAPI 启动...")
    yield
    print("FastAPI 关闭...")

# 创建 MCP 服务器
mcp = FastMCP("Tools")
mcp_app = mcp.http_app()

# 合并 lifespan
app = FastAPI(lifespan=combine_lifespans(app_lifespan, mcp_app.lifespan))
app.mount("/mcp", mcp_app)
```

### 7. OpenTelemetry 可观测性集成

FastMCP 3.0 内置 OpenTelemetry 支持，可追踪工具调用、资源读取、提示模板获取等操作。

**三层可观测性架构：**

| 层级 | 监控内容 | 关键指标 |
|------|---------|---------|
| **传输/协议层** | 握手成功率、JSON-RPC 错误码 | 握手成功率 < 99% = 严重告警 |
| **工具执行层** | 工具调用延迟、错误率 | 错误率 > 5% = 高优先级 |
| **Agent 性能层** | 任务成功率（TSR）、端到端延迟 | TSR < 80% = 高优先级 |

**73% 的生产故障始于传输层**，因此必须优先监控握手成功率和 JSON-RPC 错误码。

**基础集成示例：**

```python
from fastmcp import FastMCP
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

# 配置 OpenTelemetry
trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer("mcp-server")
span_exporter = OTLPSpanExporter(endpoint="http://otel-collector:4318")
trace.get_tracer_provider().add_span_processor(BatchSpanProcessor(span_exporter))

mcp = FastMCP("可观测服务")

@mcp.tool()
def process_data(data: str) -> str:
    """处理数据，自动创建 span"""
    with tracer.start_as_current_span("process_data") as span:
        span.set_attribute("data.length", len(data))
        # 业务逻辑
        result = data.upper()
        span.set_attribute("result.length", len(result))
        return result
```

**推荐通过 OpenTelemetry Collector 路由**，实现批处理、span-to-metric 转换和多后端导出。

### 8. 综合示例：生产级数据库服务器

```python
import asyncio
from contextlib import asynccontextmanager
from fastmcp import FastMCP, Context
from fastmcp.server.lifespan import lifespan
import asyncpg

# 数据库连接池（全局，由 lifespan 管理）
db_pool = None

@lifespan
async def db_lifespan(server):
    """管理数据库连接池生命周期"""
    global db_pool

    # 启动：创建连接池
    db_pool = await asyncpg.create_pool(
        "postgresql://user:pass@localhost/db",
        min_size=5,
        max_size=20
    )
    print("数据库连接池已创建")

    try:
        yield {"db_pool": db_pool}
    finally:
        # 关闭：释放连接池
        await db_pool.close()
        db_pool = None
        print("数据库连接池已关闭")

mcp = FastMCP("生产数据库服务", lifespan=db_lifespan)

@mcp.tool()
async def query_users(ctx: Context, limit: int = 10) -> list[dict]:
    """查询用户列表"""
    pool = ctx.lifespan_context["db_pool"]

    async with pool.acquire() as conn:
        rows = await conn.fetch(
            "SELECT id, name, email FROM users LIMIT $1",
            limit
        )
        return [dict(row) for row in rows]

@mcp.tool()
async def get_user(ctx: Context, user_id: int) -> dict | None:
    """根据 ID 查询用户"""
    pool = ctx.lifespan_context["db_pool"]

    async with pool.acquire() as conn:
        row = await conn.fetchrow(
            "SELECT id, name, email FROM users WHERE id = $1",
            user_id
        )
        return dict(row) if row else None

if __name__ == "__main__":
    mcp.run(transport="http", host="0.0.0.0", port=8000)
```

---

### 本节小结

- **Lifespan** 在服务器启动和关闭时各执行一次，适合初始化/清理昂贵资源
- 使用 `@lifespan` 装饰器定义，通过 `yield` 分割 setup 和 teardown
- 使用 `try/finally` 确保清理代码一定执行
- 通过 `Context.lifespan_context` 在工具中访问共享状态
- 使用 `|` 运算符组合多个 lifespan，实现模块化配置
- FastMCP 3.0 内置 OpenTelemetry，支持三层可观测性：传输层、工具层、Agent 层
- 生产环境建议通过 OpenTelemetry Collector 路由遥测数据
