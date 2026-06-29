---
title: 基础智能体 — DialogAgent
---

## 第三节：基础智能体 — DialogAgent

AgentScope 内置了多种智能体类型，其中 `DialogAgent` 是最基础、最常用的一个。本节将系统讲解它的用法，以及与之配套的 `UserAgent` 和 `DictDialogAgent`。

---

### 一、内置智能体概览

AgentScope 当前内置了以下智能体类型：

| 智能体类 | 说明 |
|---------|------|
| `DialogAgent` | 基础对话智能体，用自然语言交流 |
| `DictDialogAgent` | 结构化输出对话智能体，返回字典格式 |
| `UserAgent` | 用户代理，用于人机交互 |
| `ReActAgent` | 推理-行动循环智能体，支持工具调用（下节讲） |
| `LlamaIndexAgent` | RAG 智能体，支持知识库检索 |



---

### 二、DialogAgent — 基础对话智能体

`DialogAgent` 是 AgentScope 中最简单的智能体，它接收消息、调用 LLM、返回自然语言回复。

#### 2.1 基本用法

```python
import agentscope
from agentscope.agents import DialogAgent
from agentscope.message import Msg

# 1. 初始化框架
agentscope.init(
    model_configs={
        "config_name": "my-qwen-max",
        "model_name": "qwen-max",
        "model_type": "dashscope_chat",
        "api_key": "sk-xxx",
    }
)

# 2. 创建 DialogAgent
alice = DialogAgent(
    name="Alice",                          # 智能体名称（必填）
    model_config_name="my-qwen-max",       # 模型配置名（必填）
    sys_prompt="You're a helpful assistant named Alice.",  # 系统提示词
)

# 3. 发送消息并获取回复
msg = Msg(name="Bob", content="Hi! What's your name?", role="user")
response = alice(msg)

# 输出: Alice: Hello, Bob! My name is Alice. It's nice to meet you.
```



#### 2.2 关键参数详解

| 参数 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `name` | `str` | ✅ | 智能体名称，在多智能体对话中用于区分身份 |
| `model_config_name` | `str` | ✅ | 模型配置名，对应 `agentscope.init` 中的 `config_name` |
| `sys_prompt` | `str` | ❌ | 系统提示词，定义智能体的角色和行为准则 |
| `memory` | `Memory` | ❌ | 记忆组件，默认使用 `InMemoryMemory` |
| `formatter` | `Formatter` | ❌ | 格式化器，根据模型自动选择 |

#### 2.3 系统提示词（sys_prompt）的重要性

系统提示词是塑造智能体"人格"的关键。在 AgentScope 中，**在系统提示词中告诉智能体自己的名字非常重要**，这样 LLM 才能知道自己在扮演谁。

**好的系统提示词示例：**

```python
sys_prompt = """You're a helpful assistant named {name}.

Your expertise:
- Programming in Python, JavaScript, and Go
- System design and architecture
- Debugging and troubleshooting

Style guidelines:
- Be concise but thorough
- Provide code examples when helpful
- If unsure, say so honestly
"""
```

#### 2.4 对话记忆机制

`DialogAgent` 内部自动维护对话历史。每次调用时：

1. 将输入消息加入记忆
2. 将系统提示词 + 记忆历史 拼接成完整提示
3. 发送给 LLM 获取回复
4. 将回复加入记忆
5. 返回 `Msg` 对象



---

### 三、UserAgent — 用户代理

`UserAgent` 是一个特殊的智能体，它不代表 AI，而是代表**真实的人类用户**。它在对话循环中负责接收用户输入。

#### 3.1 基本用法

```python
from agentscope.agents import UserAgent

# 创建用户代理
user = UserAgent(name="user")

# 在对话循环中使用
x = user(x)  # 程序会暂停等待用户键盘输入
```

#### 3.2 完整对话循环

```python
import agentscope
from agentscope.agents import DialogAgent, UserAgent
from agentscope.message import Msg

agentscope.init(model_configs="./model_configs.json")

# 创建智能体
dialog_agent = DialogAgent(
    name="Friday",
    model_config_name="my_config",
    sys_prompt="You're a helpful assistant named Friday"
)
user_agent = UserAgent(name="user")

# 对话循环
x = None
while x is None or x.content != "exit":
    x = dialog_agent(x)   # AI 回复
    x = user_agent(x)     # 用户输入（输入 "exit" 退出）
```



---

### 四、DictDialogAgent — 结构化输出

当需要智能体返回**结构化数据**（如 JSON）而非纯文本时，使用 `DictDialogAgent`。

```python
from agentscope.agents import DictDialogAgent

agent = DictDialogAgent(
    name="Extractor",
    model_config_name="my_config",
    sys_prompt="Extract name, age, and hobby from user input. Return as JSON.",
)

msg = Msg(name="user", content="我叫张三，今年25岁，喜欢打篮球。")
response = agent(msg)

# response.content 将是一个字典：
# {
#     "name": "张三",
#     "age": 25,
#     "hobby": "打篮球"
# }
```



---

### 五、实战：多智能体简单对话

下面是一个三个智能体互相介绍的示例：

```python
import asyncio
import os
from agentscope.agents import DialogAgent
from agentscope.model import DashScopeChatModel
from agentscope.formatter import DashScopeMultiAgentFormatter
from agentscope.memory import InMemoryMemory
from agentscope.message import Msg

async def main():
    # 共享模型和格式化器
    model = DashScopeChatModel(
        model_name="qwen-max",
        api_key=os.environ["DASHSCOPE_API_KEY"],
    )
    formatter = DashScopeMultiAgentFormatter()

    # 创建三个智能体
    alice = DialogAgent(
        name="Alice",
        sys_prompt="You're a student named Alice. Introduce yourself briefly.",
        model_config_name="my_config",  # 或通过 model 参数直接传入
        formatter=formatter,
        memory=InMemoryMemory(),
    )

    bob = DialogAgent(
        name="Bob",
        sys_prompt="You're a student named Bob. Introduce yourself briefly.",
        model_config_name="my_config",
        formatter=formatter,
        memory=InMemoryMemory(),
    )

    charlie = DialogAgent(
        name="Charlie",
        sys_prompt="You're a student named Charlie. Introduce yourself briefly.",
        model_config_name="my_config",
        formatter=formatter,
        memory=InMemoryMemory(),
    )

    # 手动传递消息进行对话
    # Alice 先自我介绍
    msg = Msg(name="system", content="Please introduce yourselves.", role="system")

    alice_intro = alice(msg)
    print(f"Alice: {alice_intro.content}")

    # Bob 回应 Alice
    bob_intro = bob(alice_intro)
    print(f"Bob: {bob_intro.content}")

    # Charlie 回应 Bob
    charlie_intro = charlie(bob_intro)
    print(f"Charlie: {charlie_intro.content}")

asyncio.run(main())
```

**注意**：上述手动传递消息的方式在智能体较多时会变得繁琐。AgentScope 提供了 `MsgHub` 来自动广播消息，我们将在第六节详细讲解。



---

### 六、对话格式化器的选择

根据对话参与者的数量，需要选择不同的 Formatter：

| 场景 | 推荐 Formatter | 说明 |
|------|---------------|------|
| 1对1（用户 ↔ AI） | `DashScopeChatFormatter` | 使用 `role` 字段区分用户和助手 |
| 多智能体（≥3个） | `DashScopeMultiAgentFormatter` | 在 `content` 中嵌入对话历史，标注说话者 |

```python
# 用户-AI 对话 → 使用 ChatFormatter
friday = ReActAgent(
    name="Friday",
    formatter=DashScopeChatFormatter(),  # 适合双角色对话
)

# 多智能体对话 → 使用 MultiAgentFormatter
alice = ReActAgent(
    name="Alice",
    formatter=DashScopeMultiAgentFormatter(),  # 适合多角色对话
)
```



---

### 七、本节小结

| 要点 | 内容 |
|------|------|
| `DialogAgent` | 最基础的对话智能体，接收 `Msg` 返回 `Msg`，自动维护记忆 |
| `UserAgent` | 用户代理，用于人机交互，在对话循环中接收键盘输入 |
| `DictDialogAgent` | 结构化输出智能体，返回字典而非纯文本 |
| 系统提示词 | 务必包含智能体自己的名字，定义角色和行为准则 |
| Formatter 选择 | 双角色用 ChatFormatter，多角色用 MultiAgentFormatter |
| 记忆机制 | `DialogAgent` 内部自动维护 `InMemoryMemory` 对话历史 |

---

