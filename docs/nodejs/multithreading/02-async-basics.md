---
title: 异步编程基础
---

## 第2节：异步编程基础（Callback、Promise、async/await、错误处理、并发控制）

---

### 2.1 异步编程的演进：从 Callback 到 async/await

Node.js 的异步编程经历了四个阶段的演进。

```
Callback → Promise → async/await → top-level await
```

#### 阶段一：Callback 回调函数

Node.js 早期 API 全部采用回调函数模式，`fs.readFile`、`http.createServer` 等核心模块至今仍保留回调版本。

```javascript
const fs = require('fs');

fs.readFile('file1.txt', 'utf8', (err, data1) => {
  if (err) return console.error(err);
  fs.readFile('file2.txt', 'utf8', (err, data2) => {
    if (err) return console.error(err);
    fs.writeFile('output.txt', data1 + data2, (err) => {
      if (err) return console.error(err);
      console.log('Done!');
    });
  });
});
```

**Callback 的五大问题：**
1. **回调地狱（Callback Hell）**：嵌套层级过深，代码横向膨胀
2. **错误处理重复**：每个回调都要写 `if (err)` 检查
3. **控制流困难**：并行、串行、竞速等逻辑难以表达
4. **异常捕获困难**：`try/catch` 无法捕获异步回调中的错误
5. **"函数着色"问题**：一旦使用异步 API，调用链上的所有函数都要变成异步风格

---

### 2.2 Promise：异步操作的"收据"

Promise 是 ES2015 引入的标准，代表一个**尚未完成但预期将来完成的操作**。它始终处于三种状态之一：Pending（待定）、Fulfilled（已完成）、Rejected（已拒绝）。

```javascript
const myPromise = new Promise((resolve, reject) => {
  const success = true;
  if (success) {
    resolve('Operation completed');
  } else {
    reject(new Error('Something went wrong'));
  }
});

myPromise
  .then(result => console.log(result))
  .catch(error => console.error(error.message))
  .finally(() => console.log('Cleanup'));
```

**Promise 的核心优势：**

| 特性 | 说明 |
|------|------|
| **链式调用** | `.then()` 返回新 Promise，支持扁平化链式结构 |
| **统一错误传播** | 链中任一环节出错，自动传递到最近的 `.catch()` |
| **可组合** | `Promise.all`、`Promise.race` 等支持多 Promise 组合 |
| **返回值传递** | `.then()` 中返回普通值或 Promise，下游都能正确接收 |

**Promise 链式调用示例：**

```javascript
const fs = require("fs").promises;

fs.readFile("config.json", "utf8")
  .then(config => connectDB(JSON.parse(config).dbUrl))
  .then(db => findUser(db, "alice"))
  .then(user => loadOrders(user))
  .then(orders => console.log(orders))
  .catch(err => console.error("Something failed:", err.message));
```

对比回调地狱，代码从横向嵌套变为纵向链式，可读性大幅提升。

---

### 2.3 async/await：让异步代码看起来像同步

`async/await` 是 ES2017 标准引入的语法糖，建立在 Promise 之上。它让异步代码拥有了同步代码的结构和可读性，同时不阻塞事件循环。

**核心语法：**

- `async` 关键字：声明一个异步函数，该函数**自动返回 Promise**
- `await` 关键字：在 `async` 函数内部暂停执行，等待 Promise 完成，**仅暂停当前函数，不阻塞整个进程**

```javascript
const fs = require('fs').promises;

async function readConfig() {
  const data = await fs.readFile('config.txt', 'utf8');
  console.log('File contents:', data);
  return data.trim();  // 自动包装为 Promise.resolve(data.trim())
}

readConfig()
  .then(result => console.log('Trimmed result:', result))
  .catch(error => console.error('Error:', error.message));
```

**async/await 的底层原理：**

`async/await` 本质上是 Promise 的语法糖。编译器会将 `await` 表达式拆分为多个微任务回调，每次 `await` 都会让出控制权给事件循环。

```javascript
// async/await 写法
async function getUser(id) {
  const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
  const posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [id]);
  return { user, posts };
}

// 大致等价于 Promise 链
function getUser(id) {
  return db.query('SELECT * FROM users WHERE id = ?', [id])
    .then(user => {
      return db.query('SELECT * FROM posts WHERE user_id = ?', [id])
        .then(posts => ({ user, posts }));
    });
}
```

**关键特性：**
1. 每个 `await` 将执行拆分为独立的微任务回调
2. 每次 `await` 都会让出控制权（其他代码可以在其间运行）
3. `try/catch` 等价于 `.catch()` 进行错误处理

---

### 2.4 错误处理模式

#### 模式一：try/catch（推荐）

```javascript
async function fetchUserData(userId) {
  try {
    const response = await fetch(`https://api.example.com/users/${userId}`);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    const user = await response.json();
    return user;
  } catch (error) {
    console.error('Failed to fetch user:', error.message);
    throw error;  // 重新抛出，让上层处理
  }
}
```

#### 模式二：顶层错误捕获

```javascript
// 顶层 async 代码（Node.js 14+ ESM 支持 top-level await）
const data = await fetchData().catch(error => {
  console.error('Failed:', error.message);
  process.exit(1);
});
```

#### 模式三：Express 中的 async 错误处理

Express 不会自动捕获 async 函数中的错误，需要包装器：

```javascript
const asyncHandler = fn => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/user/:id', asyncHandler(async (req, res) => {
  const user = await fetchUser(req.params.id);
  res.json(user);
}));
```

---

### 2.5 并发控制：Promise 组合器

#### Promise.all — 全部完成

等待所有 Promise 完成，**任一失败则整体失败**。适用于独立的并行操作。

```javascript
// 错误：串行执行，总耗时 ≈ 300ms
async function slow() {
  const user = await fetchUser(id);      // 100ms
  const posts = await fetchPosts(id);    // 100ms
  const comments = await fetchComments(id); // 100ms
  return { user, posts, comments };
}

// 正确：并行执行，总耗时 ≈ 100ms
async function fast() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(id),
    fetchPosts(id),
    fetchComments(id),
  ]);
  return { user, posts, comments };
}
```

> **黄金法则**：如果多个 `await` 之间没有依赖关系，优先使用 `Promise.all`。

#### Promise.allSettled — 全部 settled

等待所有 Promise 完成（无论成功或失败），返回每个结果的状态。适用于需要获取所有结果、不因为单个失败而中断的场景。

```javascript
const results = await Promise.allSettled([
  fetchPrimaryData(),
  fetchSecondaryData(),
  fetchTertiaryData(),
]);

results.forEach((result, index) => {
  if (result.status === 'fulfilled') {
    console.log(`Source ${index + 1} succeeded:`, result.value);
  } else {
    console.log(`Source ${index + 1} failed:`, result.reason.message);
  }
});
```

#### Promise.race — 竞速

返回第一个 settled 的 Promise 结果，无论成功或失败。

```javascript
const result = await Promise.race([
  fetchFromPrimary(),
  fetchFromBackup(),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), 5000)
  ),
]);
```

#### Promise.any — 任一成功

返回第一个成功的 Promise，**只有全部失败时才 reject**（ES2021）。

```javascript
const result = await Promise.any([
  fetchFromCDN1(),
  fetchFromCDN2(),
  fetchFromCDN3(),
]);
```

---

### 2.6 并发限制：防止资源过载

`Promise.all` 会同时启动所有任务，如果任务数量很大（如批量请求 1000 个 URL），会导致内存耗尽、连接数超限或目标服务被压垮。

**方案一：手动实现批次控制**

```javascript
async function batchProcess(items, batchSize, asyncFn) {
  const results = [];
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    const batchResults = await Promise.all(
      batch.map(item => asyncFn(item))
    );
    results.push(...batchResults);
  }
  return results;
}

// 使用：每批 5 个并发
const urls = [...]; // 100 个 URL
const results = await batchProcess(urls, 5, fetchUrl);
```

**方案二：使用 p-limit（推荐）**

`p-limit` 是一个轻量级库，用于限制并发数量：

```bash
npm install p-limit
```

```javascript
const pLimit = require('p-limit');

const limit = pLimit(5); // 最多 5 个并发

const urls = [...]; // 100 个 URL
const results = await Promise.all(
  urls.map(url => limit(() => fetch(url)))
);
```

**方案三：使用 p-queue（更强大）**

`p-queue` 支持优先级、暂停/恢复、事件监听等高级功能：

```bash
npm install p-queue
```

```javascript
const PQueue = require('p-queue');

const queue = new PQueue({ concurrency: 5 });

const results = await Promise.all(
  urls.map(url => queue.add(() => fetch(url)))
);
```

---

### 2.7 循环中的异步处理

这是最容易踩坑的地方。

**错误：forEach 中使用 async**

```javascript
// 错误！forEach 不会等待 async 回调完成
userIds.forEach(async (id) => {
  const user = await fetchUser(id);  // 这些请求不会按序等待
  console.log(user.name);
});
console.log('All done');  // 这行会在所有请求完成前就执行
```

**正确方案一：for...of（串行，保证顺序）**

```javascript
async function processUsersSequentially() {
  for (const id of userIds) {
    const user = await fetchUser(id);
    console.log(user.name);
  }
  console.log('All done');  // 正确：所有请求完成后执行
}
```

**正确方案二：Promise.all + map（并发）**

```javascript
async function processUsersConcurrently() {
  const users = await Promise.all(
    userIds.map(id => fetchUser(id))
  );
  users.forEach(user => console.log(user.name));
}
```

**选择原则：**
- 需要**顺序执行**或有副作用必须逐个处理 → 使用 `for...of`
- 操作**相互独立**、追求性能 → 使用 `Promise.all` + `map`

---

### 2.8 常见陷阱与最佳实践

| 陷阱 | 说明 | 解决方案 |
|------|------|----------|
| **忘记 await** | `const user = fetchUser(1)` 得到的是 Promise，不是数据 | 始终使用 `await` 或 `.then()` |
| **混合 .then() 和 await** | 同一函数中混用两种风格，可读性差 | 一个函数内统一使用一种风格 |
| **未处理顶层 Promise reject** | Node.js 16+ 未处理的 Promise 拒绝会终止进程 | 始终附加 `.catch()` 或使用 `try/catch` |
| **微任务饿死事件循环** | 递归 `Promise.resolve().then()` 会阻塞 timers 和 I/O | 使用 `setImmediate` 或 `setTimeout` 让出控制权 |
| **并发无限制** | 大量并行 Promise 导致内存/连接耗尽 | 使用 `p-limit` 或 `p-queue` 控制并发 |

**最佳实践清单：**
1. 优先使用 `async/await` 而非 `.then` 链，可读性和调试体验更好
2. 永远在业务层使用 `try/catch`，不要让错误无声消失
3. 能并行就不要串行，优先使用 `Promise.all`
4. 大批量请求必须做并发控制，5~10 并发是大多数场景的甜点
5. 所有网络请求都应该有超时机制（`AbortController` + 8~15 秒默认值）
6. 给每个异步任务起有意义的变量名，提高可读性

---

### 2.9 本节小结

- **Callback** 是 Node.js 的原始异步模式，存在回调地狱和错误处理困难的问题
- **Promise** 提供了链式调用、统一错误传播和可组合性，是异步编程的基础
- **async/await** 是 Promise 的语法糖，让异步代码拥有同步代码的结构，同时不阻塞事件循环
- **并发控制**通过 `Promise.all` / `Promise.allSettled` / `Promise.race` 实现，大批量任务需用 `p-limit` 限制并发
- **循环中的异步**要根据需求选择 `for...of`（串行）或 `Promise.all + map`（并发）

