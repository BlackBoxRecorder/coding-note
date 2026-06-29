---
title: 构建完整的 Client-Server 应用
---

## 第九节：构建完整的 Client-Server 应用

### 1. 项目架构设计

我们将构建一个完整的「智能文档助手」应用，包含：
- **Server**：提供文档读取、搜索、分析工具
- **Client**：连接服务器，协调多轮工具调用，处理错误恢复

**通信流程：**

```
Client (Agent)          Server (FastMCP)
     |                        |
     |-- tools/list --------->|  发现能力
     |<-- tool definitions ---|
     |                        |
     |-- tools/call --------->|  调用工具
     |<-- tool result --------|
     |                        |
     |-- resources/read ----->|  读取资源
     |<-- resource data ------|
     |                        |
     |-- prompts/get -------->|  获取提示
     |<-- prompt messages ----|
```

### 2. 服务端实现

```python
# server.py
import json
from pathlib import Path
from datetime import datetime
from fastmcp import FastMCP, Context
from fastmcp.exceptions import ToolError
from fastmcp.server.lifespan import lifespan

# 模拟文档数据库
DOCUMENTS = {
    "doc1": {"title": "MCP 协议介绍", "content": "MCP 是一种标准化协议...", "tags": ["mcp", "protocol"]},
    "doc2": {"title": "FastMCP 快速入门", "content": "FastMCP 是 Python 中构建 MCP 的标准框架...", "tags": ["fastmcp", "python"]},
    "doc3": {"title": "AI Agent 架构设计", "content": "Agent 架构通常包含感知、推理、行动三个模块...", "tags": ["ai", "agent"]},
}

# Lifespan：初始化共享状态
@lifespan
async def app_lifespan(server):
    """初始化文档索引和统计信息"""
    stats = {"requests": 0, "started_at": datetime.now().isoformat()}
    print("文档服务器启动...")
    yield {"stats": stats, "documents": DOCUMENTS}
    print("文档服务器关闭...")

mcp = FastMCP("智能文档助手", lifespan=app_lifespan)

# === 工具 ===

@mcp.tool()
def search_documents(query: str, ctx: Context) -> list[dict]:
    """
    搜索文档。

    Args:
        query: 搜索关键词
    """
    stats = ctx.lifespan_context["stats"]
    stats["requests"] += 1

    docs = ctx.lifespan_context["documents"]
    results = []
    for doc_id, doc in docs.items():
        if query.lower() in doc["title"].lower() or query.lower() in doc["content"].lower():
            results.append({"id": doc_id, **doc})

    return results

@mcp.tool()
def get_document(doc_id: str, ctx: Context) -> dict:
    """
    获取指定文档的完整内容。

    Args:
        doc_id: 文档 ID
    """
    docs = ctx.lifespan_context["documents"]
    if doc_id not in docs:
        raise ToolError(f"文档不存在：{doc_id}")

    stats = ctx.lifespan_context["stats"]
    stats["requests"] += 1

    return {"id": doc_id, **docs[doc_id]}

@mcp.tool()
def analyze_document(doc_id: str, ctx: Context) -> dict:
    """
    分析文档，返回摘要、关键词和阅读难度。

    Args:
        doc_id: 文档 ID
    """
    doc = get_document(doc_id, ctx)
    content = doc["content"]

    # 模拟分析
    word_count = len(content)
    keywords = [tag for tag in doc.get("tags", [])]

    return {
        "doc_id": doc_id,
        "word_count": word_count,
        "keywords": keywords,
        "summary": content[:50] + "...",
        "readability": "简单" if word_count < 100 else "中等"
    }

# === 资源 ===

@mcp.resource("docs://list")
def list_all_documents() -> str:
    """列出所有可用文档"""
    return json.dumps([
        {"id": k, "title": v["title"], "tags": v["tags"]}
        for k, v in DOCUMENTS.items()
    ])

@mcp.resource("docs://{doc_id}/meta")
def get_document_meta(doc_id: str) -> str:
    """获取文档元数据"""
    if doc_id not in DOCUMENTS:
        raise ToolError(f"文档不存在：{doc_id}")
    doc = DOCUMENTS[doc_id]
    return json.dumps({"id": doc_id, "title": doc["title"], "tags": doc["tags"]})

# === 提示模板 ===

@mcp.prompt()
def summarize_prompt(doc_id: str) -> str:
    """生成文档摘要的提示模板"""
    return f"""请为文档「{doc_id}」生成一份简洁的摘要。
要求：
1. 不超过 100 字
2. 保留核心观点
3. 使用中文"""

@mcp.prompt()
def compare_prompt(doc_id_1: str, doc_id_2: str) -> str:
    """生成文档对比的提示模板"""
    return f"""请对比以下两篇文档的异同：
文档 A：{doc_id_1}
文档 B：{doc_id_2}

请从以下维度分析：
1. 主题相关性
2. 内容深度
3. 适用场景"""

if __name__ == "__main__":
    mcp.run()
```

### 3. 客户端实现：基础连接

```python
# client_basic.py
import asyncio
from fastmcp import Client

async def basic_demo():
    """基础客户端演示：连接、发现、调用"""
    async with Client("./server.py") as client:
        # 1. 连接检查
        await client.ping()
        print("连接成功")

        # 2. 发现工具
        tools = await client.list_tools()
        print(f"\n可用工具 ({len(tools)} 个):")
        for tool in tools:
            print(f"  - {tool.name}: {tool.description}")

        # 3. 发现资源
        resources = await client.list_resources()
        print(f"\n可用资源 ({len(resources)} 个):")
        for res in resources:
            print(f"  - {res.uri}: {res.name}")

        # 4. 发现提示模板
        prompts = await client.list_prompts()
        print(f"\n可用提示模板 ({len(prompts)} 个):")
        for prompt in prompts:
            print(f"  - {prompt.name}: {prompt.description}")

        # 5. 调用工具
        print("\n--- 搜索 'MCP' ---")
        result = await client.call_tool("search_documents", {"query": "MCP"})
        print(result.data)

        # 6. 读取资源
        print("\n--- 读取文档列表 ---")
        docs = await client.read_resource("docs://list")
        print(docs)

        # 7. 获取提示
        print("\n--- 获取摘要提示 ---")
        prompt_result = await client.get_prompt("summarize_prompt", {"doc_id": "doc1"})
        for msg in prompt_result.messages:
            print(f"[{msg.role}]: {msg.content.text[:50]}...")

asyncio.run(basic_demo())
```

### 4. 客户端实现：多轮工具调用与错误恢复

```python
# client_advanced.py
import asyncio
from fastmcp import Client
from fastmcp.exceptions import McpError

async def safe_call_tool(client, tool_name: str, params: dict, max_retries: int = 2):
    """
    安全调用工具，带重试和错误恢复。

    Args:
        client: MCP 客户端
        tool_name: 工具名
        params: 参数
        max_retries: 最大重试次数
    """
    for attempt in range(max_retries + 1):
        try:
            result = await client.call_tool(tool_name, params)
            return {"success": True, "data": result.data}
        except McpError as e:
            error_msg = str(e)
            print(f"  调用失败 (尝试 {attempt + 1}/{max_retries + 1}): {error_msg}")

            if attempt < max_retries:
                # 根据错误类型决定重试策略
                if "not found" in error_msg.lower():
                    print("  -> 错误：资源不存在，跳过重试")
                    break
                elif "timeout" in error_msg.lower():
                    print("  -> 等待 2 秒后重试...")
                    await asyncio.sleep(2)
                else:
                    print("  -> 立即重试...")
            else:
                print("  -> 达到最大重试次数，放弃")
                return {"success": False, "error": error_msg}

    return {"success": False, "error": "不可恢复的错误"}

async def multi_turn_workflow():
    """
    多轮工具调用工作流：
    1. 搜索文档
    2. 获取最相关文档的详情
    3. 分析文档
    4. 获取对比提示（如果有多个相关文档）
    """
    async with Client("./server.py") as client:
        print("=== 多轮工具调用工作流 ===\n")

        # 第 1 轮：搜索
        print("第 1 轮：搜索 'FastMCP'")
        search_result = await safe_call_tool(
            client, "search_documents", {"query": "FastMCP"}
        )

        if not search_result["success"]:
            print("搜索失败，工作流终止")
            return

        docs = search_result["data"]
        print(f"找到 {len(docs)} 个相关文档")

        if not docs:
            print("无相关文档，工作流终止")
            return

        # 第 2 轮：获取第一个文档的详情
        primary_doc = docs[0]
        doc_id = primary_doc["id"]
        print(f"\n第 2 轮：获取文档 '{doc_id}' 详情")

        detail_result = await safe_call_tool(
            client, "get_document", {"doc_id": doc_id}
        )

        if not detail_result["success"]:
            print("获取详情失败，尝试下一个文档...")
            if len(docs) > 1:
                doc_id = docs[1]["id"]
                detail_result = await safe_call_tool(
                    client, "get_document", {"doc_id": doc_id}
                )

        if not detail_result["success"]:
            print("无法获取任何文档详情，工作流终止")
            return

        print(f"文档详情：{detail_result['data']}")

        # 第 3 轮：分析文档
        print(f"\n第 3 轮：分析文档 '{doc_id}'")
        analysis_result = await safe_call_tool(
            client, "analyze_document", {"doc_id": doc_id}
        )

        if analysis_result["success"]:
            print(f"分析结果：{analysis_result['data']}")
        else:
            print("分析失败，但继续工作流...")

        # 第 4 轮：如果有多个文档，获取对比提示
        if len(docs) >= 2:
            doc_id_2 = docs[1]["id"]
            print(f"\n第 4 轮：获取 '{doc_id}' vs '{doc_id_2}' 对比提示")
            prompt_result = await safe_call_tool(
                client, "compare_prompt",
                {"doc_id_1": doc_id, "doc_id_2": doc_id_2}
            )

            if prompt_result["success"]:
                for msg in prompt_result["data"].messages:
                    print(f"提示内容：{msg.content.text[:100]}...")

        print("\n=== 工作流完成 ===")

async def error_recovery_demo():
    """错误恢复演示：处理各种错误场景"""
    async with Client("./server.py") as client:
        print("=== 错误恢复演示 ===\n")

        # 场景 1：调用不存在的工具
        print("场景 1：调用不存在的工具")
        result = await safe_call_tool(client, "nonexistent_tool", {})
        print(f"结果：{result}\n")

        # 场景 2：参数类型错误
        print("场景 2：参数类型错误（传入字符串而非整数）")
        # 注意：FastMCP 会在调用前验证参数类型
        result = await safe_call_tool(
            client, "search_documents", {"query": 12345}
        )
        print(f"结果：{result}\n")

        # 场景 3：业务逻辑错误（文档不存在）
        print("场景 3：业务逻辑错误（文档不存在）")
        result = await safe_call_tool(
            client, "get_document", {"doc_id": "nonexistent"}
        )
        print(f"结果：{result}\n")

        # 场景 4：成功调用
        print("场景 4：正常调用")
        result = await safe_call_tool(
            client, "search_documents", {"query": "AI"}
        )
        if result["success"]:
            print(f"找到 {len(result['data'])} 个文档")
        print()

async def main():
    await multi_turn_workflow()
    print("\n" + "="*50 + "\n")
    await error_recovery_demo()

asyncio.run(main())
```

### 5. 客户端实现：动态能力发现

```python
# client_discovery.py
import asyncio
from fastmcp import Client

async def dynamic_discovery():
    """
    动态发现服务器能力并自适应调用。
    不硬编码工具名，而是根据服务器返回的元数据决定操作。
    """
    async with Client("./server.py") as client:
        print("=== 动态能力发现 ===\n")

        # 获取所有工具
        tools = await client.list_tools()
        tool_map = {t.name: t for t in tools}

        print("服务器能力清单：")
        for name, tool in tool_map.items():
            args = [arg.name for arg in tool.arguments]
            print(f"  {name}({', '.join(args)})")

        # 自适应搜索：如果服务器有 search 相关工具，就使用它
        search_tools = [name for name in tool_map if "search" in name.lower()]
        if search_tools:
            print(f"\n发现搜索工具：{search_tools[0]}")
            result = await client.call_tool(search_tools[0], {"query": "MCP"})
            print(f"搜索结果：{result.data}")

        # 自适应分析：如果服务器有 analyze 相关工具
        analyze_tools = [name for name in tool_map if "analyze" in name.lower()]
        if analyze_tools and result.data:
            doc_id = result.data[0]["id"]
            print(f"\n发现分析工具：{analyze_tools[0]}")
            analysis = await client.call_tool(
                analyze_tools[0], {"doc_id": doc_id}
            )
            print(f"分析结果：{analysis.data}")

        # 检查资源支持
        resources = await client.list_resources()
        if resources:
            print(f"\n服务器支持资源访问，共 {len(resources)} 个资源")
            # 读取第一个资源
            first_res = resources[0]
            content = await client.read_resource(first_res.uri)
            print(f"资源 '{first_res.uri}' 内容预览：{str(content)[:100]}...")

        # 检查提示模板支持
        prompts = await client.list_prompts()
        if prompts:
            print(f"\n服务器支持提示模板，共 {len(prompts)} 个模板")
            for p in prompts:
                print(f"  - {p.name}")

asyncio.run(dynamic_discovery())
```

### 6. 运行与测试

```bash
# 1. 启动服务器（stdio 模式，用于本地测试）
python server.py

# 2. 在另一个终端运行客户端
python client_basic.py
python client_advanced.py
python client_discovery.py

# 3. 使用 SSE 传输测试
# 终端 1：启动 SSE 服务器
python -c "from server import mcp; mcp.run(transport='sse', port=8000)"

# 终端 2：修改客户端连接地址
# client = Client("http://localhost:8000/mcp")
```

### 7. 关键设计模式总结

| 模式 | 说明 | 应用场景 |
|------|------|---------|
| **能力发现** | 运行时查询工具/资源/提示列表 | 构建通用 Agent，不硬编码工具名 |
| **多轮调用** | 前一轮结果作为后一轮输入 | 复杂工作流：搜索→详情→分析 |
| **错误恢复** | 重试、降级、跳过 | 网络不稳定、服务暂时不可用 |
| **动态路由** | 根据工具名模式匹配 | 适配不同版本的服务器 |
| **安全包装** | `safe_call_tool` 统一处理异常 | 防止单点故障导致整个流程崩溃 |

---

### 本节小结

- 完整应用包含 Server（工具/资源/提示）和 Client（连接/调用/协调）
- Client 使用 `async with Client(...)` 建立连接，自动管理生命周期
- 多轮调用：前一轮结果驱动后一轮操作，形成工作流
- 错误恢复：重试机制、降级策略、优雅跳过，确保工作流韧性
- 动态发现：运行时查询服务器能力，构建自适应 Agent
- FastMCP 的 `Context` 和 `lifespan` 让服务器状态管理变得简单
