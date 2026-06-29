---
title: FastMCP 学习计划大纲
---

## FastMCP 学习计划大纲

FastMCP 是 Python 生态中构建 MCP（Model Context Protocol）服务器、客户端和应用的**标准框架**，由 Prefect 团队维护，目前下载量极高，约 70% 的 MCP 服务器使用 FastMCP 构建。

以下是为你规划的学习大纲，共 **12 节**，从基础概念到生产部署，循序渐进：

---

### 第一节：MCP 协议与 FastMCP 概述
- 什么是 Model Context Protocol（MCP）
- MCP 的三大核心原语：Tools、Resources、Prompts
- FastMCP 的定位与优势（vs 官方 `mcp` SDK）
- 安装与环境准备

### 第二节：构建第一个 MCP Server（基础篇）
- 使用 `FastMCP` 类创建服务器
- 使用 `@mcp.tool()` 装饰器定义工具
- 理解 docstring 如何自动生成 schema
- 运行服务器（stdio 模式）
- 使用 MCP Inspector 测试

### 第三节：深入理解 Tools（工具）
- 工具参数类型注解与验证
- 返回值的序列化处理
- 异步工具函数
- 工具的错误处理与异常传播
- 为工具添加结构化描述

### 第四节：Resources（资源）与 Prompts（提示模板）
- 使用 `@mcp.resource()` 暴露只读数据
- 资源 URI 模式与动态资源
- 使用 `@mcp.prompt()` 定义可复用提示模板
- Resources vs Tools 的使用场景对比

### 第五节：FastMCP Client 基础
- 使用 `fastmcp.client.Client` 连接服务器
- stdio 传输方式（本地子进程）
- SSE 传输方式（HTTP 流）
- 列出工具、调用工具、获取资源

### 第六节：传输协议详解
- stdio：本地桌面集成（Claude Desktop、Cursor）
- SSE（Server-Sent Events）：流式通信
- Streamable HTTP：生产环境远程部署
- 传输方式切换（一行代码切换）

### 第七节：认证与安全
- Bearer Token 认证
- OAuth 2.1 + PKCE 集成
- 输入验证与安全防护（SQL 注入、路径遍历等）
- 敏感信息保护（不在响应中暴露凭证）

### 第八节：生命周期管理与高级配置
- lifespan 上下文管理器
- 服务器启动/关闭钩子
- 连接池管理（如数据库连接）
- OpenTelemetry 可观测性集成

### 第九节：构建完整的 Client-Server 应用
- 从零搭建一个双向通信的 MCP 应用
- 客户端发现服务器能力
- 处理多轮工具调用
- 错误恢复与重试机制

### 第十节：测试与调试
- 使用 `fastmcp dev` 开发调试工具
- 编写单元测试与集成测试
- 使用 `Client` 作为测试客户端
- 常见故障排查（12 个典型问题）

### 第十一节：生产部署
- Docker 容器化
- 环境变量与配置管理
- Streamable HTTP + TLS 部署
- 速率限制与性能优化

### 第十二节：实战项目 — 构建一个完整的 MCP 应用
- 综合运用所学知识
- 设计一个真实场景的 MCP Server（如文档解析、数据库查询、API 封装）
- 配套 Client 实现
- 部署与集成到 Claude Desktop / Cursor

---

## 第一节：MCP 协议与 FastMCP 概述

### 1. 什么是 MCP（Model Context Protocol）

MCP 是由 Anthropic 发起、现已成为行业开放标准的协议，用于连接 AI 助手（如 Claude、ChatGPT、Cursor）与外部工具和数据源。

你可以把它理解为**AI 的 USB 接口**：
- 你写一个 MCP Server，暴露一组工具
- 任何兼容的 AI 客户端都能自动发现并使用这些工具
- 不需要为每个客户端写单独的集成代码

### 2. MCP 的三大核心原语

| 原语 | 作用 | 示例 |
|------|------|------|
| **Tools** | 可执行函数，AI 可以调用 | 查询数据库、发送邮件、创建工单 |
| **Resources** | 只读数据，AI 可读取获取上下文 | 配置文件、文档、数据库 schema |
| **Prompts** | 可复用的提示模板 | 特定工作流的预设提示 |

### 3. FastMCP 的定位

FastMCP 是 Python 生态中构建 MCP 应用的**标准框架**，目前 standalone 版本为 v3.x。

**两个包的区别（重要）：**
- **`fastmcp`**（standalone，推荐）：由 Prefect 维护，功能最全，包含 CLI、认证、OpenTelemetry 等高级特性，当前版本约 v3.1.1+。
- **`mcp`**（官方 SDK）：Anthropic 发布的 Python SDK，内部捆绑了 FastMCP v1 的旧版本。如果你 `from mcp.server.fastmcp import FastMCP`，用的是旧版。

**建议始终使用 standalone 的 `fastmcp` 包。**

### 4. 安装与环境准备

```bash
# 推荐方式（使用 uv，速度快 10-100 倍）
uv add "fastmcp[cli]"

# 或传统 pip
pip install "fastmcp[cli]"

# 验证安装
python -c "import fastmcp; print(fastmcp.__version__)"
```

`[cli]` 额外安装了命令行工具（如 `fastmcp dev` 调试器）。

### 5. 最简示例：Hello FastMCP

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()  # 默认使用 stdio 传输
```

这就是 FastMCP 的核心哲学：**声明一个 Python 函数，schema、验证、文档全部自动生成。**

---

### 本节小结

- MCP 是 AI 与工具之间的开放标准协议
- FastMCP 是 Python 中构建 MCP 应用的标准框架，使用 standalone `fastmcp` 包
- 三大原语：Tools（可执行）、Resources（只读数据）、Prompts（提示模板）
- 最简服务器只需几行代码，通过装饰器自动完成 schema 生成

---
