---
title: 实战项目
---

## 第9节：实战项目

本节将综合运用前面所有章节的知识，构建三个完整的实战项目：**高并发 HTTP 服务**、**CPU 密集型并行处理**、**实时数据管道**。

---

### 项目一：高并发 HTTP 服务

**目标：** 构建一个能处理高并发请求的 REST API 服务，结合 Cluster 多进程、异步并发控制、事件循环监控和优雅关闭。

**架构：**

```
Nginx (负载均衡)
    ↓
Cluster Master (进程管理)
    ↓
┌─────┬─────┬─────┬─────┐
│ W1  │ W2  │ W3  │ W4  │  ← Express + p-limit + Redis
└─────┴─────┴─────┴─────┘
```

**完整代码：**

```javascript
// server.js
const cluster = require('cluster');
const os = require('os');
const { performance } = require('perf_hooks');

if (cluster.isMaster) {
  const numWorkers = os.cpus().length;
  console.log(`Master ${process.pid} starting ${numWorkers} workers...`);

  // 故障恢复：Worker 崩溃时自动重启
  const forkWorker = () => {
    const worker = cluster.fork();

    worker.on('exit', (code, signal) => {
      console.error(`Worker ${worker.process.pid} died (code: ${code}, signal: ${signal}). Restarting...`);
      setTimeout(forkWorker, 1000);
    });
  };

  for (let i = 0; i < numWorkers; i++) {
    forkWorker();
  }

  // 优雅关闭：收到 SIGTERM 后逐个重启 Worker
  process.on('SIGTERM', () => {
    console.log('Master received SIGTERM, shutting down gracefully...');
    for (const id in cluster.workers) {
      cluster.workers[id].send({ cmd: 'shutdown' });
    }
  });

} else {
  require('./app.js');
}
```

```javascript
// app.js
const express = require('express');
const pLimit = require('p-limit');
const Redis = require('ioredis');

const app = express();
const redis = new Redis({ host: 'localhost', port: 6379 });
const dbLimit = pLimit(20); // 数据库查询最多 20 并发

// 事件循环监控
class EventLoopMonitor {
  constructor() {
    this.lags = [];
    this.lastCheck = performance.now();
    this.start();
  }

  start() {
    const check = () => {
      const now = performance.now();
      const lag = Math.max(0, now - this.lastCheck - 1000);
      this.lags.push(lag);
      if (this.lags.length > 60) this.lags.shift();
      this.lastCheck = now;
      setTimeout(check, 1000);
    };
    setTimeout(check, 1000);
  }

  getStats() {
    const lags = this.lags;
    return {
      current: lags[lags.length - 1] || 0,
      avg: lags.reduce((a, b) => a + b, 0) / lags.length,
      max: Math.max(...lags),
    };
  }
}

const monitor = new EventLoopMonitor();

// 模拟数据库查询
async function queryDatabase(userId) {
  return dbLimit(async () => {
    // 模拟 50ms 的数据库查询
    await new Promise(resolve => setTimeout(resolve, 50));
    return { id: userId, name: `User-${userId}`, data: '...' };
  });
}

// API 路由
app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await queryDatabase(req.params.id);
    res.json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// 批量查询（并发控制）
app.post('/api/users/batch', express.json(), async (req, res) => {
  const { ids } = req.body;
  if (!Array.isArray(ids) || ids.length > 100) {
    return res.status(400).json({ error: 'Max 100 IDs allowed' });
  }

  try {
    const users = await Promise.all(ids.map(id => queryDatabase(id)));
    res.json(users);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// 缓存路由（Redis）
app.get('/api/cache/:key', async (req, res) => {
  const cached = await redis.get(req.params.key);
  if (cached) {
    return res.json({ source: 'cache', data: JSON.parse(cached) });
  }

  const data = await queryDatabase(req.params.key);
  await redis.setex(req.params.key, 300, JSON.stringify(data));
  res.json({ source: 'db', data });
});

// 健康检查
app.get('/health', (req, res) => {
  const mem = process.memoryUsage();
  res.json({
    status: 'ok',
    pid: process.pid,
    uptime: process.uptime(),
    memory: {
      heapUsed: `${Math.round(mem.heapUsed / 1024 / 1024)}MB`,
      rss: `${Math.round(mem.rss / 1024 / 1024)}MB`,
    },
    eventLoop: monitor.getStats(),
  });
});

// 优雅关闭
process.on('message', (msg) => {
  if (msg.cmd === 'shutdown') {
    console.log(`Worker ${process.pid} shutting down gracefully...`);
    server.close(() => {
      redis.disconnect();
      process.exit(0);
    });
    // 30 秒后强制退出
    setTimeout(() => process.exit(1), 30000);
  }
});

const server = app.listen(3000, () => {
  console.log(`Worker ${process.pid} listening on port 3000`);
});
```

**运行与测试：**

```bash
# 启动服务
node server.js

# 压力测试（使用 autocannon）
npm install -g autocannon
autocannon -c 100 -d 30 http://localhost:3000/api/users/123

# 查看健康检查
curl http://localhost:3000/health
```

---

### 项目二：CPU 密集型并行处理——图像滤镜服务

**目标：** 构建一个图像处理服务，接收上传的图片，应用滤镜（灰度、模糊、锐化），使用 Worker Threads 并行处理，主线程保持响应。

**架构：**

```
HTTP 请求 → Express → 保存图片 → Worker Pool
                              ↓
                    ┌─────┬─────┬─────┐
                    │ W1  │ W2  │ W3  │  ← 并行处理像素
                    └─────┴─────┴─────┘
                              ↓
                        返回处理结果
```

**完整代码：**

```javascript
// image-server.js
const express = require('express');
const { Worker } = require('worker_threads');
const fs = require('fs');
const path = require('path');
const { pipeline } = require('node:stream/promises');

const app = express();
app.use(express.json());

// Worker Pool
class ImageWorkerPool {
  constructor(workerScript, poolSize = 4) {
    this.workerScript = workerScript;
    this.poolSize = poolSize;
    this.workers = [];
    this.freeWorkers = [];
    this.taskQueue = [];

    for (let i = 0; i < poolSize; i++) {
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
      this.addWorker();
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

  processQueue() {
    if (this.taskQueue.length === 0 || this.freeWorkers.length === 0) return;

    const worker = this.freeWorkers.pop();
    const task = this.taskQueue.shift();
    worker.currentTask = task;
    worker.postMessage(task.data);
  }

  execute(imageData, filter) {
    return new Promise((resolve, reject) => {
      this.taskQueue.push({
        data: { imageData, filter },
        resolve,
        reject,
      });
      this.processQueue();
    });
  }

  destroy() {
    return Promise.all(this.workers.map(w => w.terminate()));
  }
}

const pool = new ImageWorkerPool(path.join(__dirname, 'image-worker.js'), 4);

// 模拟：接收 Base64 图片数据，返回处理后的 Base64
app.post('/api/image/filter', async (req, res) => {
  const { imageBase64, filter = 'grayscale' } = req.body;

  if (!imageBase64) {
    return res.status(400).json({ error: 'imageBase64 required' });
  }

  try {
    const imageBuffer = Buffer.from(imageBase64, 'base64');

    // 使用 Worker Pool 处理
    const result = await pool.execute(imageBuffer.toString('base64'), filter);

    res.json({
      filter,
      processedImage: result.imageBase64,
      processingTime: result.time,
      workerId: result.workerId,
    });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// 批量处理
app.post('/api/image/batch', async (req, res) => {
  const { images, filter } = req.body; // images: [{id, base64}, ...]

  const startTime = Date.now();

  const results = await Promise.all(
    images.map(async (img) => {
      try {
        const result = await pool.execute(img.base64, filter);
        return { id: img.id, status: 'ok', ...result };
      } catch (err) {
        return { id: img.id, status: 'error', error: err.message };
      }
    })
  );

  res.json({
    total: images.length,
    success: results.filter(r => r.status === 'ok').length,
    failed: results.filter(r => r.status === 'error').length,
    totalTime: Date.now() - startTime,
    results,
  });
});

const server = app.listen(3001, () => {
  console.log(`Image server running on port 3001 (PID: ${process.pid})`);
});
```

```javascript
// image-worker.js
const { parentPort, threadId } = require('worker_threads');

function applyGrayscale(pixels) {
  for (let i = 0; i < pixels.length; i += 4) {
    const gray = 0.299 * pixels[i] + 0.587 * pixels[i + 1] + 0.114 * pixels[i + 2];
    pixels[i] = pixels[i + 1] = pixels[i + 2] = gray;
  }
  return pixels;
}

function applyBlur(pixels, width, height) {
  const output = new Uint8ClampedArray(pixels.length);
  for (let y = 1; y < height - 1; y++) {
    for (let x = 1; x < width - 1; x++) {
      const idx = (y * width + x) * 4;
      for (let c = 0; c < 3; c++) {
        let sum = 0;
        for (let dy = -1; dy <= 1; dy++) {
          for (let dx = -1; dx <= 1; dx++) {
            const nIdx = ((y + dy) * width + (x + dx)) * 4 + c;
            sum += pixels[nIdx];
          }
        }
        output[idx + c] = sum / 9;
      }
      output[idx + 3] = 255; // alpha
    }
  }
  return output;
}

parentPort.on('message', ({ imageData, filter }) => {
  const startTime = Date.now();

  // 模拟：解析图片数据（实际应使用 sharp/jimp 等库）
  const buffer = Buffer.from(imageData, 'base64');
  const pixels = new Uint8ClampedArray(buffer);

  // 模拟图片尺寸
  const width = Math.sqrt(pixels.length / 4);
  const height = width;

  let result;
  switch (filter) {
    case 'grayscale':
      result = applyGrayscale(pixels);
      break;
    case 'blur':
      result = applyBlur(pixels, width, height);
      break;
    default:
      result = pixels;
  }

  const processedBuffer = Buffer.from(result);

  parentPort.postMessage({
    imageBase64: processedBuffer.toString('base64'),
    time: Date.now() - startTime,
    workerId: threadId,
  });
});
```

**使用 SharedArrayBuffer 优化（零拷贝）：**

对于大量图片处理，可以通过 `SharedArrayBuffer` 避免 Base64 编解码开销：

```javascript
// 主线程
const sharedBuffer = new SharedArrayBuffer(imageSize);
const imageArray = new Uint8ClampedArray(sharedBuffer);
imageArray.set(originalPixels);

const worker = new Worker('./image-worker-sab.js', {
  workerData: { sharedBuffer, width, height, filter },
});
```

```javascript
// image-worker-sab.js
const { parentPort, workerData, threadId } = require('worker_threads');

const { sharedBuffer, width, height, filter } = workerData;
const pixels = new Uint8ClampedArray(sharedBuffer);

// 直接操作共享内存
if (filter === 'grayscale') {
  for (let i = 0; i < pixels.length; i += 4) {
    const gray = 0.299 * pixels[i] + 0.587 * pixels[i + 1] + 0.114 * pixels[i + 2];
    pixels[i] = pixels[i + 1] = pixels[i + 2] = gray;
  }
}

parentPort.postMessage({ workerId: threadId, done: true });
```

---

### 项目三：实时数据管道

**目标：** 构建一个实时数据处理管道，从模拟数据源读取日志，经过过滤、转换、聚合，最终输出到文件和数据库。结合 Stream、Transform、Worker 和背压控制。

**架构：**

```
数据源 (模拟) → 读取流 → 解析 Transform → Worker 分析 → 聚合 Transform → 输出流
                    ↓                    ↓                    ↓
               背压控制            CPU 并行处理           批量写入
```

**完整代码：**

```javascript
// data-pipeline.js
const { Transform, pipeline } = require('node:stream');
const { Worker } = require('worker_threads');
const fs = require('fs');
const path = require('path');

// 1. 模拟数据源：生成日志流
class LogGenerator extends Transform {
  constructor(options) {
    super({ objectMode: true, ...options });
    this.count = 0;
    this.interval = setInterval(() => this.generate(), 10);
  }

  generate() {
    if (this.count >= 100000) {
      clearInterval(this.interval);
      this.push(null);
      return;
    }

    this.count++;
    const log = {
      timestamp: Date.now(),
      level: ['INFO', 'WARN', 'ERROR', 'DEBUG'][Math.floor(Math.random() * 4)],
      service: ['api', 'db', 'cache', 'worker'][Math.floor(Math.random() * 4)],
      message: `Log entry ${this.count}`,
      duration: Math.random() * 1000,
      userId: `user-${Math.floor(Math.random() * 10000)}`,
    };
    this.push(log);
  }

  _transform(chunk, encoding, callback) {
    callback();
  }
}

// 2. 过滤 Transform：只保留 ERROR 和 WARN
class FilterTransform extends Transform {
  constructor(options) {
    super({ objectMode: true, ...options });
  }

  _transform(log, encoding, callback) {
    if (log.level === 'ERROR' || log.level === 'WARN') {
      this.push(log);
    }
    callback();
  }
}

// 3. Worker 分析 Transform：将日志 offload 到 Worker 进行复杂分析
class WorkerAnalysisTransform extends Transform {
  constructor(workerScript, poolSize = 4) {
    super({ objectMode: true });
    this.workers = [];
    this.freeWorkers = [];
    this.pendingCallbacks = new Map();
    this.taskId = 0;

    for (let i = 0; i < poolSize; i++) {
      this.addWorker(workerScript);
    }
  }

  addWorker(script) {
    const worker = new Worker(script);

    worker.on('message', ({ taskId, result }) => {
      const callback = this.pendingCallbacks.get(taskId);
      if (callback) {
        this.pendingCallbacks.delete(taskId);
        callback(null, result);
      }
      this.freeWorkers.push(worker);
      this.processQueue();
    });

    worker.on('error', (err) => {
      console.error('Worker error:', err);
      this.removeWorker(worker);
      this.addWorker(script);
    });

    this.workers.push(worker);
    this.freeWorkers.push(worker);
  }

  removeWorker(worker) {
    this.workers = this.workers.filter(w => w !== worker);
    this.freeWorkers = this.freeWorkers.filter(w => w !== worker);
    worker.terminate();
  }

  _transform(log, encoding, callback) {
    this.pendingCallbacks.set(this.taskId, (err, result) => {
      if (err) return callback(err);
      this.push(result);
      callback();
    });

    const task = { taskId: this.taskId, log };
    this.taskId++;

    if (this.freeWorkers.length > 0) {
      const worker = this.freeWorkers.pop();
      worker.postMessage(task);
    } else {
      // 队列满时，等待可用 Worker（背压自然形成）
      this.once('worker-free', () => {
        const worker = this.freeWorkers.pop();
        worker.postMessage(task);
      });
    }
  }
}

// 4. 聚合 Transform：按服务聚合统计
class AggregateTransform extends Transform {
  constructor(options) {
    super({ objectMode: true, ...options });
    this.buffers = new Map();
    this.flushInterval = setInterval(() => this.flush(), 5000);
  }

  _transform(analyzedLog, encoding, callback) {
    const service = analyzedLog.service;
    if (!this.buffers.has(service)) {
      this.buffers.set(service, []);
    }
    this.buffers.get(service).push(analyzedLog);

    // 每 100 条触发一次 flush
    if (this.buffers.get(service).length >= 100) {
      this.flushService(service);
    }
    callback();
  }

  flushService(service) {
    const logs = this.buffers.get(service);
    if (!logs || logs.length === 0) return;

    this.buffers.set(service, []);
    this.push({
      type: 'batch',
      service,
      count: logs.length,
      logs,
      timestamp: Date.now(),
    });
  }

  flush() {
    for (const service of this.buffers.keys()) {
      this.flushService(service);
    }
  }

  _flush(callback) {
    clearInterval(this.flushInterval);
    this.flush();
    callback();
  }
}

// 5. 输出 Writable：写入文件和模拟数据库
class MultiOutput extends Transform {
  constructor(options) {
    super({ objectMode: true, ...options });
    this.fileStream = fs.createWriteStream('output.log', { flags: 'a' });
    this.dbBatch = [];
    this.dbFlushInterval = setInterval(() => this.flushDb(), 3000);
  }

  _transform(batch, encoding, callback) {
    // 写入文件
    this.fileStream.write(JSON.stringify(batch) + '\n');

    // 累积数据库写入
    this.dbBatch.push(batch);
    if (this.dbBatch.length >= 10) {
      this.flushDb();
    }

    callback();
  }

  async flushDb() {
    if (this.dbBatch.length === 0) return;
    const batch = this.dbBatch.splice(0, this.dbBatch.length);

    // 模拟数据库批量写入
    console.log(`[DB] Writing ${batch.length} batches, total ${batch.reduce((a, b) => a + b.count, 0)} logs`);
    await new Promise(resolve => setTimeout(resolve, 100));
  }

  _flush(callback) {
    clearInterval(this.dbFlushInterval);
    this.flushDb().then(() => {
      this.fileStream.end();
      callback();
    });
  }
}

// Worker 脚本
const workerScript = `
  const { parentPort } = require('worker_threads');

  function analyzeLog(log) {
    // 模拟复杂分析：提取关键词、计算风险评分
    const riskScore = log.level === 'ERROR' ? 100 :
                      log.level === 'WARN' ? 50 : 0;

    const keywords = [];
    if (log.duration > 500) keywords.push('slow');
    if (log.message.includes('timeout')) keywords.push('timeout');

    return {
      ...log,
      riskScore,
      keywords,
      analyzedAt: Date.now(),
    };
  }

  parentPort.on('message', ({ taskId, log }) => {
    const result = analyzeLog(log);
    parentPort.postMessage({ taskId, result });
  });
`;

// 启动管道
async function runPipeline() {
  // 将 Worker 脚本写入临时文件
  const workerPath = path.join(__dirname, 'pipeline-worker.js');
  fs.writeFileSync(workerPath, workerScript);

  const source = new LogGenerator();
  const filter = new FilterTransform();
  const analyzer = new WorkerAnalysisTransform(workerPath, 4);
  const aggregator = new AggregateTransform();
  const output = new MultiOutput();

  try {
    await pipeline(
      source,
      filter,
      analyzer,
      aggregator,
      output
    );
    console.log('Pipeline completed successfully');
  } catch (err) {
    console.error('Pipeline failed:', err);
  } finally {
    await analyzer.destroy?.();
    fs.unlinkSync(workerPath);
  }
}

runPipeline();
```

**管道运行流程：**

```
LogGenerator (Transform)
    ↓ 每 10ms 生成一条日志
FilterTransform (Transform)
    ↓ 过滤掉 INFO/DEBUG，只保留 ERROR/WARN
WorkerAnalysisTransform (Transform)
    ↓ 4 个 Worker 并行分析风险评分
AggregateTransform (Transform)
    ↓ 按服务聚合，每 100 条或 5 秒 flush 一次
MultiOutput (Writable)
    ↓ 写入文件 + 批量写入数据库
```

**关键设计点：**

| 组件 | 技术点 | 作用 |
|------|--------|------|
| `LogGenerator` | `objectMode: true` | 以对象模式传递结构化日志 |
| `FilterTransform` | 同步过滤 | 轻量级筛选，不阻塞 |
| `WorkerAnalysisTransform` | Worker Pool + 背压 | CPU 密集型分析 offload 到线程，队列满时自然背压 |
| `AggregateTransform` | 批量缓冲 + 定时 flush | 减少下游写入频率 |
| `MultiOutput` | 双写 + 批量 DB | 文件实时写入，数据库批量写入 |
| `pipeline()` | 自动错误传播 | 任一流出错，整体停止并清理 |

---

### 三个项目的对比总结

| 维度 | 项目一：高并发 HTTP | 项目二：图像处理 | 项目三：实时管道 |
|------|-------------------|-----------------|----------------|
| **并发模型** | Cluster 多进程 | Worker Threads 多线程 | Stream + Worker 混合 |
| **核心挑战** | I/O 并发 + 进程管理 | CPU 密集型不阻塞主线程 | 背压控制 + 批量处理 |
| **关键技术** | `p-limit`, Redis, 优雅关闭 | Worker Pool, SharedArrayBuffer | `pipeline()`, Transform 流 |
| **性能指标** | 吞吐量、延迟 | 处理速度、CPU 利用率 | 吞吐量、内存稳定性 |
| **适用场景** | API 网关、Web 服务 | 图像/视频/数据分析服务 | ETL、日志处理、流计算 |

---

### 第九节小结

- **项目一**展示了如何用 **Cluster + Express + p-limit + Redis** 构建生产级高并发 HTTP 服务，包含健康检查、事件循环监控和优雅关闭
- **项目二**展示了如何用 **Worker Pool + SharedArrayBuffer** 处理 CPU 密集型图像任务，主线程保持响应，支持批量处理
- **项目三**展示了如何用 **Stream Pipeline + Transform + Worker** 构建实时数据管道，通过背压和批量处理实现高吞吐量、低内存消耗的流式计算

---

**至此，Node.js 多线程/异步/并发编程的完整学习计划已全部讲解完毕。**

**九节内容回顾：**

1. **核心架构与事件循环** — V8 + libuv、事件循环阶段、微任务、线程池
2. **异步编程基础** — Callback → Promise → async/await、并发控制、错误处理
3. **I/O 密集型并发** — 非阻塞 I/O、Stream、背压、异步迭代器
4. **Worker Threads 多线程（上）** — Worker 基础、创建管理、线程间通信、MessageChannel
5. **Worker Threads 多线程（下）** — SharedArrayBuffer、Atomics、线程同步、Worker Pool
6. **Cluster 多进程** — Master-Worker 模型、负载均衡、IPC、共享端口、故障恢复
7. **高级并发模式** — 生产者-消费者、任务队列、读写锁、信号量、条件变量
8. **性能优化与调试** — 事件循环监控、内存管理、GC、常见陷阱
9. **实战项目** — 高并发 HTTP 服务、CPU 密集型并行处理、实时数据管道

