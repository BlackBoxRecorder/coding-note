---
title: JSX 与模板渲染
---

好的，我们来学习第八节。先搜索 Hono JSX 与模板渲染的详细内容。
## 第八节：JSX 与模板渲染

Hono 内置了完整的 JSX 支持，可用于服务端渲染（SSR），并且通过 HonoX 框架支持 Islands 架构和客户端水合。

---

### 1. JSX 基础配置

在 Hono 中使用 JSX 需要配置 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "hono/jsx"
  }
}
```

**注意**：Deno 的 `precompile` JSX 选项与 `useRequestContext()` 不兼容，请使用 `react-jsx`。

### 2. 基础 JSX 组件

```typescript
import { Hono } from 'hono'
import { jsx } from 'hono/jsx'

const app = new Hono()

const Layout = (props: { children: any }) => {
  return (
    <html>
      <head>
        <title>Hono JSX</title>
      </head>
      <body>{props.children}</body>
    </html>
  )
}

const Page = () => {
  return (
    <Layout>
      <h1>Hello Hono JSX!</h1>
      <p>This is server-rendered content.</p>
    </Layout>
  )
}

app.get('/', (c) => c.html(<Page />))
```

### 3. JSX Renderer 中间件

`jsxRenderer` 中间件提供了一种声明式的方式来定义布局：

```typescript
import { Hono } from 'hono'
import { jsxRenderer } from 'hono/jsx-renderer'

const app = new Hono()

// 全局布局
app.use(
  jsxRenderer(({ children }) => {
    return (
      <html>
        <body>{children}</body>
      </html>
    )
  })
)

app.get('/', (c) => {
  return c.render(<h1>Hello!</h1>)
})
```

### 4. 嵌套布局（Nested Layouts）

Hono 支持通过 `Layout` 组件实现嵌套布局：

```typescript
const app = new Hono()

// 全局布局
app.use(
  jsxRenderer(({ children }) => {
    return (
      <html>
        <body>{children}</body>
      </html>
    )
  })
)

// 博客子路由
const blog = new Hono()

// 博客子布局 - 引用父布局的 Layout 组件
blog.use(
  jsxRenderer(({ children, Layout }) => {
    return (
      <Layout>
        <nav>Blog Menu</nav>
        <div>{children}</div>
      </Layout>
    )
  })
)

blog.get('/', (c) => c.render(<h1>Blog Home</h1>))
blog.get('/post', (c) => c.render(<h1>Blog Post</h1>))

app.route('/blog', blog)
```

最终渲染结构：
```html
<html>
  <body>
    <nav>Blog Menu</nav>
    <div>
      <h1>Blog Post</h1>
    </div>
  </body>
</html>
```

### 5. 在 JSX 中访问 Context

使用 `useRequestContext()` 在组件中获取 Hono 的 Context 对象：

```typescript
import { useRequestContext, jsxRenderer } from 'hono/jsx-renderer'

const RequestUrlBadge = () => {
  const c = useRequestContext()
  return <b>{c.req.url}</b>
}

app.get('/page/info', (c) => {
  return c.render(
    <div>
      You are accessing: <RequestUrlBadge />
    </div>
  )
})
```

### 6. 异步组件

Hono 的 JSX 支持异步组件：

```typescript
const AsyncData = async () => {
  const data = await fetchData()
  return <div>{data}</div>
}

app.get('/async', async (c) => {
  return c.render(
    <div>
      <h1>Async Data</h1>
      <AsyncData />
    </div>
  )
})
```

**注意**：异步组件中的错误处理需要特别注意，否则可能导致服务器崩溃。

### 7. Islands 架构

HonoX 框架支持 Islands 架构，只在需要交互的组件上加载 JavaScript：

两种实现方式：

**方式一：`'use client'` 指令**

```typescript
'use client'

import { useState } from 'hono/jsx'

export const Counter = () => {
  const [count, setCount] = useState(0)
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  )
}
```

**方式二：`islands` 目录**

将客户端组件放在特定目录（如 `/app/islands`），构建工具自动识别并水合。

对比：

| 方式 | 优点 | 缺点 |
|------|------|------|
| `'use client'` | 不需要特定目录，符合 React 趋势 | 实现较复杂 |
| `islands` 目录 | 实现简单，可用 Vite glob import | 必须放在特定目录 |

### 8. 自定义 HTML 属性

通过 TypeScript 命名空间扩展 JSX 属性：

```typescript
declare namespace Hono {
  interface HTMLAttributes {
    'hx-get'?: string
    'hx-post'?: string
    'hx-target'?: string
  }
}

// 现在可以在 JSX 中使用 htmx 属性
const Button = () => {
  return <button hx-get="/info" hx-target="#result">Get Info</button>
}
```

### 9. 与 htmx 集成

Hono 与 htmx 配合使用时，JSX 是可选的：

```typescript
// 不使用 JSX，直接返回 HTML 字符串
app.get('/info', (c) => {
  return c.html('<div id="info">Loaded content</div>')
})

// 或使用 JSX 渲染 htmx 响应
app.get('/info', (c) => {
  return c.render(
    <div id="info">
      <h2>Details</h2>
      <p>Loaded via htmx</p>
    </div>
  )
})
```

### 10. 客户端组件打包

使用 Bun 打包客户端组件：

```typescript
// src/App.tsx - 客户端入口
import { render } from 'hono/jsx/dom'
import { Counter } from './components/Counter'

render(<Counter />, document.getElementById('root')!)
```

```bash
# 打包客户端代码
bun build ./src/App.tsx --outdir ./static
```

### 11. 渲染器选项

```typescript
import { jsxRenderer } from 'hono/jsx-renderer'

app.use(
  jsxRenderer(
    ({ children, title }) => {
      return (
        <html>
          <head>
            <title>{title}</title>
          </head>
          <body>{children}</body>
        </html>
      )
    },
    {
      docType: true,           // 是否添加 <!DOCTYPE html>
      stream: true,            // 是否流式渲染
    }
  )
)

// 传递布局属性
app.get('/', (c) => {
  return c.render(<h1>Hello</h1>, { title: 'Home Page' })
})
```

---

### 本节小结

- Hono 内置 JSX 支持，配置 `jsxImportSource: "hono/jsx"` 即可使用
- `jsxRenderer` 中间件提供声明式布局，支持嵌套布局
- `useRequestContext()` 在组件中访问 Hono Context
- HonoX 框架支持 Islands 架构，通过 `'use client'` 或 `islands` 目录实现客户端水合
- 异步组件支持数据获取，但需注意错误处理
- 可通过 TypeScript 命名空间扩展自定义 HTML 属性

