---
title: 多智能体编排 — MsgHub 与 Pipeline
---

## 第六节：多智能体编排 — MsgHub 与 Pipeline

当智能体数量增多时，手动传递消息会变得极其繁琐。AgentScope 提供了 `MsgHub` 和 `Pipeline` 两大编排工具，让多智能体协作变得像搭积木一样简单。

---

### 一、MsgHub — 消息广播中心

`MsgHub` 是一个**异步上下文管理器**，采用发布-订阅模式，自动处理多智能体之间的消息广播。

#### 1.1 核心原理

```
┌─────────────────────────────────────────┐
│              MsgHub                     │
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐   │
│  │Alice│  │ Bob │  │Charlie│ │David│   │
│  └──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘   │
│     │        │        │        │       │
│     └────────┴────────┴────────┘       │
│              广播总线                    │
│  Alice发言 → 自动广播给 Bob/Charlie/David │
│  Bob发言   → 自动广播给 Alice/Charlie/David│
└─────────────────────────────────────────┘
```



#### 1.2 基础用法

```python
import asyncio
import os
from agentscope.pipeline import MsgHub
from agentscope.agent import ReActAgent
from agentscope.message import Msg
from agentscope.model import DashScopeChatModel
from agentscope.formatter import DashScopeMultiAgentFormatter

def create_agent(name: str, age: int, career: str) -> ReActAgent:
    """根据给定信息创建智能体对象。"""
    return ReActAgent(
        name=name,
        sys_prompt=f"你是{name}，一个{age}岁的{career}",
        model=DashScopeChatModel(
            model_name="qwen-max",
            api_key=os.environ["DASHSCOPE_API_KEY"],
        ),
        formatter=DashScopeMultiAgentFormatter(),
    )

# 创建四个智能体
alice = create_agent("Alice", 50, "老师")
bob = create_agent("Bob", 35, "工程师")
charlie = create_agent("Charlie", 28, "设计师")
david = create_agent("David", 30, "开发者")

# 使用 MsgHub 进行广播
async def example_broadcast():
    async with MsgHub(
        participants=[alice, bob, charlie],  # David 不参与
        announcement=Msg(
            "user",
            "现在请简要介绍一下自己，包括你的姓名、年龄和职业。",
            "user",
        ),
    ) as hub:
        # 在 MsgHub 中，智能体发言会自动广播给所有参与者
        await alice()   # Alice 的回复自动广播给 Bob 和 Charlie
        await bob()     # Bob 的回复自动广播给 Alice 和 Charlie
        await charlie() # Charlie 的回复自动广播给 Alice 和 Bob

asyncio.run(example_broadcast())
```



**执行效果：**
```
Alice: 你好，我叫Alice，今年50岁，是一名教师...
Bob: 嗨，我叫Bob，今年35岁，是一名工程师...
Charlie: 嗨，我叫Charlie，今年28岁，是一名设计师...
```

**关键观察**：Bob 和 Charlie 在自我介绍时，已经知道了 Alice 的信息，因为消息被自动广播了。



#### 1.3 验证广播效果

```python
async def check_broadcast():
    """检查消息是否正确广播。"""
    user_msg = Msg("user", "你知道 Alice 是谁吗，她是做什么的？", "user")

    # Bob 和 Charlie 在 MsgHub 中，知道 Alice
    await bob(user_msg)     # Bob: Alice 是一位50岁的教师...
    await charlie(user_msg) # Charlie: Alice 是一位50岁的教师...

    # David 不在 MsgHub 中，不知道 Alice
    await david(user_msg)   # David: Alice 这个名字很常见...

asyncio.run(check_broadcast())
```



#### 1.4 动态管理参与者

```python
async def dynamic_management():
    async with MsgHub(participants=[alice]) as hub:
        # 添加新参与者
        hub.add(david)

        # 移除参与者
        hub.delete(alice)

        # 手动广播特定消息
        await hub.broadcast(
            Msg("system", "现在我们开始新的讨论...", "system"),
        )

        # 新参与者不会收到之前的消息
        await david()
```



#### 1.5 控制广播行为

```python
# 禁用自动广播，手动控制消息流
async with MsgHub(
    participants=[alice, bob, charlie],
    enable_auto_broadcast=False,  # 默认是 True
) as hub:
    result1 = await alice()
    await hub.broadcast(result1)  # 手动广播 Alice 的回复
    result2 = await bob()
    await hub.broadcast(result2)  # 手动广播 Bob 的回复
```



---

### 二、Pipeline — 管道编排

Pipeline 是 AgentScope 提供的多智能体编排"语法糖"，让开发者用声明式方式定义智能体执行流程。

#### 2.1 管道类型总览

| 管道类型 | 类式实现 | 函数式实现 | 说明 |
|----------|----------|-----------|------|
| 顺序管道 | `SequentialPipeline` | `sequential_pipeline` | 按顺序逐个执行 |
| 扇出管道 | `FanoutPipeline` | `fanout_pipeline` | 将输入分发给多个智能体并行执行 |
| 条件管道 | `IfElsePipeline` | `ifelsepipeline` | 条件分支 |
| 多路管道 | `SwitchPipeline` | `switchpipeline` | 多分支选择 |
| 循环管道 | `ForLoopPipeline` | `forlooppipeline` | 固定次数循环 |
| 条件循环 | `WhileLoopPipeline` | `whilelooppipeline` | 条件循环 |



#### 2.2 顺序管道：SequentialPipeline

将多个智能体按顺序串联，前一个的输出作为后一个的输入。

```python
from agentscope.pipeline import sequential_pipeline, SequentialPipeline

# 方式一：函数式
msg = await sequential_pipeline(
    agents=[alice, bob, charlie, david],
    msg=None,  # 第一个输入消息，可以是 None
)

# 方式二：类式（可复用）
pipeline = SequentialPipeline(agents=[alice, bob, charlie, david])
msg = await pipeline(msg=None)
msg = await pipeline(msg=Msg("user", "你好！", "user"))  # 复用
```

**等价的手动写法：**
```python
msg = None
msg = await alice(msg)
msg = await bob(msg)
msg = await charlie(msg)
msg = await david(msg)
```



#### 2.3 扇出管道：FanoutPipeline

将相同输入分发给多个智能体，收集所有响应。

```python
from agentscope.pipeline import fanout_pipeline, FanoutPipeline

# 方式一：函数式
msgs = await fanout_pipeline(
    agents=[alice, bob, charlie, david],
    msg=None,
    enable_gather=True,  # 并发执行（默认）
)

# 方式二：类式
pipeline = FanoutPipeline(agents=[alice, bob, charlie, david])
msgs = await pipeline(msg=None)
```

**等价的手动写法：**
```python
from copy import deepcopy

msgs = []
msg = None
for agent in [alice, bob, charlie, david]:
    msgs.append(await agent(deepcopy(msg)))
```



**`enable_gather` 参数：**

| 值 | 执行模式 | 适用场景 |
|:--:|----------|----------|
| `True`（默认） | `asyncio.gather()` 并发执行 | I/O 密集型，追求性能 |
| `False` | 逐个顺序执行 | 需要确定性顺序，避免并发压垮服务 |



#### 2.4 条件管道：IfElsePipeline

```python
from agentscope.pipeline import IfElsePipeline, ifelsepipeline

# 类式
pipe = IfElsePipeline(
    condition=lambda x: "urgent" in str(x.content),
    true_branch=urgent_agent,
    false_branch=normal_agent,
)
x = await pipe(x)

# 函数式
x = await ifelsepipeline(
    lambda x: "urgent" in str(x.content),
    urgent_agent,
    normal_agent,
    x,
)
```



#### 2.5 多路管道：SwitchPipeline

```python
from agentscope.pipeline import SwitchPipeline

pipe = SwitchPipeline(
    condition=lambda x: x.metadata.get("type", "default"),
    cases={
        "tech": tech_agent,
        "finance": finance_agent,
        "medical": medical_agent,
    },
    default=general_agent,
)
x = await pipe(x)
```



---

### 三、综合实战：复杂工作流

#### 3.1 项目协作工作流

```python
from agentscope.pipeline import MsgHub, sequential_pipeline, fanout_pipeline

class TeamCollaborationSystem:
    def __init__(self):
        self.analyst = ReActAgent(name="业务分析师", ...)
        self.designer = ReActAgent(name="系统设计师", ...)
        self.developer = ReActAgent(name="开发工程师", ...)
        self.tester = ReActAgent(name="测试工程师", ...)
        self.reviewers = [ReActAgent(name=f"评审专家{i}", ...) for i in range(3)]

    async def run_project(self, requirement):
        # 阶段1：需求分析和设计（MsgHub 群聊）
        async with MsgHub(participants=[self.analyst, self.designer]):
            analysis_result = await sequential_pipeline(
                [self.analyst, self.designer],
                Msg("user", requirement, "user"),
            )

        # 阶段2：并行开发和测试（FanoutPipeline）
        dev_results = await fanout_pipeline(
            [self.developer, self.tester],
            analysis_result,
            enable_gather=True,
        )

        # 阶段3：多专家评审（FanoutPipeline）
        review_results = await fanout_pipeline(
            self.reviewers,
            dev_results,
            enable_gather=True,
        )

        return review_results
```



#### 3.2 混合执行模式

```python
async def hybrid_workflow(input_data):
    # 第一阶段：顺序处理（有依赖关系）
    stage1_result = await sequential_pipeline(
        [agent1, agent2],
        input_data,
    )

    # 第二阶段：并行处理（独立任务）
    stage2_results = await fanout_pipeline(
        [agent3, agent4, agent5],
        stage1_result,
        enable_gather=True,
    )

    # 第三阶段：最终汇总
    final_result = await sequential_pipeline(
        [agent6],
        stage2_results,
    )
    return final_result
```



---

### 四、流式消息获取

`stream_printing_messages` 可以将智能体在回复过程中调用 `self.print` 打印的消息转换为异步生成器，实现流式输出。

```python
from agentscope.pipeline import stream_printing_messages

async def run_streaming():
    agent = create_agent("Alice", 20, "student")
    agent.set_console_output_enabled(False)  # 关闭终端打印

    async for msg, last in stream_printing_messages(
        agents=[agent],
        coroutine_task=agent(Msg("user", "你好，你是谁？", "user")),
    ):
        print(msg, last)
        if last:
            print()

asyncio.run(run_streaming())
```

**输出效果：**
```
Msg(name='Alice', content=[{'type': 'text', 'text': '嗨'}], ...) False
Msg(name='Alice', content=[{'type': 'text', 'text': '嗨！'}], ...) False
Msg(name='Alice', content=[{'type': 'text', 'text': '嗨！我是Alice，'}], ...) False
...
Msg(name='Alice', content=[{'type': 'text', 'text': '嗨！我是Alice，一个20岁的学生。很高兴遇见你！你想聊些什么？'}], ...) True
```



---

### 五、性能优化策略

#### 5.1 智能体复用与池化

```python
from agentscope.pipeline import SequentialPipeline

# 创建可复用的管道实例
processing_pipeline = SequentialPipeline([agent1, agent2, agent3])

# 批量处理多个任务
tasks = [
    processing_pipeline(Msg("user", f"任务{i}", "user"))
    for i in range(10)
]
results = await asyncio.gather(*tasks)
```



#### 5.2 限制并发数

```python
# 限制最大并发数为5，避免压垮外部服务
results = await fanout_pipeline(
    agents=agent_list,
    msg=task_msg,
    enable_gather=True,
    max_concurrent=5,
)
```



---

### 六、本节小结

| 组件 | 作用 | 关键特性 |
|------|------|----------|
| **MsgHub** | 消息广播中心 | 发布-订阅模式、自动广播、动态增删参与者、announcement 公告 |
| **SequentialPipeline** | 顺序执行 | 前一个输出作为后一个输入，支持函数式和类式 |
| **FanoutPipeline** | 扇出执行 | 相同输入分发给多个智能体，`enable_gather` 控制并发/顺序 |
| **IfElsePipeline** | 条件分支 | 根据条件选择执行路径 |
| **SwitchPipeline** | 多路选择 | 多分支映射，支持 default 分支 |
| **stream_printing_messages** | 流式获取 | 将 `self.print` 输出转为异步生成器 |

**组合使用原则：**
- **MsgHub** 适合群聊、讨论、协作场景
- **SequentialPipeline** 适合有依赖关系的任务链
- **FanoutPipeline** 适合并行处理、收集多视角意见
- 三者可以嵌套组合，构建复杂工作流

---

