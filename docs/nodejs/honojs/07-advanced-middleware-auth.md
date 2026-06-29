---
title: 高级中间件与认证
---

好的，我们来学习第七节。先搜索 Hono 高级中间件与认证的详细内容。
## 第七节：高级中间件与认证

本节深入探讨 Hono 的高级中间件编写模式、认证机制以及类型安全的最佳实践。

---

### 1. 使用 hono/factory 创建类型化中间件

`hono/factory` 提供了 `createFactory` 和 `createMiddleware` 函数，用于创建类型安全的中间件和 Hono 实例。

```typescript
import { createFactory, createMiddleware } from 'hono/factory'

// 创建带类型的工厂
type Env = {
  Variables: {
    foo: string
  }
}

const factory = createFactory<Env>()

// 使用工厂创建中间件
const messageMiddleware = factory.createMiddleware(async (c, next) => {
  await next()
  c.res.headers.set('X-Message', 'Good morning!')
})

// 或者直接使用 createMiddleware（工厂快捷方式）
const loggerMiddleware = createMiddleware(async (c, next) => {
  console.log(`[${c.req.method}] ${c.req.url}`)
  await next()
})
```

### 2. 带参数的中间件

通过闭包模式创建可配置中间件：

```typescript
const messageMiddleware = (message: string) => {
  return createMiddleware(async (c, next) => {
    await next()
    c.res.headers.set('X-Message', message)
  })
}

// 使用
app.use(messageMiddleware('Good evening!'))
app.get('/', (c) => c.text('Hello!'))
```

### 3. 链式中间件的类型推断

Hono 的链式调用会自动累积类型定义，后续处理器可以访问所有前置中间件的变量：

```typescript
const authMiddleware = createMiddleware<{
  Variables: { user: { id: string; name: string } }
}>(async (c, next) => {
  c.set('user', { id: '123', name: 'Alice' })
  await next()
})

const dbMiddleware = createMiddleware<{
  Variables: { db: { query: (sql: string) => Promise<unknown> } }
}>(async (c, next) => {
  c.set('db', { query: async (sql) => { /* ... */ } })
  await next()
})

const app = new Hono()
  .use(authMiddleware)
  .use(dbMiddleware)
  .get('/', (c) => {
    // user 和 db 都可用且类型安全
    const user = c.var.user  // { id: string; name: string }
    const db = c.var.db      // { query: (sql: string) => Promise<unknown> }
    return c.json({ user })
  })
```

### 4. JWT 认证中间件

Hono 内置了 JWT 中间件，支持多种密钥配置：

```typescript
import { jwt } from 'hono/jwt'
import { env } from 'hono/adapter'

const app = new Hono().basePath('/api')

// 登录路由（不需要认证）
app.get('/login', async (c) => {
  const { JWT_SECRET } = env<{ JWT_SECRET: string }>(c)
  const token = await sign({ sub: '1234567890', name: 'John Doe' }, JWT_SECRET)
  return c.json({ token })
})

// 动态配置 JWT 中间件（推荐方式）
app.use(
  '/*',
  (c, next) => {
    const { JWT_SECRET } = env<{ JWT_SECRET: string }>(c)
    const jwtMiddleware = jwt({ secret: JWT_SECRET })
    return jwtMiddleware(c, next)
  }
)

// 受保护的路由
app.get('/auth/page', (c) => {
  const payload = c.get('jwtPayload')
  return c.json(payload)
})
```

**注意**：JWT 中间件需要在登录路由之后注册，否则登录请求也会被拦截。

### 5. JWK/JWKS 认证中间件

对于使用公钥集的场景，Hono 提供了 JWK 中间件：

```typescript
import { jwk } from 'hono/jwk'

// 从远程 JWKS URI 获取公钥
app.use('/auth/*', jwk({
  jwks_uri: 'https://example-backend.hono.dev/.well-known/jwks.json'
}))

// 或者使用本地公钥
app.use('/auth/*', jwk({
  keys: [publicKey1, publicKey2]
}))

// 也可以同时配置
app.use('/auth/*', jwk({
  keys: [localKey],
  jwks_uri: 'https://example.com/.well-known/jwks.json'
}))
```

**安全提醒**：Hono 4.11.4 之前存在 JWT 算法混淆漏洞（CVE-2026-22818），请确保使用最新版本。

### 6. Basic Auth 中间件

```typescript
import { basicAuth } from 'hono/basic-auth'

app.use(
  '/admin/*',
  basicAuth({
    username: 'admin',
    password: 'secret',
    realm: 'Admin Area',
  })
)
```

### 7. Bearer Auth 中间件

Bearer Token 认证，支持自定义验证函数：

```typescript
import { bearerAuth } from 'hono/bearer-auth'

app.use(
  '/api/*',
  bearerAuth({
    token: 'my-secret-token',
    // 或者使用验证函数
    verifyToken: async (token, c) => {
      return token === 'my-secret-token'
    },
    // 自定义错误响应
    noAuthenticationHeaderMessage: 'Please provide your API token',
    invalidAuthenticationHeaderMessage: 'Invalid authentication header format',
    invalidTokenMessage: 'Invalid API token',
  })
)
```

### 8. 自定义认证中间件（完整示例）

```typescript
import { createMiddleware } from 'hono/factory'
import { HTTPException } from 'hono/http-exception'

type AuthEnv = {
  Variables: {
    user: {
      id: string
      username: string
      roles: string[]
    }
  }
}

export const useAuth = createMiddleware<AuthEnv>(async (c, next) => {
  const token = c.req.header('Authorization')?.split('Bearer ')[1]

  if (!token) {
    throw new HTTPException(401, { message: 'Missing authorization token' })
  }

  try {
    // 验证 token 并获取用户信息
    const user = await verifyToken(token)
    c.set('user', user)
    await next()
  } catch {
    throw new HTTPException(401, { message: 'Invalid token' })
  }
})

// 角色检查中间件
export const requireRole = (role: string) => {
  return createMiddleware<AuthEnv>(async (c, next) => {
    const user = c.get('user')
    if (!user.roles.includes(role)) {
      throw new HTTPException(403, { message: 'Insufficient permissions' })
    }
    await next()
  })
}

// 使用
app.use('/api/admin/*', useAuth, requireRole('admin'))
app.get('/api/admin/dashboard', (c) => {
  const user = c.get('user')
  return c.json({ message: `Welcome, ${user.username}!` })
})
```

### 9. Firebase Auth 中间件

针对 Cloudflare Workers 的 Firebase 认证：

```typescript
import { Hono } from 'hono'
import { verifyFirebaseAuth, getFirebaseToken } from '@honojs/firebase-auth'

const app = new Hono()

app.use('*', verifyFirebaseAuth({
  projectId: 'your-project-id',
}))

app.get('/hello', (c) => {
  const idToken = getFirebaseToken(c)  // 获取 Firebase ID Token
  return c.json(idToken)
})
```

### 10. 全局错误处理

```typescript
import { HTTPException } from 'hono/http-exception'

// 全局错误处理
app.onError((err, c) => {
  if (err instanceof HTTPException) {
    return c.json(
      { error: err.message, status: err.status },
      err.status
    )
  }

  console.error('Unhandled error:', err)
  return c.json(
    { error: 'Internal server error', status: 500 },
    500
  )
})

// 404 处理
app.notFound((c) => {
  return c.json(
    { error: 'Not found', path: c.req.path },
    404
  )
})
```

### 11. 安全注意事项

近期 Hono 修复了多个安全漏洞，使用时请注意：

| 漏洞 | 影响版本 | 修复版本 | 说明 |
|------|----------|----------|------|
| CVE-2026-29087 | @hono/node-server < 1.19.10 | 1.19.10 | 静态文件 URL 解码绕过中间件 |
| CVE-2026-29045 | hono < 4.12.4 | 4.12.4 | serveStatic 与路由解码不一致 |
| CVE-2026-22818 | hono < 4.11.4 | 4.11.4 | JWT 算法混淆攻击 |
| CVE-2026-24398 | hono < 4.11.7 | 4.11.7 | IP 限制中间件正则绕过 |

**建议**：始终使用最新版本的 Hono 和 @hono/node-server，特别是在生产环境中使用静态文件服务和认证中间件时。

---

### 本节小结

- `hono/factory` 提供 `createMiddleware` 和 `createFactory` 实现类型安全的中间件
- 链式中间件自动累积类型，后续处理器可访问所有前置变量
- JWT、JWK、Basic Auth、Bearer Auth 等认证中间件内置支持
- 自定义认证中间件通过 `HTTPException` 抛出标准错误
- 注意近期安全漏洞，及时更新到最新版本

---

当你准备好后，请回复 **"下一节"**，我将为你讲解第八节：**JSX 与模板渲染**。
