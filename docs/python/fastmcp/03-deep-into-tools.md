---
title: 深入理解 Tools（工具）
---

## 第三节：深入理解 Tools（工具）

### 1. 参数类型注解与 Pydantic 验证

FastMCP 通过 Python 的类型注解自动生成 JSON Schema，并使用 Pydantic 进行参数验证。

**支持的类型：**

```python
from datetime import datetime
from pathlib import Path
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

@mcp.tool()
def create_user(user: User, tags: list[str], created_at: datetime | None = None) -> str:
    """
    创建一个新用户。

    Args:
        user: 用户信息
        tags: 用户标签列表
        created_at: 创建时间，默认为当前时间
    """
    return f"Created {user.name} with tags: {tags}"
```

FastMCP 会自动将 `User` 模型展开为嵌套的 JSON Schema，客户端传入的 JSON 会被自动反序列化为 `User` 实例。

**重要注意事项：**

当参数类型注解为 `str` 时，如果传入的字符串恰好是合法的 JSON 格式，FastMCP 可能会错误地将其解析为 `dict` 或 `list`，导致 Pydantic 验证失败。这是一个已知问题，建议对纯字符串参数进行显式处理。

### 2. 异步工具函数

FastMCP 完全支持 `async def` 定义的工具，这是处理 I/O 密集型操作（如网络请求、数据库查询）的标准方式：

```python
import asyncio

@mcp.tool()
async def fetch_url(url: str, timeout: float = 10.0) -> str:
    """异步获取 URL 内容"""
    import httpx
    async with httpx.AsyncClient(timeout=timeout) as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.text
```

异步工具的优势：
- 不会阻塞服务器的事件循环
- 可以同时处理多个并发请求
- 适合集成异步库（httpx、aiosqlite、aiohttp 等）

### 3. 错误处理与异常传播

FastMCP 提供了专门的异常类型来处理不同场景的错误。

**核心异常类：**

| 异常类型 | 用途 | 是否展示给用户 |
|---------|------|-------------|
| `ToolError` | 工具执行错误（业务逻辑错误、权限不足等） | 是 |
| `ClientError` | 客户端连接错误 | 是 |
| `FastMCPError` | 协议级别错误 | 否（内部处理） |

**推荐模式：所有工具都包裹 try/except**

```python
from fastmcp.exceptions import ToolError

@mcp.tool()
async def query_database(sql: str) -> dict:
    """
    执行 SQL 查询。

    Args:
        sql: SQL 查询语句
    """
    try:
        # 安全检查：防止危险操作
        dangerous_keywords = ["DROP", "DELETE", "TRUNCATE"]
        upper_sql = sql.upper()
        for kw in dangerous_keywords:
            if kw in upper_sql:
                raise ToolError(f"危险操作不允许：{kw}")

        result = await db.execute(sql)
        return {"success": True, "rows": result}

    except ToolError:
        raise  # 直接抛出，让客户端收到明确错误

    except Exception as e:
        # 将内部异常转换为 ToolError，避免暴露敏感信息
        raise ToolError(f"查询失败：{str(e)}")
```

**关键原则：** 始终使用 `except ToolError: raise` 保护模式，防止外层 `except Exception` 捕获并重新映射 `ToolError` 为通用内部错误。

**错误信息最佳实践：**

```python
# 错误示例：过于笼统
raise ToolError("Invalid input")

# 正确示例：具体且可操作
raise ToolError("文件大小超过 10MB 限制，请上传更小的文件。")

# 错误示例：暴露内部信息
raise ToolError(f"数据库错误：{db_error.stack}")

# 正确示例：用户友好的消息
raise ToolError("无法保存数据，请稍后重试。")
```

### 4. 返回值的序列化处理

FastMCP 会自动处理多种返回类型：

```python
@mcp.tool()
def get_user() -> dict:
    """返回字典"""
    return {"name": "Alice", "age": 30}

@mcp.tool()
def get_users() -> list[dict]:
    """返回列表"""
    return [{"name": "Alice"}, {"name": "Bob"}]

@mcp.tool()
def get_status() -> str:
    """返回字符串"""
    return "一切正常"

@mcp.tool()
def get_binary_data() -> bytes:
    """返回二进制数据（自动 base64 编码）"""
    return b"binary content"
```

对于复杂场景，推荐使用 Pydantic 模型作为返回类型，FastMCP 会自动序列化：

```python
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    summary: str
    confidence: float
    keywords: list[str]

@mcp.tool()
def analyze_text(text: str) -> AnalysisResult:
    """分析文本内容"""
    return AnalysisResult(
        summary="这是一段摘要",
        confidence=0.95,
        keywords=["AI", "MCP"]
    )
```

### 5. 为工具添加结构化描述

除了 docstring，你还可以通过装饰器参数为工具添加元数据：

```python
@mcp.tool(
    name="advanced_search",
    description="高级搜索工具，支持多条件过滤",
    tags={"search", "advanced"},
    timeout=60.0,
    version="2.0",
)
async def search(
    query: str,
    filters: dict[str, str] | None = None,
    limit: int = 10
) -> list[dict]:
    """..."""
    ...
```

**标签（tags）的用途：**
- 在 Inspector 中按标签分组显示
- 在客户端中过滤工具列表
- 结合 Middleware 实现权限控制（如禁止访问 `private` 标签的工具）

### 6. 工具超时控制

FastMCP 支持为单个工具设置超时：

```python
@mcp.tool(timeout=30.0)
async def long_running_task(data: str) -> str:
    """耗时操作"""
    await asyncio.sleep(25)
    return "完成"
```

如果工具执行超过设定时间，FastMCP 会取消任务并返回超时错误。注意：超时处理需要配合 `RequestResponder` 上下文使用，以确保会话不会断开。

### 7. 综合示例：安全的文件操作工具

```python
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
import os

mcp = FastMCP("安全文件工具")

BASE_DIR = Path("/allowed/path")

@mcp.tool()
def safe_read_file(filepath: str) -> str:
    """
    安全读取文件内容。只能访问 BASE_DIR 下的文件。

    Args:
        filepath: 相对于 BASE_DIR 的文件路径
    """
    try:
        # 解析并规范化路径
        target = (BASE_DIR / filepath).resolve()

        # 安全检查：防止路径遍历攻击
        if not str(target).startswith(str(BASE_DIR.resolve())):
            raise ToolError("路径越界：不允许访问指定目录外的文件")

        if not target.exists():
            raise ToolError(f"文件不存在：{filepath}")

        if not target.is_file():
            raise ToolError(f"路径不是文件：{filepath}")

        return target.read_text(encoding="utf-8")

    except ToolError:
        raise
    except Exception as e:
        raise ToolError(f"读取失败：{str(e)}")

@mcp.tool()
def safe_list_files(directory: str = ".") -> list[str]:
    """
    安全列出目录内容。

    Args:
        directory: 相对于 BASE_DIR 的子目录
    """
    try:
        target = (BASE_DIR / directory).resolve()

        if not str(target).startswith(str(BASE_DIR.resolve())):
            raise ToolError("路径越界")

        if not target.exists():
            raise ToolError("目录不存在")

        return [f.name for f in target.iterdir()]

    except ToolError:
        raise
    except Exception as e:
        raise ToolError(f"列出失败：{str(e)}")
```

---

### 本节小结

- FastMCP 使用 Pydantic 自动验证参数，支持复杂类型（Pydantic 模型、datetime、Path 等）
- 异步工具使用 `async def`，适合 I/O 密集型操作
- 使用 `ToolError` 处理业务错误，始终包裹 `except ToolError: raise` 保护
- 错误信息要具体、可操作，避免暴露内部敏感信息
- 通过装饰器参数设置超时、标签、版本等元数据
- 始终进行输入验证（路径安全、SQL 注入防护等）
