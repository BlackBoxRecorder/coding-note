---
title: FastMCP Client 基础
---

## 第五节：FastMCP Client 基础

### 1. Client 概述

FastMCP 提供了 `Client` 类，让你从 Python 代码中直接连接和操作任何 MCP 服务器，无需手动处理 JSON-RPC 协议细节。

**使用场景：**
- 本地或 CI 中测试服务器
- 编写确定性脚本调用 MCP 工具
- 构建更高级别的 Agent 或 UI 的基础层

**重要特点：** FastMCP Client 不是「智能」的，你需要显式调用方法，完全控制调用流程。

### 2. 创建 Client 的四种方式

FastMCP Client 会根据传入的参数**自动推断传输方式**：

```python
from fastmcp import Client, FastMCP

# 方式一：内存服务器（最快，适合测试）
server = FastMCP("TestServer")
client = Client(server)

# 方式二：本地 Python stdio 服务器
client = Client("./server.py")

# 方式三：远程 HTTP/SSE 服务器
client = Client("http://localhost:8000/mcp")

# 方式四：多服务器配置（自动前缀区分）
client = Client({
    "mcpServers": {
        "weather": {"url": "https://weather-api.example.com/mcp"},
        "assistant": {"command": "python", "args": ["./assistant_server.py"]}
    }
})
```

### 3. 基本操作流程

所有客户端操作必须在 `async with client:` 上下文中执行，以确保连接正确打开和关闭：

```python
import asyncio
from fastmcp import Client

async def main():
    async with Client("./server.py") as client:
        # 1. 连接检查
        await client.ping()

        # 2. 列出可用工具
        tools = await client.list_tools()
        print("可用工具：", [t.name for t in tools])

        # 3. 调用工具
        result = await client.call_tool("add", {"a": 5, "b": 3})
        print("结果：", result.data)

asyncio.run(main())
```

### 4. 核心操作方法

#### 工具操作

```python
async with client:
    # 列出所有工具
    tools = await client.list_tools()
    for tool in tools:
        print(f"{tool.name}: {tool.description}")
        print(f"  参数: {[arg.name for arg in tool.arguments]}")

    # 调用工具（参数为字典）
    result = await client.call_tool("multiply", {"a": 4, "b": 5})
    print(result.data)  # -> 20

    # 调用带复杂参数的工具
    result = await client.call_tool(
        "analyze_data",
        {
            "data": [1, 2, 3, 4, 5],
            "method": "average"
        }
    )
```

#### 资源操作

```python
async with client:
    # 列出所有资源
    resources = await client.list_resources()
    print("可用资源：", [r.uri for r in resources])

    # 读取静态资源
    config = await client.read_resource("config://app")
    print("配置：", config)

    # 读取动态资源
    weather = await client.read_resource("weather://beijing/current")
    print("天气：", weather)
```

#### 提示模板操作

```python
async with client:
    # 列出所有提示模板
    prompts = await client.list_prompts()
    print("可用提示：", [p.name for p in prompts])

    # 获取渲染后的提示
    result = await client.get_prompt("analyze_code", {
        "code": "x = 1\nprint(x)",
        "language": "python"
    })

    # 访问返回的消息
    for message in result.messages:
        print(f"角色: {message.role}")
        print(f"内容: {message.content.text}")
```

### 5. 多服务器客户端

当使用多服务器配置时，工具名和资源 URI 会自动添加服务器前缀，避免命名冲突：

```python
client = Client({
    "mcpServers": {
        "weather": {"url": "https://weather.example.com/mcp"},
        "finance": {"url": "https://finance.example.com/mcp"}
    }
})

async with client:
    # 工具名会自动添加前缀
    tools = await client.list_tools()
    # 例如: "weather_get_forecast", "finance_get_stock_price"

    # 调用时需要使用完整前缀名
    result = await client.call_tool("weather_get_forecast", {"city": "Beijing"})
```

**注意：** 提示模板（prompts）在多服务器模式下不需要前缀，可以直接访问。

### 6. 使用 stdio 传输连接本地服务器

stdio 是最常见的传输方式，Client 会启动一个子进程并与其通信：

```python
import asyncio
from fastmcp import Client

async def test_stdio_server():
    # Client 会自动启动 server.py 作为子进程
    async with Client("./server.py") as client:
        tools = await client.list_tools()
        print(f"可用工具: {[t.name for t in tools]}")

        result = await client.call_tool("add_numbers", {"a": 5, "b": 3})
        print(f"5 + 3 = {result.data}")

asyncio.run(test_stdio_server())
```

### 7. 使用 SSE 传输连接远程服务器

SSE（Server-Sent Events）通过 HTTP 流式通信：

```python
# 服务器端：使用 SSE 传输
# server.py
from fastmcp import FastMCP

mcp = FastMCP("RemoteServer")

@mcp.tool()
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b

if __name__ == "__main__":
    mcp.run(transport="sse", host="0.0.0.0", port=8000)
```

```python
# 客户端：连接 SSE 服务器
import asyncio
from fastmcp import Client

async def test_sse_client():
    async with Client("http://localhost:8000/mcp") as client:
        await client.ping()

        result = await client.call_tool("multiply", {"a": 6, "b": 7})
        print(f"6 * 7 = {result.data}")

asyncio.run(test_sse_client())
```

### 8. 完整示例：Client 测试套件

```python
import asyncio
from fastmcp import Client

async def full_test():
    async with Client("./server.py") as client:
        print("=== 连接测试 ===")
        await client.ping()
        print("连接成功")

        print("\n=== 工具测试 ===")
        tools = await client.list_tools()
        for tool in tools:
            print(f"  - {tool.name}: {tool.description}")

        if tools:
            tool = tools[0]
            print(f"\n调用工具 {tool.name}...")
            # 根据工具参数构造调用
            result = await client.call_tool(tool.name, {"a": 1, "b": 2})
            print(f"结果: {result.data}")

        print("\n=== 资源测试 ===")
        resources = await client.list_resources()
        for res in resources:
            print(f"  - {res.uri}: {res.name}")

        if resources:
            res = resources[0]
            print(f"\n读取资源 {res.uri}...")
            content = await client.read_resource(res.uri)
            print(f"内容: {content[:200]}...")

        print("\n=== 提示模板测试 ===")
        prompts = await client.list_prompts()
        for prompt in prompts:
            print(f"  - {prompt.name}: {prompt.description}")

        if prompts:
            prompt = prompts[0]
            print(f"\n获取提示 {prompt.name}...")
            result = await client.get_prompt(prompt.name, {})
            for msg in result.messages:
                print(f"  [{msg.role}]: {msg.content.text[:100]}")

asyncio.run(full_test())
```

### 9. 原始 MCP 协议访问

如果需要访问完整的 MCP 协议对象（而非简化后的结果），可以使用 `*_mcp` 方法：

```python
async with client:
    # 返回完整的 ListPromptsResult 对象
    raw_result = await client.list_prompts_mcp()
    print(raw_result.prompts)  # 完整的协议对象

    # 返回完整的 GetPromptResult 对象
    raw_prompt = await client.get_prompt_mcp("example", {"arg": "value"})
    print(raw_prompt.messages)
```

### 10. 错误处理

```python
import asyncio
from fastmcp import Client
from fastmcp.exceptions import McpError

async def safe_call():
    async with Client("./server.py") as client:
        try:
            result = await client.call_tool("nonexistent_tool", {})
        except McpError as e:
            print(f"MCP 错误: {e}")
        except RuntimeError as e:
            print(f"连接错误: {e}")

asyncio.run(safe_call())
```

---

### 本节小结

- `Client` 自动推断传输方式（内存、stdio、SSE、HTTP）
- 所有操作必须在 `async with client:` 上下文中执行
- 核心方法：`list_tools()`、`call_tool()`、`list_resources()`、`read_resource()`、`list_prompts()`、`get_prompt()`
- 多服务器配置时工具名自动添加前缀，提示模板不需要前缀
- 使用 `*_mcp` 方法获取完整的 MCP 协议对象
