---
title: 中间件系统
---

好的，我们来学习第四节。先搜索 Hono 中间件系统的详细内容。
## 第四节：中间件系统

Hono 的中间件系统采用经典的"洋葱模型"（Onion Structure），每个中间件可以在请求处理前后执行操作。

---

### 1. 中间件基础概念

Hono 中有两种核心概念：

- **Handler（处理器）**：必须返回 `Response` 对象，且只会有一个被调用
- **Middleware（中间件）**：必须 `await next()` 来继续执行下一个中间件，或者返回 `Response` 提前终止

执行顺序示例：
```
logger() -> cors() -> basicAuth() -> *handler*
```

### 2. 注册中间件

```typescript
import { Hono } from 'hono'

const app = new Hono()

// 匹配所有路径、所有方法
app.use(logger())

// 指定路径
app.use('/api/*', cors())

// 指定方法和路径
app.post('/admin/*', basicAuth())
```

### 3. 内置中间件

Hono 自带丰富的内置中间件，不依赖任何外部库：

```typescript
import { Hono } from 'hono'
import { poweredBy } from 'hono/powered-by'
import { logger } from 'hono/logger'
import { basicAuth } from 'hono/basic-auth'
import { cors } from 'hono/cors'
import { csrf } from 'hono/csrf'

const app = new Hono()

app.use(poweredBy())
app.use(logger())

// Basic Auth 中间件
app.use(
  '/auth/*',
  basicAuth({
    username: 'hono',
    password: 'acoolproject',
  })
)

app.get('/auth/page', (c) => {
  return c.text('You are authorized')
})
```

### 4. CORS 中间件详解

CORS 中间件是 Web API 最常用的中间件之一：

```typescript
import { cors } from 'hono/cors'

const app = new Hono()

// 基础配置
app.use('/api/*', cors())

// 详细配置
app.use(
  '/api2/*',
  cors({
    origin: 'http://example.com',
    allowHeaders: ['X-Custom-Header', 'Upgrade-Insecure-Requests'],
    allowMethods: ['POST', 'GET', 'OPTIONS'],
    exposeHeaders: ['Content-Length', 'X-Kuma-Revision'],
    maxAge: 600,
    credentials: true,
  })
)

// 多来源配置
app.use(
  '/api3/*',
  cors({
    origin: ['https://example.com', 'https://example.org'],
  })
)

// 动态来源验证（函数形式）
app.use(
  '/api4/*',
  cors({
    origin: (origin, c) => {
      return origin.endsWith('.example.com')
        ? origin
        : 'http://example.com'
    },
  })
)
```

**重要**：CORS 中间件必须在路由之前注册，否则跨域请求无法被正确处理。

### 5. 自定义中间件

直接在 `app.use()` 中编写自定义中间件：

```typescript
// 自定义日志中间件
app.use(async (c, next) => {
  console.log(`[${c.req.method}] ${c.req.url}`)
  await next()
})

// 在响应后添加自定义头部
app.use('/message/*', async (c, next) => {
  await next()
  c.header('x-message', 'This is middleware!')
})

app.get('/message/hello', (c) => c.text('Hello Middleware!'))
```

### 6. 使用 createMiddleware 创建可复用中间件

为了类型安全和可复用性，推荐使用 `createMiddleware` 从 `hono/factory` 创建中间件：

```typescript
import { createMiddleware } from 'hono/factory'

const logger = createMiddleware(async (c, next) => {
  console.log(`[${c.req.method}] ${c.req.url}`)
  await next()
})

// 带类型的中间件
const authMiddleware = createMiddleware<{
  Variables: {
    user: { id: string; name: string }
  }
}>(async (c, next) => {
  const token = c.req.header('Authorization')
  if (!token) {
    return c.json({ error: 'Unauthorized' }, 401)
  }

  // 验证 token 并设置用户信息
  c.set('user', { id: '123', name: 'Jane' })
  await next()
})

// 在路由中使用
app.use('/api/*', authMiddleware)

app.get('/api/profile', (c) => {
  const user = c.get('user')  // 类型安全
  return c.json(user)
})
```

### 7. 修改响应的中间件

中间件可以在 `await next()` 之后修改响应：

```typescript
const stripRes = createMiddleware(async (c, next) => {
  await next()
  // 完全替换响应
  c.res = undefined
  c.res = new Response('New Response')
})

// 使用 HTMLRewriter 修改 HTML 响应
app.get('/pages/*', async (c, next) => {
  await next()

  class AttributeRewriter {
    constructor(attributeName: string) {
      this.attributeName = attributeName
    }
    element(element: Element) {
      const attribute = element.getAttribute(this.attributeName)
      if (attribute) {
        element.setAttribute(
          this.attributeName,
          attribute.replace('oldhost', 'newhost')
        )
      }
    }
  }

  const rewriter = new HTMLRewriter().on(
    'a',
    new AttributeRewriter('href')
  )

  const contentType = c.res.headers.get('Content-Type')
  if (contentType?.startsWith('text/html')) {
    c.res = rewriter.transform(c.res)
  }
})
```

### 8. 中间件执行顺序与路径匹配

中间件按注册顺序执行，第一个匹配的路径会触发对应的中间件。可以通过路径模式精确控制中间件作用范围：

```typescript
// 全局中间件
app.use('*', logger())

// 只对 API 路径生效
app.use('/api/*', cors())

// 只对 POST 请求生效
app.post('/api/*', validateBody)

// 组合使用：先注册通用中间件，再注册特定中间件
app.use('*', logger())
app.use('/api/*', cors())
app.use('/api/admin/*', authMiddleware)
app.post('/api/users', validateUser)
```

### 9. 错误处理中间件

```typescript
// 全局错误处理
app.onError((err, c) => {
  console.error(err)
  return c.json(
    { error: err.message || 'Internal Server Error' },
    err instanceof HTTPException ? err.status : 500
  )
})

// 404 处理
app.notFound((c) => {
  return c.json({ error: 'Not Found' }, 404)
})
```

### 10. 第三方中间件

Hono 的第三方中间件由社区维护，发布在 `@hono` 命名空间下：

```bash
npm install @hono/zod-validator
npm install @hono/jwt
npm install @hono/sentry
```

---

### 本节小结

- Hono 中间件采用洋葱模型，通过 `await next()` 控制执行流程
- 内置中间件丰富，涵盖 CORS、认证、日志、CSRF 等
- 使用 `createMiddleware` 实现类型安全的可复用中间件
- 中间件可以在 `next()` 前后执行操作，包括修改响应
- CORS 等中间件必须在路由之前注册
- 第三方中间件通过 `@hono/*` 命名空间分发

