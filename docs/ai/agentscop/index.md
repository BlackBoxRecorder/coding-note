---
title: AgentScope 框架学习大纲
---

## 📚 AgentScope 框架 — 分步学习大纲

AgentScope 是由阿里巴巴达摩院（DAMO Academy）开源的 **Python 多智能体框架**，最新版本为 **AgentScope 2.0**（2026年5月发布）。它基于 **ReAct（Reason + Act）范式**，采用全异步架构，支持生产级部署。

以下是为你规划的 **10节系统学习大纲**：

---

| 节次 | 主题 | 内容概要 |
|:---:|------|----------|
| **第1节** | **框架概览与环境搭建** | AgentScope 是什么、核心架构（SDK/Runtime/Studio）、安装配置、模型接入（DashScope/OpenAI/Ollama 等）、Hello World 示例 |
| **第2节** | **核心概念：消息与模型** | `Msg` 消息对象（文本/多模态）、模型配置与初始化、`Formatter` 格式化器、多模型兼容 |
| **第3节** | **基础智能体：DialogAgent** | `DialogAgent` 对话智能体、`UserAgent` 用户代理、系统提示词设计、简单对话循环 |
| **第4节** | **ReAct 智能体与工具调用** | `ReActAgent` 推理-行动循环、`@tool` 装饰器注册工具、工具参数自动解析、多工具组合调用 |
| **第5节** | **记忆系统** | 短期记忆（`InMemoryMemory`）、长期记忆（向量存储）、记忆压缩、`ReMe` 检索增强记忆、自定义记忆钩子 |
| **第6节** | **多智能体编排：MsgHub 与 Pipeline** | `MsgHub` 消息中枢、顺序/并行流水线（`SequentialPipeline` / `FanoutPipeline`）、动态增删智能体、广播消息 |
| **第7节** | **多智能体工作流实战** | 多智能体对话、辩论场景、路由与交接（Routing/Handoffs）、Agent Team 协作模式 |
| **第8节** | **协议支持：MCP 与 A2A** | Google MCP（模型上下文协议）工具集成、A2A（Agent-to-Agent）跨框架通信、协议配置与实战 |
| **第9节** | **生产部署与可观测性** | AgentScope Runtime（沙箱/容器/K8s）、Studio 可视化平台、OpenTelemetry 链路追踪、权限与多租户 |
| **第10节** | **高级特性** | 实时语音智能体、模型微调（Trinity-RFT）、多模态（图文/语音）、事件流处理、Human-in-the-Loop |

---

## ✅ 第一节：框架概览与环境搭建

这是你的 **第一节** 内容。如果你准备好了，可以回复"**下一节**"继续学习第二节。

---

### 一、AgentScope 是什么？

AgentScope 是一款**面向生产环境**的开源多智能体框架，核心理念是 **"Agent-Oriented Programming（面向智能体的编程）"** —— 将智能体作为一等公民，而非简单的 LLM 调用链。

它的设计哲学是：**充分发挥模型自身的推理和工具调用能力**，而不是用严格的提示词和固化的编排方式来束缚它们。

**三大核心组件：**

| 组件 | 作用 |
|------|------|
| **AgentScope SDK** | 核心开发框架，提供智能体、工具、记忆、编排等抽象 |
| **AgentScope Runtime** | 安全运行时，提供沙箱隔离、分布式部署、状态管理 |
| **AgentScope Studio** | 可视化平台，支持拖拽编排、实时调试、日志监控 |



---

### 二、核心特性一览

- **全异步架构**：基于 Python `async/await`，每个智能体调用都是异步的
- **ReAct 范式内置**：`ReActAgent` 自动实现"思考 → 行动 → 观察"循环
- **多模型兼容**：支持 OpenAI、Anthropic、DashScope（通义千问）、Ollama 本地模型等 17+ 提供商
- **MCP + A2A 协议**：原生支持 Google 的模型上下文协议和智能体间通信协议
- **内置模型微调**：集成 Trinity-RFT 库，可对底层模型进行强化学习微调
- **实时语音**：2026年2月新增，支持 OpenAI/Gemini/DashScope 的实时语音 API
- **安全沙箱**：支持 Docker/K8s/E2B 隔离环境执行代码和工具
- **Human-in-the-Loop**：可在任意步骤注入人工干预



---

### 三、环境搭建

#### 1. 前置要求

- **Python 3.11+**（AgentScope 2.0 要求，旧版需 3.10+）
- 可选：Docker（用于 Runtime 沙箱）

#### 2. 安装方式

**方式一：PyPI 安装（推荐）**

```bash
# 基础版（核心SDK）
pip install agentscope

# 完整版（含Runtime、Studio、所有模型依赖）
pip install 'agentscope[full]'   # Linux/Mac
pip install agentscope[full]     # Windows

# 使用 uv（更快）
uv pip install agentscope
```

**方式二：源码安装（获取最新特性）**

```bash
git clone -b main https://github.com/agentscope-ai/agentscope.git
cd agentscope
pip install -e .
```

**验证安装：**

```bash
python -c "import agentscope; print(agentscope.__version__)"
```



---

### 四、模型配置

AgentScope 通过 **JSON 配置文件**统一管理模型接入，支持同时配置多个模型。

创建 `model_config.json`：

```json
{
  "model_configs": [
    {
      "config_name": "dashscope_qwen",
      "model_type": "dashscope_chat",
      "model_name": "qwen-max",
      "api_key": "${DASHSCOPE_API_KEY}",
      "temperature": 0.1,
      "stream": true
    },
    {
      "config_name": "openai_gpt4",
      "model_type": "openai_chat",
      "model_name": "gpt-4o",
      "api_key": "${OPENAI_API_KEY}",
      "base_url": "https://api.openai.com/v1"
    },
    {
      "config_name": "ollama_llama3",
      "model_type": "ollama_chat",
      "model_name": "llama3:8b",
      "base_url": "http://localhost:11434"
    }
  ]
}
```

设置环境变量：

```bash
# Linux/Mac
export DASHSCOPE_API_KEY="sk-xxx"
export OPENAI_API_KEY="sk-xxx"

# Windows PowerShell
$env:DASHSCOPE_API_KEY="sk-xxx"
```



---

### 五、Hello World 示例

下面是一个最基础的对话程序：

```python
import agentscope
from agentscope.agents import DialogAgent, UserAgent
from agentscope.message import Msg

# 1. 初始化框架，加载模型配置
agentscope.init(model_configs="model_config.json")

# 2. 创建对话智能体
assistant = DialogAgent(
    name="Assistant",
    sys_prompt="你是一个乐于助人的AI助手，回答简洁准确。",
    model_config_name="dashscope_qwen"  # 对应配置文件中的 config_name
)

# 3. 创建用户代理（用于接收用户输入）
user = UserAgent()

# 4. 启动对话循环
x = None
while x is None or str(x.content) != "exit":
    x = assistant(x)   # 智能体回复
    x = user(x)        # 用户输入
```

**运行效果：**
- 程序会等待你输入问题
- 智能体调用配置的 LLM 生成回复
- 输入 `exit` 结束对话



---

### 六、启动可视化界面（Studio）

如果你想看到图形化界面而非命令行：

```bash
# 确保安装了 full 版本
as_studio your_script.py
# 或
agentscope studio
```

然后访问 `http://localhost:8000`，即可在浏览器中与智能体交互，并查看完整的执行轨迹和日志。



---

### 七、本节小结

| 要点 | 内容 |
|------|------|
| AgentScope 定位 | 生产级多智能体框架，面向日益自主的 LLM |
| 安装 | `pip install agentscope`（Python 3.11+） |
| 模型配置 | JSON 文件统一管理，支持多提供商 |
| 最小示例 | `DialogAgent` + `UserAgent` + 对话循环 |
| 可视化 | `as_studio` 一键启动 Web UI |

---

