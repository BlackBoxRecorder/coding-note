---
title: 部署与多运行时适配
---

好的，我们来学习第十一节。先搜索 Hono 部署与多运行时适配的详细内容。
## 第十一节：部署与多运行时适配

Hono 的核心优势之一是"同一份代码，多处运行"。本节详细介绍如何在各个主流 JavaScript 运行时上部署 Hono 应用。

---

### 1. 多运行时架构概述

Hono 基于 Web 标准 API（Request、Response、Fetch API）构建，天然支持所有实现这些标准的运行时：

- **Cloudflare Workers**：原生支持，Hono 最初的设计目标
- **Deno**：原生支持 Web 标准 API
- **Bun**：原生支持，性能优异
- **Node.js**：通过 `@hono/node-server` 适配器
- **Vercel / AWS Lambda**：通过适配器转换
- **Fastly Compute@Edge**：边缘计算平台

### 2. Cloudflare Workers 部署

Cloudflare Workers 是 Hono 最原生的运行环境。

```typescript
// src/index.ts
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello Cloudflare!'))

// Workers 直接导出 app.fetch
export default app
```

**wrangler.toml 配置**：

```toml
name = "my-hono-app"
main = "src/index.ts"
compatibility_date = "2026-01-01"

# 绑定 KV、D1 等服务
[[kv_namespaces]]
binding = "MY_KV"
id = "xxx"
```

**环境变量访问**：

```typescript
type Env = {
  Bindings: {
    MY_KV: KVNamespace
    DATABASE_URL: string
  }
}

const app = new Hono<{ Bindings: Env['Bindings'] }>()

app.get('/kv', async (c) => {
  const value = await c.env.MY_KV.get('key')
  return c.json({ value })
})
```

### 3. Node.js 部署

Node.js 需要通过 `@hono/node-server` 适配器。Hono 最初并非为 Node.js 设计，但适配器使其成为可能。

```bash
npm install @hono/node-server
```

```typescript
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hono meets Node.js'))

// 启动服务器
serve(app, (info) => {
  console.log(`Listening on http://localhost:${info.port}`)
})
```

**性能数据**：Hono + `@hono/node-server` 比 Express 快 3.5-4.1 倍。

**Node.js 版本要求**：

- 18.x => 18.14.1+
- 19.x => 19.7.0+
- 20.x => 20.0.0+

**HTTPS 配置**：

```typescript
import { createServer } from 'node:https'
import fs from 'node:fs'

serve({
  fetch: app.fetch,
  createServer: createServer,
  serverOptions: {
    key: fs.readFileSync('key.pem'),
    cert: fs.readFileSync('cert.pem'),
  },
})
```

**WebSocket 支持**：

```typescript
import { serve, upgradeWebSocket } from '@hono/node-server'
import { WebSocketServer } from 'ws'

const app = new Hono()

app.get('/ws', upgradeWebSocket(() => ({
  onMessage(event, ws) {
    ws.send(event.data)
  },
})))

const wss = new WebSocketServer({ noServer: true })
serve({
  fetch: app.fetch,
  websocket: { server: wss },
})
```

### 4. Deno 部署

Deno 原生支持 Web 标准 API，无需适配器。

```typescript
import { Hono } from 'https://deno.land/x/hono/mod.ts'

const app = new Hono()

app.get('/', (c) => c.text('Hello Deno!'))

// Deno Deploy 直接导出
export default app
```

**本地运行**：

```bash
deno run --allow-net index.ts
```

### 5. Bun 部署

Bun 对 Web 标准 API 有原生支持，性能优异。

```typescript
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello Bun!'))

// Bun 直接导出
export default app
```

**Bun 运行**：

```bash
bun run index.ts
```

**注意**：Bun 的热重载模式（`--hot`）在某些情况下可能导致崩溃，生产环境建议谨慎使用。

### 6. Vercel 部署

通过 Vercel 适配器部署：

```typescript
// api/index.ts
import { Hono } from 'hono'
import { handle } from 'hono/vercel'

const app = new Hono()

app.get('/', (c) => c.text('Hello Vercel!'))

export default handle(app)
```

### 7. AWS Lambda 部署

使用 Lambda 适配器：

```typescript
import { Hono } from 'hono'
import { handle } from 'hono/aws-lambda'

const app = new Hono()

app.get('/', (c) => c.text('Hello Lambda!'))

export const handler = handle(app)
```

**Lambda@Edge 注意事项**：近期修复了重复请求头处理的问题（CVE-2026-54289），确保使用 Hono 4.12.25+ 版本。

### 8. 环境适配器（Adapter）

Hono 提供 `hono/adapter` 模块来统一不同运行时的环境变量访问：

```typescript
import { env } from 'hono/adapter'

const app = new Hono()

app.get('/env', (c) => {
  // 自动适配不同运行时的环境变量获取方式
  const { API_KEY } = env<{ API_KEY: string }>(c)
  return c.json({ apiKey: API_KEY })
})
```

### 9. 运行时选择建议

| 场景 | 推荐运行时 | 理由 |
|------|-----------|------|
| 边缘计算 / 低延迟 | Cloudflare Workers | 全球分布，冷启动极快 |
| 全栈应用 / 快速开发 | Bun | 内置 bundler，开发体验好 |
| 企业级 / 生态丰富 | Node.js | 生态成熟，工具链完善 |
| 安全沙箱 / 现代标准 | Deno | 内置权限系统，原生 TS |
| 简单静态站点 | Vercel / Netlify | 部署简单，CDN 加速 |

### 10. 安全注意事项

近期 Hono 修复了多个与部署相关的安全漏洞，生产环境务必使用最新版本：

| 漏洞 | 影响版本 | 修复版本 | 场景 |
|------|----------|----------|------|
| CVE-2026-54289 | < 4.12.25 | 4.12.25 | Lambda@Edge 重复请求头截断 |
| CVE-2026-54287 | < 4.12.25 | 4.12.25 | AWS Lambda Cookie 合并问题 |
| CVE-2026-24473 | < 4.11.7 | 4.11.7 | Cloudflare Workers 静态文件信息泄露 |
| CVE-2026-29087 | < 1.19.10 | 1.19.10 | @hono/node-server 静态文件绕过 |

### 11. 项目创建模板

使用 `npm create hono@latest` 创建项目时，可以选择不同运行时模板：

```bash
npm create hono@latest my-app
# 选择模板：
# - cloudflare-workers
# - cloudflare-pages
# - deno
# - bun
# - nodejs
# - vercel
# - aws-lambda
# - netlify
```

---

### 本节小结

- Hono 基于 Web 标准 API，支持 Cloudflare Workers、Deno、Bun、Node.js 等多种运行时
- Node.js 需要 `@hono/node-server` 适配器，性能仍比 Express 快 3.5-4 倍
- Cloudflare Workers 是 Hono 最原生的环境，支持 KV、D1 等绑定
- 使用 `hono/adapter` 统一环境变量访问
- 生产环境务必使用最新版本，注意近期安全漏洞修复

