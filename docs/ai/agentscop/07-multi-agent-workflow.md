---
title: 多智能体工作流实战
---

## 第七节：多智能体工作流实战

本节将结合 AgentScope 的多智能体编排能力，讲解三种经典的多智能体协作模式：**辩论（Debate）**、**路由（Routing）** 和 **交接（Handoffs）**。

---

### 一、多智能体协作的三大模式

在生产环境中，多智能体系统通常采用以下协作模式：

| 模式 | 核心机制 | 适用场景 |
|------|----------|----------|
| **辩论（Debate）** | 多智能体轮流发言，通过多轮讨论达成共识 | 决策分析、方案评估、创意碰撞 |
| **路由（Routing）** | 智能体根据输入分类，路由到最合适的专家智能体 | 客服分流、任务分发 |
| **交接（Handoffs）** | 状态驱动，通过工具调用在不同智能体间转移控制权 | 销售转支持、流程接力 |


---

### 二、辩论模式（Debate）

辩论模式让多个智能体就同一议题发表不同观点，通过多轮讨论逐步收敛到共识。

#### 2.1 辩论架构

```
┌─────────────────────────────────────────────┐
│              辩论流程                          │
│                                              │
│  用户提问                                     │
│      ↓                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ 正方Agent │  │ 反方Agent │  │ 中立Agent │    │
│  │ (Alice)  │  │  (Bob)   │  │(Charlie) │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       └─────────────┴─────────────┘          │
│              ↓  MsgHub 广播                   │
│       ┌──────────────────────┐               │
│       │    仲裁Agent         │               │
│       │   (Moderator)        │               │
│       │  判断是否达成共识      │               │
│       └──────────────────────┘               │
│              ↓                               │
│       输出最终结论 / 继续下一轮                │
└─────────────────────────────────────────────┘
```


#### 2.2 辩论实现

```python
import asyncio
import os
from agentscope.pipeline import MsgHub
from agentscope.agents import ReActAgent, DictDialogAgent
from agentscope.message import Msg
from agentscope.model import DashScopeChatModel
from agentscope.formatter import DashScopeMultiAgentFormatter

# 创建模型
model = DashScopeChatModel(
    model_name="qwen-max",
    api_key=os.environ["DASHSCOPE_API_KEY"],
)

formatter = DashScopeMultiAgentFormatter()

# 创建辩论参与者
pro_agent = ReActAgent(
    name="正方",
    sys_prompt="""你是正方辩手。你的任务是支持以下观点：
"人工智能将极大促进人类社会发展"。
请提供有力的论据，引用数据、案例和逻辑推理。
每次发言控制在200字以内。""",
    model_config_name="my-qwen",
    formatter=formatter,
)

con_agent = ReActAgent(
    name="反方",
    sys_prompt="""你是反方辩手。你的任务是反对以下观点：
"人工智能将极大促进人类社会发展"。
请指出潜在风险、伦理问题和负面案例。
每次发言控制在200字以内。""",
    model_config_name="my-qwen",
    formatter=formatter,
)

neutral_agent = ReActAgent(
    name="中立",
    sys_prompt="""你是中立观察员。你的任务是客观分析正反双方的观点，
指出各自的合理之处和逻辑漏洞，促进讨论深入。
每次发言控制在200字以内。""",
    model_config_name="my-qwen",
    formatter=formatter,
)

# 仲裁智能体：判断是否达成共识
moderator = DictDialogAgent(
    name="仲裁员",
    sys_prompt="""你是辩论仲裁员。你的任务是：
1. 分析当前讨论状态
2. 判断是否已达成共识或充分讨论了各方观点
3. 如果达成共识，输出 {"consensus": true, "conclusion": "..."}
4. 如果未达成共识，输出 {"consensus": false, "next_speaker": "正方/反方/中立"}

只输出 JSON 格式，不要其他内容。""",
    model_config_name="my-qwen",
    formatter=formatter,
)

async def debate(topic: str, max_rounds: int = 5):
    """执行多轮辩论。"""

    # 初始化辩论
    announcement = Msg(
        "user",
        f"辩论主题：{topic}\n\n请各方依次发表观点。",
        "user",
    )

    async with MsgHub(
        participants=[pro_agent, con_agent, neutral_agent, moderator],
        announcement=announcement,
    ) as hub:

        for round_num in range(max_rounds):
            print(f"\n=== 第 {round_num + 1} 轮 ===")

            # 正方发言
            pro_response = await pro_agent()
            print(f"正方: {pro_response.get_text_content()}")

            # 反方发言
            con_response = await con_agent()
            print(f"反方: {con_response.get_text_content()}")

            # 中立发言
            neutral_response = await neutral_agent()
            print(f"中立: {neutral_response.get_text_content()}")

            # 仲裁员判断是否结束
            moderator_msg = Msg(
                "user",
                "请判断辩论是否已达成共识。",
                "user",
            )
            decision = await moderator(moderator_msg)
            result = decision.content  # DictDialogAgent 返回字典

            if result.get("consensus"):
                print(f"\n✅ 达成共识：{result['conclusion']}")
                break
            else:
                print(f"\n⏳ 未达成共识，下一轮由 {result.get('next_speaker', '正方')} 继续")

        else:
            print("\n⚠️ 达到最大轮数，辩论结束")

# 运行辩论
asyncio.run(debate("人工智能将极大促进人类社会发展"))
```



**关键设计要点：**
- **MsgHub** 确保所有参与者都能看到彼此的完整发言
- **Round Robin** 轮流发言，保证每个智能体至少发言两次
- **Moderator** 使用 `DictDialogAgent` 输出结构化 JSON，便于程序判断
- 当 Moderator 输出 `consensus: true` 时，辩论终止



---

### 三、路由模式（Routing）

路由模式根据用户输入的内容，自动分类并分发给最合适的专家智能体。

#### 3.1 路由架构

```
┌─────────────────────────────────────────────┐
│              路由流程                          │
│                                              │
│  用户输入                                     │
│      ↓                                       │
│  ┌──────────────────────┐                   │
│  │    Router Agent      │                   │
│  │  (分类 + 路由决策)     │                   │
│  │  输出：{"target": "tech"} │               │
│  └──────────────────────┘                   │
│      ↓                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │技术专家  │  │销售专家  │  │支持专家  │    │
│  │(Tech)   │  │(Sales)  │  │(Support)│    │
│  └──────────┘  └──────────┘  └──────────┘    │
│                                              │
└─────────────────────────────────────────────┘
```


#### 3.2 路由实现

```python
from agentscope.agents import ReActAgent, DictDialogAgent
from agentscope.tools import Toolkit, tool
from agentscope.message import Msg
from agentscope.pipeline import SequentialPipeline

# 定义路由工具
@tool
def route_to_tech(query: str) -> str:
    """将查询路由到技术专家。"""
    return f"[ROUTED_TO_TECH] {query}"

@tool
def route_to_sales(query: str) -> str:
    """将查询路由到销售专家。"""
    return f"[ROUTED_TO_SALES] {query}"

@tool
def route_to_support(query: str) -> str:
    """将查询路由到支持专家。"""
    return f"[ROUTED_TO_SUPPORT] {query}"

# 创建 Router Agent
router_toolkit = Toolkit()
router_toolkit.register_tools([route_to_tech, route_to_sales, route_to_support])

router = ReActAgent(
    name="路由器",
    sys_prompt="""你是一个智能路由助手。分析用户查询，选择最合适的专家：
- 技术问题（代码、架构、API）→ route_to_tech
- 价格、购买、产品信息 → route_to_sales
- 账户问题、故障排查 → route_to_support

直接调用对应工具，不要额外解释。""",
    model_config_name="my-qwen",
    toolkit=router_toolkit,
)

# 创建专家智能体
tech_expert = ReActAgent(
    name="技术专家",
    sys_prompt="你是技术专家，擅长编程、系统架构和API设计。",
    model_config_name="my-qwen",
)

sales_expert = ReActAgent(
    name="销售专家",
    sys_prompt="你是销售专家，擅长产品介绍、定价和方案推荐。",
    model_config_name="my-qwen",
)

support_expert = ReActAgent(
    name="支持专家",
    sys_prompt="你是客户支持专家，擅长故障排查和账户问题解决。",
    model_config_name="my-qwen",
)

async def routing_system(user_input: str):
    """路由系统主流程。"""
    # 第一步：路由决策
    router_response = await router(Msg("user", user_input, "user"))

    # 解析路由结果
    content = str(router_response.content)

    if "[ROUTED_TO_TECH]" in content:
        print("→ 路由到技术专家")
        result = await tech_expert(Msg("user", user_input, "user"))
    elif "[ROUTED_TO_SALES]" in content:
        print("→ 路由到销售专家")
        result = await sales_expert(Msg("user", user_input, "user"))
    elif "[ROUTED_TO_SUPPORT]" in content:
        print("→ 路由到支持专家")
        result = await support_expert(Msg("user", user_input, "user"))
    else:
        print("→ 默认路由到支持专家")
        result = await support_expert(Msg("user", user_input, "user"))

    return result

# 测试
asyncio.run(routing_system("这个API怎么调用？"))      # → 技术专家
asyncio.run(routing_system("你们的产品多少钱？"))        # → 销售专家
asyncio.run(routing_system("我的账户登录不了"))          # → 支持专家
```


---

### 四、交接模式（Handoffs）

交接模式是生产环境中最常用的多智能体协作模式之一，特别适合客服、销售等需要按角色切换的场景。

#### 4.1 交接核心机制

```
┌─────────────────────────────────────────────────────────┐
│                    Handoffs 状态图                         │
│                                                          │
│   START ──route_initial──► sales_agent ──route_after_sales──┐   │
│        \\                      │                             │   │
│         \\                     │ (transfer_to_support)        │   │
│          \\                    ▼                             ▼   │
│           └────────────► support_agent ──route_after_support  END  │
│                                │                             ▲   │
│                                │ (transfer_to_sales)         │   │
│                                └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```


**核心特点：**
- **状态驱动路由**：通过 `active_agent` 状态变量决定下一个执行节点
- **工具调用转移**：智能体通过调用交接工具更新状态，触发路由
- **状态持久化**：`active_agent` 在多次对话轮次间保持
- **直接与用户交互**：每个智能体依次处理用户消息


#### 4.2 交接实现（Python SDK 风格）

虽然 AgentScope 的 Handoffs 文档主要基于 Java/Spring AI Graph，但核心思想在 Python SDK 中同样适用：

```python
from agentscope.agents import ReActAgent
from agentscope.tools import Toolkit, tool
from agentscope.message import Msg
from agentscope.memory import InMemoryMemory

# 共享状态（模拟 Graph 状态）
shared_state = {
    "active_agent": "sales",  # 当前活跃智能体
    "conversation_history": [],
}

# 交接工具
@tool
def transfer_to_support(reason: str = "") -> str:
    """将对话转接给支持智能体。当客户询问技术问题、故障排查或账户问题时使用。"""
    shared_state["active_agent"] = "support"
    return f"已从销售智能体转接至支持智能体。原因：{reason or '客户需要支持'}"

@tool
def transfer_to_sales(reason: str = "") -> str:
    """将对话转接给销售智能体。当客户询问价格、购买或产品库存时使用。"""
    shared_state["active_agent"] = "sales"
    return f"已从支持智能体转接至销售智能体。原因：{reason or '客户需要销售'}"

# 创建销售智能体
sales_toolkit = Toolkit()
sales_toolkit.register_tool(transfer_to_support)

sales_agent = ReActAgent(
    name="销售助手",
    sys_prompt="""你是销售助手，负责处理价格、购买和产品库存相关咨询。
如果客户询问技术问题、故障排查或账户问题，请使用 transfer_to_support 转接给支持团队。
当前你只处理销售相关事务。""",
    model_config_name="my-qwen",
    toolkit=sales_toolkit,
    memory=InMemoryMemory(),
)

# 创建支持智能体
support_toolkit = Toolkit()
support_toolkit.register_tool(transfer_to_sales)

support_agent = ReActAgent(
    name="支持助手",
    sys_prompt="""你是客户支持助手，负责处理技术问题、故障排查和账户问题。
如果客户询问价格、购买或产品库存，请使用 transfer_to_sales 转接给销售团队。
当前你只处理支持相关事务。""",
    model_config_name="my-qwen",
    toolkit=support_toolkit,
    memory=InMemoryMemory(),
)

async def handoff_system():
    """交接系统主循环。"""
    agents = {
        "sales": sales_agent,
        "support": support_agent,
    }

    # 初始用户消息
    user_msg = Msg("user", "你好，我想了解一下你们产品的价格", "user")
    shared_state["conversation_history"].append(user_msg)

    max_turns = 10
    for turn in range(max_turns):
        active = shared_state["active_agent"]
        agent = agents[active]

        print(f"\n--- 第 {turn + 1} 轮 [{active}] ---")

        # 构建包含历史的消息
        context_msg = Msg(
            "system",
            f"当前对话历史：{[m.content for m in shared_state['conversation_history']]}",
            "system",
        )

        # 执行当前智能体
        response = await agent(user_msg if turn == 0 else context_msg)
        print(f"{active}: {response.get_text_content()}")

        # 保存到历史
        shared_state["conversation_history"].append(response)

        # 检查是否发生了交接
        new_active = shared_state["active_agent"]
        if new_active != active:
            print(f"🔄 交接：{active} → {new_active}")
            # 继续循环，新智能体将处理
            continue

        # 模拟用户输入（实际应用中从用户获取）
        if "价格" in str(response.content) or "多少钱" in str(response.content):
            user_input = "好的，那如果产品出了技术问题怎么办？"
        elif "技术" in str(response.content) or "故障" in str(response.content):
            user_input = "明白了，那我想购买的话怎么操作？"
        else:
            user_input = "谢谢，暂时没问题了"

        if user_input == "谢谢，暂时没问题了":
            print("\n✅ 对话结束")
            break

        user_msg = Msg("user", user_input, "user")
        shared_state["conversation_history"].append(user_msg)

    else:
        print("\n⚠️ 达到最大轮数")

# 运行
asyncio.run(handoff_system())
```



**预期输出：**
```
--- 第 1 轮 [sales] ---
sales: 您好！我们的基础版每月99元，专业版每月299元...
🔄 交接：sales → support

--- 第 2 轮 [support] ---
support: 关于技术问题，我们提供7x24小时技术支持...
🔄 交接：support → sales

--- 第 3 轮 [sales] ---
sales: 购买非常简单，您可以直接在官网下单...
```

---

### 五、Agent Team 协作模式

将上述模式组合，可以构建更复杂的 Agent Team。

#### 5.1 团队架构

```
┌─────────────────────────────────────────────────────────┐
│                    Agent Team 架构                         │
│                                                          │
│  ┌─────────────┐                                         │
│  │  协调者Agent │ ← 负责任务分解、进度监控、冲突仲裁        │
│  │ (Coordinator)│                                         │
│  └──────┬──────┘                                         │
│         │ 分配任务                                         │
│    ┌────┴────┬────────┬────────┐                         │
│    ↓         ↓        ↓        ↓                         │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                     │
│ │研究员 │ │写手  │ │审校  │ │设计师 │                     │
│ │Research│ │Writer│ │Editor│ │Designer│                     │
│ └──────┘ └──────┘ └──────┘ └──────┘                     │
│    │         │        │        │                         │
│    └─────────┴────────┴────────┘                         │
│              ↓                                           │
│         结果汇总                                          │
│              ↓                                           │
│         最终输出                                          │
└─────────────────────────────────────────────────────────┘
```



#### 5.2 团队实现

```python
from agentscope.pipeline import MsgHub, sequential_pipeline, fanout_pipeline
from agentscope.agents import ReActAgent, DictDialogAgent

async def agent_team_workflow(task: str):
    """Agent Team 协作工作流。"""

    # 1. 协调者分解任务
    coordinator = DictDialogAgent(
        name="协调者",
        sys_prompt="""你是项目协调者。将用户任务分解为子任务，输出 JSON：
{
  "subtasks": [
    {"id": 1, "agent": "研究员", "description": "..."},
    {"id": 2, "agent": "写手", "description": "..."}
  ]
}""",
        model_config_name="my-qwen",
    )

    plan = await coordinator(Msg("user", task, "user"))
    subtasks = plan.content["subtasks"]

    # 2. 创建专业智能体
    researcher = ReActAgent(
        name="研究员",
        sys_prompt="你是研究员，负责收集和分析信息。",
        model_config_name="my-qwen",
    )

    writer = ReActAgent(
        name="写手",
        sys_prompt="你是写手，负责撰写内容。",
        model_config_name="my-qwen",
    )

    editor = ReActAgent(
        name="审校",
        sys_prompt="你是审校，负责检查质量和提出修改建议。",
        model_config_name="my-qwen",
    )

    # 3. 执行子任务（顺序 + 并行组合）
    results = {}

    # 研究员并行收集信息
    research_results = await fanout_pipeline(
        [researcher],
        Msg("user", subtasks[0]["description"], "user"),
    )
    results["research"] = research_results

    # 写手基于研究结果撰写
    write_input = Msg(
        "user",
        f"基于以下研究结果撰写：{research_results[0].get_text_content()}",
        "user",
    )
    write_results = await sequential_pipeline(
        [writer],
        write_input,
    )
    results["draft"] = write_results

    # 审校检查
    edit_input = Msg(
        "user",
        f"请审校以下内容：{write_results.get_text_content()}",
        "user",
    )
    edit_results = await sequential_pipeline(
        [editor],
        edit_input,
    )
    results["review"] = edit_results

    # 4. 协调者汇总
    final_input = Msg(
        "user",
        f"请汇总以下结果生成最终报告：\n{results}",
        "user",
    )
    final_report = await coordinator(final_input)

    return final_report

# 运行
asyncio.run(agent_team_workflow("写一篇关于AgentScope框架的技术文章"))
```



---

### 六、冲突解决与共识机制

当智能体意见不一致时，需要明确的冲突解决规则：

| 机制 | 说明 | 适用场景 |
|------|------|----------|
| **投票** | 每个智能体返回答案 + 置信度，聚合结果 | 简单决策 |
| **置信度加权** | 选择最高置信度的答案（需满足证据要求） | 质量评估 |
| **仲裁智能体** | 专门的 Judge Agent 根据评分标准裁决 | 复杂争议 |
| **人工升级** | 争议持续时转人工审核 | 高风险场景 |



```python
# 仲裁智能体示例
judge = ReActAgent(
    name="仲裁员",
    sys_prompt="""你是仲裁员。当智能体意见不一致时：
1. 分析各方论据的合理性
2. 检查证据的可靠性
3. 根据明确的标准做出裁决
4. 说明裁决理由""",
    model_config_name="my-qwen",
)

async def resolve_conflict(agent_opinions: list[Msg]):
    """解决智能体间的冲突。"""
    opinions_text = "\n".join([
        f"{opinion.name}: {opinion.get_text_content()}"
        for opinion in agent_opinions
    ])

    conflict_msg = Msg(
        "user",
        f"以下智能体意见不一致，请裁决：\n{opinions_text}",
        "user",
    )

    decision = await judge(conflict_msg)
    return decision
```



---

### 七、本节小结

| 模式 | 核心机制 | AgentScope 实现 |
|------|----------|----------------|
| **辩论（Debate）** | 多智能体轮流发言 + 仲裁员判断共识 | `MsgHub` + `DictDialogAgent` 结构化输出 |
| **路由（Routing）** | 分类 + 分发到专家智能体 | `ReActAgent` 工具调用 + 条件判断 |
| **交接（Handoffs）** | 状态驱动 + 工具调用转移控制权 | 共享状态 + 交接工具更新 `active_agent` |
| **Agent Team** | 协调者分解任务 + 专业智能体执行 | `Pipeline` 组合 + `MsgHub` 通信 |
| **冲突解决** | 投票 / 置信度 / 仲裁 / 人工升级 | 专门的 Judge Agent |

**设计原则：**
- **消息流为中心**：AgentScope 用消息流而非复杂运行时来连接智能体
- **结构化输出**：用 `DictDialogAgent` 输出 JSON 便于程序控制流程
- **状态持久化**：Handoffs 模式依赖跨轮次的状态保持
- **工具即路由**：交接通过工具调用实现，与 ReAct 循环天然融合

---

**🎉 第七节讲解完毕！**

请回复 **"下一节"**，我将为你讲解 **第八节：协议支持 — MCP 与 A2A**，深入理解 AgentScope 如何与外部生态系统和远程智能体进行互操作。
