---
title: 请求处理与验证
---

好的，我们来学习第五节。先搜索 Hono 请求处理与验证的详细内容。
## 第五节：请求处理与验证

Hono 提供了多种方式来处理请求数据和进行验证，从手动解析到使用 Zod 等第三方验证库。

---

### 1. 基础请求处理

Hono 的 `c.req` 对象提供了丰富的请求操作方法：

```typescript
// 获取 JSON body
const body = await c.req.json()

// 获取 FormData
const formData = await c.req.formData()

// 获取纯文本 body
const text = await c.req.text()

// 获取 Blob
const blob = await c.req.blob()

// 获取 ArrayBuffer
const buffer = await c.req.arrayBuffer()

// 获取解析后的 URL
const url = c.req.url
const path = c.req.path
const query = c.req.query('key')
const queries = c.req.queries('key')  // 同名多个参数
```

**重要**：验证 JSON body 时，请求必须包含正确的 `Content-Type: application/json` 头部，否则 `c.req.valid('json')` 会返回空对象 `{}`。

---

### 2. 手动验证（validator 中间件）

Hono 内置了 `validator` 中间件，可以直接使用：

```typescript
import { Hono } from 'hono'
import { validator } from 'hono/validator'

const app = new Hono()

app.post(
  '/posts',
  validator('json', (value, c) => {
    // value 是解析后的数据
    // 可以在这里进行验证
    if (!value || typeof value.title !== 'string') {
      return c.text('Invalid!', 400)
    }
    return value
  }),
  (c) => {
    const body = c.req.valid('json')
    return c.json(body)
  }
)
```

Hono 支持六种验证目标：

| 目标 | 说明 |
|------|------|
| `json` | `application/json` 请求体 |
| `form` | `multipart/form-data` 或 `application/x-www-form-urlencoded` |
| `query` | URL 查询参数 |
| `param` | 路径参数 |
| `header` | 请求头（注意使用小写键名） |
| `cookie` | Cookie |

**注意**：验证 `header` 时，必须使用小写名称作为键。例如 `Idempotency-Key` 应使用 `idempotency-key`。

---

### 3. 使用 Zod 进行验证（推荐）

Zod 是 Hono 官方推荐的验证方案，提供强大的类型安全和运行时验证。

#### 基础使用

```typescript
import { Hono } from 'hono'
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const app = new Hono()

const schema = z.object({
  name: z.string(),
  age: z.number(),
})

app.post(
  '/author',
  zValidator('json', schema),
  (c) => {
    const data = c.req.valid('json')
    // data.name 是 string 类型
    // data.age 是 number 类型
    return c.json({
      success: true,
      message: `${data.name} is ${data.age}`,
    })
  }
)
```

#### 自定义错误处理

`zValidator` 接受第三个参数作为 hook，用于自定义验证失败时的行为：

```typescript
app.post(
  '/post',
  zValidator('json', schema, (result, c) => {
    if (!result.success) {
      return c.json(
        {
          timestamp: Date.now(),
          message: 'Invalid request body',
          issues: result.error.issues,
        },
        400
      )
    }
  }),
  (c) => {
    const data = c.req.valid('json')
    return c.json(data)
  }
)
```

#### 封装可复用的验证器

为了统一错误处理，可以封装自定义验证器：

```typescript
import { zValidator } from '@hono/zod-validator'
import type { ValidationTargets } from 'hono'

export const customZodValidator = <Target extends keyof ValidationTargets, Schema extends z.ZodSchema>(
  target: Target,
  schema: Schema
) => {
  return zValidator(target, schema, (result, c) => {
    if (!result.success) {
      return c.json(
        {
          timestamp: Date.now(),
          message: `Invalid ${target}`,
          issues: result.error.issues,
        },
        400
      )
    }
    return result.data
  })
}
```

#### 自定义验证函数

默认使用 `.safeParseAsync`，但可以通过 `validationFunction` 选项自定义：

```typescript
app.post(
  '/',
  zValidator('json', schema, undefined, {
    validationFunction: async (schema, value) => {
      return await schema.passthrough().safeParseAsync(value)
    },
  }),
  (c) => {
    // ...
  }
)
```

---

### 4. 多目标验证

可以在同一个路由中验证多个目标：

```typescript
app.post(
  '/posts/:id',
  zValidator('param', z.object({ id: z.string() })),
  zValidator('query', z.object({ page: z.string().optional() })),
  zValidator('json', z.object({ title: z.string(), body: z.string() })),
  (c) => {
    const params = c.req.valid('param')
    const query = c.req.valid('query')
    const body = c.req.valid('json')

    return c.json({ params, query, body })
  }
)
```

---

### 5. Standard Schema 验证器

Hono 支持 Standard Schema 规范，允许使用任何兼容的验证库：

```bash
npm install @hono/standard-validator
```

```typescript
import { sValidator } from '@hono/standard-validator'

// 使用 Zod
app.post('/author', sValidator('json', z.object({ name: z.string(), age: z.number() })), (c) => {
  const data = c.req.valid('json')
  return c.json({ message: `${data.name} is ${data.age}` })
})

// 使用 Valibot
import * as v from 'valibot'
app.post('/author', sValidator('json', v.object({ name: v.string(), age: v.number() })), (c) => {
  const data = c.req.valid('json')
  return c.json({ message: `${data.name} is ${data.age}` })
})

// 使用 ArkType
import { type } from 'arktype'
app.post('/author', sValidator('json', type({ name: 'string', age: 'number' })), (c) => {
  const data = c.req.valid('json')
  return c.json({ message: `${data.name} is ${data.age}` })
})
```

---

### 6. 文件上传处理

处理文件上传需要使用 `formData` 和 `multipart/form-data`：

```typescript
import { Hono } from 'hono'

const app = new Hono()

app.post('/upload', async (c) => {
  const body = await c.req.parseBody()

  // 获取单个文件
  const file = body['file'] as File
  if (file) {
    console.log(file.name, file.size, file.type)
    // 读取文件内容
    const arrayBuffer = await file.arrayBuffer()
    // 处理文件...
  }

  return c.json({ success: true })
})
```

使用 Zod 验证文件上传：

```typescript
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const uploadSchema = z.object({
  file: z.instanceof(File),
  description: z.string().optional(),
})

app.post(
  '/upload',
  zValidator('form', uploadSchema),
  async (c) => {
    const data = c.req.valid('form')
    const file = data.file
    // 处理文件...
    return c.json({ filename: file.name, size: file.size })
  }
)
```

---

### 7. 测试中的验证

Hono 的 Web 标准设计使得测试验证非常简单：

```typescript
// 正确的测试方式 - 必须设置 Content-Type
const res = await app.request('/testing', {
  method: 'POST',
  body: JSON.stringify({ key: 'value' }),
  headers: new Headers({ 'Content-Type': 'application/json' }),
})

// 错误的测试方式 - 缺少 Content-Type 会导致验证失败
const res = await app.request('/testing', {
  method: 'POST',
  body: JSON.stringify({ key: 'value' }),
})
```

---

### 本节小结

- Hono 内置 `validator` 中间件支持六种验证目标
- Zod 是官方推荐的验证方案，通过 `@hono/zod-validator` 使用
- 验证中间件必须直接注册在路由处理器中，不能通过 `app.use()` 全局注册
- 验证 JSON body 时必须设置 `Content-Type: application/json`
- Standard Schema 支持 Zod、Valibot、ArkType 等多种验证库
- 文件上传通过 `c.req.parseBody()` 或 `c.req.formData()` 处理

