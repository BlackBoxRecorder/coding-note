---
title: RPC 模式与类型安全
---

好的，我们来学习第六节。先搜索 Hono RPC 模式与类型安全的详细内容。
## 第六节：RPC 模式与类型安全

Hono 的 RPC 模式是其最具特色的功能之一，它允许前端和后端共享 API 类型定义，实现端到端的类型安全，无需代码生成或 OpenAPI 规范。

---

### 1. RPC 模式概述

Hono RPC 的核心思想：

- 服务端导出路由类型 `AppType`
- 客户端通过 `hc<AppType>()` 创建类型化的 HTTP 客户端
- TypeScript 在编译时自动推断所有请求参数和响应类型
- 无需代码生成、无需 OpenAPI 规范、无需额外依赖

与其他方案的对比：

| 特性 | Hono RPC | tRPC | OpenAPI | GraphQL |
|------|----------|------|---------|---------|
| 代码生成 | 不需要 | 不需要 | 需要 | 需要 |
| 框架锁定 | 仅 Hono | 框架无关 | 无关 | 无关 |
| 包体积 | 极小 | 中等 | 较大 | 较大 |
| Edge 运行时 | 原生支持 | 有限 | 无关 | 无关 |
| 学习曲线 | 低 | 低-中等 | 中等 | 高 |

---

### 2. 服务端实现

服务端只需正常编写路由并导出类型：

```typescript
// server.ts
import { Hono } from 'hono'
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const app = new Hono()

const route = app.post(
  '/posts',
  zValidator('json', z.object({
    title: z.string().min(1),
    body: z.string()
  })),
  (c) => {
    const data = c.req.valid('json')
    return c.json({ ok: true, id: 1, ...data }, 201)
  }
)

// 关键：导出类型供客户端使用
export type AppType = typeof route
export default app
```

**关键要求**：路由必须链式定义，类型必须从变量推断。

---

### 3. 客户端实现

客户端使用 `hc` 函数创建类型化的客户端：

```typescript
// client.ts
import type { AppType } from './server'
import { hc } from 'hono/client'

const client = hc<AppType>('http://localhost:8787/')

// 完全类型安全：
// - 路径自动补全：client.posts
// - 方法自动补全：.$post()
// - 请求体类型检查：必须包含 title 和 body
const res = await client.posts.$post({
  json: { title: 'Hello', body: 'Hono RPC is great!' }
})

if (res.ok) {
  const data = await res.json()
  // data 类型自动推断为 { ok: true, id: number, title: string, body: string }
}
```

---

### 4. 类型推断工具

Hono 提供了 `InferRequestType` 和 `InferResponseType` 来提取类型：

```typescript
import { InferRequestType, InferResponseType } from 'hono/client'

// 提取请求类型
type CreatePostInput = InferRequestType<typeof client.posts.$post>['json']
// => { title: string; body: string }

// 提取响应类型（指定状态码）
type CreatePostOutput = InferResponseType<typeof client.posts.$post, 201>
// => { ok: boolean; id: number; title: string; body: string }
```

---

### 5. URL 工具

`$url()` 和 `$path()` 方法避免硬编码 URL：

```typescript
const url = client.posts.$url()
// => URL { href: 'http://localhost:8787/posts' }

const path = client.posts.$path()
// => '/posts'

// 带路径参数
const postUrl = client.posts[':id'].$url({ param: { id: '42' } })
// => URL { href: 'http://localhost:8787/posts/42' }
```

---

### 6. 多路由集成

大型应用可以拆分路由，然后合并类型：

```typescript
// routes/posts.ts
const postsRoute = new Hono()
  .get('/', (c) => c.json({ posts: [] }))
  .post('/', zValidator('json', postSchema), (c) => {
    return c.json({ ok: true }, 201)
  })
export type PostsType = typeof postsRoute

// routes/users.ts
const usersRoute = new Hono()
  .get('/:id', (c) => c.json({ user: { id: c.req.param('id') } }))
export type UsersType = typeof usersRoute

// app.ts
const app = new Hono()
  .route('/posts', postsRoute)
  .route('/users', usersRoute)

export type AppType = typeof app
```

---

### 7. 全局错误响应类型

使用 `ApplyGlobalResponse` 将全局错误类型合并到所有路由：

```typescript
import type { ApplyGlobalResponse } from 'hono/client'

const app = new Hono()
  .get('/api/users', (c) => c.json({ users: ['alice', 'bob'] }, 200))
  .onError((err, c) => c.json({ error: err.message }, 500))

type AppWithErrors = ApplyGlobalResponse<
  typeof app,
  {
    500: { json: { error: string } }
  }
>

const client = hc<AppWithErrors>('http://localhost')

const res = await client.api.users.$get()

if (res.ok) {
  const data = await res.json() // { users: string[] }
}

// 错误类型也包含在推断中
type ResType = InferResponseType<typeof client.api.users.$get>
// { users: string[] } | { error: string }
```

---

### 8. 自定义查询序列化

自定义查询参数的序列化方式：

```typescript
const client = hc<AppType>('http://localhost', {
  buildSearchParams: (query) => {
    const searchParams = new URLSearchParams()
    for (const [k, v] of Object.entries(query)) {
      if (v === undefined) continue
      if (Array.isArray(v)) {
        v.forEach((item) => searchParams.append(`${k}[]`, item))
      } else {
        searchParams.set(k, v)
      }
    }
    return searchParams
  },
})
```

---

### 9. 与 Next.js / React 集成

在 Next.js 中使用 RPC 客户端：

```typescript
// lib/client.ts
import { hc } from 'hono/client'
import type { AppType } from '@/server/app'

// 单例模式保持类型推断稳定
export const client = hc<AppType>(process.env.NEXT_PUBLIC_API_URL!)

// app/posts/page.tsx (Server Component)
import { client } from '@/lib/client'

export default async function PostsPage() {
  const res = await client.posts.$get()
  const { posts } = await res.json()
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>
}
```

---

### 10. 性能优化建议

RPC 的类型推断在大型项目中可能影响 IDE 性能，官方建议：

1. **按领域拆分路由**：缩小类型推断范围
2. **避免深层嵌套**：减少类型复杂度
3. **单例 hc 客户端**：消除重复实例化开销
4. **使用 TypeScript 5.5+ 增量构建**：差异编译加速重建
5. **预编译类型**：将类型计算移到编译阶段

```typescript
// 预编译类型（推荐用于 monorepo）
import { app } from './app'
import { hc } from 'hono/client'

export type Client = ReturnType<typeof hc<typeof app>>
export const hcWithType = (...args: Parameters<typeof hc>): Client =>
  hc<typeof app>(...args)
```

---

### 11. 测试中的 RPC

使用 `testClient` 进行类型安全的测试：

```typescript
import { testClient } from 'hono/testing'
import app from './server'

it('Should return 200 response', async () => {
  const client = testClient(app)
  const res = await client.api.users[':id'].$get({
    param: { id: '123' }
  })
  expect(res.status).toBe(200)
  expect(await res.json()).toEqual({ message: 'my id is 123' })
})
```

---

### 本节小结

- Hono RPC 通过 TypeScript 类型实现端到端类型安全，无需代码生成
- 服务端导出 `AppType`，客户端通过 `hc<AppType>()` 使用
- `InferRequestType` 和 `InferResponseType` 提取具体类型
- `$url()` 和 `$path()` 避免硬编码 URL
- 大型项目注意 IDE 性能，可通过预编译和路由拆分优化
- 与 Next.js、React 等前端框架集成良好

