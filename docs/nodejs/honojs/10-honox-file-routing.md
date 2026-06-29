---
title: HonoX 与文件路由
---

好的，我们来学习第十节。先搜索 HonoX 框架与文件路由系统的详细内容。
## 第十节：HonoX 与文件路由

HonoX 是 Hono 官方推出的全栈元框架（meta-framework），基于 Hono + Vite + UI 库构建，提供类似 Next.js 的文件路由和 Islands 架构。

---

### 1. HonoX 概述

HonoX 的核心特性：

- **文件路由**：基于文件系统的路由，类似 Next.js
- **快速 SSR**：继承 Hono 的超快渲染性能
- **BYOR（自带渲染器）**：支持 Hono JSX、React、Preact、Vue 等
- **Islands 水合**：只在需要交互的组件上加载 JavaScript
- **中间件系统**：完整使用 Hono 的中间件生态

**注意**：HonoX 目前处于 alpha 阶段（v0.1.55），同一主版本内可能引入破坏性变更。

### 2. 项目创建

```bash
npm create hono@latest
# 选择 x-basic 模板
```

项目结构：

```
├── app
│   ├── global.d.ts
│   ├── routes
│   │   ├── _404.tsx
│   │   ├── _error.tsx
│   │   ├── _renderer.tsx
│   │   └── index.tsx
│   ├── client.ts
│   ├── server.ts
│   └── style.css
├── public
│   └── favicon.ico
├── package.json
├── tsconfig.json
├── vite.config.ts
└── wrangler.jsonc
```

### 3. 文件路由系统

HonoX 使用 `app/routes` 目录下的文件自动生成路由：

| 文件/目录 | 路由 | 说明 |
|-----------|------|------|
| `index.tsx` | `/` | 目录根路由 |
| `about.tsx` | `/about` | 普通页面 |
| `posts/[id].tsx` | `/posts/:id` | 动态参数 |
| `docs/[...slug].tsx` | `/docs/*` | 通配符路由 |
| `(group)/` | 不影响 URL | 路由分组 |
| `_renderer.tsx` | 当前目录及子目录 | 渲染器布局 |
| `_error.tsx` | 当前目录及子目录 | 错误处理 |
| `_404.tsx` | 当前目录及子目录 | 404 页面 |
| `_middleware.tsx` | 当前目录及子目录 | 中间件 |

动态路由示例：

```typescript
// app/routes/posts/[id].tsx
import { createRoute } from 'honox/factory'

export default createRoute((c) => {
  const id = c.req.param('id')
  return c.render(
    <div>
      <h1>Post {id}</h1>
    </div>
  )
})
```

### 4. 渲染器（Renderer）

`_renderer.tsx` 定义布局，作用于当前目录及所有子目录：

```typescript
// app/routes/_renderer.tsx
import { jsxRenderer } from 'hono/jsx-renderer'

export default jsxRenderer(({ children, title }) => {
  return (
    <html lang="en">
      <head>
        <title>{title}</title>
      </head>
      <body>{children}</body>
    </html>
  )
})
```

### 5. 嵌套布局

通过 `Layout` 组件实现嵌套布局：

```typescript
// app/routes/posts/_renderer.tsx
import { jsxRenderer } from 'hono/jsx-renderer'

export default jsxRenderer(({ children, Layout, title }) => {
  return (
    <Layout title={title}>
      <nav>Posts Menu</nav>
      <div>{children}</div>
    </Layout>
  )
})
```

渲染结果：

```html
<html lang="en">
  <head><title>Dashboard</title></head>
  <body>
    <nav>Posts Menu</nav>
    <div>
      <h1>Post Content</h1>
    </div>
  </body>
</html>
```

**注意**：嵌套渲染器的 props 不会自动传递给父渲染器，需要显式传递。

### 6. Islands 架构

Islands 组件有三种定义方式：

1. 放在 `app/islands` 目录
2. 文件名以 `$` 前缀（如 `$Counter.tsx`）
3. 文件名以 `.island` 后缀（如 `_Counter.island.tsx`）

Islands 组件示例：

```typescript
// app/islands/Counter.tsx
import { useState } from 'hono/jsx'

export default function Counter({ initialCount = 0 }) {
  const [count, setCount] = useState(initialCount)

  return (
    <div class="counter">
      <button onClick={() => setCount(count - 1)}>-</button>
      <span>{count}</span>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  )
}
```

在路由中使用：

```typescript
// app/routes/index.tsx
import { createRoute } from 'honox/factory'
import Counter from '../islands/Counter'

export default createRoute((c) => {
  return c.render(
    <div>
      <h1>Hello, HonoX!</h1>
      <p>这段文字是纯静态的，不需要 JavaScript</p>
      <Counter initialCount={0} />
    </div>
  )
})
```

**关键特性**：

- 服务器先渲染 Islands 组件的静态 HTML
- 客户端只加载 Islands 组件的 JavaScript
- Islands 组件不能直接访问 Context，数据必须通过 props 传递
- 支持 `Suspense` 和异步组件

### 7. 支持的 React 风格 Hooks

HonoX 客户端组件支持以下 React 兼容 Hooks：

- `useState`, `useEffect`, `useRef`, `useCallback`
- `useMemo`, `useReducer`, `useLayoutEffect`
- `useTransition`, `useDeferredValue`, `useId`
- `useContext`, `useSyncExternalStore`
- `useFormStatus`, `useActionState`, `useOptimistic`

### 8. 使用 BYOR 自定义渲染器

HonoX 支持"自带渲染器"（Bring Your Own Renderer），可以使用 React 替代默认的 Hono JSX：

```bash
npm i @hono/react-renderer react react-dom
npm i -D @types/react @types/react-dom
```

```typescript
// app/routes/_renderer.tsx
import { reactRenderer } from '@hono/react-renderer'

export default reactRenderer(({ children, title }) => {
  return (
    <html>
      <head><title>{title}</title></head>
      <body>{children}</body>
    </html>
  )
})
```

### 9. RPC 模式在 HonoX 中的应用

在 HonoX 中同样可以使用 RPC 模式：

```typescript
// app/routes/api/index.ts
import { Hono } from 'hono'
import { z } from 'zod'
import { zValidator } from '@hono/zod-validator'

const app = new Hono()
const schema = z.object({ name: z.string() })

const routes = app.get('/echo', zValidator('query', schema), (c) => {
  const { name } = c.req.valid('query')
  return c.json({ message: `Hello, ${name}!` })
})

export type AppType = typeof routes
export default app
```

### 10. 部署选项

HonoX 支持多种部署方式：

- **Cloudflare Pages**：使用 `@hono/vite-build/cloudflare-pages` 适配器
- **静态站点生成（SSG）**：使用 `@hono/vite-ssg` 插件
- **其他平台**：通过 `@hono/vite-build` 的各种适配器

### 11. 与 Next.js 的对比

| 特性 | HonoX | Next.js |
|------|-------|---------|
| 体积 | 更轻量 | 较大 |
| 运行时 | 多运行时支持 | 主要 Node.js |
| 冷启动 | 更快 | 较慢 |
| 生态 | 较新（alpha） | 成熟 |
| RSC | 不支持 | 支持 |
| ISR | 不支持 | 支持 |
| 图像优化 | 不支持 | 内置 |
| 学习曲线 | 更简单 | 较复杂 |

### 12. 生产环境建议

由于 HonoX 仍处于 alpha 阶段，生产环境建议：

- 对于新项目，可以尝试 HonoX 但需关注版本更新
- 对于现有项目，建议 Hono + 独立前端（Astro、SvelteKit、Nuxt 3）的组合
- 关注 HonoX 稳定版本发布

---

### 本节小结

- HonoX 是 Hono 的全栈元框架，基于 Vite，目前处于 alpha 阶段
- 文件路由系统类似 Next.js，支持动态参数、通配符、路由分组
- `_renderer.tsx` 定义布局，支持嵌套布局，需显式传递 props
- Islands 架构通过 `app/islands` 目录或 `$` 前缀实现客户端水合
- 支持 BYOR，可使用 React、Preact 等替代默认 Hono JSX
- 生产环境建议谨慎使用，或采用 Hono + 独立前端方案

