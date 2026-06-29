---
title: 生产部署与可观测性
---

## 第九节：生产部署与可观测性

AgentScope 2.0 将原本独立的 `agentscope-runtime` 仓库的所有能力原生集成到核心框架中，提供了从开发到生产的完整闭环。



---

### 一、AgentScope Runtime 核心能力

AgentScope Runtime 解决两大核心挑战：**高效部署与服务** 和 **安全沙箱执行**。



**核心公式：**

```
AgentScope Runtime = 工具沙箱 + AaaS APIs + 弹性部署 + 全栈可观测性 + 框架兼容
```



#### 1.1 五大核心特性

| 特性 | 说明 |
|------|------|
| **工具沙箱** | 工具调用在加固沙箱中运行，防止影响宿主系统 |
| **Agent-as-a-Service (AaaS)** | 将智能体暴露为流式、生产级 API |
| **弹性部署** | 本地、Kubernetes 或无服务器部署 |
| **全栈可观测性** | 日志、链路追踪、指标监控 |
| **框架兼容** | 支持 AgentScope、LangGraph、Microsoft Agent Framework 等 |



#### 1.2 框架兼容矩阵

| 框架 | 消息/事件 | 工具 |
|------|:---------:|:----:|
| AgentScope | ✅ | ✅ |
| Microsoft Agent Framework | ✅ | ✅ |
| Agno | ✅ | ✅ |
| LangGraph | ✅ | 🚧 |
| AutoGen | 🚧 | ✅ |



---

### 二、Agent as Service (AaaS)

AaaS 是 AgentScope Runtime 的核心使命：将智能体应用转变为可通过标准化 API 访问的可部署、可扩展服务。



#### 2.1 部署方式

| 部署模式 | 适用场景 | 命令 |
|----------|----------|------|
| **本地开发** | 调试和原型验证 | `python app.py` |
| **Docker** | 容器化部署 | `docker run -p 8000:8000 agentscope-app` |
| **Kubernetes** | 生产级弹性伸缩 | `kubectl apply -f k8s/` |
| **Serverless** | 按需计费、自动扩缩容 | 云平台 Serverless 部署 |



#### 2.2 AgentApp 快速部署

```python
from agentscope.deploy import AgentApp

# 创建智能体应用
app = AgentApp(
    name="customer-service-agent",
    agent=agent,  # 你的 ReActAgent 实例
    endpoints=[
        "chat",           # 聊天接口
        "stream",         # 流式输出
        "tool",           # 工具调用
    ],
    sandbox=True,         # 启用沙箱
    observability=True,   # 启用可观测性
)

# 启动服务
app.run(host="0.0.0.0", port=8000)
```



**暴露的 API 端点：**

| 端点 | 方法 | 说明 |
|------|------|------|
| `/chat` | POST | 同步聊天 |
| `/stream` | POST | 流式聊天（SSE） |
| `/tool` | POST | 工具调用 |
| `/health` | GET | 健康检查 |
| `/metrics` | GET | Prometheus 指标 |

---

### 三、安全沙箱

沙箱是生产部署中最重要的安全机制，确保不受信任的工具代码在隔离环境中执行。

#### 3.1 沙箱类型

| 沙箱类型 | 隔离级别 | 启动时间 | 适用场景 |
|----------|----------|----------|----------|
| **Docker** | 进程级隔离 | 秒级 | 通用工具执行 |
| **Kubernetes** | Pod 级隔离 | 秒级 | 大规模集群部署 |
| **E2B** | 云端沙箱 | 毫秒级 | 快速启动、高安全要求 |
| **本地沙箱** | 受限进程 | 即时 | 开发调试 |



#### 3.2 沙箱配置

```python
from agentscope.runtime import SandboxConfig

# 配置 Docker 沙箱
sandbox = SandboxConfig(
    type="docker",
    image="agentscope-sandbox:latest",
    resources={
        "cpu": "1",
        "memory": "512m",
        "timeout": 30,  # 工具执行超时（秒）
    },
    network="none",  # 禁用网络访问
    volumes_readonly=["/data"],  # 只读挂载
)

# 应用到 AgentApp
app = AgentApp(
    agent=agent,
    sandbox=sandbox,
)
```



#### 3.3 预置沙箱

AgentScope 提供开箱即用的沙箱环境：

- **GUI 自动化沙箱**：浏览器自动化、桌面操作
- **文件系统沙箱**：安全的文件读写
- **移动设备沙箱**：Android/iOS 设备交互



---

### 四、全栈可观测性

AgentScope 的可观测性基于 **OpenTelemetry**，覆盖智能体执行的完整链路。



#### 4.1 自动追踪的 Span 类型

| Span 类型 | 追踪内容 |
|-----------|----------|
| **LLM 调用** | 每次模型 `__call__`（聊天、流式、工具调用） |
| **智能体回复** | 每次智能体 `reply`（推理和行动） |
| **格式化器** | 发送给模型前的消息格式化 |
| **工具调用** | `Toolkit.call_tool_function` 调用 |
| **嵌入模型** | Embedding 模型调用 |



#### 4.2 初始化可观测性

```python
import agentscope

# 方式一：连接到 AgentScope Studio（可视化）
agentscope.init(
    model_configs="model_config.json",
    studio_url="http://localhost:8000",  # Studio 地址
    project="my-project",
)

# 方式二：导出到第三方 OTLP 后端
agentscope.init(
    model_configs="model_config.json",
    otlp_endpoint="http://localhost:4317",  # OTLP gRPC 端点
    otlp_headers={"authorization": "Bearer xxx"},
)

# 方式三：同时连接 Studio 和第三方后端
agentscope.init(
    model_configs="model_config.json",
    studio_url="http://localhost:8000",
    otlp_endpoint="http://arize-phoenix:4317",
)
```



#### 4.3 支持的第三方后端

| 平台 | 类型 | 说明 |
|------|------|------|
| **AgentScope Studio** | 原生 | 可视化调试和监控 |
| **Arize-Phoenix** | OTLP | 开源 LLM 可观测性平台 |
| **Langfuse** | OTLP | 开源 LLM 工程平台 |
| **阿里云** | OTLP | 阿里云可观测服务 |
| **Jaeger** | OTLP | 分布式追踪系统 |
| **Prometheus** | Metrics | 指标监控 |



#### 4.4 自定义 OpenTelemetry 追踪

AgentScope 的追踪与你的自定义 OpenTelemetry  instrumentation 兼容：

```python
from opentelemetry import trace

tracer = trace.get_tracer("my-app")

@tracer.start_as_current_span("custom-operation")
def my_custom_function():
    # 这个 span 会出现在 AgentScope 的 trace 上下文中
    pass
```



---

### 五、AgentScope Studio

Studio 是 AgentScope 的原生可视化平台，提供实时调试、监控和工作流检查。

#### 5.1 启动 Studio

```bash
# 方式一：通过命令行
as_studio your_script.py

# 方式二：独立启动
agentscope studio

# 方式三：Docker 部署
docker run -p 8000:8000 agentscope/studio:latest
```



#### 5.2 Studio 功能

| 功能 | 说明 |
|------|------|
| **Trace 可视化** | 查看 LLM 调用、工具调用、智能体回复的完整链路 |
| **Token 使用监控** | 实时显示 token 消耗和成本 |
| **消息流查看** | 查看多智能体之间的消息传递 |
| **实时调试** | 在运行中暂停、修改、继续 |
| **日志聚合** | 集中查看所有智能体的日志 |



---

### 六、Java SDK 的高性能特性

AgentScope 的 Java SDK 针对生产环境进行了深度优化：

| 特性 | 说明 |
|------|------|
| **Project Reactor** | 响应式架构，非阻塞执行 |
| **GraalVM Native Image** | 200ms 冷启动时间，适合 Serverless |
| **Nacos 集成** | 服务发现和配置中心 |
| **Quarkus 扩展** | 云原生 Java 框架支持 |



---

### 七、本节小结

| 组件 | 作用 | 关键特性 |
|------|------|----------|
| **AgentScope Runtime** | 生产运行时 | 沙箱、AaaS、弹性部署、可观测性 |
| **AaaS** | 服务化部署 | AgentApp、REST API、流式输出 |
| **安全沙箱** | 工具隔离 | Docker/K8s/E2B、资源限制、网络控制 |
| **OpenTelemetry** | 链路追踪 | LLM/Agent/Tool/Formatter 自动追踪 |
| **Studio** | 可视化平台 | Trace 查看、Token 监控、实时调试 |
| **第三方导出** | 生态集成 | Arize-Phoenix、Langfuse、阿里云等 |

**生产部署 checklist：**
- [ ] 启用沙箱（`sandbox=True`）
- [ ] 配置资源限制（CPU/内存/超时）
- [ ] 启用可观测性（OpenTelemetry + Studio）
- [ ] 配置健康检查和监控
- [ ] 使用 Kubernetes 或 Serverless 实现弹性伸缩

---

