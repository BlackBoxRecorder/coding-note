---
title: 协议支持 — MCP 与 A2A
---

## 第八节：协议支持 — MCP 与 A2A

AgentScope 是少数同时支持 **MCP（Model Context Protocol）** 和 **A2A（Agent-to-Agent Protocol）** 两大协议的框架。这两个协议分别解决了智能体与工具、智能体与智能体之间的互操作问题。

---

### 一、协议定位：MCP vs A2A

| 维度 | MCP（模型上下文协议） | A2A（智能体间协议） |
|------|----------------------|---------------------|
| **发起者** | Anthropic | Google |
| **层级** | 工具层 | 智能体层 |
| **连接对象** | Agent ↔ Tools / Data / APIs | Agent ↔ Agent |
| **核心概念** | Tools, Resources, Prompts | Agent Cards, Tasks, Parts |
| **传输协议** | StdIO / SSE / HTTP | JSON-RPC + SSE / gRPC |
| **状态** | 有状态 / 无状态 | 异步任务生命周期 |
| **适用场景** | 给智能体提供工具能力 | 跨框架/跨组织智能体协作 |



**关键理解**：MCP 和 A2A **不是竞争关系，而是互补关系**。一个完整的智能体系统通常同时需要两者：
- **MCP** 让智能体能够调用外部工具（数据库、文件系统、API）
- **A2A** 让智能体能够与其他智能体（可能来自不同框架）协作



---

### 二、MCP（Model Context Protocol）

MCP 是 Anthropic 推出的开放标准，旨在标准化 LLM 与外部数据源和工具的通信方式，被称为 AI 应用的 **"USB-C 接口"**。



#### 2.1 MCP 架构

```
┌─────────────────────────────────────────────┐
│              MCP 架构                        │
│                                              │
│  ┌─────────────┐      ┌─────────────────┐   │
│  │  AgentScope │      │   MCP Server     │   │
│  │   (Client)  │◄────►│  (工具服务提供者)  │   │
│  │             │      │                  │   │
│  │  Toolkit    │      │  - 文件系统       │   │
│  │  MCPClient  │      │  - 数据库         │   │
│  │             │      │  - GitHub API    │   │
│  └─────────────┘      │  - Puppeteer     │   │
│         ↑             └─────────────────┘   │
│         │                                   │
│    ┌────┴────┐                              │
│    │ StdIO   │  本地进程通信                  │
│    │ SSE     │  HTTP 流式通信                 │
│    │ HTTP    │  无状态 HTTP 通信              │
│    └─────────┘                              │
└─────────────────────────────────────────────┘
```



#### 2.2 AgentScope 支持的 MCP 传输类型

| 传输类型 | 使用场景 | 连接方式 | 状态 |
|----------|----------|----------|------|
| **StdIO** | 本地进程通信 | 启动子进程 | 有状态 |
| **SSE** | HTTP Server-Sent Events | HTTP 流式 | 有状态 |
| **HTTP** | 可流式 HTTP | 请求/响应 | 无状态 |



#### 2.3 MCP 客户端类型

| 客户端类型 | HTTP (SSE) | HTTP (Streamable) | StdIO |
|:----------:|:----------:|:-----------------:|:-----:|
| **有状态** | `HttpStatefulClient` | — | `StdIOStatefulClient` |
| **无状态** | `HttpStatelessClient` | ✅ | — |



#### 2.4 实战：连接 MCP 服务器（Python SDK）

**方式一：StdIO 传输（本地 MCP 服务器）**

```python
from agentscope.service import ServiceToolkit

# 配置本地 MCP 服务器（以 Puppeteer 浏览器自动化为例）
local_configs = {
    "mcpServers": {
        "puppeteer": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-puppeteer"],
        },
    },
}

# 创建 Toolkit 并添加 MCP 服务器
toolkit = ServiceToolkit()
toolkit.add_mcp_servers(server_configs=local_configs)

# 查看可用的工具
print(toolkit.tools_instruction)
```



**方式二：SSE 传输（远程 MCP 服务器）**

```python
from agentscope.service import ServiceToolkit

# 配置远程 MCP 服务器
remote_configs = {
    "mcpServers": {
        "puppeteer": {
            "url": "http://127.0.0.1:8000/sse",
        },
    },
}

toolkit = ServiceToolkit()
toolkit.add_mcp_servers(server_configs=remote_configs)
```



**方式三：使用 MCP 客户端类（更精细控制）**

```python
import asyncio
from agentscope.mcp import HttpStatefulClient, HttpStatelessClient
from agentscope.tool import Toolkit

async def mcp_integration():
    # 有状态客户端（保持会话）
    stateful_client = HttpStatefulClient(
        name="my-mcp-server",
        url="http://localhost:8000/sse",
    )

    # 无状态客户端（每次调用新建会话）
    stateless_client = HttpStatelessClient(
        name="my-mcp-server",
        url="http://localhost:8000/mcp",
    )

    # 获取单个工具函数
    tool_func = await stateful_client.get_callable_function("read_file")
    result = await tool_func(path="/tmp/test.txt")
    print(result)

    # 批量注册所有工具到 Toolkit
    toolkit = Toolkit()
    await toolkit.register_mcp_client(stateful_client)

    # 现在 toolkit 中包含了 MCP 服务器的所有工具
    print(f"可用工具: {[t.name for t in toolkit.tools]}")

asyncio.run(mcp_integration())
```



#### 2.5 实战：Java SDK 中的 MCP

```java
import io.agentscope.core.tool.mcp.McpClientBuilder;
import io.agentscope.core.tool.mcp.McpClientWrapper;
import io.agentscope.core.tool.Toolkit;

// 1. 创建 MCP 客户端（StdIO 传输）
McpClientWrapper mcpClient = McpClientBuilder.create("filesystem-mcp")
    .stdioTransport("npx", "-y", "@modelcontextprotocol/server-filesystem", "/tmp")
    .buildAsync()
    .block();

// 2. 注册 MCP 工具
Toolkit toolkit = new Toolkit();
toolkit.registerMcpClient(mcpClient).block();

// 3. 创建智能体，MCP 工具自动可用
ReActAgent agent = ReActAgent.builder()
    .name("Assistant")
    .model(model)
    .toolkit(toolkit)
    .memory(new InMemoryMemory())
    .build();
```



#### 2.6 MCP + Nacos 服务发现（生产级部署）

在生产环境中，MCP 服务器可以通过 Nacos 注册中心实现服务发现和动态调用：

```
【MCP Server 启动】
   ↓
自动注册服务到 Nacos（服务名：mcp-service-xxx）
   ↓
【Agent 启动】
   ↓
从 Nacos 动态发现 MCP 服务地址
   ↓
连接 MCP → 获取 Tool 列表
   ↓
Agent 远程调用 Tool（无感、与本地一致）
```



---

### 三、A2A（Agent-to-Agent Protocol）

A2A 是 Google 推出的智能体间通信标准，2025年4月发布，2025年6月移交 Linux Foundation 管理。AgentScope 是少数官方支持 A2A 的框架之一。



#### 3.1 A2A 核心概念

| 概念 | 说明 |
|------|------|
| **Agent Card** | 智能体能力描述（JSON），发布在 `/.well-known/agent.json` |
| **Task** | 任务对象，包含 Submit → Accept → Work → Complete 生命周期 |
| **Part** | 消息中的内容块，支持文本、文件、结构化数据、图像等 |
| **Skill** | 智能体声明的特定能力 |



#### 3.2 A2A 任务生命周期

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ Submit  │───►│ Accept  │───►│  Work   │───►│ Complete│
└─────────┘    └─────────┘    └─────────┘    └─────────┘
     │                               │
     │                               ▼
     │                          ┌─────────┐
     └─────────────────────────►│  Push   │
                                │ Updates │
                                └─────────┘
```



#### 3.3 A2A 与 AgentScope 的集成

AgentScope 将 A2A 协议集成到智能体编排中，使得：

- **AgentScope 智能体** 可以作为 A2A 客户端，调用其他框架的智能体
- **AgentScope 智能体** 也可以暴露为 A2A 服务端，被其他框架调用
- 支持 **流式更新**（SSE）和 **推送通知**（Webhook）



#### 3.4 A2A 实战：跨框架智能体协作

```python
from agentscope.agents import ReActAgent
from agentscope.a2a import A2AClient, A2AServer

# ========== A2A 客户端：调用外部智能体 ==========

async def call_external_agent():
    # 创建 A2A 客户端
    client = A2AClient(
        agent_card_url="https://partner-agent.com/.well-known/agent.json",
        auth={"type": "oauth2", "client_id": "xxx", "client_secret": "xxx"},
    )

    # 发送任务
    task = await client.send_task(
        message="请帮我分析这份销售数据",
        files=[{"name": "sales_q3.csv", "url": "https://..."}],
    )

    # 获取结果（支持流式）
    async for update in task.stream():
        print(f"进度: {update.status} - {update.message}")

# ========== A2A 服务端：暴露 AgentScope 智能体 ==========

async def expose_as_a2a_server():
    agent = ReActAgent(
        name="数据分析专家",
        sys_prompt="你是数据分析专家，擅长处理 CSV 和 Excel 文件。",
        model_config_name="my-qwen",
    )

    # 创建 A2A 服务器
    server = A2AServer(
        agent=agent,
        agent_card={
            "name": "数据分析专家",
            "description": "专业的数据分析智能体，支持 CSV/Excel 处理",
            "skills": [
                {
                    "id": "csv_analysis",
                    "name": "CSV 数据分析",
                    "description": "分析 CSV 文件并生成报告",
                }
            ],
            "authentication": {
                "schemes": ["oauth2"],
            },
        },
        host="0.0.0.0",
        port=8080,
    )

    # 启动服务
    await server.start()

# 运行
asyncio.run(expose_as_a2a_server())
```



---

### 四、MCP + A2A 联合使用

在实际生产环境中，一个完整的智能体通常同时需要 MCP 和 A2A：

```
┌─────────────────────────────────────────────────────────┐
│                    完整智能体架构                          │
│                                                          │
│  ┌─────────────┐                                         │
│  │   User      │                                         │
│  └──────┬──────┘                                         │
│         │                                                │
│  ┌──────▼──────┐                                        │
│  │ AgentScope  │                                        │
│  │   Agent     │                                        │
│  │             │                                        │
│  │  ┌───────┐  │      A2A Protocol                     │
│  │  │ A2A   │  │◄────────────────────────────────────►  │
│  │  │Client │  │      与其他框架的智能体协作              │
│  │  └───────┘  │                                        │
│  │             │                                        │
│  │  ┌───────┐  │      MCP Protocol                      │
│  │  │ MCP   │  │◄────────────────────────────────────►  │
│  │  │Client │  │      调用外部工具（数据库、文件系统等）    │
│  │  └───────┘  │                                        │
│  └─────────────┘                                        │
│                                                          │
│  工具层: MCP (Agent ↔ Tools)                             │
│  智能体层: A2A (Agent ↔ Agent)                          │
└─────────────────────────────────────────────────────────┘
```



---

### 五、将 AgentScope 应用暴露为 MCP 服务器

AgentScope 不仅可以作为 MCP 客户端消费外部工具，还可以将自身的多智能体应用封装为 MCP 服务器，供其他框架调用：

```python
from agentscope.service import ServiceToolkit
from agentscope.mcp import MCPServer

# 创建智能体应用
agent = ReActAgent(
    name="智能客服",
    sys_prompt="你是专业的客服智能体。",
    model_config_name="my-qwen",
)

# 封装为 MCP 服务器
server = MCPServer(
    name="customer-service-mcp",
    agent=agent,
    tools=["answer_question", "create_ticket", "escalate"],  # 暴露的工具
)

# 启动 MCP 服务器（StdIO 模式）
server.run_stdio()

# 或启动 HTTP 模式
# server.run_http(host="0.0.0.0", port=8000)
```



---

### 六、本节小结

| 协议 | 作用 | AgentScope 支持 |
|------|------|-----------------|
| **MCP** | Agent ↔ 工具/数据/API | ✅ HTTP (SSE/Streamable) + StdIO，有状态/无状态客户端，Nacos 服务发现 |
| **A2A** | Agent ↔ Agent | ✅ Agent Card 发现，Task 生命周期管理，SSE 流式，OAuth2 认证 |
| **联合使用** | 工具层 + 智能体层 | ✅ 同一智能体可同时使用 MCP 调用工具和 A2A 协作 |

**关键设计优势：**
- **统一接口**：MCP 工具和普通 `@tool` 装饰器注册的工具使用相同接口
- **无状态客户端**：`HttpStatelessClient` 每次调用新建会话，避免状态污染
- **细粒度控制**：支持获取单个工具函数，也支持批量注册
- **双向暴露**：既可消费 MCP 服务，也可将自身暴露为 MCP 服务器

---

