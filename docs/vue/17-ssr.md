---
title: 服务端渲染（SSR）
---

## 🎯 第17节：服务端渲染（SSR）

服务端渲染（SSR）在服务器端生成完整 HTML，解决 Vue SPA 的 SEO 和首屏性能问题。Nuxt 3 是基于 Vue 3 的全栈框架，提供了开箱即用的 SSR 解决方案。

---

### 一、CSR vs SSR 对比

| 特性 | CSR（客户端渲染） | SSR（服务端渲染） |
|------|------------------|------------------|
| **首屏时间** | 慢（需下载 JS + 执行 + 请求数据） | 快（直接返回完整 HTML） |
| **SEO** | 差（爬虫可能无法执行 JS） | 好（爬虫直接看到内容） |
| **服务器压力** | 低 | 高（每次请求都渲染） |
| **交互性** | 好（完整 SPA 体验） | 需 Hydration 后交互 |
| **社交分享** | 差（Meta 信息可能缺失） | 好（Meta 嵌入 HTML） |



**渲染流程对比**：

```
CSR 流程：
1. 浏览器请求页面
2. 服务器返回空 HTML + JS
3. 浏览器下载执行 JS
4. JS 请求数据
5. JS 渲染页面

SSR 流程：
1. 浏览器请求页面
2. 服务器执行 JS 获取数据
3. 服务器渲染 HTML
4. 返回完整 HTML
5. 浏览器直接显示
```



---

### 二、Nuxt 3 简介

Nuxt 3 是基于 Vue 3、Vite 和 Nitro 引擎的全栈框架，提供多种渲染模式。

| 特性 | Nuxt 3 | 传统 Vue 3 |
|------|--------|-----------|
| **渲染模式** | SSR/SSG/CSR/ISR/Edge | 仅 CSR |
| **路由系统** | 文件系统自动生成 | 手动配置 vue-router |
| **自动导入** | 组件、Composables 自动导入 | 手动 import |
| **TypeScript** | 原生支持 | 需额外配置 |
| **构建工具** | Vite + Nitro | 手动配置 Vite |
| **全栈能力** | 内置 API 服务、中间件 | 需额外集成 |



#### 创建 Nuxt 3 项目

```bash
npx nuxi@latest init my-nuxt-app
cd my-nuxt-app
npm install
npm run dev
```

#### 文件系统路由

```
pages/                    # 自动生成的路由
├── index.vue             # 首页 /
├── about.vue             # /about
├── users/
│   ├── index.vue         # /users
│   └── [id].vue          # /users/:id
└── blog/
    └── [slug].vue        # /blog/:slug
```

---

### 三、Nuxt 3 渲染模式

Nuxt 3 支持多种渲染模式，可按路由灵活配置。

#### 1. SSR（服务端渲染）

每次请求动态生成 HTML，适合数据频繁更新的场景。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  ssr: true  // 默认开启
})
```

#### 2. SSG（静态站点生成）

构建时预生成所有页面，适合内容稳定的场景。

```bash
# 生成静态站点
npm run generate
```

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    prerender: {
      routes: ['/sitemap.xml']
    }
  }
})
```

#### 3. ISR（增量静态再生）

静态生成 + 定时更新，兼顾性能和实时性。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/blog/**': { isr: 60 }  // 60 秒后重新生成
  }
})
```

#### 4. 混合渲染（推荐）

按路由配置不同渲染策略，是 2026 年最务实的方案。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // 营销页：预渲染 + 缓存
    '/': { prerender: true },
    '/about': { prerender: true },

    // 博客：静态生成
    '/blog/**': { prerender: true },

    // 产品详情：ISR
    '/product/**': { isr: 3600 },

    // 仪表盘：纯客户端渲染
    '/dashboard/**': { ssr: false },

    // API：不预渲染
    '/api/**': { prerender: false }
  }
})
```

---

### 四、数据获取：useFetch 与 useAsyncData

Nuxt 3 提供 `useFetch` 和 `useAsyncData` 进行服务端数据获取，自动处理 hydration。

```vue
<!-- pages/users/[id].vue -->
<script setup>
// 方式1：useFetch（推荐）
const { data: user, pending, error } = await useFetch(`/api/users/${useRoute().params.id}`)

// 方式2：useAsyncData（更灵活）
const { data: posts } = await useAsyncData('posts', () => {
  return $fetch('/api/posts')
})

// 客户端获取（不在服务端执行）
const { data: clientData } = useFetch('/api/client-only', {
  server: false
})
</script>

<template>
  <div>
    <div v-if="pending">加载中...</div>
    <div v-else-if="error">错误: {{ error.message }}</div>
    <div v-else>
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </div>
  </div>
</template>
```

---

### 五、Hydration（水合）机制

Hydration 是 SSR 的核心环节：客户端 Vue 接管服务端渲染的静态 HTML，绑定事件监听器和响应式数据，使其变为可交互的 SPA。

```
SSR 完整流程：
1. 用户请求 → 2. 服务器 Render → 3. 返回 Rendered HTML
→ 4. 客户端 Hydrate → 5. 数据交互
```

**Hydration 不匹配（Hydration Mismatch）**：

当服务端渲染的 HTML 与客户端期望的 DOM 不一致时，Vue 会尝试自动恢复，但会导致性能损失。

**常见原因**：
- 服务端和客户端生成不同的时间戳
- 浏览器特定 API（如 `window`、`document`）仅在客户端可用
- 随机值或 ID 在服务端和客户端不同
- CSS-in-JS 生成不同的类名

**解决方案**：

```vue
<template>
  <!-- 方式1：只在客户端渲染 -->
  <ClientOnly>
    <BrowserSpecificComponent />
  </ClientOnly>

  <!-- 方式2：条件渲染 -->
  <div v-if="process.client">
    客户端内容
  </div>

  <!-- 方式3：Vue 3.5+ 抑制不匹配警告 -->
  <span data-allow-mismatch>{{ randomValue }}</span>
</template>
```



---

### 六、懒加载 Hydration（Lazy Hydration）

Nuxt 3 支持延迟 Hydration，只对需要交互的组件做 Hydration，提升性能。

```vue
<template>
  <div>
    <!-- 首屏关键内容：立即 Hydrate -->
    <Header />

    <!-- 非关键组件：可见时 Hydrate -->
    <LazyComments hydrate-on-visible />

    <!-- 非关键组件：浏览器空闲时 Hydrate -->
    <LazyFooter hydrate-on-idle />

    <!-- 非关键组件：用户交互时 Hydrate -->
    <LazyChatWidget hydrate-on-interaction="click" />
  </div>
</template>
```

---

### 七、SEO 优化

Nuxt 3 提供强大的 SEO 支持。

```vue
<!-- 页面级 Head 管理 -->
<script setup>
useHead({
  title: '我的页面',
  meta: [
    { name: 'description', content: '页面描述' },
    { property: 'og:title', content: '社交分享标题' },
    { property: 'og:image', content: 'https://example.com/image.jpg' }
  ],
  link: [
    { rel: 'canonical', href: 'https://example.com/page' }
  ]
})

useSeoMeta({
  title: '我的页面',
  description: '页面描述',
  ogTitle: '社交分享标题',
  ogDescription: '社交分享描述'
})
</script>
```

**SEO 效果对比**：

| 指标 | 纯 CSR | 全量 SSR | 混合渲染 |
|------|--------|----------|----------|
| 首屏可读时间 | 2.8s | 0.9s | 0.95s |
| Googlebot 索引率 | 42% | 98% | 96% |
| 首屏 JS 体积 | 1.2MB | 2.1MB | 1.4MB |



---

### 八、本节总结

| 概念 | 要点 |
|------|------|
| **SSR** | 服务端生成 HTML，首屏快、SEO 好 |
| **Nuxt 3** | Vue 3 全栈框架，支持多种渲染模式 |
| **混合渲染** | 按路由配置 SSR/SSG/ISR/CSR，最务实 |
| **Hydration** | 客户端接管静态 HTML，绑定交互 |
| **Hydration Mismatch** | 服务端与客户端 DOM 不一致，需避免 |
| **懒加载 Hydration** | 延迟非关键组件的 Hydration，提升性能 |
| **SEO** | `useHead`/`useSeoMeta` 管理页面元信息 |

> 💡 **核心思想**：SSR 不是银弹，应根据页面特性选择渲染策略。营销页用 SSG，动态内容用 SSR，仪表盘用 CSR，通过混合渲染实现性能与 SEO 的最佳平衡。

---

**下一节预告**：第18节（最后一节）将讲解 **实战项目整合**，综合运用 Vue 3 + Vite + Pinia + Router + TypeScript 构建完整项目架构。

