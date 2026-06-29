---
title: 传输协议详解
---

## 第六节：传输协议详解

### 1. MCP 三种传输协议概览

MCP 定义了三种传输机制，用于在客户端（如 Claude Desktop、Cursor）和服务器之间传递 JSON-RPC 2.0 消息。

| 传输协议 | 状态 | 适用场景 |
|---------|------|---------|
| **stdio** | 标准协议 | 本地开发、桌面集成 |
| **SSE** (Server-Sent Events) | **已废弃** | 仅向后兼容，新项目勿用 |
| **Streamable HTTP** | 标准协议（2025-03-26 引入） | 远程部署、生产环境 |

**核心原则：** 传输是管道，你的工具逻辑、资源、提示模板完全不变——只需切换传输方式。

---

### 2. stdio — 本地工作马

stdio 是最简单、最广泛部署的传输方式。客户端将 MCP 服务器作为子进程启动，通过操作系统的标准输入输出管道通信。

**通信方式：**
- 客户端向服务器的 `stdin` 写入 JSON-RPC 消息
- 服务器向 `stdout` 写入响应
- 无网络、无端口、无认证

**优点：**

| 优势 | 说明 |
|------|------|
| **零网络开销** | 通过 OS 管道通信，可达 10,000+ ops/s |
| **无安全面** | 不开放网络端口，进程边界即安全边界 |
| **部署极简** | 打包脚本，告诉客户端如何启动即可 |
| **通用支持** | Claude Desktop、Cursor、Windsurf 全部支持 |

**限制：**

- **仅限本地**：服务器必须与客户端在同一台机器
- **1:1 关系**：一个客户端对应一个服务器进程
- **stdout 神圣不可侵犯**：不能用 `print()` 调试，必须输出到 `stderr`
- **无流式通知**：服务器无法在请求/响应周期外主动推送消息

**FastMCP 中使用 stdio（默认）：**

```python
from fastmcp import FastMCP

mcp = FastMCP("本地工具")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()  # 默认 transport="stdio"
```

**Claude Desktop 配置：**

```json
{
  "mcpServers": {
    "本地工具": {
      "command": "python",
      "args": ["/绝对路径/to/server.py"],
      "env": { "API_KEY": "your-key" }
    }
  }
}
```

---

### 3. SSE — 已废弃的中间方案

SSE 是 MCP 早期（2024-11-05 规范）的远程传输方案，使用**双端点架构**：

- `GET /sse` — 客户端建立持久连接接收流式响应
- `POST /messages` — 客户端发送请求

**为什么被废弃：**

- 两个端点增加运维复杂度
- 负载均衡器、CDN 对长连接 SSE 支持不佳
- 无内置会话管理
- 水平扩展困难

**重要：新项目不要使用 SSE。** 现有 SSE 服务器仍可运行，但下次维护时应迁移到 Streamable HTTP。

---

### 4. Streamable HTTP — 现代标准

Streamable HTTP 是 2025-03-26 规范引入的替代方案，使用**单一端点**同时支持请求-响应和流式模式。

**核心特性：**

| 特性 | 说明 |
|------|------|
| **单一端点** | 一个 URL，一套 CORS 规则，一个负载均衡规则 |
| **多客户端** | 独立进程处理多个连接，部署一次服务整个团队 |
| **会话管理** | `MCP-Session-Id` 头部机制，支持跨请求状态保持 |
| **认证授权** | 原生支持 OAuth 2.1、API Keys、mTLS |
| **渐进能力** | 可从简单 HTTP 服务开始，后续添加流式能力 |
| **云原生** | 与 API 网关、负载均衡器、容器编排器无缝配合 |

**FastMCP 中使用 Streamable HTTP：**

```python
from fastmcp import FastMCP

mcp = FastMCP("远程服务")

@mcp.tool()
def lookup_shipment(shipment_id: str) -> dict:
    """查询物流信息"""
    return {"id": shipment_id, "status": "in_transit"}

if __name__ == "__main__":
    mcp.run(
        transport="http",      # 或 "streamable-http"
        host="0.0.0.0",
        port=8000,
        path="/mcp",
    )
```

**注意：** FastMCP 中 `transport="http"` 即 Streamable HTTP。

---

### 5. 三种传输方式性能对比

| 场景 | stdio | Streamable HTTP |
|------|-------|-----------------|
| **单次调用 p50** | ~0.3-1 ms | ~5-10 ms（同数据中心） |
| **单次调用 p95** | ~2-3 ms | ~15-25 ms |
| **冷启动** | ~250-400 ms | 无冷启动 |
| **10 次并行调用** | 性能急剧下降（单进程串行） | 线性扩展（多 pod） |
| **吞吐量** | 10,000+ ops/s | 100-1,000 ops/s |

**结论：** 单次调用 stdio 更快，但 Streamable HTTP 在并行和扩展性上胜出。考虑到 LLM 调用通常是数百毫秒到秒级，5-10ms 的 HTTP 开销通常不是瓶颈。

---

### 6. 传输方式切换：一行代码

FastMCP 将传输与工具逻辑完全分离，切换传输只需修改 `run()` 参数：

```python
from fastmcp import FastMCP

mcp = FastMCP("物流API")

@mcp.tool()
def lookup_shipment(shipment_id: str) -> dict:
    return {"id": shipment_id, "status": "in_transit"}

# --- 开发阶段：stdio ---
# mcp.run()

# --- 生产阶段：Streamable HTTP ---
mcp.run(
    transport="http",
    host="0.0.0.0",
    port=8000,
    path="/mcp",
)
```

**常见模式：通过环境变量切换**

```python
import os
from fastmcp import FastMCP

mcp = FastMCP("自适应服务")

@mcp.tool()
def hello(name: str) -> str:
    return f"Hello, {name}!"

if __name__ == "__main__":
    transport = os.getenv("MCP_TRANSPORT", "stdio")
    if transport == "http":
        mcp.run(transport="http", host="0.0.0.0", port=8000)
    else:
        mcp.run()  # stdio 默认
```

---

### 7. 传输方式选择决策树

```
服务器需要通过网络访问吗？
├── 否 → 使用 stdio
│     ├── 本地开发工具
│     ├── IDE 插件（Cursor、Claude Code）
│     ├── 本地数据库连接器
│     └── 个人 CLI 工具
│
└── 是 → 使用 Streamable HTTP
      ├── 共享团队知识库
      ├── SaaS 产品集成
      ├── 云端部署 API 封装
      └── 企业文件连接器（需 ACL）
```

**绝对不要在新项目中使用 SSE。**

---

### 8. 混合架构模式

生产环境中常见的混合模式：本地 stdio 服务器 + 远程 Streamable HTTP 服务器。

```python
# 本地 stdio 服务器：处理文件系统访问
from fastmcp import FastMCP

local_mcp = FastMCP("本地网关")

@local_mcp.tool()
def read_local_file(path: str) -> str:
    """读取本地文件"""
    with open(path) as f:
        return f.read()

# 同时连接远程 Streamable HTTP 服务器获取云能力
# 通过 mcp-remote 等工具桥接
```

---

### 9. 关键注意事项

**日志输出：** 无论使用哪种传输，日志必须输出到 `stderr`，否则 stdout 的 JSON-RPC 流会被破坏。

```python
import sys

# 正确
print("调试信息", file=sys.stderr)

# 错误（stdio 模式下会崩溃）
print("调试信息")  # 不要这样做！
```

**Streamable HTTP 安全：**

- 必须实现 TLS
- 必须验证 `Origin` 头部防止 DNS 重绑定攻击
- 会话 ID 必须使用加密安全随机数（UUID、JWT 或哈希）

---

### 本节小结

- **stdio**：本地专用，零配置，最快，适合开发和桌面集成
- **SSE**：已废弃，新项目勿用，现有项目应迁移
- **Streamable HTTP**：远程标准，单端点，支持认证和扩展，适合生产
- 切换传输只需修改 `mcp.run()` 的参数，工具逻辑完全不变
- 生产环境推荐混合架构：本地 stdio + 远程 Streamable HTTP
