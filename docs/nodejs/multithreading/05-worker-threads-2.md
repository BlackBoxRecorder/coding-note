---
title: Worker Threads 多线程（下）
---

## 第5节：Worker Threads 多线程（下）—— SharedArrayBuffer、Atomics 原子操作、线程同步、Worker Pool

---

### 5.1 SharedArrayBuffer：真正的共享内存

上一节中，Worker 线程与主线程通过 `postMessage` 通信，数据经过**结构化克隆**深拷贝传递。这种方式安全但存在性能开销：每次传递都需要序列化和反序列化，对于大量数据（如图像像素、大数组、矩阵运算）效率很低。

`SharedArrayBuffer` 提供了一种**真正的共享内存**机制：多个线程可以访问同一块物理内存区域，任何一方的修改对另一方立即可见。

```javascript
const { Worker, isMainThread, workerData } = require('worker_threads');

// 创建 1024 字节的共享内存
const sharedBuffer = new SharedArrayBuffer(1024);
// 使用 Int32Array 视图操作共享内存
const sharedArray = new Int32Array(sharedBuffer);

if (isMainThread) {
  // 主线程：将共享内存传递给 Worker
  const worker = new Worker(__filename, {
    workerData: sharedBuffer,  // 传递 SharedArrayBuffer
  });

  worker.on('message', () => {
    // Worker 修改后，主线程直接读取共享内存
    console.log('Shared value:', sharedArray[0]);  // 1000
  });

} else {
  // Worker 线程：接收共享内存并操作
  const arr = new Int32Array(workerData);

  for (let i = 0; i < 1000; i++) {
    arr[0]++;  // 直接修改共享内存
  }

  parentPort.postMessage('done');
}
```

**关键特性：**

| 特性 | 说明 |
|------|------|
| **非 Transferable** | `SharedArrayBuffer` 不会被转移所有权，而是共享引用 |
| **多视图支持** | 同一块 `SharedArrayBuffer` 可以被多个 `TypedArray` 视图同时访问 |
| **立即可见** | 一个线程的修改，其他线程能读取到（但受 CPU 缓存一致性影响，可能有短暂延迟） |
| **需要同步** | 共享内存带来**数据竞争（Race Condition）**风险，必须使用 `Atomics` 进行同步 |

---

### 5.2 数据竞争：为什么需要 Atomics

当多个线程同时读写同一块内存时，如果没有同步机制，就会出现数据竞争。考虑以下代码：

```javascript
// 两个 Worker 同时执行：
for (let i = 0; i < 100000; i++) {
  arr[0]++;  // 非原子操作：读取 → 加1 → 写入
}
```

**期望结果：** `arr[0]` 增加 200000

**实际结果：** 可能只有 150000 或更少

**原因：** `arr[0]++` 实际上分解为三个步骤：
1. 读取 `arr[0]` 的值到寄存器
2. 寄存器值加 1
3. 将结果写回 `arr[0]`

如果线程 A 执行完步骤 1 后，线程 B 也读取了旧值，然后两者都基于旧值加 1 写回，就会**丢失一次更新**。这就是典型的数据竞争。

---

### 5.3 Atomics 原子操作

`Atomics` 对象提供了一组**原子操作**函数，保证对共享内存的读写是**不可分割**的。在执行原子操作期间，其他线程无法中断或插入。

**常用原子操作：**

| 方法 | 作用 | 示例 |
|------|------|------|
| `Atomics.load(arr, index)` | 原子读取 | `const val = Atomics.load(arr, 0)` |
| `Atomics.store(arr, index, value)` | 原子写入 | `Atomics.store(arr, 0, 123)` |
| `Atomics.add(arr, index, value)` | 原子加法 | `Atomics.add(arr, 0, 1)` 返回旧值 |
| `Atomics.sub(arr, index, value)` | 原子减法 | `Atomics.sub(arr, 0, 1)` |
| `Atomics.and/or/xor` | 原子位运算 | `Atomics.and(arr, 0, 0xFF)` |
| `Atomics.compareExchange(arr, index, expected, replacement)` | CAS 操作 | 如果当前值等于 expected，则替换为 replacement |

**用 Atomics.add 修正计数器：**

```javascript
// 修正后的 Worker 代码
for (let i = 0; i < 100000; i++) {
  Atomics.add(arr, 0, 1);  // 原子加法，线程安全
}
// 两个 Worker 各执行 10 万次，结果一定是 200000
```

**CAS 操作示例：**

```javascript
// 尝试将 arr[0] 从 0 改为 1
const oldValue = Atomics.compareExchange(arr, 0, 0, 1);
if (oldValue === 0) {
  console.log('成功获取锁');
} else {
  console.log('锁已被占用，当前值:', oldValue);
}
```

---

### 5.4 线程同步：Atomics.wait 与 Atomics.notify

原子操作解决了"同时读写"的问题，但还需要解决"等待与唤醒"的问题——当一个线程需要等待某个条件满足时，不应占用 CPU 空转（忙等待），而应进入休眠状态，等待其他线程唤醒。

**`Atomics.wait`：** 让当前线程在指定内存位置等待，直到被唤醒或超时

```javascript
Atomics.wait(typedArray, index, expectedValue, timeout);
```

- `typedArray`：`Int32Array` 或 `BigInt64Array`，基于 `SharedArrayBuffer`
- `index`：等待的数组索引
- `expectedValue`：期望值。只有当 `typedArray[index] === expectedValue` 时，线程才会进入休眠
- `timeout`：超时时间（毫秒），默认 `Infinity`

**返回值：**
- `'ok'`：被 `Atomics.notify` 唤醒
- `'timed-out'`：等待超时
- `'not-equal'`：当前值不等于期望值，未进入休眠

**`Atomics.notify`：** 唤醒在指定内存位置等待的线程

```javascript
Atomics.notify(typedArray, index, count);
```

- `count`：唤醒的线程数量，默认 `Infinity`（唤醒所有等待线程）

**基础同步示例：**

```javascript
const { Worker, isMainThread, workerData } = require('worker_threads');

const sharedBuffer = new SharedArrayBuffer(4);
const arr = new Int32Array(sharedBuffer);

if (isMainThread) {
  // 主线程
  const worker = new Worker(__filename, { workerData: sharedBuffer });

  console.log('Main: waiting for worker...');

  // 等待 arr[0] 的值从 0 变为非 0
  Atomics.wait(arr, 0, 0);

  console.log('Main: woken up! Value:', arr[0]);  // 123

} else {
  // Worker 线程
  const arr = new Int32Array(workerData);

  setTimeout(() => {
    Atomics.store(arr, 0, 123);      // 修改共享内存
    Atomics.notify(arr, 0, 1);       // 唤醒 1 个等待线程
    console.log('Worker: notified main thread');
  }, 1000);
}
```

**重要限制：** `Atomics.wait` 是**阻塞调用**，只能在 Worker 线程中使用。如果在主线程调用，会抛出 `TypeError`。

---

### 5.5 Atomics.waitAsync：主线程的异步等待

从 Node.js 16 / V8 8.7 开始，引入了 `Atomics.waitAsync`，它是 `Atomics.wait` 的非阻塞版本，可以在主线程中使用。

```javascript
const sab = new SharedArrayBuffer(16);
const i32a = new Int32Array(sab);

// 主线程使用 waitAsync
const result = Atomics.waitAsync(i32a, 0, 0, 1000);  // 等待 i32a[0] === 0

if (result.value === 'not-equal') {
  console.log('Value already changed');
} else {
  // result.value 是 Promise
  result.value.then((value) => {
    if (value === 'ok') {
      console.log('Notified!');
    } else {
      console.log('Timed out');
    }
  });
}

// 在 Worker 或其他地方：
Atomics.store(i32a, 0, 1);
Atomics.notify(i32a, 0);
```

---

### 5.6 实现互斥锁（Mutex）

利用 `Atomics.compareExchange` + `Atomics.wait` + `Atomics.notify`，可以实现经典的互斥锁，保护临界区代码。

```javascript
// mutex.js
class Mutex {
  constructor(sharedBuffer, index = 0) {
    this.sab = sharedBuffer;
    this.i32a = new Int32Array(sharedBuffer);
    this.index = index;
    // 初始化：0 = 未锁定，1 = 已锁定
    Atomics.store(this.i32a, index, 0);
  }

  lock() {
    while (true) {
      // CAS：尝试将 0 改为 1
      const oldValue = Atomics.compareExchange(
        this.i32a, this.index, 0, 1
      );

      if (oldValue === 0) {
        return;  // 成功获取锁
      }

      // 锁已被占用，等待被唤醒
      Atomics.wait(this.i32a, this.index, 1);
    }
  }

  unlock() {
    // CAS：将 1 改回 0
    const oldValue = Atomics.compareExchange(
      this.i32a, this.index, 1, 0
    );

    if (oldValue !== 1) {
      throw new Error('Tried to unlock while not holding the mutex');
    }

    // 唤醒一个等待的线程
    Atomics.notify(this.i32a, this.index, 1);
  }

  executeLocked(fn) {
    this.lock();
    try {
      return fn();
    } finally {
      this.unlock();
    }
  }
}

module.exports = { Mutex };
```

**使用互斥锁：**

```javascript
// main.js
const { Worker } = require('worker_threads');
const { Mutex } = require('./mutex');

const sharedBuffer = new SharedArrayBuffer(4);
const mutex = new Mutex(sharedBuffer, 0);
const arr = new Int32Array(sharedBuffer);

// 启动 4 个 Worker
for (let i = 0; i < 4; i++) {
  const worker = new Worker('./counter-worker.js', {
    workerData: sharedBuffer,
  });
}

// counter-worker.js
const { workerData, parentPort } = require('worker_threads');
const { Mutex } = require('./mutex');

const mutex = new Mutex(workerData, 0);
const arr = new Int32Array(workerData);

for (let i = 0; i < 100000; i++) {
  mutex.executeLocked(() => {
    arr[0]++;  // 临界区：受锁保护
  });
}

parentPort.postMessage('done');
```

**锁的注意事项：**
- 此实现是**非公平锁**（先等待的线程不一定先获得锁）
- 必须在 Worker 线程中使用（`lock()` 调用了 `Atomics.wait`）
- 不支持重入（同一线程多次 `lock()` 会死锁）
- 务必保证 `unlock()` 被调用，否则会造成死锁

---

### 5.7 Worker Pool：线程池模式

创建 Worker 是有开销的（初始化 V8 实例、加载模块），对于频繁的小任务，反复创建和销毁 Worker 效率很低。**Worker Pool（线程池）**维护一组固定数量的 Worker，将任务分配给空闲的 Worker，执行完毕后 Worker 回到池中等待下一个任务。

**自定义线程池实现：**

```javascript
// thread-pool.js
const { Worker } = require('worker_threads');
const os = require('os');

class ThreadPool {
  constructor(workerScript, poolSize = os.availableParallelism()) {
    this.workerScript = workerScript;
    this.poolSize = poolSize;
    this.workers = [];
    this.freeWorkers = [];
    this.taskQueue = [];

    this.initializeWorkers();
  }

  initializeWorkers() {
    for (let i = 0; i < this.poolSize; i++) {
      this.addWorker();
    }
  }

  addWorker() {
    const worker = new Worker(this.workerScript);

    worker.on('message', (result) => {
      if (worker.currentTask) {
        worker.currentTask.resolve(result);
        worker.currentTask = null;
      }
      this.freeWorkers.push(worker);
      this.processQueue();
    });

    worker.on('error', (err) => {
      if (worker.currentTask) {
        worker.currentTask.reject(err);
      }
      this.removeWorker(worker);
      this.addWorker();  // 替换崩溃的 Worker
      this.processQueue();
    });

    this.workers.push(worker);
    this.freeWorkers.push(worker);
  }

  removeWorker(worker) {
    this.workers = this.workers.filter(w => w !== worker);
    this.freeWorkers = this.freeWorkers.filter(w => w !== worker);
    worker.terminate();
  }

  runTask(data) {
    return new Promise((resolve, reject) => {
      this.taskQueue.push({ data, resolve, reject });
      this.processQueue();
    });
  }

  processQueue() {
    if (this.taskQueue.length === 0 || this.freeWorkers.length === 0) {
      return;
    }

    const worker = this.freeWorkers.pop();
    const task = this.taskQueue.shift();
    worker.currentTask = task;
    worker.postMessage(task.data);
  }

  async destroy() {
    await Promise.all(this.workers.map(w => w.terminate()));
    this.workers = [];
    this.freeWorkers = [];
    this.taskQueue = [];
  }
}

module.exports = { ThreadPool };
```

**Worker 脚本：**

```javascript
// compute-worker.js
const { parentPort } = require('worker_threads');

function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

parentPort.on('message', (n) => {
  const result = fibonacci(n);
  parentPort.postMessage(result);
});
```

**使用线程池：**

```javascript
const { ThreadPool } = require('./thread-pool');

const pool = new ThreadPool('./compute-worker.js', 4);

async function main() {
  const tasks = [35, 40, 38, 42, 36, 39, 37, 41];

  console.time('pool');
  const results = await Promise.all(
    tasks.map(n => pool.runTask(n))
  );
  console.timeEnd('pool');

  console.log('Results:', results);

  await pool.destroy();
}

main();
```

**线程池的优势：**

| 特性 | 说明 |
|------|------|
| **复用 Worker** | 避免反复创建/销毁的开销 |
| **并发控制** | 固定数量的 Worker，不会无限增长 |
| **任务队列** | 任务排队等待，自动分配给空闲 Worker |
| **故障恢复** | Worker 崩溃时自动替换 |
| **Promise 接口** | 调用方通过 `await pool.runTask()` 获取结果 |

**第三方库：workerpool**

如果不想自己实现，可以使用成熟的 `workerpool` 库：

```bash
npm install workerpool
```

```javascript
const workerpool = require('workerpool');

// 定义 Worker 函数
function add(a, b) {
  return a + b;
}

// 创建线程池
const pool = workerpool.pool({
  workerType: 'threads',  // 使用 worker_threads
  maxWorkers: 4,
});

// 动态将函数 offload 到 Worker
const result = await pool.exec(add, [3, 4]);
console.log(result);  // 7

await pool.terminate();
```

---

### 5.8 生产者-消费者模型实战

使用 `SharedArrayBuffer` + `Atomics` 实现经典的生产者-消费者模型：

```javascript
// ring-buffer.js - 基于共享内存的环形队列
const { Worker } = require('worker_threads');

const BUFFER_SIZE = 10;
const sharedBuffer = new SharedArrayBuffer(
  Int32Array.BYTES_PER_ELEMENT * (BUFFER_SIZE + 2)
);
const buffer = new Int32Array(sharedBuffer);

// buffer[BUFFER_SIZE] = 数据计数（生产者增加，消费者减少）
// buffer[BUFFER_SIZE + 1] = 写入位置

const COUNT_IDX = BUFFER_SIZE;
const WRITE_IDX = BUFFER_SIZE + 1;

Atomics.store(buffer, COUNT_IDX, 0);
Atomics.store(buffer, WRITE_IDX, 0);

// 生产者 Worker
const producer = new Worker(`
  const { parentPort, workerData } = require('worker_threads');
  const { BUFFER_SIZE, sharedBuffer } = workerData;
  const buffer = new Int32Array(sharedBuffer);
  const COUNT_IDX = BUFFER_SIZE;
  const WRITE_IDX = BUFFER_SIZE + 1;

  function produce(item) {
    // 等待缓冲区不满
    while (Atomics.load(buffer, COUNT_IDX) >= BUFFER_SIZE) {
      // 简单忙等待（生产环境应使用 Atomics.wait）
    }

    const writePos = Atomics.load(buffer, WRITE_IDX);
    buffer[writePos] = item;

    Atomics.store(buffer, WRITE_IDX, (writePos + 1) % BUFFER_SIZE);
    Atomics.add(buffer, COUNT_IDX, 1);

    parentPort.postMessage({ action: 'produced', item });
  }

  let item = 1;
  setInterval(() => {
    produce(item++);
  }, 100);
`, { eval: true, workerData: { BUFFER_SIZE, sharedBuffer } });

// 消费者 Worker
const consumer = new Worker(`
  const { parentPort, workerData } = require('worker_threads');
  const { BUFFER_SIZE, sharedBuffer } = workerData;
  const buffer = new Int32Array(sharedBuffer);
  const COUNT_IDX = BUFFER_SIZE;
  const READ_IDX = 0;  // 使用单独的读取位置

  function consume() {
    // 等待缓冲区不空
    while (Atomics.load(buffer, COUNT_IDX) === 0) {
      // 简单忙等待
    }

    const readPos = Atomics.load(buffer, READ_IDX);
    const item = buffer[readPos];

    Atomics.store(buffer, READ_IDX, (readPos + 1) % BUFFER_SIZE);
    Atomics.sub(buffer, COUNT_IDX, 1);

    return item;
  }

  setInterval(() => {
    const item = consume();
    parentPort.postMessage({ action: 'consumed', item });
  }, 150);
`, { eval: true, workerData: { BUFFER_SIZE, sharedBuffer } });

producer.on('message', console.log);
consumer.on('message', console.log);
```

---

### 5.9 本节小结

- `SharedArrayBuffer` 提供了**真正的共享内存**，多个线程可以直接访问同一块物理内存，避免了 `postMessage` 的序列化开销
- 共享内存带来**数据竞争**风险，必须使用 `Atomics` 原子操作保证读写安全
- `Atomics.wait` / `Atomics.notify` 提供了**线程等待/唤醒**机制，类似于条件变量，是实现锁和信号量的基础
- `Atomics.waitAsync` 是主线程可用的非阻塞版本，返回 Promise
- 利用 `Atomics.compareExchange` + `wait` + `notify` 可以实现**互斥锁**，保护临界区代码
- **Worker Pool** 通过复用固定数量的 Worker 处理大量任务，避免频繁创建销毁的开销，是生产环境的推荐模式

