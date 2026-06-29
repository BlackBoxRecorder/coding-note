---
title: Vite 构建工具深入
---

## 🎯 第12节：Vite 构建工具深入

Vite 是 Vue 3 官方推荐的构建工具，由 Vue 作者尤雨溪开发。它利用浏览器原生 ES 模块实现极速的开发服务器启动，使用 Rollup 进行生产构建优化。

---

### 一、Vite 核心架构

Vite 的工作模式分为两个阶段：

| 阶段 | 工具 | 原理 |
|------|------|------|
| **开发模式** | 原生 ESM + esbuild | 浏览器直接请求源码，按需编译，无需打包 |
| **生产模式** | Rollup | 打包、代码分割、压缩，输出优化后的静态资源 |



---

### 二、配置文件结构

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'

export default defineConfig(({ command, mode }) => {
  // command: 'serve' | 'build'
  // mode: 'development' | 'production'

  return {
    // === 插件 ===
    plugins: [vue()],

    // === 解析配置 ===
    resolve: { /* 别名 */ },

    // === 开发服务器 ===
    server: { /* 端口、代理 */ },

    // === 构建配置 ===
    build: { /* 输出、分包 */ },

    // === CSS 配置 ===
    css: { /* 预处理器 */ },

    // === 环境变量 ===
    envPrefix: 'VITE_'
  }
})
```



---

### 三、路径别名配置

路径别名让导入路径更简洁，避免 `../../../` 地狱。

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import path from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@views': path.resolve(__dirname, './src/views'),
      '@stores': path.resolve(__dirname, './src/stores'),
      '@utils': path.resolve(__dirname, './src/utils'),
      '@assets': path.resolve(__dirname, './src/assets')
    }
  }
})
```

**同步配置 TypeScript 路径**：

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@views/*": ["src/views/*"]
    }
  }
}
```

> ⚠️ **重要**：`vite.config.ts` 和 `tsconfig.json` 中的路径别名必须同步配置，缺一不可。

---

### 四、开发服务器代理

代理配置解决开发环境的跨域问题，将前端请求转发到后端服务器。

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    port: 3000,              // 开发服务器端口
    open: true,              // 启动时自动打开浏览器
    cors: true,              // 启用 CORS

    proxy: {
      // 简单代理
      '/api': {
        target: 'http://localhost:8080',  // 后端地址
        changeOrigin: true,               // 改变请求源
        // rewrite: (path) => path.replace(/^\/api/, '')  // 重写路径
      },

      // WebSocket 代理
      '/ws': {
        target: 'ws://localhost:8080',
        ws: true
      },

      // 带路径重写
      '/dev-api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/dev-api/, '')
      }
    }
  }
})
```

**前端请求**：

```typescript
// 开发环境：/api/users → http://localhost:8080/api/users
// 生产环境：/api/users → 由 Nginx 反向代理
const res = await fetch('/api/users')
```

---

### 五、构建优化配置

#### 1. 代码分包（Code Splitting）

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    outDir: 'dist',           // 输出目录
    sourcemap: false,         // 生产环境不生成 sourcemap
    minify: 'terser',         // 压缩方式：terser | esbuild

    rollupOptions: {
      output: {
        // 手动分包策略
        manualChunks: {
          // 将大型依赖单独打包
          vue: ['vue', 'vue-router', 'pinia'],
          ui: ['element-plus'],
          charts: ['echarts']
        },

        // 或按动态规则分包
        manualChunks(id) {
          // 将 node_modules 中的依赖打包到 vendor
          if (id.includes('node_modules')) {
            return 'vendor'
          }
          // 按路由分包
          if (id.includes('/views/')) {
            return 'views'
          }
        },

        // 入口文件命名
        entryFileNames: 'js/[name]-[hash].js',
        // 代码块命名
        chunkFileNames: 'js/[name]-[hash].js',
        // 资源文件命名
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.')
          const ext = info[info.length - 1]
          if (/\.(png|jpe?g|gif|svg|webp)$/i.test(assetInfo.name)) {
            return 'img/[name]-[hash][extname]'
          }
          if (/\.(woff2?|eot|ttf|otf)$/i.test(assetInfo.name)) {
            return 'fonts/[name]-[hash][extname]'
          }
          return 'assets/[name]-[hash][extname]'
        }
      }
    },

    // 块大小警告阈值（KB）
    chunkSizeWarningLimit: 500
  }
})
```



#### 2. Gzip 压缩

```typescript
// vite.config.ts
import viteCompression from 'vite-plugin-compression'

export default defineConfig({
  plugins: [
    vue(),
    viteCompression({
      algorithm: 'gzip',       // 压缩算法
      ext: '.gz',              // 输出文件后缀
      deleteOriginFile: false  // 是否删除源文件
    })
  ]
})
```

> 生产环境还需在 Nginx 中开启 gzip 支持。

---

### 六、CSS 预处理器配置

```typescript
// vite.config.ts
export default defineConfig({
  css: {
    // 配置预处理器
    preprocessorOptions: {
      scss: {
        // 全局注入 SCSS 变量（无需在每个文件 import）
        additionalData: `@use "@/styles/variables.scss" as *;`
      },
      less: {
        math: 'strict',
        javascriptEnabled: true
      }
    },

    // CSS Modules 配置
    modules: {
      localsConvention: 'camelCase',  // 类名转换规则
      generateScopedName: '[name]_[local]_[hash:base64:5]'
    },

    // PostCSS 配置（自动在 postcss.config.js 中配置）
    postcss: './postcss.config.js'
  }
})
```

---

### 七、常用插件推荐

| 插件 | 功能 |
|------|------|
| `@vitejs/plugin-vue` | Vue 单文件组件支持 |
| `@vitejs/plugin-vue-jsx` | JSX/TSX 语法支持 |
| `vite-plugin-pwa` | PWA 支持 |
| `vite-plugin-compression` | Gzip/Brotli 压缩 |
| `unplugin-vue-components` | 按需自动导入组件 |
| `unplugin-auto-import` | 按需自动导入 API |
| `vite-plugin-svg-icons` | SVG 图标精灵 |
| `vite-plugin-mock` | Mock 数据支持 |



**自动导入配置示例**：

```typescript
// vite.config.ts
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      imports: ['vue', 'vue-router', 'pinia'],
      resolvers: [ElementPlusResolver()],
      dts: 'src/typings/auto-imports.d.ts'
    }),
    Components({
      resolvers: [ElementPlusResolver()],
      dts: 'src/typings/components.d.ts'
    })
  ]
})
```

> 配置后无需手动 `import { ref } from 'vue'`，组件也无需手动导入。

---

### 八、环境变量

Vite 使用 `.env` 文件管理环境变量，**只有以 `VITE_` 开头的变量才会暴露给客户端代码**。

```
# .env.development
VITE_API_BASE_URL=http://localhost:8080/api
VITE_APP_TITLE=Vue3 App (Dev)

# .env.production
VITE_API_BASE_URL=https://api.example.com
VITE_APP_TITLE=Vue3 App
```

```typescript
// 在代码中使用
const apiUrl = import.meta.env.VITE_API_BASE_URL
const appTitle = import.meta.env.VITE_APP_TITLE

// 类型声明（env.d.ts）
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_BASE_URL: string
  readonly VITE_APP_TITLE: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

---

### 九、本节总结

| 配置项 | 作用 |
|--------|------|
| `resolve.alias` | 路径别名，简化导入路径 |
| `server.proxy` | API 代理，解决跨域问题 |
| `build.rollupOptions` | 代码分包、资源命名策略 |
| `build.minify` | 代码压缩方式 |
| `css.preprocessorOptions` | SCSS/Less 预处理器配置 |
| `plugins` | 扩展 Vite 功能 |
| `envPrefix` | 环境变量前缀过滤 |

> 💡 **核心思想**：Vite 的配置遵循"约定优于配置"原则，大部分场景下默认配置即可工作。需要定制时，通过 `vite.config.ts` 的模块化配置实现，开发服务器和生产构建使用不同的优化策略。

---

**下一节预告**：第13节将讲解 **性能优化**，包括 `shallowRef`、`v-memo`、懒加载、虚拟列表和 `nextTick` 等优化技巧。

