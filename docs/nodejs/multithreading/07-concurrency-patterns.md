---
title: 高级并发模式
---

## 第7节：高级并发模式（生产者-消费者、任务队列、读写锁、信号量、条件变量）

---

### 7.1 两种并发模型：异步并发 vs 多线程并发

在深入高级模式之前，需要明确 Node.js 中两种截然不同的并发控制场景：

| 场景 | 模型 | 工具 | 解决的问题 |
|------|------|------|------------|
| **单线程异步** | 事件循环中的多个异步操作"并发" | `async-mutex`、`p-limit`、`Promise` | 控制异步任务的执行顺序、限制并发数、防止竞态条件 |
| **多线程并行** | Worker Threads 同时运行 | `Atomics`、`SharedArrayBuffer` | 线程间同步、共享数据保护、等待/通知 |

本节将分别覆盖这两种场景下的高级模式。

---

### 7.2 生产者-消费者模式

生产者-消费者是最经典的并发模式：生产者生成任务放入队列，消费者从队列取出任务处理。在 Node.js 中有两种实现方式。

#### 异步单线程版本（基于事件循环）

适用于 I/O 密集型任务，利用 `async/await` 和队列实现：

```javascript
class AsyncTaskQueue {
  constructor(concurrency = 5) {
    this.concurrency = concurrency;
    this.queue = [];
    this.running = 0;
  }

  async produce(taskFn) {
    return new Promise((resolve, reject) => {
      this.queue.push({ taskFn, resolve, reject });
      this.process();
    });
  }

  async process() {
    if (this.running >= this.concurrency || this.queue.length === 0) {
      return;
    }

    this.running++;
    const { taskFn, resolve, reject } = this.queue.shift();

    try {
      const result = await taskFn();
      resolve(result);
    } catch (err) {
      reject(err);
    } finally {
      this.running--;
      this.process(); // 处理下一个
    }
  }
}

// 使用
const queue = new AsyncTaskQueue(3); // 最多 3 个并发

// 生产者：不断提交任务
const urls = ['https://api1.com', 'https://api2.com', ...];

const results = await Promise.all(
  urls.map(url => queue.produce(() => fetch(url).then(r => r.json())))
);
```

**特点：**
- 利用事件循环实现"伪并发"，没有真正的并行计算
- 适合 HTTP 请求、数据库查询等 I/O 操作
- 内存开销小，因为只有一个线程

#### 多线程版本（基于 Worker + SharedArrayBuffer）

适用于 CPU 密集型任务，利用 Worker Pool 和共享内存：

```javascript
const { Worker, isMainThread, workerData, parentPort } = require('worker_threads');

// 基于 Atomics 的阻塞队列（简化版）
class SharedBlockingQueue {
  constructor(buffer, capacity) {
    this.capacity = capacity;
    this.buffer = new Int32Array(buffer);
    // 布局: [head, tail, count, ...data...]
    this.HEAD = 0;
    this.TAIL = 1;
    this.COUNT = 2;
    this.DATA_START = 3;

    Atomics.store(this.buffer, this.HEAD, 0);
    Atomics.store(this.buffer, this.TAIL, 0);
    Atomics.store(this.buffer, this.COUNT, 0);
  }

  enqueue(value) {
    while (Atomics.load(this.buffer, this.COUNT) >= this.capacity) {
      Atomics.wait(this.buffer, this.COUNT, this.capacity);
    }

    const tail = Atomics.load(this.buffer, this.TAIL);
    this.buffer[this.DATA_START + tail] = value;
    Atomics.store(this.buffer, this.TAIL, (tail + 1) % this.capacity);
    const newCount = Atomics.add(this.buffer, this.COUNT, 1) + 1;

    Atomics.notify(this.buffer, this.COUNT, 1);
    return newCount;
  }

  dequeue() {
    while (Atomics.load(this.buffer, this.COUNT) === 0) {
      Atomics.wait(this.buffer, this.COUNT, 0);
    }

    const head = Atomics.load(this.buffer, this.HEAD);
    const value = this.buffer[this.DATA_START + head];
    Atomics.store(this.buffer, this.HEAD, (head + 1) % this.capacity);
    const newCount = Atomics.sub(this.buffer, this.COUNT, 1) - 1;

    Atomics.notify(this.buffer, this.COUNT, 1);
    return value;
  }
}
```

---

### 7.3 异步任务队列与并发限制

在单线程异步场景中，经常需要限制同时运行的异步任务数量。除了第二节提到的 `p-limit`，还可以使用 `async-mutex` 库提供的 `Semaphore`。

```bash
npm install async-mutex
```

```javascript
const { Semaphore } = require('async-mutex');

// 创建一个初始值为 5 的信号量，允许最多 5 个并发
const semaphore = new Semaphore(5);

async function fetchWithLimit(url) {
  // runExclusive 会自动获取和释放信号量
  return semaphore.runExclusive(async () => {
    const response = await fetch(url);
    return response.json();
  });
}

// 同时启动 100 个请求，但内部只有 5 个真正并发
const urls = Array.from({ length: 100 }, (_, i) => `https://api.example.com/data/${i}`);
const results = await Promise.all(urls.map(url => fetchWithLimit(url)));
```

**`async-mutex` 的核心 API：**

| 类/方法 | 作用 |
|---------|------|
| `Mutex` | 互斥锁，同一时间只允许一个任务执行 |
| `Semaphore(n)` | 信号量，最多允许 n 个任务同时执行 |
| `runExclusive(fn)` | 自动获取锁/信号量，执行函数，然后释放 |
| `acquire()` | 手动获取锁，返回释放函数 |
| `withTimeout(mutex, ms)` | 为锁添加超时机制 |
| `cancel()` | 取消所有等待中的锁请求 |

**带超时的信号量：**

```javascript
const { Semaphore, withTimeout, E_TIMEOUT } = require('async-mutex');

const semaphore = withTimeout(new Semaphore(3), 2000); // 2 秒超时

try {
  await semaphore.runExclusive(async () => {
    await slowOperation();
  });
} catch (e) {
  if (e === E_TIMEOUT) {
    console.log('Operation timed out waiting for slot');
  }
}
```

---

### 7.4 互斥锁（Mutex）

#### 异步互斥锁（async-mutex）

在单线程异步场景中，Mutex 用于防止多个异步操作同时修改共享状态。虽然 JavaScript 是单线程的，但 `await` 会让出控制权，其他异步任务可能在此时修改同一状态，导致竞态条件。

```javascript
const { Mutex } = require('async-mutex');

const mutex = new Mutex();
let sharedCounter = 0;

async function increment() {
  // runExclusive 保证同一时刻只有一个异步任务进入临界区
  return mutex.runExclusive(async () => {
    const current = sharedCounter;
    await new Promise(resolve => setTimeout(resolve, 10)); // 模拟异步操作
    sharedCounter = current + 1;
    return sharedCounter;
  });
}

// 并发调用 100 次
await Promise.all(Array.from({ length: 100 }, () => increment()));
console.log(sharedCounter); // 100，没有竞态条件
```

> 如果没有 `mutex`，`await` 让出控制权后，另一个 `increment()` 可能读取到旧的 `current` 值，导致更新丢失。

#### 多线程互斥锁（基于 Atomics）

在 Worker Threads 中，我们已经在第5节实现了基于 `Atomics.compareExchange` + `Atomics.wait/notify` 的互斥锁。这里补充一个更完善的版本：

```javascript
// mutex-atomics.js
class AtomicsMutex {
  constructor(sharedBuffer, index = 0) {
    this.array = new Int32Array(sharedBuffer);
    this.index = index;
    this.UNLOCKED = 0;
    this.LOCKED = 1;
    Atomics.store(this.array, index, this.UNLOCKED);
  }

  lock() {
    while (true) {
      const value = Atomics.load(this.array, this.index);
      if (value === this.LOCKED) {
        Atomics.wait(this.array, this.index, this.LOCKED);
        continue;
      }
      if (Atomics.compareExchange(
        this.array, this.index, this.UNLOCKED, this.LOCKED
      ) === this.UNLOCKED) {
        return; // 成功获取锁
      }
    }
  }

  unlock() {
    const oldValue = Atomics.compareExchange(
      this.array, this.index, this.LOCKED, this.UNLOCKED
    );
    if (oldValue !== this.LOCKED) {
      throw new Error('Unlocking a mutex that is not locked by this thread');
    }
    Atomics.notify(this.array, this.index, 1);
  }

  withLock(fn) {
    this.lock();
    try {
      return fn();
    } finally {
      this.unlock();
    }
  }
}

module.exports = { AtomicsMutex };
```

---

### 7.5 信号量（Semaphore）

信号量是 Mutex 的泛化：Mutex 只允许一个线程进入临界区（二进制信号量），而计数信号量允许最多 N 个线程同时访问。

#### 异步信号量（async-mutex）

```javascript
const { Semaphore } = require('async-mutex');

// 数据库连接池模拟：最多 10 个并发连接
const dbSemaphore = new Semaphore(10);

async function queryDatabase(sql) {
  return dbSemaphore.runExclusive(async () => {
    const connection = await getConnection();
    try {
      return await connection.query(sql);
    } finally {
      connection.release();
    }
  });
}
```

#### 多线程信号量（基于 Atomics）

```javascript
class AtomicsSemaphore {
  constructor(sharedBuffer, index = 0, initialCount = 1) {
    this.array = new Int32Array(sharedBuffer);
    this.index = index;
    Atomics.store(this.array, index, initialCount);
  }

  acquire() {
    while (true) {
      const current = Atomics.load(this.array, this.index);
      if (current <= 0) {
        Atomics.wait(this.array, this.index, 0);
        continue;
      }
      if (Atomics.compareExchange(
        this.array, this.index, current, current - 1
      ) === current) {
        return; // 成功获取
      }
    }
  }

  release() {
    const newValue = Atomics.add(this.array, this.index, 1);
    Atomics.notify(this.array, this.index, 1);
    return newValue;
  }
}
```

---

### 7.6 读写锁（Read-Write Lock）

读写锁解决了一个特殊场景：**读操作可以并发，写操作必须独占**。当读远多于写时，读写锁比互斥锁性能更好。

**规则：**
- 没有写锁时，多个读锁可以同时持有
- 写锁请求时，必须等待所有读锁释放
- 写锁持有期间，所有读请求和写请求都阻塞

#### 基于 Atomics 的读写锁实现

```javascript
class ReadWriteLock {
  constructor(sharedBuffer, readIndex = 0, writeIndex = 1) {
    this.array = new Int32Array(sharedBuffer);
    this.readIndex = readIndex;
    this.writeIndex = writeIndex;
    // readIndex: 当前持有读锁的线程数
    // writeIndex: 0=空闲, 1=写锁持有中, -1=有写锁等待
    Atomics.store(this.array, readIndex, 0);
    Atomics.store(this.array, writeIndex, 0);
  }

  readLock() {
    while (true) {
      const writeState = Atomics.load(this.array, this.writeIndex);
      if (writeState !== 0) {
        Atomics.wait(this.array, this.writeIndex, writeState);
        continue;
      }

      const readers = Atomics.add(this.array, this.readIndex, 1) + 1;

      // 再次检查，防止在 add 期间写锁被获取
      if (Atomics.load(this.array, this.writeIndex) === 0) {
        return; // 成功获取读锁
      }

      // 写锁被获取了，回退读锁计数，重试
      Atomics.sub(this.array, this.readIndex, 1);
      Atomics.wait(this.array, this.writeIndex, 1);
    }
  }

  readUnlock() {
    const readers = Atomics.sub(this.array, this.readIndex, 1) - 1;
    if (readers === 0) {
      Atomics.notify(this.array, this.readIndex, Infinity);
    }
  }

  writeLock() {
    while (true) {
      // 标记写锁等待
      Atomics.compareExchange(this.array, this.writeIndex, 0, -1);

      const readers = Atomics.load(this.array, this.readIndex);
      if (readers === 0) {
        if (Atomics.compareExchange(
          this.array, this.writeIndex, -1, 1
        ) === -1) {
          return; // 成功获取写锁
        }
      } else {
        Atomics.wait(this.array, this.readIndex, readers);
      }
    }
  }

  writeUnlock() {
    Atomics.store(this.array, this.writeIndex, 0);
    Atomics.notify(this.array, this.writeIndex, Infinity);
    Atomics.notify(this.array, this.readIndex, Infinity);
  }
}
```

**使用场景：**

```javascript
// 配置缓存：频繁读取，偶尔写入
const rwLock = new ReadWriteLock(sharedBuffer);

// 多个 Worker 同时读取配置（并发安全）
rwLock.readLock();
const config = readConfigFromSharedMemory();
rwLock.readUnlock();

// 管理员更新配置（独占）
rwLock.writeLock();
updateConfigInSharedMemory(newConfig);
rwLock.writeUnlock();
```

---

### 7.7 条件变量（Condition Variable）

条件变量用于线程间的复杂同步：线程 A 等待某个条件成立，线程 B 在条件成立后唤醒线程 A。在 Node.js 中，通过 `Atomics.wait` 和 `Atomics.notify` 的组合来模拟条件变量。

**经典场景：等待任务完成**

```javascript
class ConditionVariable {
  constructor(sharedBuffer, index = 0) {
    this.array = new Int32Array(sharedBuffer);
    this.index = index;
    Atomics.store(this.array, index, 0);
  }

  // 等待条件满足
  wait(expectedValue) {
    Atomics.wait(this.array, this.index, expectedValue);
  }

  // 唤醒一个等待线程
  signal() {
    Atomics.notify(this.array, this.index, 1);
  }

  // 唤醒所有等待线程
  broadcast() {
    Atomics.notify(this.array, this.index, Infinity);
  }
}

// 使用示例：主线程等待所有 Worker 完成初始化
const initCv = new ConditionVariable(sharedBuffer, 0);
let initializedCount = 0;

// Worker 中
initializedCount = Atomics.add(sharedArray, 1, 1) + 1;
if (initializedCount === totalWorkers) {
  initCv.signal(); // 最后一个 Worker 唤醒主线程
}

// 主线程中
initCv.wait(0); // 等待信号
console.log('All workers initialized');
```

**更复杂的条件变量：结合互斥锁**

```javascript
class ConditionVariableWithMutex {
  constructor(sharedBuffer, mutexIndex, condIndex) {
    this.mutex = new AtomicsMutex(sharedBuffer, mutexIndex);
    this.cond = new ConditionVariable(sharedBuffer, condIndex);
  }

  // 原子地释放锁并等待条件，被唤醒后重新获取锁
  async wait(conditionFn) {
    this.mutex.unlock();
    this.cond.wait();
    this.mutex.lock();

    // 被虚假唤醒后检查条件
    while (!conditionFn()) {
      this.mutex.unlock();
      this.cond.wait();
      this.mutex.lock();
    }
  }

  signal() {
    this.cond.signal();
  }

  broadcast() {
    this.cond.broadcast();
  }
}
```

---

### 7.8 实战：构建带优先级和超时的高级任务队列

结合本节所有模式，构建一个生产级任务队列：

```javascript
const { Semaphore, withTimeout, E_TIMEOUT } = require('async-mutex');

class AdvancedTaskQueue {
  constructor(options = {}) {
    this.concurrency = options.concurrency || 5;
    this.timeout = options.timeout || 30000;
    this.semaphore = withTimeout(
      new Semaphore(this.concurrency),
      this.timeout
    );
    this.stats = {
      pending: 0,
      running: 0,
      completed: 0,
      failed: 0,
      timedOut: 0,
    };
  }

  async execute(taskFn, priority = 0) {
    this.stats.pending++;

    try {
      this.stats.pending--;
      this.stats.running++;

      const result = await this.semaphore.runExclusive(async () => {
        return await taskFn();
      });

      this.stats.completed++;
      return result;

    } catch (error) {
      if (error === E_TIMEOUT) {
        this.stats.timedOut++;
        throw new Error('Task timed out waiting for execution slot');
      }
      this.stats.failed++;
      throw error;
    } finally {
      this.stats.running--;
    }
  }

  getStats() {
    return { ...this.stats };
  }

  async drain() {
    // 等待所有任务完成
    while (this.stats.pending > 0 || this.stats.running > 0) {
      await new Promise(resolve => setTimeout(resolve, 100));
    }
  }
}

// 使用
const queue = new AdvancedTaskQueue({ concurrency: 10, timeout: 5000 });

const tasks = urls.map(url => () => fetch(url));
const results = await Promise.allSettled(
  tasks.map(task => queue.execute(task))
);
```

---

### 7.9 本节小结

- **生产者-消费者**模式在 Node.js 中有两种实现：异步单线程版本（基于事件循环和队列）和多线程版本（基于 Worker + SharedArrayBuffer + Atomics）
- **async-mutex** 库为单线程异步场景提供了 `Mutex` 和 `Semaphore`，通过 `runExclusive` 自动管理锁的获取和释放，支持超时和取消
- **信号量**是 Mutex 的泛化，允许 N 个并发，适合连接池、资源池等场景
- **读写锁**允许多个读操作并发，但写操作独占，适合读多写少的共享数据场景
- **条件变量**通过 `Atomics.wait/notify` 实现线程间的等待/唤醒机制，用于复杂同步场景
- 所有多线程同步原语都基于 `Atomics` API，必须在 Worker 线程中使用（`Atomics.wait` 不能在主线程调用）

