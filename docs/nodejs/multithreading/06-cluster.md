---
title: Cluster 多进程
---

## 第6节：Cluster 多进程（Master-Worker 模型、负载均衡、IPC、共享端口、故障恢复）

---

### 6.1 为什么需要 Cluster 模块

Worker Threads 解决了 CPU 密集型任务在单个进程内的并行问题，但 Node.js 的 HTTP 服务器仍然受限于**单个进程只能使用一个 CPU 核心**。当流量增长时，单进程的事件循环和单个核心会成为瓶颈。

Cluster 模块是 Node.js 官方提供的解决方案，它允许你创建**多个独立的 Node.js 进程（Worker）**，这些进程共享同一个服务器端口，由 Master（主进程）统一管理和调度，从而充分利用多核 CPU 的算力。

**Cluster 的核心价值：**

| 能力 | 说明 |
|------|------|
| **多核利用** | 每个 Worker 进程运行在独立的 CPU 核心上 |
| **端口共享** | 多个进程监听同一个端口，无需反向代理 |
| **内置负载均衡** | Master 自动将请求分发给各个 Worker |
| **故障恢复** | Worker 崩溃时自动重启，保证服务可用性 |
| **零停机部署** | 支持逐个 Worker 滚动重启 |

---

### 6.2 Master-Worker 模型

Cluster 采用经典的**主从（Master-Worker）架构**。

```
┌─────────────────────────────────────────┐
│           Master Process                │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │ Worker 1│  │ Worker 2│  │ Worker 3│ │
│  │  PID: A │  │  PID: B │  │  PID: C │ │
│  │ CPU: 0  │  │  CPU: 1 │  │  CPU: 2 │ │
│  └────┬────┘  └────┬────┘  └────┬────┘ │
│       │            │            │      │
│       └────────────┴────────────┘      │
│              共享端口 8000              │
└─────────────────────────────────────────┘
              ↑
         客户端请求
```

**角色分工：**

| 角色 | 职责 | 代码判断 |
|------|------|----------|
| **Master** | 负责 fork Worker、管理生命周期、负载均衡、故障恢复 | `cluster.isMaster` / `cluster.isPrimary` |
| **Worker** | 负责处理实际请求和业务逻辑 | `cluster.isWorker` |

**基础示例：**

```javascript
const cluster = require('cluster');
const http = require('http');
const os = require('os');

const numCPUs = os.cpus().length;

if (cluster.isMaster) {
  console.log(`Master ${process.pid} is running`);

  // 为每个 CPU 核心 fork 一个 Worker
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  // Worker 退出时自动重启
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork();
  });

} else {
  // Worker 进程：创建 HTTP 服务器
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Hello from Worker ${process.pid}\n`);
  }).listen(8000);

  console.log(`Worker ${process.pid} started`);
}
```

**关键特性：**
- `cluster.fork()` 底层调用 `child_process.fork()`，创建新的 Node.js 进程
- 每个 Worker 是**完全独立的进程**，拥有独立的内存空间和 V8 实例
- Worker 之间**不共享内存**，需要通过 IPC 或外部存储（Redis）通信

---

### 6.3 共享端口机制：多个进程如何监听同一端口

正常情况下，多个进程监听同一个端口会抛出 `EADDRINUSE` 错误。Cluster 模块通过特殊机制解决了这个问题。

**实现原理：**

```
Master 进程：
  1. 创建 TCP socket，绑定并监听端口（如 8000）
  2. 当新的连接到达时，accept 该连接
  3. 根据负载均衡策略，选择目标 Worker
  4. 将 socket 的 file descriptor 通过 IPC 发送给选中的 Worker
  5. Worker 接收到 fd 后，将其包装为 socket 对象，开始处理请求

Worker 进程：
  表面上执行了 server.listen(8000)
  实际上并没有真正监听端口，而是向 Master 注册"我想处理这个端口的请求"
  Master 分发连接后，Worker 直接处理
```

**两种端口共享模式：**

| 模式 | 机制 | 适用平台 |
|------|------|----------|
| **Round-Robin（默认）** | Master 统一 accept 连接，按轮询分发给 Worker | 类 Unix 系统（Linux/macOS） |
| **Shared Handle** | 所有 Worker 竞争 accept 连接，OS 内核调度 | Windows（默认）、UDP 连接 |

**切换负载均衡策略：**

```javascript
const cluster = require('cluster');

// 强制使用 Round-Robin（默认）
cluster.schedulingPolicy = cluster.SCHED_RR;

// 强制使用 Shared Handle（OS 竞争）
cluster.schedulingPolicy = cluster.SCHED_NONE;

// 或通过环境变量
// NODE_CLUSTER_SCHED_POLICY=rr node app.js
```

---

### 6.4 负载均衡策略

#### Round-Robin（轮询）

Master 进程维护一个 Worker 队列，新连接按顺序分配给下一个 Worker。

```
连接1 → Worker 1
连接2 → Worker 2
连接3 → Worker 3
连接4 → Worker 1（循环）
连接5 → Worker 2
```

**优点：** 实现简单，连接分布均匀
**缺点：** 假设所有 Worker 处理能力相同，如果某个请求特别耗时（CPU 密集型），该 Worker 会被阻塞，但 Master 仍会继续分配新连接给它，导致该 Worker 过载

#### Shared Handle（共享句柄）

所有 Worker 通过共享的 socket 句柄竞争 `accept()` 连接，由操作系统内核调度。

**优点：** 无需 Master 介入，减少一层转发
**缺点：** 在 Linux 上，内核倾向于将连接分配给空闲的进程，可能导致负载不均（某些 Worker 特别忙，某些特别闲）

**生产环境建议：**
- 类 Unix 系统：使用 Round-Robin（默认）
- 结合 Nginx 等反向代理做七层负载均衡，Cluster 做进程级负载均衡

---

### 6.5 IPC：Master 与 Worker 的通信

Cluster 模块基于 `child_process.fork()`，天然支持 IPC（Inter-Process Communication）通道。Master 和 Worker 可以通过 `send()` 和 `message` 事件双向通信。

**通信方向：**

| 方向 | 方法 | 说明 |
|------|------|------|
| Master → Worker | `worker.send(msg)` | 向指定 Worker 发送消息 |
| Worker → Master | `process.send(msg)` | Worker 向 Master 发送消息 |
| Worker → Worker | 必须通过 Master 转发 | IPC 通道仅在 Master-Worker 之间 |

**基础通信示例：**

```javascript
const cluster = require('cluster');
const http = require('http');

if (cluster.isMaster) {
  const requestCounts = {};

  for (let i = 0; i < 4; i++) {
    const worker = cluster.fork();
    requestCounts[worker.id] = 0;

    // 接收 Worker 的消息
    worker.on('message', (msg) => {
      if (msg.cmd === 'incrementRequestCount') {
        requestCounts[worker.id]++;
        console.log(`Worker ${worker.id} handled ${requestCounts[worker.id]} requests`);
      }
    });
  }

  // 定期向所有 Worker 广播状态
  setInterval(() => {
    for (const id in cluster.workers) {
      cluster.workers[id].send({
        cmd: 'reportStatus',
        totalRequests: requestCounts[id],
      });
    }
  }, 10000);

} else {
  let localRequestCount = 0;

  // 接收 Master 的消息
  process.on('message', (msg) => {
    if (msg.cmd === 'reportStatus') {
      console.log(`Worker ${process.pid}: master says I've handled ${msg.totalRequests} requests`);
    }
  });

  http.createServer((req, res) => {
    localRequestCount++;

    // 向 Master 报告
    process.send({ cmd: 'incrementRequestCount' });

    res.writeHead(200);
    res.end(`Worker ${process.pid}, local count: ${localRequestCount}\n`);
  }).listen(8000);
}
```

**Worker 间通信（通过 Master 转发）：**

```javascript
// Master 作为消息路由器
if (cluster.isMaster) {
  const workers = {};

  for (let i = 0; i < 4; i++) {
    const worker = cluster.fork();
    workers[worker.id] = worker;

    worker.on('message', (msg) => {
      if (msg.toWorkerId && workers[msg.toWorkerId]) {
        // 转发消息给目标 Worker
        workers[msg.toWorkerId].send({
          fromWorkerId: worker.id,
          data: msg.data,
        });
      }
    });
  }
}
```

---

### 6.6 Worker 生命周期与事件

Cluster 提供了丰富的事件来监控 Worker 的状态变化。

| 事件 | 触发时机 | 典型用途 |
|------|----------|----------|
| `fork` | Master 调用 `cluster.fork()` 时 | 记录 Worker 创建日志 |
| `online` | Worker 成功启动并运行 | 确认 Worker 已就绪 |
| `listening` | Worker 开始监听端口 | 记录 Worker 服务地址 |
| `disconnect` | Worker 的 IPC 通道断开 | 准备优雅关闭 |
| `exit` | Worker 进程退出 | 故障恢复、重启 Worker |

```javascript
if (cluster.isMaster) {
  const worker = cluster.fork();

  worker.on('fork', () => {
    console.log(`Worker ${worker.id} is being forked`);
  });

  worker.on('online', () => {
    console.log(`Worker ${worker.id} is online`);
  });

  worker.on('listening', (address) => {
    console.log(`Worker ${worker.id} listening on ${address.port}`);
  });

  worker.on('disconnect', () => {
    console.log(`Worker ${worker.id} disconnected`);
  });

  worker.on('exit', (code, signal) => {
    if (signal) {
      console.log(`Worker was killed by signal: ${signal}`);
    } else if (code !== 0) {
      console.log(`Worker exited with error code: ${code}`);
    } else {
      console.log('Worker exited successfully');
    }
  });
}
```

---

### 6.7 故障恢复与优雅关闭

生产环境中，Worker 可能因未捕获的异常而崩溃。Cluster 的 `exit` 事件是实现**自动故障恢复**的关键。

**基础故障恢复：**

```javascript
if (cluster.isMaster) {
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.error(`Worker ${worker.process.pid} died. Code: ${code}, Signal: ${signal}`);

    // 延迟重启，避免崩溃循环（crash loop）
    setTimeout(() => {
      console.log('Forking a new worker...');
      cluster.fork();
    }, 1000);
  });
}
```

**优雅关闭（Graceful Shutdown）：**

当需要重启服务（如部署新版本）时，应该让 Worker 先处理完当前请求再退出，避免连接中断。

```javascript
if (cluster.isMaster) {
  // 收到重启信号
  process.on('SIGUSR2', () => {
    const workers = Object.values(cluster.workers);

    // 逐个重启 Worker
    async function restartWorkers() {
      for (const worker of workers) {
        // 1. 断开新连接
        worker.send({ cmd: 'shutdown' });

        // 2. 等待 Worker 优雅退出
        await new Promise((resolve) => {
          worker.on('exit', () => resolve());
          // 超时强制终止
          setTimeout(() => {
            worker.kill('SIGTERM');
            resolve();
          }, 30000);
        });

        // 3. 启动新 Worker
        cluster.fork();
      }
    }

    restartWorkers();
  });

} else {
  const server = http.createServer((req, res) => {
    res.end('Hello');
  }).listen(8000);

  process.on('message', (msg) => {
    if (msg.cmd === 'shutdown') {
      // 停止接受新连接
      server.close(() => {
        console.log(`Worker ${process.pid} server closed`);
      });

      // 等待现有连接处理完毕（简化版，实际需跟踪连接数）
      setTimeout(() => {
        console.log(`Worker ${process.pid} exiting gracefully`);
        process.exit(0);
      }, 5000);
    }
  });
}
```

---

### 6.8 共享状态与会话管理

由于每个 Worker 是独立的进程，它们**不共享内存**。这意味着：

- 内存中的 session 数据在不同 Worker 之间不一致
- 内存缓存（如简单的对象缓存）在每个 Worker 中都是独立的副本
- WebSocket 连接绑定到特定 Worker，如果后续请求被路由到另一个 Worker，连接会断开

**解决方案：**

| 方案 | 适用场景 |
|------|----------|
| **Redis / Memcached** | Session 存储、共享缓存、分布式锁 |
| **数据库存储** | 持久化会话、用户状态 |
| **Sticky Sessions（会话保持）** | 将同一客户端的请求始终路由到同一 Worker |
| **JWT（无状态认证）** | 将认证信息放在客户端，服务端无需存储 session |

**Sticky Sessions 示例：**

```javascript
if (cluster.isMaster) {
  const workers = {};

  for (let i = 0; i < numCPUs; i++) {
    const worker = cluster.fork();
    workers[worker.id] = worker;
  }

  // 基于客户端 IP 的哈希选择 Worker
  const server = require('net').createServer({ pauseOnConnect: true }, (connection) => {
    const clientIP = connection.remoteAddress;
    const workerIds = Object.keys(workers);
    const hash = clientIP.split('.').reduce((a, b) => a + parseInt(b), 0);
    const workerId = workerIds[hash % workerIds.length];

    workers[workerId].send('sticky-connection', connection);
  });

  server.listen(8000);
} else {
  const http = require('http');
  const server = http.createServer((req, res) => {
    res.end(`Worker ${process.pid}`);
  });

  process.on('message', (msg, connection) => {
    if (msg === 'sticky-connection' && connection) {
      server.emit('connection', connection);
      connection.resume();
    }
  });
}
```

> 生产环境中，更常见的做法是在 Nginx 层面配置 `ip_hash` 或使用 Redis 存储 session，而不是在 Node.js Cluster 中实现 sticky sessions。

---

### 6.9 Cluster 与 Express 集成

将现有 Express 应用改造为 Cluster 模式非常简单，只需添加一个包装层。

```javascript
// server.js —— Cluster 包装层
const cluster = require('cluster');
const os = require('os');

if (cluster.isMaster) {
  const numCPUs = os.cpus().length;
  console.log(`Master ${process.pid} is running, forking ${numCPUs} workers...`);

  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.error(`Worker ${worker.process.pid} died. Restarting...`);
    setTimeout(() => cluster.fork(), 1000);
  });

} else {
  // 加载业务应用
  require('./app.js');
}
```

```javascript
// app.js —— 业务逻辑（无需修改）
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send(`Hello from process ${process.pid}`);
});

app.listen(3000, () => {
  console.log(`Worker ${process.pid} listening on port 3000`);
});

module.exports = app;
```

**最佳实践：**
- 将 Cluster 逻辑与业务逻辑分离，方便本地开发和测试
- 本地开发时可以直接运行 `node app.js`（单进程）
- 生产环境通过 `node server.js` 启动（多进程）

---

### 6.10 Cluster vs PM2

虽然 Cluster 模块功能强大，但生产环境中通常使用 **PM2** 等进程管理器，它们基于 Cluster 模块提供了更完善的功能。

| 功能 | 原生 Cluster | PM2 |
|------|-------------|-----|
| 多进程启动 | 手动编码 | 一行命令 `pm2 start app.js -i max` |
| 自动重启 | 手动实现 | 内置 |
| 日志管理 | 手动处理 | 内置日志聚合 |
| 监控 | 无 | 内置 Web 监控 |
| 零停机部署 | 手动实现 | 内置 `pm2 reload` |
| 内存限制 | 无 | 内置内存溢出重启 |
| 负载均衡 | Round-Robin | 多种策略可选 |

**PM2 快速启动：**

```bash
# 安装
npm install -g pm2

# 启动集群模式（自动使用所有 CPU 核心）
pm2 start app.js -i max

# 查看状态
pm2 status

# 零停机重启
pm2 reload app.js

# 监控
pm2 monit
```

---

### 6.11 本节小结

- Cluster 模块通过 **Master-Worker 模型**让 Node.js 应用利用多核 CPU，每个 Worker 是独立进程
- **共享端口**通过 Master 统一 accept 连接并分发给 Worker 实现，避免了 `EADDRINUSE` 错误
- **负载均衡**默认使用 Round-Robin 轮询策略，类 Unix 系统上由 Master 分发；Windows 上使用 Shared Handle 由 OS 内核调度
- **IPC 通信**通过 `worker.send()` 和 `process.send()` 实现，Worker 之间通信必须通过 Master 转发
- **故障恢复**通过监听 `exit` 事件并重新 `fork` 实现，建议加入延迟避免崩溃循环
- **共享状态**需通过 Redis 等外部存储解决，内存中的数据在 Worker 之间不共享
- 生产环境推荐使用 **PM2** 替代手动 Cluster 管理，获得更完善的进程管理、监控和零停机部署能力

