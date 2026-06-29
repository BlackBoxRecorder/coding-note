---
title: 高级特性
---

## 第十节：高级特性

本节涵盖 AgentScope 的五大前沿高级特性：实时语音智能体、模型微调（Trinity-RFT）、多模态处理、事件流和 Human-in-the-Loop。

---

### 一、实时语音智能体（Realtime Voice Agent）

AgentScope 于 **2026年2月** 正式支持实时语音交互，这是框架向多模态演进的重要里程碑。



#### 1.1 语音智能体的三层架构

AgentScope 的语音智能体采用**三层抽象架构**：

| 层级 | 组件 | 说明 |
|------|------|------|
| **传输层** | WebSocket / WebRTC | 低延迟音频流传输 |
| **模型层** | Realtime API (OpenAI/Gemini/DashScope) | 端到端语音模型 |
| **应用层** | ChatRoom / RealtimeAgent | 多智能体语音协作 |



#### 1.2 核心特性

- **实时打断处理**：支持用户随时打断，智能体无缝恢复上下文
- **多智能体语音对话**：支持多人语音会议、狼人杀等场景
- **记忆连续性**：打断时保留对话记忆，不丢失上下文
- **多提供商支持**：OpenAI Realtime API、Gemini、DashScope



#### 1.3 语音智能体实战

```python
from agentscope.agents import RealtimeAgent
from agentscope.message import AudioBlock

# 创建实时语音智能体
voice_agent = RealtimeAgent(
    name="VoiceAssistant",
    model_config_name="openai-realtime",  # 或 dashscope-realtime
    sys_prompt="你是一个语音助手，用自然口语回答用户问题。",
)

# 语音输入 → 文本/语音输出
async def voice_chat():
    # 接收音频输入（WebSocket 传输）
    audio_input = AudioBlock(
        type="audio",
        source=Base64Source(
            type="base64",
            media_type="audio/mpeg",
            data="SUQzBAAAAA...",  # 用户语音数据
        ),
    )

    # 智能体处理并返回语音回复
    response = await voice_agent(audio_input)

    # response.content 包含语音回复
    print(f"回复文本: {response.get_text_content()}")
    # 语音数据可通过 response.get_audio_content() 获取

asyncio.run(voice_chat())
```



#### 1.4 多智能体语音场景：狼人杀

AgentScope 社区已实现基于实时语音的多智能体狼人杀游戏，多个 AI 智能体通过语音进行推理、辩论和投票。



---

### 二、模型微调：Trinity-RFT

Trinity-RFT 是 AgentScope 生态的核心组件之一，用于对底层 LLM 进行**强化学习微调**，让智能体在特定任务上持续进化。



#### 2.1 Trinity-RFT 的三组件架构

```
┌─────────────────────────────────────────────┐
│              Trinity-RFT                     │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Explorer │  │  Buffer  │  │ Trainer  │   │
│  │  探索者   │  │  缓冲池   │  │  训练器   │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │             │         │
│       ▼             ▼             ▼         │
│  与环境交互生成      数据清洗/增强/      更新模型权重 │
│  经验数据           优先级管理          (PPO/GRPO等) │
│                                              │
│  支持模式: 同步/异步、在线/离线、同策略/异策略   │
└─────────────────────────────────────────────┘
```



#### 2.2 支持的算法

| 算法 | 说明 | 适用场景 |
|------|------|----------|
| **PPO** | Proximal Policy Optimization | 通用 RL 微调 |
| **GRPO** | Group Relative Policy Optimization | 组相对策略优化 |
| **DPO** | Direct Preference Optimization | 直接偏好优化（离线） |
| **SFT** | Supervised Fine-Tuning | 监督微调（预热阶段） |
| **CHORD** | 动态 SFT + RL 集成 | 高级微调策略 |



#### 2.3 与 AgentScope 集成

Trinity-RFT 可以直接训练基于 AgentScope 开发的智能体应用：

```python
# 1. 定义 AgentScope 工作流
from agentscope.agents import ReActAgent
from agentscope.tools import Toolkit, tool

@tool
def search_web(query: str) -> str:
    """搜索网页"""
    return f"搜索结果: {query}"

agent = ReActAgent(
    name="WebSearchAgent",
    sys_prompt="你是一个网络搜索助手。",
    toolkit=Toolkit([search_web]),
    model_config_name="my-qwen",
)

# 2. 配置 Trinity-RFT 训练
from trinity_rft import Explorer, Trainer, Buffer

# 定义奖励函数
def calculate_reward(response: str, ground_truth: str) -> float:
    return 1.0 if ground_truth in response else 0.0

# 启动训练
explorer = Explorer(
    workflow=agent,           # 直接使用 AgentScope 智能体作为工作流
    task_dataset="search_tasks.json",
    reward_fn=calculate_reward,
)

trainer = Trainer(
    base_model="qwen-7b",
    algorithm="GRPO",
)

buffer = Buffer()

# 开始训练循环
for epoch in range(100):
    experiences = explorer.rollout()      # 智能体与环境交互
    buffer.add(experiences)                # 存入经验池
    trainer.train(buffer.sample())         # 训练更新模型
```



#### 2.4 关键特性

- **零代码修改**：无需修改智能体代码即可接入训练
- **多智能体微调**：支持同时训练多个智能体（如狼人杀中的 30B 模型）
- **多模态支持**：v0.5.1 增强了对 Qwen2.5 VL、Qwen3 VL、Kimi-VL 等视觉语言模型的支持
- **分布式训练**：Explorer 和 Trainer 可在不同设备上独立扩展



---

### 三、多模态处理

AgentScope 在 2.0 版本中大幅增强了多模态能力。

#### 3.1 支持的多模态类型

| 模态 | 支持情况 | 说明 |
|------|----------|------|
| **图像** | ✅ 完整支持 | 输入/输出，支持 URL 和 Base64 |
| **音频** | ✅ 完整支持 | 语音输入/输出，6种 TTS 模型 |
| **视频** | ✅ 基础支持 | 视频输入分析 |
| **文件** | ✅ 完整支持 | PDF、文档等 |



#### 3.2 TTS（文本转语音）

AgentScope 支持 6 种 TTS 模型：

```python
from agentscope.model import TTSModel

# 使用 DashScope TTS
tts = TTSModel(
    model_type="dashscope_tts",
    model_name="cosyvoice-v1",
    api_key="sk-xxx",
)

# 将文本转为语音
audio = await tts.synthesize("你好，我是 AgentScope 语音助手。")
```



#### 3.3 多模态消息实战

```python
from agentscope.message import Msg, TextBlock, ImageBlock, AudioBlock

# 构建多模态消息
msg = Msg(
    name="user",
    role="user",
    content=[
        TextBlock(type="text", text="请描述这张图片并告诉我音频里说了什么"),
        ImageBlock(type="image", url="https://example.com/image.jpg"),
        AudioBlock(type="audio", url="https://example.com/audio.mp3"),
    ],
)

# 发送给多模态模型
response = await multimodal_agent(msg)
```



---

### 四、事件流处理

AgentScope 2.0 引入了**事件系统**，支持 Human-in-the-Loop 和实时干预。

#### 4.1 事件类型

| 事件 | 说明 |
|------|------|
| `ToolExecutionEvent` | 工具执行事件，可暂停、修改或取消 |
| `AgentReplyEvent` | 智能体回复事件 |
| `MemoryUpdateEvent` | 记忆更新事件 |



#### 4.2 Human-in-the-Loop

```python
from agentscope.events import ToolExecutionEvent

# 注册事件监听器
@agent.on_event(ToolExecutionEvent)
async def on_tool_execution(event):
    print(f"工具 {event.tool_name} 即将执行，参数: {event.args}")

    # 人工审核
    user_input = input("是否允许执行？(y/n/modify): ")

    if user_input == "n":
        event.cancel()  # 取消执行
    elif user_input == "modify":
        event.args["param"] = input("请输入新参数: ")  # 修改参数
        event.allow()  # 允许修改后执行
    else:
        event.allow()  # 允许执行
```



#### 4.3 实时介入

```python
# 暂停智能体执行
agent.pause()

# 修改系统提示词
agent.update_sys_prompt("新的提示词...")

# 注入人工消息
agent.inject_message(Msg("human", "请重新考虑这个方案", "user"))

# 恢复执行
agent.resume()
```



---

### 五、本节小结

| 特性 | 核心能力 | 适用场景 |
|------|----------|----------|
| **实时语音** | WebSocket/WebRTC 低延迟、多智能体语音对话、打断处理 | 语音客服、语音会议、语音游戏 |
| **Trinity-RFT** | 三组件解耦、多算法支持、多模态微调、分布式训练 | 智能体持续学习、领域适配 |
| **多模态** | 图像/音频/视频/文件、6种 TTS 模型 | 多模态客服、内容生成 |
| **事件系统** | Human-in-the-Loop、工具执行审核、实时干预 | 高风险操作审核、调试 |

---

### 六、AgentScope 完整学习路径总结

恭喜你完成了全部 **10 节** AgentScope 框架的系统学习！

| 节次 | 主题 | 核心收获 |
|:---:|------|----------|
| 1 | 框架概览与环境搭建 | 了解 AgentScope 定位、安装、模型配置 |
| 2 | 消息与模型 | 掌握 `Msg` 多模态消息、`Model` 统一接口、`Formatter` 格式化 |
| 3 | DialogAgent | 基础对话智能体、系统提示词设计、对话循环 |
| 4 | ReAct 智能体与工具 | `@tool` 装饰器、`ReActAgent` 循环、并行工具调用 |
| 5 | 记忆系统 | 短期/长期记忆、Mem0/ReMe、向量检索、记忆压缩 |
| 6 | MsgHub 与 Pipeline | 消息广播、顺序/扇出/条件管道、流式输出 |
| 7 | 多智能体工作流 | 辩论、路由、交接、Agent Team 协作 |
| 8 | MCP 与 A2A | 工具协议、智能体间协议、跨框架互操作 |
| 9 | 生产部署与可观测性 | Runtime、AaaS、沙箱、OpenTelemetry、Studio |
| 10 | 高级特性 | 语音智能体、Trinity-RFT 微调、多模态、事件系统 |

---

