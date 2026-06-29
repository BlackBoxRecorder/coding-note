---
title: OpenAPI 与文档生成
---

好的，我们来学习第九节。先搜索 Hono OpenAPI 与文档生成的详细内容。
## 第九节：OpenAPI 与文档生成

Hono 提供了多种方式来生成 OpenAPI 文档，从官方推荐的 `@hono/zod-openapi` 到社区开发的 `hono-openapi`，满足不同场景需求。

---

### 1. 官方方案：@hono/zod-openapi

这是 Hono 官方推荐的 OpenAPI 方案，基于 Zod 验证和类型推断。

#### 基础用法

```typescript
import { z, OpenAPIHono, createRoute } from '@hono/zod-openapi'

// 定义 Schema（注意：z 从 @hono/zod-openapi 导入）
const ParamsSchema = z.object({
  id: z.string().min(3).openapi({
    param: { name: 'id', in: 'path' },
    example: '1212121',
  }),
})

const UserSchema = z.object({
  id: z.string().openapi({ example: '123' }),
  name: z.string().openapi({ example: 'John Doe' }),
  age: z.number().openapi({ example: 42 }),
}).openapi('User')

// 创建路由定义
const route = createRoute({
  method: 'get',
  path: '/users/{id}',
  request: { params: ParamsSchema },
  responses: {
    200: {
      content: {
        'application/json': { schema: UserSchema },
      },
      description: 'Retrieve the user',
    },
  },
})

// 使用 OpenAPIHono 替代 Hono
const app = new OpenAPIHono()

app.openapi(route, (c) => {
  const { id } = c.req.valid('param')
  return c.json({ id, age: 20, name: 'Ultra-man' }, 200)
})

// 生成 OpenAPI 文档
app.doc('/doc', {
  openapi: '3.0.0',
  info: { version: '1.0.0', title: 'My API' },
})

export default app
```

**关键点**：使用 `OpenAPIHono` 替代 `Hono`，使用 `app.openapi()` 替代 `app.get()`。

#### 统一错误处理（defaultHook）

```typescript
const app = new OpenAPIHono({
  defaultHook: (result, c) => {
    if (!result.success) {
      return c.json(
        {
          ok: false,
          errors: formatZodErrors(result),
          source: 'custom_error_handler',
        },
        422
      )
    }
  },
})

// 使用默认 hook
app.openapi(createPostRoute, (c) => {
  const { title } = c.req.valid('json')
  return c.json({ title })
})

// 覆盖默认 hook
app.openapi(
  createBookRoute,
  (c) => {
    const { title } = c.req.valid('json')
    return c.json({ title }, 200)
  },
  (result, c) => {
    if (!result.success) {
      return c.json({ ok: false, source: 'routeHook' }, 400)
    }
  }
)
```

#### OpenAPI v3.1 支持

```typescript
// 生成 v3.1 文档
app.doc31('/docs', {
  openapi: '3.1.0',
  info: { title: 'foo', version: '1' },
})

// 或者获取文档对象
const doc = app.getOpenAPI31Document({
  openapi: '3.1.0',
  info: { title: 'foo', version: '1' },
})
```

#### 认证配置

```typescript
// 注册安全方案
app.openAPIRegistry.registerComponent('securitySchemes', 'Bearer', {
  type: 'http',
  scheme: 'bearer',
})

// 在路由中使用
const route = createRoute({
  method: 'get',
  path: '/users/{id}',
  security: [{ Bearer: [] }],
  request: { params: ParamsSchema },
  responses: {
    200: {
      content: { 'application/json': { schema: UserSchema } },
      description: 'Retrieve the user',
    },
  },
})
```

#### 排除特定路由

```typescript
const route = createRoute({
  method: 'get',
  path: '/internal/health',
  hide: true,  // 不生成 OpenAPI 文档
  responses: {
    200: { description: 'Health check' },
  },
})
```

#### 访问 Context 生成文档

```typescript
app.doc('/doc', (c) => ({
  openapi: '3.0.0',
  info: { version: '1.0.0', title: 'My API' },
  servers: [
    {
      url: new URL(c.req.url).origin,
      description: 'Current environment',
    },
  ],
}))
```

#### 中间件集成

```typescript
// 方式一：在路由定义中使用 middleware 属性
const route = createRoute({
  method: 'get',
  path: '/users/{id}',
  middleware: [prettyJSON(), cache({ cacheName: 'my-cache' })] as const,
  request: { params: ParamsSchema },
  responses: {
    200: {
      content: { 'application/json': { schema: UserSchema } },
      description: 'Retrieve the user',
    },
  },
})

// 方式二：使用 getRoutingPath()
app.use(route.getRoutingPath(), prettyJSON())
app.openapi(route, handler)
```

#### RPC 模式支持

```typescript
const appRoutes = app.openapi(route, (c) => {
  const data = c.req.valid('json')
  return c.json({ id: data.id, message: 'Success' }, 200)
})

const client = hc<typeof appRoutes>('http://localhost:8787/')
```

---

### 2. 社区方案：hono-openapi

社区开发的 `hono-openapi` 提供了更简洁的 API，支持多种验证库。

```typescript
import { Hono } from 'hono'
import * as z from 'zod'
import { createOpenApiDocument, openApi } from 'hono-zod-openapi'

const app = new Hono().get(
  '/user',
  openApi({
    tags: ['User'],
    responses: {
      200: z.object({ hi: z.string() }).meta({
        examples: [{ hi: 'user' }],
      }),
    },
    request: {
      query: z.object({ id: z.string() }),
    },
  }),
  (c) => {
    const { id } = c.req.valid('query')
    return c.json({ hi: id }, 200)
  }
)

// 自动添加 /doc 路由
createOpenApiDocument(app, {
  info: { title: 'Example API', version: '1.0.0' },
})
```

**优势**：
- 与标准 Hono 工作流一致，无需学习新 API
- 作为中间件使用，可轻松集成到现有项目
- 支持多种验证库（Zod、TypeBox、ArkType、Valibot）
- 内置验证，无需额外使用 `zod-validator`

---

### 3. 文档 UI 展示

#### Swagger UI

```typescript
import { swaggerUI } from '@hono/swagger-ui'

app.get('/ui', swaggerUI({ url: '/doc' }))
```

#### Scalar OpenAPI UI

```typescript
import { apiReference } from '@scalar/hono-api-reference'

app.get(
  '/docs',
  apiReference({
    theme: 'saturn',
    spec: { url: '/openapi' },
  })
)
```

#### 完整项目示例

```typescript
import { OpenAPIHono } from '@hono/zod-openapi'
import { swaggerUI } from '@hono/swagger-ui'
import { apiReference } from '@scalar/hono-api-reference'

const app = new OpenAPIHono()

// ... 定义路由 ...

// OpenAPI 文档
app.doc('/doc', {
  openapi: '3.0.0',
  info: { version: '1.0.0', title: 'My API' },
})

// Swagger UI
app.get('/swagger', swaggerUI({ url: '/doc' }))

// Scalar UI
app.get('/reference', apiReference({
  theme: 'kepler',
  layout: 'classic',
  defaultHttpClient: {
    targetKey: 'javascript',
    clientKey: 'fetch',
  },
  spec: { url: '/doc' },
}))

export default app
```

---

### 4. 两种方案对比

| 特性 | @hono/zod-openapi | hono-openapi |
|------|-------------------|--------------|
| 官方支持 | 是（Hono 官方） | 否（社区） |
| 学习曲线 | 需要学习新 API | 与标准 Hono 一致 |
| 验证库支持 | 仅 Zod | Zod、TypeBox、ArkType、Valibot |
| 集成方式 | 替换 Hono 类 | 中间件形式 |
| RPC 支持 | 完整支持 | 待确认 |
| 现有项目迁移 | 需要重写路由 | 轻松添加 |

---

### 5. 安全注意事项

使用 OpenAPI 相关功能时需注意近期安全漏洞：

- **CVE-2026-29087**：`@hono/node-server` < 1.19.10 存在静态文件 URL 解码绕过中间件的问题
- 建议始终使用最新版本的 Hono 和相关包

---

### 本节小结

- `@hono/zod-openapi` 是官方推荐的 OpenAPI 方案，使用 `OpenAPIHono` 和 `createRoute`
- 支持 OpenAPI 3.0 和 3.1，可配置认证、错误处理、文档排除等
- 社区方案 `hono-openapi` 提供更简洁的 API，支持多种验证库
- 可使用 Swagger UI 或 Scalar 展示 API 文档
- 两种方案各有优势，根据项目需求选择

