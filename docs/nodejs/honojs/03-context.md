---
title: Context 对象详解
---

好的，我们来学习第三节。先搜索 Hono Context 对象的详细内容。
## 第三节：Context 对象详解

Context 对象是 Hono 框架的核心，每个请求都会实例化一个独立的 Context，贯穿整个请求生命周期。

---

### 1. Context 对象概述

Hono 的处理函数接收一个 `Context` 对象（通常简写为 `c`），它整合了 Express 中分离的 `req` 和 `res` 功能。

```typescript
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => {
  // c.req  - 请求对象
  // c.res  - 响应对象
  // c.env  - 环境变量/绑定（Cloudflare Workers 等）
  // c.var  - 通过 c.set() 设置的变量
  return c.text('Hello!')
})
```

与 Express 的关键区别：Express 中需要 `res.json(data)` 且不需要 return，而 Hono 必须 `return c.json(data)` —— Hono 通过返回值来确定处理完成。

---

### 2. 请求对象 c.req

`c.req` 是 `HonoRequest` 的实例，提供丰富的请求操作方法：

```typescript
app.get('/hello', (c) => {
  // 获取请求头
  const userAgent = c.req.header('User-Agent')

  // 获取路径参数
  const id = c.req.param('id')

  // 获取查询参数
  const search = c.req.query('q')
  const tags = c.req.queries('tag')  // 同名多个参数

  // 获取原始 Request 对象
  const rawRequest = c.req.raw

  // ...
})
```

---

### 3. 响应方法

Hono 提供多种便捷的响应方法，自动设置正确的 Content-Type：

```typescript
// 纯文本响应 - Content-Type: text/plain
app.get('/text', (c) => c.text('Hello!'))

// JSON 响应 - Content-Type: application/json
app.get('/api', (c) => c.json({ message: 'Hello!' }))

// JSON 响应 + 自定义状态码
app.post('/users', (c) => c.json({ created: true }, 201))

// HTML 响应 - Content-Type: text/html
app.get('/', (c) => c.html('<h1>Hello! Hono!</h1>'))

// 原始 body 响应（可自定义状态码和头部）
app.get('/welcome', (c) => {
  return c.body('Thank you for coming', 201, {
    'X-Message': 'Hello!',
    'Content-Type': 'text/plain',
  })
})

// 重定向 - 默认 302
app.get('/redirect', (c) => c.redirect('/'))
app.get('/redirect-permanent', (c) => c.redirect('/', 301))

// 404 响应
app.get('/notfound', (c) => c.notFound())
```

设置响应状态码和头部：

```typescript
app.post('/posts', (c) => {
  c.status(201)                    // 设置状态码
  c.header('X-Custom', 'value')    // 设置响应头
  return c.text('Your post is created!')
})
```

---

### 4. 变量传递：c.set() / c.get()

这是 Hono 最强大的特性之一 —— 在请求生命周期内安全地传递数据。

```typescript
// 中间件设置变量
app.use(async (c, next) => {
  c.set('message', 'Hono is cool!!')
  await next()
})

// 路由处理器获取变量
app.get('/', (c) => {
  const message = c.get('message')
  return c.text(`The message is "${message}"`)
})
```

**关键特性**：`c.set()` / `c.get()` 只在同一请求内保持，不同请求之间不共享。

---

### 5. 类型安全的变量定义

通过 TypeScript 泛型，可以实现完全类型安全的变量传递：

```typescript
import { Hono } from 'hono'
import type { Context, Next } from 'hono'

// 定义变量类型
type AppVariables = {
  user: {
    id: string
    name: string
    roles: string[]
  }
}

// 将类型传递给 Hono 应用
const app = new Hono<{ Variables: AppVariables }>()

// 认证中间件
const authMiddleware = async (c: Context, next: Next) => {
  const userId = c.req.header('X-User-ID')
  if (!userId) {
    return c.json({ error: 'Missing X-User-ID header' }, 401)
  }

  const user = {
    id: userId,
    name: 'Jane Doe',
    roles: ['admin', 'editor'],
  }

  // 类型安全地设置变量
  c.set('user', user)
  await next()
}

// 路由中使用类型安全的变量
app.get('/admin/dashboard', authMiddleware, (c) => {
  const user = c.get('user')  // TypeScript 知道类型是 { id, name, roles }

  if (!user.roles.includes('admin')) {
    return c.json({ error: 'Forbidden' }, 403)
  }

  return c.json({
    message: `Welcome, ${user.name}!`,
    userId: user.id,
  })
})
```

---

### 6. 环境变量与绑定

在不同运行时中，环境变量通过 `c.env` 访问：

```typescript
// Cloudflare Workers 示例
type Env = {
  Bindings: {
    KV: KVNamespace
    DATABASE_URL: string
  }
}

const app = new Hono<{ Bindings: Env['Bindings'] }>()

app.get('/kv', async (c) => {
  const value = await c.env.KV.get('key')
  return c.json({ value })
})
```

---

### 7. Context Storage 中间件

对于需要在处理函数外部访问 Context 的场景，可以使用 `contextStorage` 中间件：

```typescript
import { Hono } from 'hono'
import { contextStorage, getContext } from 'hono/context-storage'

type Env = {
  Variables: {
    message: string
  }
}

const app = new Hono<Env>()

app.use(contextStorage())

app.use(async (c, next) => {
  c.set('message', 'Hello!')
  await next()
})

// 在路由处理器外部获取 Context
const getMessage = () => {
  return getContext<Env>().var.message
}

app.get('/', (c) => {
  return c.text(getMessage())
})
```

**注意**：此中间件使用 `AsyncLocalStorage`，运行时需支持该特性。Cloudflare Workers 需要添加 `nodejs_compat` 或 `nodejs_als` 标志。

---

### 8. 测试中的 Context

Hono 的 Web 标准设计使得测试极其简单，无需 supertest 或端口绑定：

```typescript
// 直接调用 app.request() 进行测试
const res = await app.request('/users/123', {
  method: 'GET',
  headers: { 'X-User-ID': '123' }
})

const data = await res.json()
// 断言数据
```

Mock 依赖通过 Context 变量注入：

```typescript
// 测试前设置 mock 数据
app.use(async (c, next) => {
  c.set('db', mockDatabase)  // 注入 mock
  await next()
})
```

---

### 本节小结

- Context 是 Hono 的核心，每个请求独立实例化
- `c.req` 提供请求操作，`c.json()`/`c.text()`/`c.html()` 提供响应方法
- `c.set()`/`c.get()` 实现类型安全的请求级数据传递
- 通过 TypeScript 泛型定义 `Variables` 和 `Bindings` 实现完全类型安全
- `contextStorage` 支持在处理器外部访问 Context

