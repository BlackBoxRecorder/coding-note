---
title: Worker Threads 多线程（上）
---

## 第4节：Worker Threads 多线程（上）—— Worker 基础、创建与管理、线程间通信

---

### 4.1 为什么需要 Worker Threads

Node.js 的 JavaScript 代码运行在单线程中，事件循环擅长处理 I/O 密集型任务，但**CPU 密集型任务会阻塞事件循环**。当主线程执行复杂的计算（如密码哈希、图像处理、大数据解析、斐波那契递归）时，整个进程无法处理新的请求、定时器或 I/O 回调，所有用户都会感受到卡顿。

Worker Threads 模块从 Node.js 10.5.0 开始实验性引入，在后续版本中逐渐稳定。它为 Node.js 提供了**真正的多线程能力**：每个 Worker 拥有独立的 V8 实例和事件循环，可以在不同的 CPU 核心上并行执行，而主线程继续处理 I/O 和请求。

**Worker Threads vs 其他并发方案：**

| 方案 | 进程/线程 | 内存共享 | 通信方式 | 适用场景 |
|------|-----------|----------|----------|----------|
| **Worker Threads** | 线程 | 可通过 SharedArrayBuffer 共享 | MessageChannel / postMessage | CPU 密集型计算 |
| **Cluster** | 进程 | 不共享 | IPC | 多核负载均衡、HTTP 服务 |
| **Child Process** | 进程 | 不共享 | IPC / stdio | 隔离性要求高的任务 |

---

### 4.2 核心 API 概览

`worker_threads` 模块提供了以下核心对象：

| API | 作用 | 使用位置 |
|-----|------|----------|
| `Worker` | 创建并管理子线程 | 主线程 |
| `isMainThread` | 判断当前是否在主线程 | 主线程 / Worker 线程 |
| `parentPort` | Worker 线程向主线程发送消息的端口 | Worker 线程 |
| `workerData` | 主线程向 Worker 传递初始数据 | Worker 线程（只读） |
| `threadId` | 当前线程的唯一标识 | 任意位置 |
| `MessageChannel` | 创建一对双向通信的 MessagePort | 任意位置 |
| `MessagePort` | 用于线程间消息传递的端口 | 任意位置 |

---

### 4.3 创建第一个 Worker

Worker 的创建方式非常直观：主线程通过 `new Worker(filename)` 启动一个独立的 JS 文件作为子线程执行。

**基础示例：计算斐波那契数列**

```javascript
// fibonacci-worker.js
const { parentPort, workerData } = require('worker_threads');

function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

// 从主线程接收初始数据
const result = fibonacci(workerData);
// 将结果发送回主线程
parentPort.postMessage(result);
```

```javascript
// main.js
const { Worker } = require('worker_threads');

function runFibonacci(n) {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./fibonacci-worker.js', {
      workerData: n,  // 传递给 worker 的初始数据
    });

    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', (code) => {
      if (code !== 0) {
        reject(new Error(`Worker stopped with exit code ${code}`));
      }
    });
  });
}

(async () => {
  console.time('fibonacci');
  const result = await runFibonacci(40);
  console.timeEnd('fibonacci');
  console.log(`Fibonacci(40) = ${result}`);
})();
```

**执行流程：**

```
主线程                              Worker 线程
  │                                    │
  ├─ new Worker('./fibonacci-worker.js') ──> 启动新 V8 实例
  │                                    │
  │         workerData: 40            ├── 读取 workerData
  │                                    ├── 执行 fibonacci(40)
  │                                    ├── 计算完成
  │         result: 102334155         ├── parentPort.postMessage(result)
  │         <────────── message ──────│
  ├─ resolve(result)                   │
  │                                    ├── 脚本执行完毕，自动退出
  │         exit 0                    │
```

---

### 4.4 单文件 Worker 模式（isMainThread）

如果 Worker 的逻辑比较简单，可以将主线程和 Worker 线程的代码写在同一个文件中，通过 `isMainThread` 区分执行路径。

```javascript
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

function heavyComputation(input) {
  let result = 0;
  for (let i = 0; i < 1e9; i++) {
    result += Math.sqrt(i) * input;
  }
  return result;
}

if (isMainThread) {
  // 主线程代码
  console.log('Running in main thread');

  const worker = new Worker(__filename, {
    workerData: { input: 42 },
  });

  worker.on('message', (result) => {
    console.log('Worker result:', result);
  });

  worker.on('error', (err) => {
    console.error('Worker error:', err);
  });

  worker.on('exit', (code) => {
    console.log(`Worker exited with code ${code}`);
  });

} else {
  // Worker 线程代码
  console.log(`Worker thread ${require('worker_threads').threadId} started`);
  const result = heavyComputation(workerData.input);
  parentPort.postMessage(result);
}
```

**关键点：**
- `__filename` 指向当前文件路径，Worker 会重新加载并执行该文件
- `isMainThread` 在主线程为 `true`，在 Worker 线程为 `false`
- 这种方式避免了维护多个文件，适合逻辑紧凑的场景

---

### 4.5 线程间通信：postMessage 与双向消息

Worker 线程与主线程之间通过**消息传递**进行通信，而不是共享内存（除非使用 SharedArrayBuffer，将在第5节讲解）。所有通过 `postMessage` 发送的数据都会经过**结构化克隆算法**序列化，支持大多数 JavaScript 类型（对象、数组、Map、Set、TypedArray 等），但不支持函数和 DOM 对象。

**双向通信示例：**

```javascript
// main.js
const { Worker } = require('worker_threads');

const worker = new Worker('./echo-worker.js');

// 向 Worker 发送消息
worker.postMessage({ type: 'greet', name: 'Alice' });

// 监听 Worker 的回复
worker.on('message', (msg) => {
  console.log('Main received:', msg);
  if (msg.type === 'ready') {
    worker.postMessage({ type: 'compute', data: [1, 2, 3, 4, 5] });
  }
});

worker.on('error', console.error);
```

```javascript
// echo-worker.js
const { parentPort } = require('worker_threads');

parentPort.on('message', (msg) => {
  console.log('Worker received:', msg);

  if (msg.type === 'greet') {
    parentPort.postMessage({
      type: 'ready',
      greeting: `Hello, ${msg.name}! Worker ready.`
    });
  }

  if (msg.type === 'compute') {
    const sum = msg.data.reduce((a, b) => a + b, 0);
    parentPort.postMessage({
      type: 'result',
      sum: sum
    });
  }
});
```

**通信特点：**
- 消息是**异步**的，发送后立即返回，不等待对方处理
- 消息是**深拷贝**的，接收方拿到的是独立副本，修改不会影响发送方
- 可以发送多次消息，顺序得到保证（FIFO）

---

### 4.6 MessageChannel：创建独立通信通道

`MessageChannel` 创建一对相互连接的 `MessagePort`（`port1` 和 `port2`），可以在任意两个上下文之间建立通信。它的典型用途包括：

- 主线程与 Worker 之间建立多条独立通道
- 两个 Worker 之间直接通信（绕过主线程转发）
- 将端口转移给 Worker，让 Worker 与其他实体通信

**基础用法：**

```javascript
const { MessageChannel } = require('worker_threads');

const { port1, port2 } = new MessageChannel();

// port1 发送
port1.postMessage({ hello: 'world' });

// port2 接收
port2.on('message', (msg) => {
  console.log('Received:', msg);  // { hello: 'world' }
});
```

**将 MessagePort 转移给 Worker：**

```javascript
const { Worker, MessageChannel } = require('worker_threads');

const { port1, port2 } = new MessageChannel();

// 创建 Worker，并将 port2 转移给它
const worker = new Worker('./port-worker.js', {
  workerData: { port: port2 },
  transferList: [port2],  // 将 port2 的所有权转移给 Worker
});

// 主线程通过 port1 与 Worker 通信
port1.postMessage('Hello from main thread');

port1.on('message', (msg) => {
  console.log('Main received:', msg);
});
```

```javascript
// port-worker.js
const { parentPort, workerData } = require('worker_threads');

// 接收转移过来的 port
const port = workerData.port;

port.on('message', (msg) => {
  console.log('Worker received via port:', msg);
  port.postMessage('Reply from worker');
});
```

**`transferList` 的作用：**
- 将 `MessagePort`、`ArrayBuffer` 等对象的所有权转移给目标线程
- 转移后，原线程不再能访问该对象（避免共享内存的竞争问题）
- 这是实现零拷贝通信的关键机制

---

### 4.7 Worker 的生命周期管理

Worker 对象继承自 `EventEmitter`，提供了一系列事件和方法来管理其生命周期。

**核心事件：**

| 事件 | 触发时机 | 处理建议 |
|------|----------|----------|
| `online` | Worker 线程成功启动并开始执行 | 可以开始发送消息 |
| `message` | Worker 通过 `postMessage` 发送消息 | 接收并处理结果 |
| `error` | Worker 中抛出未捕获的错误 | 记录日志，考虑重启 Worker |
| `messageerror` | 消息反序列化失败 | 记录错误，检查数据类型 |
| `exit` | Worker 停止运行（正常或异常） | 清理资源，检查退出码 |

**核心方法：**

| 方法 | 作用 |
|------|------|
| `worker.postMessage(value[, transferList])` | 向 Worker 发送消息 |
| `worker.terminate()` | 强制终止 Worker，返回 Promise |
| `worker.ref()` / `worker.unref()` | 控制 Worker 是否阻止进程退出 |

**优雅关闭 Worker：**

```javascript
const worker = new Worker('./task-worker.js');

// 发送终止信号，让 Worker 自行清理
worker.postMessage({ type: 'shutdown' });

// 监听 Worker 完成清理后的退出
worker.on('exit', (code) => {
  if (code === 0) {
    console.log('Worker exited gracefully');
  } else {
    console.error(`Worker exited with code ${code}`);
  }
});

// 超时强制终止
setTimeout(() => {
  worker.terminate().then(() => {
    console.log('Worker force terminated');
  });
}, 5000);
```

```javascript
// task-worker.js
const { parentPort } = require('worker_threads');

let isShuttingDown = false;

parentPort.on('message', (msg) => {
  if (msg.type === 'shutdown') {
    isShuttingDown = true;
    // 执行清理逻辑...
    cleanup().then(() => {
      process.exit(0);  // 正常退出
    });
    return;
  }

  if (!isShuttingDown) {
    processTask(msg);
  }
});
```

---

### 4.8 Worker 资源限制

创建 Worker 时可以设置资源限制，防止单个 Worker 耗尽系统资源。

```javascript
const { Worker } = require('worker_threads');

const worker = new Worker('./compute.js', {
  workerData: { task: 'heavy' },
  resourceLimits: {
    maxOldGenerationSizeMb: 512,   // 老生代堆内存上限 (MB)
    maxYoungGenerationSizeMb: 128, // 新生代堆内存上限 (MB)
    codeRangeSizeMb: 64,           // 代码段内存上限
    stackSizeMb: 8,                // 栈大小上限
  },
  env: process.env,                // 共享环境变量
  argv: ['--flag', 'value'],       // 传递给 Worker 的命令行参数
  execArgv: ['--max-old-space-size=512'], // Node.js 运行时参数
});
```

---

### 4.9 本节小结

- Worker Threads 为 Node.js 提供了**真正的多线程能力**，每个 Worker 拥有独立的 V8 实例和事件循环，适合处理 CPU 密集型任务
- 核心 API 包括 `Worker`（创建线程）、`isMainThread`（判断线程身份）、`parentPort`（Worker 向主线程发消息）、`workerData`（传递初始数据）
- 线程间通信通过 `postMessage` 实现，数据经过**结构化克隆**深拷贝传递
- `MessageChannel` 创建独立的 `MessagePort` 对，支持多通道通信和端口转移
- Worker 提供 `online`、`message`、`error`、`exit` 等事件，应通过事件监听实现生命周期管理
- 可以通过 `resourceLimits` 限制 Worker 的内存和栈大小，防止资源耗尽

