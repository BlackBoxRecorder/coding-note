---
title: I/O 密集型并发
---

## 第3节：I/O 密集型并发（非阻塞 I/O、Stream、事件驱动、异步迭代器）

---

### 3.1 非阻塞 I/O 的本质

Node.js 的核心优势在于**非阻塞 I/O（Non-blocking I/O）**。在传统的阻塞模型中，当程序发起一个 I/O 请求（如读取文件、查询数据库）时，线程会停下来等待操作完成，期间什么都不做。而在 Node.js 中，I/O 请求被委托给操作系统内核或 libuv 线程池，JS 主线程立即返回继续处理其他任务，待 I/O 完成后再通过回调通知主线程。

**阻塞 vs 非阻塞对比：**

```
阻塞模型（Python/Java 同步线程）：
线程A: [发起文件读取] → [等待...] → [等待...] → [处理数据] → [下一个任务]
线程B: [发起文件读取] → [等待...] → [等待...] → [处理数据] → [下一个任务]
        ↑ 每个线程都在等待，需要大量线程才能处理并发

非阻塞模型（Node.js）：
JS主线程: [发起文件读取A] → [发起文件读取B] → [发起网络请求C] → [处理其他逻辑]
              ↓                     ↓                     ↓
           OS内核                OS内核                OS内核
              ↓                     ↓                     ↓
           [回调A]               [回调B]               [回调C]
              ↓                     ↓                     ↓
         [事件循环调度] ← [poll阶段] ← [poll阶段] ← [poll阶段]
              ↓
         [执行回调处理数据]
```

**关键结论：** 在 Node.js 中，I/O 操作本身不会阻塞 JS 主线程，真正阻塞主线程的是**同步计算（CPU 密集型操作）**。

---

### 3.2 Stream 流：Node.js 的数据管道

Stream 是 Node.js 处理 I/O 的核心抽象，它允许数据以**分块（chunk）**的方式流动，而不是一次性全部加载到内存。这对于处理大文件、网络传输等场景至关重要。

**Stream 的四种类型：**

| 类型 | 说明 | 示例 |
|------|------|------|
| **Readable** | 可读流，数据的生产者 | `fs.createReadStream`、HTTP 请求体 |
| **Writable** | 可写流，数据的消费者 | `fs.createWriteStream`、HTTP 响应 |
| **Duplex** | 双工流，既可读又可写 | TCP Socket |
| **Transform** | 转换流，读入数据、处理后再写出 | `zlib.createGzip()`、自定义加密流 |

**两种工作模式：**

- **字节模式（默认）**：数据以 `Buffer` 或 `string` 分块传输
- **对象模式（`objectMode: true`）**：数据以 JavaScript 对象分块传输，适合处理结构化数据

---

### 3.3 流的消费方式：三种模式

Node.js 提供了三种消费 Readable 流的方式，各有适用场景。

#### 方式一：事件驱动（Flowing Mode）

通过监听 `data` 事件消费数据，流会自动进入 flowing 模式，持续推送数据。

```javascript
const fs = require('fs');

const readable = fs.createReadStream('large-file.txt', { highWaterMark: 64 * 1024 });

readable.on('data', (chunk) => {
  console.log(`Received chunk: ${chunk.length} bytes`);
  // 如果 processChunk 是异步的，这里不会自动等待
  // 需要手动 pause/resume 来控制背压
});

readable.on('end', () => {
  console.log('Stream ended');
});

readable.on('error', (err) => {
  console.error('Stream error:', err);
});
```

**特点：** 适合同步处理快的场景。如果处理逻辑是异步的（如每块数据都要发 HTTP 请求），需要手动管理 `pause()` 和 `resume()`，否则可能内存溢出。

#### 方式二：显式读取（Paused Mode）

通过 `readable` 事件和 `read()` 方法主动拉取数据，消费者完全控制节奏。

```javascript
const readable = fs.createReadStream('file.txt');

readable.on('readable', () => {
  let chunk;
  // read() 返回 Buffer 或 null（表示暂时没有数据）
  while ((chunk = readable.read()) !== null) {
    console.log(`Read ${chunk.length} bytes`);
  }
});

readable.on('end', () => console.log('Done'));
```

**特点：** 适合需要精确控制字节数的场景，如解析二进制协议（先读固定长度头部，再按长度读取 body）。

#### 方式三：异步迭代器（推荐）

Readable 流实现了异步可迭代协议（Async Iterable），可以直接用 `for await...of` 消费。

```javascript
const fs = require('fs');

async function processFile() {
  const readable = fs.createReadStream('large-file.txt');

  try {
    for await (const chunk of readable) {
      // 每次迭代自动等待当前 chunk 处理完成
      await processChunk(chunk);
    }
    console.log('All chunks processed');
  } catch (err) {
    console.error('Error during processing:', err);
  }
}

processFile();
```

**特点：**
- 天然支持异步处理，每次 `await` 完成后才读取下一块
- 自动处理消费者端的背压（背压发生在循环边界）
- 代码结构清晰，错误处理统一用 `try/catch`
- 流内部仍会预读到 `highWaterMark` 缓冲区，所以不是零预读

> **选择建议：** 简单快速处理用事件模式；需要精确控制用 `read()`；每块需要异步处理用 `for await...of`。

---

### 3.4 背压（Backpressure）：防止内存爆炸

背压是流处理中最重要的概念。当**生产者速度 > 消费者速度**时，数据会在内存中堆积，最终导致内存溢出。Node.js Stream 提供了内置的背压机制来解决这个问题。

**背压的工作原理：**

```
Readable Stream                    Writable Stream
┌─────────────┐                   ┌─────────────┐
│  内部缓冲区  │  ──chunk──>       │  内部缓冲区  │
│ highWaterMark│                   │ highWaterMark│
│  (默认64KB) │                   │  (默认16KB) │
└─────────────┘                   └─────────────┘
       ↑                                  ↓
       │         write(chunk) 返回 false   │
       │    ←──── 消费者缓冲区满，通知暂停  │
       │         可读流自动 pause()        │
       │                                  │
       │    ←──── drain 事件，通知恢复     │
       │         可读流自动 resume()       │
```

**Writable 的 `write()` 返回值：**

```javascript
const writable = fs.createWriteStream('output.txt');

const canContinue = writable.write(largeChunk);

if (!canContinue) {
  // 缓冲区已满，暂停写入，等待 drain 事件
  writable.once('drain', () => {
    // 缓冲区已排空，可以继续写入
    writeMoreData();
  });
}
```

- `write()` 返回 `true`：数据已写入内核缓冲区或内部队列，可以继续写
- `write()` 返回 `false`：内部缓冲区达到 `highWaterMark`，应暂停写入
- 当缓冲区排空后，触发 `drain` 事件，通知可以继续

**动态调整 highWaterMark（高级优化）：**

```javascript
const { Transform } = require('stream');

class AdaptiveTransform extends Transform {
  constructor() {
    super({
      highWaterMark: this.calculateBufferSize()
    });
  }

  calculateBufferSize() {
    const { heapTotal } = process.memoryUsage();
    // 内存压力大时减小缓冲区，空闲时增大
    return heapTotal > 1_000_000_000 ? 16 * 1024 : 64 * 1024;
  }

  _transform(chunk, encoding, callback) {
    this.push(processChunk(chunk));
    callback();
  }
}
```

---

### 3.5 管道：pipe() 与 pipeline()

将多个流连接起来形成数据处理管道是 Stream 的典型用法。

#### pipe() 基础用法

`pipe()` 自动连接 Readable 到 Writable，并处理背压（暂停/恢复）。

```javascript
const fs = require('fs');
const zlib = require('zlib');

// 读取文件 → gzip压缩 → 写入新文件
fs.createReadStream('input.txt')
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream('input.txt.gz'))
  .on('finish', () => console.log('Compression complete'));
```

**pipe() 的局限：**
- 错误不会自动传播（源流出错不会通知下游，下游出错不会通知上游）
- 出错时清理资源比较麻烦
- 不自动关闭所有流

#### pipeline()：生产环境推荐

`pipeline()` 从 `node:stream/promises` 引入，集中处理背压、错误传播和资源清理。

```javascript
const { pipeline } = require('node:stream/promises');
const fs = require('fs');
const zlib = require('zlib');

async function compressFile() {
  try {
    await pipeline(
      fs.createReadStream('input.txt'),
      zlib.createGzip(),
      fs.createWriteStream('input.txt.gz')
    );
    console.log('Pipeline succeeded');
  } catch (err) {
    console.error('Pipeline failed:', err);
    // pipeline 会自动销毁所有需要清理的流
  }
}

compressFile();
```

**pipeline() 的优势：**

| 特性 | pipe() | pipeline() |
|------|--------|------------|
| 背压处理 | 自动 | 自动 |
| 错误传播 | 否 | 是，任一流出错整体 reject |
| 资源清理 | 手动 | 自动销毁未完成的流 |
| 返回值 | Writable 流 | Promise |
| 支持 Transform | 是 | 是，且支持传递函数 |

**pipeline() 支持异步迭代器：**

```javascript
const { pipeline } = require('node:stream/promises');
const fs = require('fs');

async function* generate() {
  yield 'a';
  await someLongRunningFn();
  yield 'b';
  yield 'c';
}

await pipeline(generate, fs.createWriteStream('output.txt'));
```

---

### 3.6 异步迭代器与 Stream 的深度融合

ES2018 引入的异步迭代器（`for await...of`）与 Node.js Stream 是天然搭档。Stream 本身实现了异步可迭代协议，同时 `Readable.from()` 可以将任何异步可迭代对象转换为 Stream。

#### 将异步生成器转为 Stream

```javascript
const { Readable } = require('node:stream');

// 分页获取 API 数据的异步生成器
async function* fetchPages(url) {
  let page = 1;
  while (true) {
    const response = await fetch(`${url}?page=${page}`);
    const data = await response.json();
    if (data.items.length === 0) break;

    for (const item of data.items) {
      yield item;  // 每个 item 作为一个 chunk
    }
    page++;
  }
}

// 转为 Readable 流（默认 objectMode: true）
const stream = Readable.from(fetchPages('https://api.example.com/items'));

// 可以像普通流一样消费
for await (const item of stream) {
  await writeToDatabase(item);
}
```

**特点：**
- `Readable.from()` 自动处理生成器的 `next()` 调用和 Promise 等待
- 生成器抛错时，流会触发 `error` 事件
- 生成器完成时，流自动推入 `null` 表示结束
- 默认启用 `objectMode`，适合传递对象

#### 结合 AbortController 实现可取消流

```javascript
const { Readable } = require('node:stream');

const ac = new AbortController();
const { signal } = ac;

async function* generate() {
  yield 'a';
  await someLongRunningFn({ signal });  // 传递 signal 支持内部取消
  yield 'b';
  yield 'c';
}

const readable = Readable.from(generate());

// 流关闭时取消内部操作
readable.on('close', () => {
  ac.abort();
});

// 5 秒后强制取消
setTimeout(() => readable.destroy(), 5000);
```

---

### 3.7 事件驱动编程模型

Node.js 的 EventEmitter 是事件驱动架构的基础。Stream 本身继承自 EventEmitter，许多核心模块（HTTP、Net、Process）也基于它构建。

```javascript
const { EventEmitter, once } = require('node:events');

class DataProcessor extends EventEmitter {
  async *processStream() {
    for (let i = 0; i < 10; i++) {
      this.emit('data', `chunk-${i}`);
      yield `processed-${i}`;
      await new Promise(resolve => setTimeout(resolve, 100));
    }
    this.emit('end');
  }
}

// 使用 async iterator 消费事件
const processor = new DataProcessor();

for await (const result of processor.processStream()) {
  console.log('处理结果:', result);
}
```

**关键事件：**

| 事件 | 触发时机 | 适用场景 |
|------|----------|----------|
| `data` | Readable 有新数据块 | flowing 模式消费 |
| `end` | Readable 数据全部读取完毕 | 清理资源 |
| `finish` | Writable 所有数据已写入并刷新 | 确认写入完成 |
| `drain` | Writable 缓冲区排空 | 恢复写入 |
| `error` | 发生错误 | 错误处理 |
| `close` | 流被关闭/销毁 | 最终清理 |

---

### 3.8 实战：构建高吞吐量数据处理管道

以下是一个完整的实战示例，展示如何将多个技术点组合使用：

```javascript
const { pipeline, Readable, Transform } = require('node:stream/promises');
const fs = require('fs');
const { createHash } = require('crypto');

// 1. 异步生成器：模拟从数据库分页读取大量记录
async function* fetchFromDatabase() {
  let offset = 0;
  const pageSize = 1000;
  while (true) {
    const rows = await db.query('SELECT * FROM logs LIMIT ? OFFSET ?', [pageSize, offset]);
    if (rows.length === 0) break;
    for (const row of rows) {
      yield row;
    }
    offset += pageSize;
  }
}

// 2. Transform 流：数据清洗和转换
const transform = new Transform({
  objectMode: true,
  transform(row, encoding, callback) {
    // 模拟 CPU 密集型处理
    const cleaned = {
      id: row.id,
      timestamp: new Date(row.created_at).toISOString(),
      hash: createHash('md5').update(row.content).digest('hex')
    };
    callback(null, JSON.stringify(cleaned) + '\n');
  }
});

// 3. 构建管道：数据库 → 转换 → 压缩 → 文件
async function runPipeline() {
  try {
    await pipeline(
      Readable.from(fetchFromDatabase()),  // 异步生成器 → Stream
      transform,                            // 对象模式 → 字符串
      fs.createWriteStream('output.ndjson') // 写入文件
    );
    console.log('Pipeline completed successfully');
  } catch (err) {
    console.error('Pipeline failed:', err);
    process.exit(1);
  }
}

runPipeline();
```

---

### 3.9 本节小结

- **非阻塞 I/O** 是 Node.js 高并发的根基，JS 主线程发起 I/O 后立即返回，由 OS 内核或 libuv 后台处理
- **Stream** 提供分块处理数据的机制，避免大文件一次性载入内存，分为 Readable、Writable、Duplex、Transform 四种类型
- **三种消费模式**：事件驱动（`data` 事件）、显式读取（`read()`）、异步迭代器（`for await...of`），后者最适合异步处理场景
- **背压**机制通过 `write()` 返回值和 `drain` 事件协调生产者和消费者速度，防止内存溢出
- **`pipeline()`** 是生产环境连接流的首选，自动处理背压、错误传播和资源清理
- **异步迭代器**与 Stream 深度融合，`Readable.from()` 可将任何异步生成器转为标准流，实现优雅的数据管道编排

