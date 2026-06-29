---
title: 核心概念 — 消息与模型
---

## 第二节：核心概念 — 消息（Msg）与模型（Model）

在 AgentScope 中，**消息（Msg）** 和 **模型（Model）** 是两大最基础的概念。所有智能体之间的交互、与用户的交互、甚至与工具的交互，都围绕这两个核心组件展开。

---

### 一、消息系统：Msg — 智能体间的"通用语言"

AgentScope 中的 `Msg` 是 **唯一且标准化的通信载体**，它是整个框架中所有信息交换的基础单元。

#### 1.1 Msg 的核心字段

```python
from agentscope.message import Msg

msg = Msg(
    name="Alice",        # 发送者名称（必填）
    role="user",         # 角色：user / assistant / system
    content="你好！",     # 内容（支持纯文本或多模态块列表）
    metadata=None,       # 元数据字典，用于追踪、路由等
)
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | `str` | 发送者名称（必填），在多智能体对话中用于区分说话者 |
| `role` | `str` | 角色：`user`（用户）、`assistant`（助手）、`system`（系统提示） |
| `content` | `str` / `list` | 消息内容，可以是纯文本或 `ContentBlock` 列表 |
| `metadata` | `dict` | 扩展元数据，如追踪 ID、路由信息等 |
| `id` | `str` | 自动生成的唯一标识符 |
| `timestamp` | `str` | 自动记录的消息时间戳 |



#### 1.2 设计哲学：不可变性与多模态

`Msg` 对象一旦创建，其内容便**不可变**（Immutable），这带来了三大好处：

- **线程安全**：多智能体并发通信时无需担心状态被意外修改
- **可追溯性**：每条消息都是清晰的历史快照，便于调试和全链路追踪
- **函数式友好**：天然支持无副作用的操作，与异步流完美契合



#### 1.3 多模态消息：ContentBlock 体系

现代 AI 早已超越纯文本。AgentScope 通过 **ContentBlock** 抽象，优雅地支持多种内容类型：

```python
from agentscope.message import (
    Msg,
    TextBlock,      # 文本块
    ImageBlock,     # 图像块
    AudioBlock,     # 音频块
    VideoBlock,     # 视频块
    FileBlock,      # 文件块
    ToolUseBlock,   # 工具调用块
    ToolResultBlock,# 工具结果块
)
```

**支持的 Block 类型总览：**

| Block 类 | 说明 | 数据来源 |
|----------|------|----------|
| `TextBlock` | 纯文本 | 直接传入 |
| `ImageBlock` | 图像 | URL 或 Base64 编码 |
| `AudioBlock` | 音频 | URL 或 Base64 编码 |
| `VideoBlock` | 视频 | URL 或 Base64 编码 |
| `FileBlock` | 文件 | URL |
| `ToolUseBlock` | 工具调用请求 | 智能体自动生成 |
| `ToolResultBlock` | 工具执行结果 | 工具返回 |



#### 1.4 多模态消息实战示例

**方式一：通过 URL 引用资源**

```python
msg = Msg(
    name="User",
    role="user",
    content=[
        TextBlock(type="text", text="请描述这张图片"),
        ImageBlock(type="image", url="https://example.com/image.jpg"),
    ],
)
```

**方式二：通过 Base64 编码嵌入资源**

```python
from agentscope.message import Base64Source

msg = Msg(
    name="Jarvis",
    role="assistant",
    content=[
        TextBlock(type="text", text="这是一个多模态消息"),
        ImageBlock(
            type="image",
            source=Base64Source(
                type="base64",
                media_type="image/jpeg",
                data="/9j/4AAQSkZ...",  # Base64 编码的图片数据
            ),
        ),
        AudioBlock(
            type="audio",
            source=Base64Source(
                type="base64",
                media_type="audio/mpeg",
                data="SUQzBAAAAA...",  # Base64 编码的音频数据
            ),
        ),
    ],
)
```



**支持的 MIME 类型：**
- **图像**：`image/png`, `image/jpeg`, `image/gif`, `image/webp`
- **音频**：`audio/mp3`, `audio/wav`, `audio/mpeg`
- **视频**：`video/mp4`, `video/mpeg`



#### 1.5 消息的序列化与反序列化

消息可以轻松地在 JSON 和 Python 对象之间转换：

```python
import json

# 序列化：Msg → dict
serialized = msg.to_dict()
print(json.dumps(serialized, indent=2))

# 反序列化：dict → Msg
new_msg = Msg.from_dict(serialized)
print(f"发送者: {new_msg.name}")
print(f"角色: {new_msg.role}")
```



#### 1.6 便捷方法

```python
# 获取纯文本内容
text = msg.get_text_content()

# 获取消息中的图像
images = msg.get_image_content()

# 检查消息是否包含工具调用
has_tools = msg.has_tool_use()
```

---

### 二、模型系统：Model — 智能体的"大脑"

AgentScope 的模型层通过 `ChatModelBase` 接口提供**标准化的 LLM 访问**，屏蔽了不同提供商之间的差异。

#### 2.1 支持的模型提供商

AgentScope 原生支持 **17+ 模型提供商**：

| 提供商 | 类名 | 说明 |
|--------|------|------|
| OpenAI | `OpenAIChatModel` | GPT-4o / GPT-5 系列 |
| DashScope（阿里云） | `DashScopeChatModel` | 通义千问 Qwen 系列 |
| Anthropic | `AnthropicChatModel` | Claude 系列 |
| Google Gemini | `GeminiChatModel` | Gemini 2.5 系列 |
| Ollama | `OllamaChatModel` | 本地开源模型 |
| DeepSeek | `DeepSeekChatModel` | DeepSeek V3/R1 |
| vLLM | `vLLMChatModel` | 自托管模型服务 |



#### 2.2 模型的初始化方式

**方式一：通过 JSON 配置（推荐）**

```python
import agentscope

# 初始化时加载配置文件
agentscope.init(model_configs="model_config.json")
```

然后在创建智能体时通过 `model_config_name` 引用：

```python
from agentscope.agents import DialogAgent

agent = DialogAgent(
    name="Assistant",
    model_config_name="dashscope_qwen",  # 对应配置文件中的 config_name
)
```

**方式二：直接实例化（更灵活）**

```python
from agentscope.model import OpenAIChatModel

model = OpenAIChatModel(
    model_name="gpt-4o",
    api_key="sk-xxx",          # 或从环境变量获取
    stream=True,               # 启用流式输出
    temperature=0.7,
)
```



#### 2.3 模型核心参数

```python
model = OpenAIChatModel(
    model_name="gpt-4o",       # 模型名称
    api_key="sk-xxx",          # API 密钥
    base_url="https://...",    # 自定义 API 地址（可选）
    stream=True,               # 是否流式输出
    temperature=0.7,           # 随机性（0~2）
    max_tokens=4096,           # 最大输出 token 数
    generate_kwargs={          # 额外参数
        "top_p": 0.9,
        "frequency_penalty": 0.0,
    },
)
```

#### 2.4 异步调用

AgentScope 的所有模型调用都是**异步**的：

```python
import asyncio
from agentscope.message import Msg

async def chat():
    msg = Msg(name="user", role="user", content="你好")
    response = await model(msg)  # 异步调用
    print(response.content)

asyncio.run(chat())
```

---

### 三、Formatter：消息格式化的"翻译官"

不同 LLM API 对消息格式的要求各不相同。AgentScope 通过 **Formatter** 自动处理这些差异。

#### 3.1 Formatter 的作用

Formatter 负责将 AgentScope 的 `Msg` 对象转换为特定 LLM API 所需的格式，包括：
- 系统提示词的格式转换
- 多模态内容的适配
- 工具调用/结果的格式处理
- 多智能体对话历史的组织



#### 3.2 常用 Formatter

| Formatter | 适用模型 | 多智能体支持 | 工具 API | 视觉 |
|-----------|----------|:-----------:|:--------:|:----:|
| `OpenAIChatFormatter` | GPT 系列 | ✅ | ✅ | ✅ |
| `OpenAIMultiAgentFormatter` | GPT 多智能体 | ✅ | ✅ | ✅ |
| `DashScopeChatFormatter` | 通义千问 | ✅ | ✅ | ✅ |
| `DashScopeMultiAgentFormatter` | 通义千问多智能体 | ✅ | ✅ | ✅ |
| `GeminiChatFormatter` | Gemini | ✅ | ✅ | ✅ |
| `AnthropicChatFormatter` | Claude | ✅ | ✅ | ✅ |
| `OllamaChatFormatter` | Ollama 本地模型 | ✅ | ✅ | ✅ |



#### 3.3 Formatter 使用示例

```python
from agentscope.formatter import OpenAIChatFormatter

formatter = OpenAIChatFormatter(
    conversation_history_prompt=(
        "# Conversation History\n"
        "The content between <history></history> tags contains "
        "your conversation history\n"
    ),
    max_tokens=8000,  # 超过则自动截断
)
```

**重要提示**：在多智能体对话中，**在系统提示词中告诉智能体自己的名字非常重要**，这样 LLM 才能知道自己在扮演谁。

---

### 四、完整实战：Msg + Model + Formatter

下面是一个完整示例，展示如何手动组合这三个核心组件：

```python
import asyncio
import os
from agentscope.model import OpenAIChatModel
from agentscope.formatter import OpenAIChatFormatter
from agentscope.message import Msg

async def main():
    # 1. 初始化模型
    model = OpenAIChatModel(
        model_name="gpt-4o",
        api_key=os.environ["OPENAI_API_KEY"],
        stream=True,
    )

    # 2. 初始化格式化器
    formatter = OpenAIChatFormatter()

    # 3. 构建消息列表
    messages = [
        Msg(name="system", role="system", content="你是一个乐于助人的助手。"),
        Msg(name="user", role="user", content="请用一句话介绍 AgentScope。"),
    ]

    # 4. 格式化消息（转换为 OpenAI API 格式）
    formatted = await formatter.format(messages)
    print("格式化后的消息:", formatted)

    # 5. 调用模型
    response = await model(messages)
    print(f"模型回复: {response.content}")

asyncio.run(main())
```

---

### 五、本节小结

| 概念 | 核心要点 |
|------|----------|
| **Msg** | 不可变的标准化消息对象，支持多模态（文本/图/音/视频），自动携带 ID 和时间戳 |
| **Model** | 通过 `ChatModelBase` 统一接口访问 17+ LLM 提供商，全异步调用 |
| **Formatter** | 自动将 `Msg` 转换为各 LLM API 所需格式，处理多智能体对话历史和工具调用 |
| **组合关系** | `Msg` 是数据载体 → `Formatter` 做格式转换 → `Model` 执行推理 |

---

