---
title: 实战项目与最佳实践
---

好的，我们来学习最后一节——第十二节：实战项目与最佳实践。这是整个学习计划的收尾，将结合前面所有内容，给出实际项目中的最佳实践建议。
## 第十二节：实战项目与最佳实践

这是 HonoJS 学习计划的最后一节，我们将综合前面所有内容，总结生产环境中的最佳实践。

---

### 1. 项目结构设计

Hono 官方推荐将运行时适配层与核心应用分离，这是多运行时迁移时最重要的结构决策。

```
my-hono-app/
├── src/
│   ├── index.ts           # 适配器入口（Node/Bun/Workers 可替换）
│   ├── app.ts             # Hono 应用定义（运行时无关，可导出）
│   ├── routes/
│   │   ├── index.ts       # 路由聚合器
│   │   ├── posts.ts       # 资源路由
│   │   └── health.ts      # 健康检查
│   ├── middleware/
│   │   ├── auth.ts        # JWT 验证
│   │   ├── error.ts       # 集中错误处理
│   │   └── logging.ts     # 请求 ID、结构化日志
│   ├── validators/
│   │   └── posts.ts       # Zod Schema（与 RPC 客户端共享）
│   ├── services/
│   │   └── posts.ts       # 业务逻辑，运行时无关
│   ├── lib/
│   │   └── db.ts          # 数据库客户端
│   └── types/
│       └── index.ts       # 共享类型：Variables、Bindings、Env
├── tsconfig.json
├── package.json
└── .env
```

**核心原则**：`app.ts` 运行时无关，`index.ts` 是运行时适配入口。

```typescript
// src/app.ts — 运行时无关
import { Hono } from 'hono'
import { logger } from 'hono/logger'
import { secureHeaders } from 'hono/secure-headers'
import { cors } from 'hono/cors'
import { routes } from './routes'
import { errorHandler } from './middleware/error'
import type { Variables } from './types'

const app = new Hono<{ Variables: Variables }>()

app.use('*', logger())
app.use('*', secureHeaders())
app.use('/api/*', cors({ origin: ['https://yourdomain.com'] }))
app.onError(errorHandler)
app.route('/', routes)

export { app }
export type AppType = typeof app

// src/index.ts — Node 适配器
import { serve } from '@hono/node-server'
import { app } from './app'

const port = parseInt(process.env.PORT || '3000', 10)
serve({ fetch: app.fetch, port }, (info) => {
  console.log(`Server listening on port ${info.port}`)
})
```

### 2. 不要创建"控制器"

Hono 官方明确建议不要创建类似 Ruby on Rails 的控制器。原因是路径参数无法在不写复杂泛型的情况下被推断。cite

```typescript
// 不推荐：路径参数无法推断
const bookPermalink = (c: Context) => {
  const id = c.req.param('id') // 类型推断失败
  return c.json(`get ${id}`)
}

// 推荐：直接内联定义处理器
app.get('/books/:id', (c) => {
  const id = c.req.param('id') // 类型正确推断
  return c.json(`get ${id}`)
})
```

如果确实需要控制器风格，使用 `factory.createHandlers()`：

```typescript
import { createFactory } from 'hono/factory'

const factory = createFactory()
const handlers = factory.createHandlers(
  logger(),
  middleware,
  (c) => c.json(c.var.foo)
)

app.get('/api', ...handlers)
```

### 3. 中间件组合模式

生产环境推荐的中间件栈：

```typescript
import { Hono } from 'hono'
import { logger } from 'hono/logger'
import { secureHeaders } from 'hono/secure-headers'
import { cors } from 'hono/cors'
import { csrf } from 'hono/csrf'
import { compress } from 'hono/compress'
import { etag } from 'hono/etag'
import { bodyLimit } from 'hono/body-limit'
import { timeout } from 'hono/timeout'
import { timing } from 'hono/timing'

const app = new Hono()

// 全局中间件
app.use('*', timing())
app.use('*', logger())
app.use('*', secureHeaders())
app.use('*', etag())

// API 路由中间件
app.use('/api/*', cors({
  origin: ['https://yourdomain.com'],
  allowMethods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  maxAge: 86400
}))

app.use('/api/*', csrf({ origin: 'yourdomain.com' }))
app.use('/api/*', bodyLimit({ maxSize: 1024 * 1024 }))   // 1 MB
app.use('/api/*', timeout(15_000))                        // 15s
app.use('/api/*', compress())                             // Node 环境
```

### 4. 类型安全的中间件工厂

使用 `hono/factory` 创建类型安全的可复用中间件：

```typescript
import { createMiddleware } from 'hono/factory'
import { HTTPException } from 'hono/http-exception'

// 认证中间件
export const requireAuth = createMiddleware<{
  Variables: { user: { id: string; email: string; role: string } }
}>(async (c, next) => {
  const token = c.req.header('Authorization')?.replace(/^Bearer\s+/i, '')
  if (!token) throw new HTTPException(401, { message: 'Authentication required' })

  const user = await verifyJwt(token)
  c.set('user', user)
  await next()
})

// 角色检查中间件
export const requireRole = (role: string) =>
  createMiddleware<{ Variables: { user: { role: string } } }>(async (c, next) => {
    const user = c.get('user')
    if (user.role !== role) throw new HTTPException(403, { message: 'Forbidden' })
    await next()
  })

// 使用
app.use('/api/admin/*', requireAuth, requireRole('admin'))
```

### 5. 集中式错误处理

```typescript
// src/middleware/error.ts
import type { ErrorHandler } from 'hono'
import { HTTPException } from 'hono/http-exception'
import { ZodError } from 'zod'

export const errorHandler: ErrorHandler = (err, c) => {
  if (err instanceof HTTPException) return err.getResponse()

  if (err instanceof ZodError) {
    return c.json({ error: 'Validation failed', issues: err.issues }, 400)
  }

  console.error('Unhandled error:', err)
  return c.json({ error: 'Internal server error' }, 500)
}
```

### 6. 链式路由挂载保持类型

为了让 RPC 客户端能看到完整的路由树，必须链式调用 `.route()`：

```typescript
// 正确：链式调用，类型自动推断
const app = new Hono()
  .route('/posts', postsRouter)
  .route('/users', usersRouter)
  .route('/auth', authRouter)

export type AppType = typeof app

// 错误：单独调用会破坏类型链
app.route('/posts', postsRouter)
app.route('/users', usersRouter)
// 此时 AppType 只包含最后一个路由
```

### 7. HEAD 请求处理

Hono 自动将 HEAD 请求转换为 GET 请求并剥离响应体。不要创建专门的 HEAD 处理器，它们永远不会被调用。

```typescript
// 正确：GET 路由自动处理 HEAD 请求
app.get('/api/users', async (c) => {
  const users = await getUsers()
  c.header('X-Total-Count', users.length.toString())
  return c.json(users)
})

// 错误：永远不会被调用
app.head('/api/users', (c) => {
  c.header('X-Custom', 'value')
  return c.text('ignored') // 被忽略
})
```

如果需要在 HEAD 请求中跳过昂贵的 body 生成，使用中间件：

```typescript
app.use('/api/resource', async (c, next) => {
  await next()
  if (c.req.method === 'HEAD') {
    c.res = new Response(null, c.res)
  }
})
```

### 8. 测试策略

Hono 的 Web 标准设计使测试非常简单，无需 supertest：

```typescript
describe('API', () => {
  it('GET /posts returns posts list', async () => {
    const res = await app.request('/posts')
    expect(res.status).toBe(200)
    const body = await res.json()
    expect(body.posts).toBeDefined()
  })

  it('POST /posts creates new post', async () => {
    const res = await app.request('/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: 'Test' }),
    })
    expect(res.status).toBe(201)
  })

  // Mock 环境变量
  it('Mock KV', async () => {
    const res = await app.request('/kv/test', {}, {
      Bindings: { MY_KV: { get: () => 'value' } },
    })
    expect(res.status).toBe(200)
  })
})
```

### 9. 性能优化

- **使用 RegExpRouter 或 SmartRouter**：默认预设已是最优选择
- **避免在 GET 处理器中进行昂贵操作**：如果预期大量 HEAD 请求，使用中间件跳过 body 生成
- **缓存频繁访问数据**：使用 Hono 的缓存中间件或自定义缓存
- **连接池**：数据库连接使用连接池
- **压缩响应**：使用 `hono/compress` 中间件（Node 环境）

### 10. 安全最佳实践

- **始终验证输入**：永远不要信任客户端数据
- **生产环境使用 HTTPS**
- **实现速率限制**：使用 `@hono/rate-limiter` 或自定义实现
- **清理错误信息**：不要泄露堆栈跟踪
- **使用最新版本**：近期修复了多个安全漏洞（CVE-2026-29087、CVE-2026-22818 等）

### 11. 生产环境部署建议

| 场景 | 推荐方案 | 理由 |
|------|---------|------|
| 边缘计算 / 低延迟 | Cloudflare Workers | 全球分布，冷启动极快 |
| 全栈应用 / 快速开发 | Bun | 内置 bundler，开发体验好 |
| 企业级 / 生态丰富 | Node.js + PM2 | 生态成熟，工具链完善 |
| 安全沙箱 / 现代标准 | Deno | 内置权限系统，原生 TS |
| 简单静态站点 | Vercel / Netlify | 部署简单，CDN 加速 |

### 12. 企业级架构参考

对于大型应用，社区推荐按功能模块组织代码：

```
src/
├── core/                  # 核心组件
│   ├── db/                # 数据库 schema 和迁移
│   ├── errors/            # 错误处理系统
│   ├── factories/         # 创建工厂
│   ├── logging/           # 日志工具
│   └── monitoring/        # 监控和可观测性
├── features/              # 功能模块
│   ├── auth/              # 认证功能
│   └── users/             # 用户管理
│       ├── me/            # 用户资料
│       ├── media/         # 媒体处理
│       └── notifications/ # 用户通知
├── integrations/          # 第三方服务集成
│   ├── cache/             # 缓存系统
│   ├── database/          # 数据库连接
│   └── email/             # 邮件服务
├── shared/                # 共享组件
│   ├── middlewares/       # 应用中间件
│   ├── services/          # 共享服务
│   └── utils/             # 工具函数
├── app.ts                 # 主应用设置
├── container.ts           # DI 容器设置
├── index.ts               # 应用入口
└── openapi.ts             # OpenAPI 集成
```

**关键建议**：
- 使用依赖注入（如 Awilix、typedi）管理依赖
- 使用 Drizzle ORM 或 Kysely 进行类型安全的数据库操作
- 使用 `jose` 库进行 JWT 验证（原生 Node.js 方式）
- 使用 OpenTelemetry + Pino 进行可观测性

---

### 本节小结

- **分离运行时适配层**：`app.ts` 运行时无关，`index.ts` 是适配入口
- **不要创建控制器**：直接内联处理器或使用 `factory.createHandlers()`
- **链式路由挂载**：保持 RPC 类型推断完整
- **中间件分层**：全局 -> API 特定 -> 路由特定
- **集中错误处理**：统一处理 HTTPException、ZodError 等
- **测试无需 supertest**：直接调用 `app.request()`
- **安全优先**：验证输入、HTTPS、速率限制、最新版本

---

## 学习计划总结

恭喜你完成了 HonoJS 的 12 节学习计划！以下是核心知识回顾：

| 章节 | 核心要点 |
|------|---------|
| 第一节 | Hono 基于 Web 标准，多运行时支持，超快路由 |
| 第二节 | 路由分组、四种 Router 实现、路径参数 |
| 第三节 | Context 对象、`c.set()`/`c.get()` 类型安全变量传递 |
| 第四节 | 洋葱模型中间件、`createMiddleware`、内置中间件 |
| 第五节 | Zod 验证、`@hono/zod-validator`、多目标验证 |
| 第六节 | RPC 模式、`hc` 客户端、端到端类型安全 |
| 第七节 | `hono/factory`、JWT/JWK 认证、安全漏洞注意 |
| 第八节 | JSX 渲染器、嵌套布局、Islands 架构 |
| 第九节 | `@hono/zod-openapi`、Swagger UI、Scalar 文档 |
| 第十节 | HonoX 文件路由、嵌套布局、Islands 水合 |
| 第十一节 | 多运行时部署、适配器、环境变量统一访问 |
| 第十二节 | 项目结构、最佳实践、性能优化、安全建议 |

