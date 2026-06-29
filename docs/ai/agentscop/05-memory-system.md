---
title: 记忆系统
---

## 第五节：记忆系统

AgentScope 设计了**分层记忆管理系统**，将短期记忆与长期记忆有机结合，让智能体既能记住当前对话上下文，又能积累跨会话的用户偏好和知识。

---

### 一、记忆系统架构概览

AgentScope 的记忆体系分为两大层次：

| 层次 | 实现类 | 作用 | 持久化 |
|------|--------|------|--------|
| **短期记忆** | `InMemoryMemory` | 存储当前会话的完整对话历史 | 可选（需 SessionManager） |
| **长期记忆** | `Mem0LongTermMemory` / `ReMeLongTermMemory` / `BailianLongTermMemory` | 跨会话持久化用户偏好和知识 | 自动持久化 |



```
┌─────────────────────────────────────────────┐
│              ReActAgent                      │
│  ┌─────────────────────────────────────┐    │
│  │        Short-term Memory            │    │
│  │    (InMemoryMemory)                 │    │
│  │  - 当前会话对话历史 (List<Msg>)      │    │
│  │  - 为 LLM 提供直接上下文             │    │
│  └─────────────────────────────────────┘    │
│              ↑ record / retrieve            │
│  ┌─────────────────────────────────────┐    │
│  │        Long-term Memory             │    │
│  │  (Mem0 / ReMe / Bailian)            │    │
│  │  - 用户偏好、跨会话知识              │    │
│  │  - 向量检索（RAG 技术）              │    │
│  │  - 自动持久化存储                    │    │
│  └─────────────────────────────────────┘    │
│              ↑ record / retrieve            │
│  ┌─────────────────────────────────────┐    │
│  │     Vector Database                 │    │
│  │  (Chroma / Milvus / DashVector)     │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```



---

### 二、短期记忆：InMemoryMemory

`InMemoryMemory` 是默认的短期记忆实现，所有 `DialogAgent` 和 `ReActAgent` 内部都会自动使用它。

#### 2.1 基本特性

- **简单内存存储**：消息存储在内存列表中
- **无上下文管理**：消息会无限增长，直到超出模型上下文窗口
- **适合简单短对话**：对于长对话需要配合记忆压缩或摘要



#### 2.2 使用方式

```python
from agentscope.memory import InMemoryMemory
from agentscope.agents import ReActAgent

# 方式一：智能体自动创建（默认）
agent = ReActAgent(
    name="Friday",
    sys_prompt="You're a helpful assistant.",
    model_config_name="my-qwen",
)
# agent 内部自动使用 InMemoryMemory

# 方式二：手动指定（可配置参数）
memory = InMemoryMemory(
    max_messages=100,    # 限制最大消息数
    summarization=True,  # 自动摘要旧消息
)

agent = ReActAgent(
    name="Friday",
    sys_prompt="You're a helpful assistant.",
    model_config_name="my-qwen",
    memory=memory,
)
```



#### 2.3 访问和清空记忆

```python
# 获取对话历史
history = agent.memory.get_messages()
for msg in history:
    print(f"{msg.name}: {msg.content}")

# 清空短期记忆（用于测试长期记忆是否生效）
await agent.memory.clear()
```



#### 2.4 短期记忆持久化

AgentScope 通过 `SessionManager` 支持会话的保存和恢复：

```python
from agentscope.session import SessionManager, JsonSession

# 创建 SessionManager
session_manager = SessionManager.forSessionId("session-001")
    .withSession(JsonSession("./sessions/"))
    .addComponent(agent)
    .addComponent(agent.memory)

# 加载已有会话（如果存在）
session_manager.loadIfExists()

# ... 进行多轮对话 ...

# 保存会话
session_manager.saveSession()
```



---

### 三、长期记忆

长期记忆解决的是**跨会话**的信息持久化问题。AgentScope 提供了三种长期记忆实现：

| 实现 | 底层技术 | 特点 |
|------|----------|------|
| `Mem0LongTermMemory` | Mem0 库 + 向量存储 | 开箱即用，支持向量检索 |
| `ReMeLongTermMemory` | ReMe 框架 | 文件化记忆，支持 wikilinks 和渐进式混合搜索 |
| `BailianLongTermMemory` | 阿里云百炼记忆库 | 阿里云生态集成 |



#### 3.1 Mem0 长期记忆

Mem0 是一个流行的 AI 记忆层，AgentScope 对其进行了封装。

**基础用法：**

```python
import os
import asyncio
from agentscope.memory import Mem0LongTermMemory
from agentscope.embedding import DashScopeTextEmbedding
from agentscope.model import DashScopeChatModel
from agentscope.message import Msg

# 创建长期记忆实例
long_term_memory = Mem0LongTermMemory(
    agent_name="Friday",
    user_name="user_123",
    model=DashScopeChatModel(
        model_name="qwen-max-latest",
        api_key=os.environ.get("DASHSCOPE_API_KEY"),
    ),
    embedding_model=DashScopeTextEmbedding(
        model_name="text-embedding-v2",
        api_key=os.environ.get("DASHSCOPE_API_KEY"),
    ),
    on_disk=False,  # False=内存模式（测试用），True=持久化
)

async def basic_usage():
    # 记录记忆
    await long_term_memory.record(
        [Msg(name="user", content="我喜欢住民宿", role="user")]
    )

    # 检索记忆
    results = await long_term_memory.retrieve(
        [Msg(name="user", content="我的住宿偏好是什么", role="user")]
    )
    print(f"检索结果: {results}")
    # 输出: 检索结果: Likes staying in homestays

asyncio.run(basic_usage())
```



**使用 Chroma 向量数据库（本地持久化）：**

```python
from mem0.vector_stores.configs import VectorStoreConfig

vector_store_config = VectorStoreConfig(
    provider="chroma",
    config={
        "path": "/tmp/my_chroma",  # Chroma 数据存储路径
    }
)

long_term_memory = Mem0LongTermMemory(
    agent_name="Friday",
    user_name="user_0",
    model=DashScopeChatModel(...),
    embedding_model=DashScopeTextEmbedding(...),
    vector_store_config=vector_store_config,
    on_disk=False,
)
```



#### 3.2 ReMe 长期记忆

ReMe（Remember Me, Refine Me）是 AgentScope 团队自研的记忆管理工具包，核心理念是**"记忆即文件"**。

**核心特点：**

- **Markdown 文件化**：记忆以 Markdown 文件存储，带 frontmatter 和 wikilinks
- **渐进式混合搜索**：结合 wikilinks、BM25 关键词匹配和语义嵌入检索
- **自进化知识库**：自动将对话和资源转化为长期记忆，自动构建链接关系
- **Agent 友好**：通过 SKILL.md + CLI 集成，方便不同 Agent 读写维护



**使用示例：**

```python
from agentscope.memory import ReMeLongTermMemory

reme_memory = ReMeLongTermMemory(
    user_id="example_user",
    api_base_url="http://localhost:8002",
)
```



#### 3.3 百炼长期记忆

基于阿里云百炼平台的记忆库：

```python
from agentscope.memory import BailianLongTermMemory

bailian_memory = BailianLongTermMemory(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    user_id="your_user_id",
    memory_library_id="your_library_id",
    project_id="your_project_id",
    profile_schema="your_profile_schema",
)
```



---

### 四、长期记忆与 ReActAgent 集成

`ReActAgent` 支持三种长期记忆模式：

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| `static_control` | 开发者显式控制记忆操作 | 需要精确控制记忆读写时机 |
| `agent_control` | 智能体通过工具调用自主管理记忆 | 让智能体自己决定何时记、何时查 |
| `both` | 同时启用两种模式 | 灵活性与控制性兼顾 |



#### 4.1 static_control 模式

```python
from agentscope.agents import ReActAgent
from agentscope.memory import InMemoryMemory, Mem0LongTermMemory

agent = ReActAgent(
    name="Friday",
    sys_prompt="你是一个有长期记忆能力的助手。",
    model=DashScopeChatModel(...),
    formatter=DashScopeChatFormatter(),
    toolkit=Toolkit(),
    memory=InMemoryMemory(),
    long_term_memory=long_term_memory,
    long_term_memory_mode="static_control",  # 开发者控制
)

# 开发者手动记录和检索
async def record_preferences():
    msg = Msg("user", "我去杭州旅行喜欢住民宿", "user")
    await agent(msg)  # 正常对话

    # 手动记录到长期记忆
    await long_term_memory.record([msg])
```



#### 4.2 agent_control 模式（推荐）

在此模式下，`ReActAgent` 会自动注册两个工具函数：
- `record_to_memory` — 记录信息到长期记忆
- `retrieve_from_memory` — 从长期记忆检索信息

```python
agent = ReActAgent(
    name="Friday",
    sys_prompt="""你是一个有长期记忆能力的助手。

## 记忆管理指南：
1. **记录记忆**：当用户分享个人信息、偏好、习惯时，务必使用 `record_to_memory` 记录。
2. **检索记忆**：回答关于用户偏好、过往信息的问题前，必须先调用 `retrieve_from_memory` 检查记忆。不要仅依赖当前对话上下文。
3. **何时检索**：用户问"我喜欢什么？"、"我的偏好是什么？"、"你了解我什么？"时，必须先检索记忆。
""",
    model=DashScopeChatModel(...),
    formatter=DashScopeChatFormatter(),
    toolkit=Toolkit(),
    memory=InMemoryMemory(),
    long_term_memory=long_term_memory,
    long_term_memory_mode="agent_control",  # 智能体自主控制
)

# 测试：先记录偏好，再清空短期记忆，最后查询
async def test_memory():
    # 用户分享偏好
    msg1 = Msg("user", "我去杭州旅行喜欢住民宿", "user")
    response1 = await agent(msg1)
    print(f"Agent: {response1.get_text_content()}")

    # 清空短期记忆，模拟新会话
    await agent.memory.clear()

    # 查询偏好 —— 智能体应该自动调用 retrieve_from_memory
    msg2 = Msg("user", "我有什么偏好？简要回答。", "user")
    response2 = await agent(msg2)
    print(f"Agent: {response2.get_text_content()}")
    # 预期输出：你喜欢在杭州旅行时住民宿。

asyncio.run(test_memory())
```



---

### 五、自定义长期记忆

AgentScope 提供了 `LongTermMemoryBase` 基类，开发者可以继承它实现自定义长期记忆：

```python
from agentscope.memory import LongTermMemoryBase
from agentscope.message import Msg

class MyCustomMemory(LongTermMemoryBase):
    async def record(self, messages: list[Msg]) -> None:
        """记录消息到长期记忆（static_control 模式必需）"""
        # 自定义存储逻辑
        pass

    async def retrieve(self, messages: list[Msg]) -> str:
        """从长期记忆检索信息（static_control 模式必需）"""
        # 自定义检索逻辑
        return ""

    async def record_to_memory(self, content: str) -> str:
        """记录到记忆（agent_control 模式必需）"""
        # 自定义存储逻辑
        return "已记录"

    async def retrieve_from_memory(self, query: str) -> str:
        """从记忆检索（agent_control 模式必需）"""
        # 自定义检索逻辑
        return "检索结果"
```



---

### 六、记忆压缩与摘要

对于长对话，短期记忆会不断增长，可能超出 LLM 的上下文窗口。AgentScope 提供了以下策略：

```python
from agentscope.memory import InMemoryMemory

memory = InMemoryMemory(
    max_messages=100,      # 限制最大消息数
    summarization=True,    # 启用自动摘要
)
```

当消息数超过 `max_messages` 时，旧消息会被自动摘要压缩，保留关键信息。



---

### 七、本节小结

| 要点 | 内容 |
|------|------|
| **短期记忆** | `InMemoryMemory` 存储当前会话对话历史，支持 SessionManager 持久化 |
| **长期记忆** | `Mem0LongTermMemory`（Mem0）、`ReMeLongTermMemory`（ReMe）、`BailianLongTermMemory`（百炼） |
| **记忆模式** | `static_control`（开发者控制）、`agent_control`（智能体自主）、`both`（两者兼顾） |
| **agent_control 工具** | 自动注册 `record_to_memory` 和 `retrieve_from_memory` |
| **向量存储** | 支持 Chroma、Milvus、DashVector 等向量数据库 |
| **自定义记忆** | 继承 `LongTermMemoryBase` 实现自定义长期记忆 |
| **记忆压缩** | `max_messages` + `summarization` 自动摘要旧消息 |

---

