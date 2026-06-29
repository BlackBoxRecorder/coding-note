---
title: ReAct 智能体与工具调用
---

## 第四节：ReAct 智能体与工具调用

ReAct（Reasoning + Acting）是 AgentScope 最核心的实现范式。它让智能体能够"边思考边行动"，通过迭代循环解决复杂任务。

---

### 一、ReAct 循环原理

ReAct 循环由三个核心步骤交替进行：

```
┌─────────────────────────────────────────┐
│  Thought（思考）                         │
│  分析当前状态，决定下一步行动             │
│         ↓                               │
│  Action（行动）                          │
│  调用工具获取信息或执行操作               │
│         ↓                               │
│  Observation（观察）                     │
│  获取工具执行结果，纳入上下文             │
│         ↓                               │
│  [循环，直到任务完成]                     │
└─────────────────────────────────────────┘
```



**为什么 ReAct 比单次推理更强？**
- **外部信息接入**：模型不再局限于训练数据，可以实时查询外部信息
- **错误自纠正**：如果工具调用失败或结果异常，模型可以在下一轮调整策略
- **动态适应**：任务步骤无法预先确定时，边做边规划比预设计划更灵活



---

### 二、AgentScope 中的 ReActAgent

`ReActAgent` 是 AgentScope 提供的开箱即用实现，支持以下核心能力：

| 能力 | 说明 |
|------|------|
| **基础 ReAct 循环** | Thought → Action → Observation 迭代 |
| **并行工具调用** | 单轮推理中可同时调用多个工具 |
| **动态工具切换** | 运行时切换可用工具集 |
| **结构化输出** | 支持指定输出格式（JSON 等） |
| **实时介入** | 支持用户中断、人工干预 |
| **钩子系统** | 可在推理/行动前后插入自定义逻辑 |



---

### 三、工具注册：@tool 装饰器

在 AgentScope 中，任何 Python 函数都可以通过 `@tool` 装饰器注册为工具。框架会自动从函数签名和 docstring 生成 JSON Schema，供 LLM 理解工具用途。

#### 3.1 基础工具注册

```python
from agentscope.tools import tool

@tool
def get_weather(city: str, date: str = "today") -> str:
    """
    获取指定城市的天气信息。

    Args:
        city: 城市名称，例如 "北京"、"上海"
        date: 日期，默认为今天

    Returns:
        天气描述字符串
    """
    # 这里可以调用真实天气 API
    return f"{city} {date} 天气：晴朗，25°C"

@tool
def calculate(expression: str) -> float:
    """
    计算数学表达式。

    Args:
        expression: 数学表达式，例如 "2 + 3 * 4"

    Returns:
        计算结果
    """
    return eval(expression)
```



#### 3.2 工具注册到 Toolkit

```python
from agentscope.tools import Toolkit

# 创建工具集
toolkit = Toolkit()

# 注册工具
toolkit.register_tool(get_weather)
toolkit.register_tool(calculate)

# 也可以批量注册
toolkit.register_tools([get_weather, calculate])
```

#### 3.3 支持的工具类型

| 类型 | 说明 | 示例 |
|------|------|------|
| 同步函数 | 普通 Python 函数 | `get_weather()` |
| 异步函数 | `async def` 函数 | `async def fetch_data()` |
| 流式返回 | 返回生成器 | 实时数据流 |
| MCP 远程工具 | 通过 MCP 协议连接远程服务 | `HttpStatelessClient` |



---

### 四、创建 ReActAgent

#### 4.1 基础用法

```python
import agentscope
from agentscope.agents import ReActAgent
from agentscope.tools import Toolkit, tool

# 初始化框架
agentscope.init(model_configs={
    "config_name": "my-qwen",
    "model_type": "dashscope_chat",
    "model_name": "qwen-max",
    "api_key": "sk-xxx",
})

# 定义工具
@tool
def search_web(query: str) -> str:
    """搜索网页获取信息"""
    # 实际实现调用搜索引擎 API
    return f"搜索结果：{query} 的相关信息..."

@tool
def calculator(expression: str) -> float:
    """计算数学表达式"""
    return eval(expression)

# 创建工具集
toolkit = Toolkit()
toolkit.register_tools([search_web, calculator])

# 创建 ReActAgent
agent = ReActAgent(
    name="Friday",
    model_config_name="my-qwen",
    sys_prompt="你是一个智能助手，可以使用工具帮助用户解决问题。",
    toolkit=toolkit,
    max_iters=10,  # 最大迭代轮数
)

# 调用智能体
from agentscope.message import Msg

msg = Msg(name="user", content="北京今天天气怎么样？25的平方是多少？")
response = agent(msg)
print(response.content)
```



#### 4.2 关键参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `name` | `str` | 智能体名称 |
| `model_config_name` | `str` | 模型配置名 |
| `sys_prompt` | `str` | 系统提示词 |
| `toolkit` | `Toolkit` | 工具集 |
| `max_iters` | `int` | 最大 ReAct 迭代轮数（默认 10） |
| `memory` | `Memory` | 记忆组件 |
| `formatter` | `Formatter` | 消息格式化器 |

---

### 五、ReAct 循环内部机制

当调用 `agent(msg)` 时，内部发生以下流程：

```
1. 将用户消息加入记忆
2. 【循环开始，最多 max_iters 轮】
   │
   ├── 推理阶段 (Reasoning)
   │   ├── 构建提示：系统提示 + 工具说明 + 对话历史
   │   ├── 调用 LLM 生成回复
   │   └── 解析回复中的 Thought 和 Action
   │
   ├── 判断阶段
   │   ├── 如果包含 tool_use → 进入行动阶段
   │   └── 如果不包含 tool_use → 生成最终回复，退出循环
   │
   ├── 行动阶段 (Acting)
   │   ├── 并行执行所有工具调用
   │   ├── 收集工具返回结果
   │   └── 将结果作为 Observation 加入记忆
   │
   └── 【下一轮循环】
3. 返回最终回复
```



**重要设计**：AgentScope 的 ReAct 循环会在 LLM 返回**仅包含思考块（thinking blocks）**而没有实际文本或工具调用时，继续循环而不是提前退出，避免返回空内容。

---

### 六、并行工具调用

AgentScope 支持在**单轮推理中同时调用多个工具**，大幅提升效率：

```python
# 用户提问："北京和上海今天天气怎么样？"
# LLM 可能同时生成两个工具调用：
#   - get_weather(city="北京")
#   - get_weather(city="上海")
#
# AgentScope 会用 asyncio.gather 并行执行
```



---

### 七、动态工具切换

AgentScope 支持在运行时动态切换智能体的可用工具集：

```python
@tool
def reset_equipped_tools(tool_groups: list[str]) -> str:
    """
    切换当前可用的工具组。

    Args:
        tool_groups: 要激活的工具组名称列表，例如 ["web", "math"]
    """
    # 这个工具本身也是由 ReActAgent 调用的！
    return "工具组已更新"

# 智能体可以在任务不同阶段切换工具：
# 阶段1：使用 "research" 工具组（搜索、浏览网页）
# 阶段2：使用 "coding" 工具组（代码执行、文件操作）
```

这样可以减少上下文窗口占用，降低 LLM 选择工具的难度。

---

### 八、完整实战：数学问题求解器

```python
import agentscope
from agentscope.agents import ReActAgent
from agentscope.tools import Toolkit, tool
from agentscope.message import Msg

# 初始化
agentscope.init(model_configs={
    "config_name": "qwen",
    "model_type": "dashscope_chat",
    "model_name": "qwen-max",
    "api_key": "sk-xxx",
})

# 定义工具
@tool
def add(a: float, b: float) -> float:
    """两数相加"""
    return a + b

@tool
def multiply(a: float, b: float) -> float:
    """两数相乘"""
    return a * b

@tool
def sqrt(x: float) -> float:
    """求平方根"""
    import math
    return math.sqrt(x)

# 创建 ReActAgent
toolkit = Toolkit()
toolkit.register_tools([add, multiply, sqrt])

agent = ReActAgent(
    name="MathSolver",
    model_config_name="qwen",
    sys_prompt="""你是一个数学解题助手。你可以使用计算工具来解决数学问题。
请逐步思考，先分析需要什么计算，再调用工具。
""",
    toolkit=toolkit,
    max_iters=5,
)

# 测试：计算 (3 + 5) * 2 的平方根
msg = Msg(name="user", content="计算 (3 + 5) 乘以 2 的平方根")
response = agent(msg)

print(f"最终答案: {response.content}")
```

**可能的执行轨迹：**

```
Round 1:
  Thought: 用户要求计算 (3+5)*2 的平方根。我需要先计算 3+5=8，然后 8*2=16，最后 sqrt(16)=4。
  Action: add(a=3, b=5)
  Observation: 8

Round 2:
  Thought: 得到了 8，接下来需要 8*2=16。
  Action: multiply(a=8, b=2)
  Observation: 16

Round 3:
  Thought: 得到了 16，最后需要计算 sqrt(16)。
  Action: sqrt(x=16)
  Observation: 4.0

Round 4:
  Thought: 已经得到了最终结果 4.0。
  Final Answer: (3 + 5) * 2 的平方根是 4.0
```

---

### 九、本节小结

| 要点 | 内容 |
|------|------|
| **ReAct 范式** | Thought → Action → Observation 循环，直到任务完成 |
| **@tool 装饰器** | 将普通 Python 函数注册为 LLM 可调用的工具 |
| **Toolkit** | 工具集合管理器，负责工具注册和调用 |
| **ReActAgent** | 内置 ReAct 循环实现，支持并行工具调用和动态工具切换 |
| **并行调用** | 单轮可生成多个工具调用，通过 `asyncio.gather` 并行执行 |
| **动态切换** | `reset_equipped_tools` 可在运行时切换可用工具组 |
| **安全机制** | 最大迭代轮数限制，防止无限循环 |

---

