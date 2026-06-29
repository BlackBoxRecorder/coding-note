---
title: 核心路由系统
---

好的，我们来学习第二节。先搜索 Hono 路由系统的详细内容。
## 第二节：核心路由系统

路由是 Hono 框架最核心的部分。Hono 提供了多种 Router 实现，每种都针对不同的使用场景优化。

---

### 1. 基础路由定义

Hono 支持标准的 HTTP 方法路由：

```typescript
import { Hono } from 'hono'

const app = new Hono()

// 基本路由
app.get('/', (c) => c.text('Hello!'))
app.post('/users', (c) => c.json({ created: true }))
app.put('/users/:id', (c) => c.json({ updated: true }))
app.delete('/users/:id', (c) => c.json({ deleted: true }))

// 支持所有 HTTP 方法
app.patch('/users/:id', (c) => c.text('patched'))
app.head('/users', (c) => c.text(''))
app.options('/users', (c) => c.text(''))

// 同时注册多个方法
app.on('GET', '/hello', (c) => c.text('GET hello'))
app.on(['GET', 'POST'], '/hello', (c) => c.text('GET or POST hello'))
```

### 2. 路由参数与查询参数

```typescript
// 路径参数 - 使用 :param 语法
app.get('/users/:id', (c) => {
  const id = c.req.param('id')  // 获取路径参数
  return c.json({ id })
})

// 多个路径参数
app.get('/users/:id/posts/:postId', (c) => {
  const id = c.req.param('id')
  const postId = c.req.param('postId')
  return c.json({ id, postId })
})

// 查询参数
app.get('/search', (c) => {
  const query = c.req.query('q')       // 单个查询参数
  const allQueries = c.req.queries('tag') // 同名多个参数
  return c.json({ query, allQueries })
})
```

### 3. 路由分组（Grouping）

Hono 支持将路由分组管理，这是构建大型应用的关键特性。

```typescript
import { Hono } from 'hono'

const app = new Hono()
const api = new Hono()

// 定义 API 路由组
api.get('/users', (c) => c.json({ users: [] }))
api.post('/users', (c) => c.json({ created: true }))
api.get('/users/:id', (c) => c.json({ id: c.req.param('id') }))

// 将路由组挂载到主应用
app.route('/api', api)

// 最终路由：
// GET /api/users
// POST /api/users
// GET /api/users/:id
```

也可以嵌套路由组：

```typescript
const v1 = new Hono()
v1.get('/users', (c) => c.json({ version: 'v1', users: [] }))

const v2 = new Hono()
v2.get('/users', (c) => c.json({ version: 'v2', users: [] }))

const api = new Hono()
api.route('/v1', v1)
api.route('/v2', v2)

app.route('/api', api)

// 最终路由：
// GET /api/v1/users
// GET /api/v2/users
```

### 4. 多种 Router 实现

Hono 提供了四种 Router 实现，你可以根据需求选择：

| Router | 特点 | 适用场景 |
|--------|------|----------|
| **RegExpRouter** | 使用正则表达式匹配，不循环遍历，性能极快 | 大多数场景（默认） |
| **SmartRouter** | 组合多个 Router，自动选择最优方案 | 推荐默认使用 |
| **LinearRouter** | 线性匹配，注册速度快 | 每次请求都初始化应用的环境 |
| **PatternRouter** | 最轻量，使用模式匹配 | 资源受限环境 |

通过预设选择 Router：

```typescript
// 默认预设 - SmartRouter（RegExpRouter + TrieRouter）
import { Hono } from 'hono'

// 快速启动预设 - LinearRouter + TrieRouter
import { Hono } from 'hono/quick'

// 超轻量预设 - PatternRouter
import { Hono } from 'hono/tiny'
```

**预设选择建议**（来自官方文档）：

- `hono`：推荐大多数场景。适合 Deno、Bun、Node.js 等长生命周期服务器，也适合 Cloudflare Workers 等使用 V8 Isolate 的环境（启动后隔离实例会持续一段时间）。
- `hono/quick`：每次请求都初始化应用的环境，注册阶段更快。
- `hono/tiny`：资源受限环境，体积最小。

### 5. 通配符与正则路由

```typescript
// 通配符匹配
app.get('/wild/*/card', (c) => {
  return c.text('匹配 /wild/anything/card')
})

// 所有路径匹配
app.get('*', (c) => c.text('匹配所有路径'))

// 正则表达式路由
app.get('/user/:id{[0-9]+}', (c) => {
  // 只匹配数字 ID
  return c.json({ id: c.req.param('id') })
})
```

### 6. 路由执行顺序

Hono 的路由按注册顺序执行，第一个匹配的路由会处理请求：

```typescript
app.get('/users/:id', (c) => c.text('specific'))
app.get('/users/:type', (c) => c.text('generic'))

// GET /users/123  =>  "specific"（第一个匹配）
// GET /users/admin => "generic"
```

### 7. 路由与中间件结合

```typescript
// 路由级别的中间件
app.use('/api/*', cors())  // 只对 /api/* 路径生效

// 特定路由的中间件
app.post('/api/users', authMiddleware, (c) => {
  return c.json({ created: true })
})
```

---

### 本节小结

- Hono 路由语法与 Express 类似，但基于 Web 标准
- 路由分组通过 `app.route()` 实现，支持无限嵌套
- 四种 Router 实现满足不同性能需求，默认 SmartRouter 适合大多数场景
- 路径参数、查询参数、通配符、正则表达式都支持

