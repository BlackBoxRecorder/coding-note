---
title: Node.js 多线程/异步/并发编程学习大纲
---

## Node.js 多线程/异步/并发编程 学习计划大纲

| 章节 | 主题 | 核心内容 |
|------|------|----------|
| **第1节** | **Node.js 核心架构与事件循环** | V8 + libuv 架构、事件循环阶段、微任务队列、libuv 线程池 |
| **第2节** | **异步编程基础** | Callback、Promise、async/await、错误处理、并发控制 |
| **第3节** | **I/O 密集型并发** | 非阻塞 I/O、Stream、事件驱动、异步迭代器 |
| **第4节** | **Worker Threads 多线程（上）** | Worker 基础、创建与管理、线程间通信、MessageChannel |
| **第5节** | **Worker Threads 多线程（下）** | SharedArrayBuffer、Atomics 原子操作、线程同步、Worker Pool |
| **第6节** | **Cluster 多进程** | Master-Worker 模型、负载均衡、IPC、共享端口、故障恢复 |
| **第7节** | **高级并发模式** | 生产者-消费者、任务队列、读写锁、信号量、条件变量 |
| **第8节** | **性能优化与调试** | 事件循环监控、性能调优、内存管理、常见并发陷阱 |
| **第9节** | **实战项目** | 构建高并发 HTTP 服务、CPU 密集型并行处理、实时数据管道 |

---

## 第1节：Node.js 核心架构与事件循环（Event Loop）

### 1.1 Node.js 架构分层

Node.js 并不是简单的 JavaScript 运行时，它的核心架构由 **V8 引擎** 和 **libuv 库** 构成，采用**单线程、非阻塞 I/O、事件驱动**的架构。

```
┌─────────────────────────────────┐
│  Layer 1: Node.js 应用层        │
│  JavaScript Code / Node.js API  │
├─────────────────────────────────┤
│  Layer 2: 绑定层                │
│  Node.js Bindings (C++)         │
├─────────────────────────────────┤
│  Layer 3: 核心引擎层              │
│  V8 Engine  │  libuv            │
│  (执行 JS)  │  (Event Loop,     │
│             │   Thread Pool)    │
├─────────────────────────────────┤
│  Layer 4: 操作系统层              │
│  OS Kernel (FS, Network, DNS)   │
└─────────────────────────────────┘
```

**核心组件解析：**

- **V8 Engine**：Google 开源的 JavaScript 引擎，负责将 JS 代码编译成机器码执行，管理变量、函数、循环、对象等所有 JS 逻辑。但 V8 完全不懂如何读写文件、发起网络请求、处理 `setTimeout` 等操作。

- **libuv**：Node.js 的灵魂，一个用 C++ 编写的跨平台异步 I/O 库。它负责：
  - 文件系统操作
  - 网络通信
  - 定时器处理（`setTimeout` 等）
  - 管理 **Event Loop（事件循环）**
  - 管理 **Thread Pool（线程池，默认 4 个线程）**

### 1.2 事件循环（Event Loop）详解

事件循环是 Node.js 非阻塞 I/O 的核心机制。它是一个无限循环，持续检查各种任务队列，按阶段调度执行。

**事件循环的六个阶段（按顺序执行）：**

```
┌─────────────────────────────┐
│  1. timers 阶段              │
│     执行 setTimeout/setInterval │
├─────────────────────────────┤
│  2. pending callbacks 阶段   │
│     执行系统级回调（如 TCP 错误）│
├─────────────────────────────┤
│  3. idle, prepare 阶段       │
│     Node 内部使用             │
├─────────────────────────────┤
│  4. poll 阶段（核心）         │
│     获取新的 I/O 事件，执行 I/O │
│     回调。可能阻塞等待新事件    │
├─────────────────────────────┤
│  5. check 阶段               │
│     执行 setImmediate 回调    │
├─────────────────────────────┤
│  6. close callbacks 阶段     │
│     执行 socket.on('close') 等 │
└─────────────────────────────┘
        ↑ 循环回到 timers 阶段
```

**关键特性：**
- 事件循环**不会掉头**，只会由上往下循环执行
- 每个阶段都有一个 FIFO 回调队列
- 当队列执行完或达到回调上限，进入下一个阶段

### 1.3 微任务队列（Microtask Queue）

微任务队列**不属于 libuv**，是 Node.js 自己的部分，但**在每个事件循环阶段之间都会被执行**，优先级极高。

微任务分为两种，按优先级排序：

1. **`process.nextTick()`** — 优先级最高，甚至高于 Promise
2. **Promise 回调**（`.then()` / `.catch()` / `async/await`）

**执行顺序示例：**

```javascript
console.log("1. 同步代码");

setTimeout(() => {
  console.log("2. setTimeout");
}, 0);

setImmediate(() => {
  console.log("3. setImmediate");
});

Promise.resolve().then(() => {
  console.log("4. Promise");
});

process.nextTick(() => {
  console.log("5. nextTick");
});

console.log("6. 同步代码结束");
```

**输出顺序：**
```
1. 同步代码
6. 同步代码结束
5. nextTick        ← 微任务，优先级最高
4. Promise         ← 微任务
2. setTimeout      ← timers 阶段
3. setImmediate    ← check 阶段
```

> 注意：`setTimeout` 和 `setImmediate` 的执行顺序**不固定**。如果事件循环进入 timers 阶段时，`setTimeout` 的回调已经就绪，则先执行 `setTimeout`；否则可能先执行 `setImmediate`（在 I/O 回调后）。

### 1.4 libuv 线程池

虽然 Node.js 的 JavaScript 代码是单线程执行的，但 libuv 内部维护了一个**线程池（默认 4 个线程）**，用于处理那些操作系统无法提供原生异步 API 的操作。

**使用线程池的操作：**
- 文件系统操作（`fs.readFile`, `fs.writeFile` 等）
- DNS 查询（`dns.lookup()`）
- 加密函数（`crypto.pbkdf2`, `crypto.scrypt`）
- 压缩/解压（`zlib.gzip`）

**不使用线程池的操作（由 OS 内核直接异步处理）：**
- TCP/UDP 网络 I/O
- 管道（Pipe）
- `dns.resolve()`（使用系统设施，通常非阻塞）
- 子进程（`child_process`）

**线程池工作流程：**

```
JS 主线程调用 fs.readFile()
        ↓
libuv 将任务放入线程池队列
        ↓
线程池中的某个工作线程执行文件读取（阻塞该线程）
        ↓
读取完成后，工作线程通知事件循环
        ↓
事件循环将回调放入 poll 阶段队列
        ↓
JS 主线程执行回调
```

**调整线程池大小：**

```bash
# 环境变量方式（推荐）
UV_THREADPOOL_SIZE=8 node app.js

# 或在代码中设置（必须在第一次使用线程池前）
process.env.UV_THREADPOOL_SIZE = '8';
```

最大可设置为 1024（libuv v1.30.0+），但更多线程意味着更多内存和 CPU 上下文切换开销，需要根据实际情况基准测试。

### 1.5 为什么 Node.js 是"单线程"却能处理并发？

这是 Node.js 最核心的设计哲学：

| 层面 | 说明 |
|------|------|
| **JS 执行层面** | 单线程，所有 JS 代码在一个线程中顺序执行 |
| **I/O 处理层面** | 异步非阻塞，通过事件循环 + OS 内核异步 API 处理 |
| **阻塞操作层面** | 通过 libuv 线程池在后台线程处理，不阻塞主线程 |

**形象比喻：**
- 把 JS 主线程想象成一位**餐厅服务员**
- 顾客点餐（I/O 请求）后，服务员把订单交给厨房（libuv/OS），然后**立刻去服务下一桌**
- 厨房做好后按铃通知（事件循环回调），服务员再去上菜
- 服务员（JS 线程）永远不会在等菜时站着发呆，而是不断服务其他顾客

### 1.6 本节小结

- Node.js 采用 **V8 + libuv** 分层架构
- **事件循环**是调度核心，分 6 个阶段循环执行
- **微任务**（`nextTick` + Promise）在每个阶段之间执行，优先级高于宏任务
- **libuv 线程池**（默认 4 线程）处理文件 I/O、DNS、加密等阻塞操作
- JavaScript 代码单线程执行，但通过**异步 I/O + 线程池**实现高并发

