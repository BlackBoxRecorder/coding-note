---
title: 实战项目整合
---

## 🎯 第18节（收官）：实战项目整合

本节将综合运用前面 17 节的知识，构建一个**生产级 Vue 3 项目架构**，涵盖目录结构、工程化配置、代码规范和部署流程。

---

### 一、推荐目录结构

```
my-vue-app/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions CI/CD
├── public/                     # 静态资源（不经过构建）
├── src/
│   ├── api/                    # API 请求层
│   │   ├── user.ts
│   │   ├── product.ts
│   │   └── index.ts            # 统一导出
│   │
│   ├── assets/                 # 样式、图片等资源
│   │   ├── images/
│   │   └── styles/
│   │       ├── variables.scss  # SCSS 变量
│   │       ├── mixins.scss     # SCSS 混入
│   │       └── global.scss     # 全局样式
│   │
│   ├── components/             # 公共组件
│   │   ├── base/               # 基础组件（Button、Input 等）
│   │   ├── business/           # 业务组件（UserCard 等）
│   │   └── layout/             # 布局组件（Header、Sidebar）
│   │
│   ├── composables/            # 组合式函数
│   │   ├── useAuth.ts
│   │   ├── useWindowSize.ts
│   │   └── useIntersectionObserver.ts
│   │
│   ├── directives/             # 自定义指令
│   │   ├── vLazyLoad.ts
│   │   └── vPermission.ts
│   │
│   ├── layouts/                # 页面布局
│   │   ├── AdminLayout.vue
│   │   └── BlankLayout.vue
│   │
│   ├── router/                 # 路由配置
│   │   ├── index.ts
│   │   ├── guards.ts           # 导航守卫
│   │   └── routes/
│   │       ├── auth.ts
│   │       ├── admin.ts
│   │       └── public.ts
│   │
│   ├── stores/                 # Pinia Store
│   │   ├── auth.ts
│   │   ├── cart.ts
│   │   ├── ui.ts
│   │   └── product.ts
│   │
│   ├── types/                  # TypeScript 类型定义
│   │   ├── global.d.ts         # 全局类型
│   │   ├── api.ts              # API 接口类型
│   │   ├── router.d.ts         # 路由元信息类型
│   │   └── env.d.ts            # 环境变量类型
│   │
│   ├── utils/                  # 工具函数
│   │   ├── request.ts          # Axios 封装
│   │   ├── storage.ts          # localStorage 封装
│   │   ├── format.ts           # 格式化工具
│   │   └── env.ts              # 环境变量读取
│   │
│   ├── views/                  # 页面组件
│   │   ├── auth/
│   │   │   ├── LoginView.vue
│   │   │   └── RegisterView.vue
│   │   ├── dashboard/
│   │   │   └── DashboardView.vue
│   │   └── error/
│   │       ├── 403View.vue
│   │       └── 404View.vue
│   │
│   ├── App.vue                 # 根组件
│   ├── main.ts                 # 入口文件
│   ├── auto-imports.d.ts       # 自动导入类型（自动生成）
│   └── components.d.ts         # 组件自动注册类型（自动生成）
│
├── .env                        # 环境变量
├── .env.development
├── .env.production
├── .eslintrc.cjs
├── .prettierrc
├── commitlint.config.js
├── docker-compose.yml
├── Dockerfile
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── vitest.config.ts
```



---

### 二、完整 Vite 配置

```typescript
// vite.config.ts
import { defineConfig, loadEnv } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueJsx from '@vitejs/plugin-vue-jsx'
import { resolve } from 'path'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    plugins: [
      vue(),
      vueJsx(),
      AutoImport({
        imports: ['vue', 'vue-router', 'pinia', '@vueuse/core'],
        dts: 'src/auto-imports.d.ts',
        dirs: ['src/composables', 'src/stores', 'src/utils'],
        eslintrc: { enabled: true, filepath: './.eslintrc-auto-import.json' }
      }),
      Components({
        resolvers: [ElementPlusResolver()],
        dts: 'src/components.d.ts'
      })
    ],

    resolve: {
      alias: {
        '@': resolve(__dirname, 'src'),
        '@components': resolve(__dirname, 'src/components'),
        '@views': resolve(__dirname, 'src/views'),
        '@stores': resolve(__dirname, 'src/stores'),
        '@utils': resolve(__dirname, 'src/utils'),
        '@api': resolve(__dirname, 'src/api'),
        '@types': resolve(__dirname, 'src/types')
      }
    },

    server: {
      port: 5173,
      open: true,
      proxy: {
        '/api': {
          target: env.VITE_API_BASE_URL || 'http://localhost:3000',
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, '')
        }
      }
    },

    build: {
      target: 'es2015',
      outDir: 'dist',
      minify: 'esbuild',
      sourcemap: mode === 'development',
      rollupOptions: {
        output: {
          manualChunks: {
            'vue-vendor': ['vue', 'vue-router', 'pinia'],
            'ui-vendor': ['element-plus'],
            'chart-vendor': ['echarts']
          },
          chunkFileNames: 'assets/js/[name]-[hash].js',
          entryFileNames: 'assets/js/[name]-[hash].js',
          assetFileNames: 'assets/[ext]/[name]-[hash].[ext]'
        }
      },
      chunkSizeWarningLimit: 600
    },

    css: {
      preprocessorOptions: {
        scss: {
          additionalData: `
            @use "@/styles/variables.scss" as *;
            @use "@/styles/mixins.scss" as *;
          `
        }
      }
    },

    optimizeDeps: {
      include: ['vue', 'vue-router', 'pinia', 'axios', 'dayjs']
    }
  }
})
```



---

### 三、TypeScript 严格配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@views/*": ["src/views/*"],
      "@stores/*": ["src/stores/*"],
      "@utils/*": ["src/utils/*"],
      "@api/*": ["src/api/*"],
      "@types/*": ["src/types/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.d.ts", "src/**/*.tsx", "src/**/*.vue"],
  "exclude": ["node_modules", "dist"]
}
```



---

### 四、API 请求层封装

```typescript
// src/utils/request.ts
import axios, { AxiosError, AxiosInstance, AxiosRequestConfig } from 'axios'
import { useAuthStore } from '@/stores/auth'

const request: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000
})

// 请求拦截器
request.interceptors.request.use(
  (config) => {
    const authStore = useAuthStore()
    if (authStore.token) {
      config.headers.Authorization = `Bearer ${authStore.token}`
    }
    return config
  },
  (error) => Promise.reject(error)
)

// 响应拦截器
request.interceptors.response.use(
  (response) => response.data,
  (error: AxiosError) => {
    if (error.response?.status === 401) {
      const authStore = useAuthStore()
      authStore.logout()
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default request
```

```typescript
// src/api/user.ts
import request from '@/utils/request'
import type { ApiResponse, UserInfo, LoginRequest, LoginResponse } from '@/types/api'

export const userAPI = {
  login: (data: LoginRequest) =>
    request.post<ApiResponse<LoginResponse>>('/auth/login', data),

  getUserInfo: (id: number) =>
    request.get<ApiResponse<UserInfo>>(`/users/${id}`),

  updateUser: (id: number, data: Partial<UserInfo>) =>
    request.patch<ApiResponse<UserInfo>>(`/users/${id}`, data),

  getUserList: (params: { page: number; pageSize: number }) =>
    request.get<ApiResponse<PageResult<UserInfo>>>('/users', { params })
}
```



---

### 五、路由守卫与权限控制

```typescript
// src/router/guards.ts
import type { NavigationGuardNext, RouteLocationNormalized } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const whiteList = ['/login', '/register', '/404']

export function setupRouterGuards(router: any) {
  router.beforeEach((to: RouteLocationNormalized, from: RouteLocationNormalized, next: NavigationGuardNext) => {
    const authStore = useAuthStore()
    const token = authStore.token

    if (token) {
      if (to.path === '/login') {
        next({ path: '/' })
      } else {
        // 检查路由权限
        if (to.meta.roles && !to.meta.roles.includes(authStore.userRole)) {
          next({ path: '/403' })
        } else {
          next()
        }
      }
    } else {
      if (whiteList.includes(to.path)) {
        next()
      } else {
        next({ path: '/login', query: { redirect: to.fullPath } })
      }
    }
  })
}
```

---

### 六、GitHub Actions CI/CD

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  quality:
    name: Code Quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run type-check
      - run: npm run lint

  build:
    name: Build
    needs: quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  deploy:
    name: Deploy
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - name: Deploy to server
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          source: "dist/*"
          target: "/var/www/myapp"
          rm: true
      - name: Reload Nginx
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: nginx -s reload
```



---

### 七、Nginx 部署配置

```nginx
# /etc/nginx/sites-available/myapp.conf
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/myapp/dist;
    index index.html;

    # Gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;
    gzip_min_length 1024;

    # 静态资源长期缓存
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # HTML 不缓存
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Vue Router history 模式
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 反向代理
    location /api/ {
        proxy_pass http://localhost:3000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```



---

### 八、Vue 3 知识体系全景图

```
┌─────────────────────────────────────────────────────────────┐
│                     Vue 3 完整知识体系                        │
├─────────────────────────────────────────────────────────────┤
│  基础层                                                        │
│  ├── 模板语法（插值、指令、事件、双向绑定）                      │
│  ├── 响应式系统（ref、reactive、computed、watch）              │
│  └── 组件基础（Props、Emits、Slots、Expose）                   │
├─────────────────────────────────────────────────────────────┤
│  进阶层                                                        │
│  ├── Composition API（setup、生命周期、Composables）            │
│  ├── 组件进阶（动态组件、异步组件、Teleport、Suspense）         │
│  └── 渲染机制（虚拟 DOM、Diff、渲染函数、JSX）                 │
├─────────────────────────────────────────────────────────────┤
│  生态层                                                        │
│  ├── Vue Router 4（路由、守卫、懒加载、动态路由）                │
│  ├── Pinia（Store、State、Getter、Action、持久化）             │
│  └── TypeScript（类型推断、Props 类型、泛型组件）               │
├─────────────────────────────────────────────────────────────┤
│  工程化层                                                      │
│  ├── Vite（配置、别名、代理、构建优化）                         │
│  ├── 性能优化（v-memo、shallowRef、虚拟列表、懒加载）           │
│  ├── 测试调试（Vitest、Vue Test Utils、DevTools）              │
│  └── 自定义扩展（自定义指令、插件开发）                         │
├─────────────────────────────────────────────────────────────┤
│  部署层                                                        │
│  ├── SSR / Nuxt 3（服务端渲染、SEO、Hydration）               │
│  └── 部署（Nginx、Docker、CI/CD）                             │
└─────────────────────────────────────────────────────────────┘
```



---

### 九、学习路径建议

| 阶段 | 目标 | 时间 |
|------|------|------|
| **入门** | 掌握模板语法、响应式、组件基础 | 1-2 周 |
| **进阶** | 熟练使用 Composition API、路由、状态管理 | 2-3 周 |
| **实战** | 独立完成一个完整项目 | 2-4 周 |
| **深入** | 理解渲染机制、自定义扩展、性能优化 | 持续学习 |

---

### 十、推荐学习资源

| 资源 | 链接 |
|------|------|
| Vue 官方文档 | https://vuejs.org/ |
| Vue Router 文档 | https://router.vuejs.org/ |
| Pinia 文档 | https://pinia.vuejs.org/ |
| VueUse | https://vueuse.org/ |
| Vite 文档 | https://vitejs.dev/ |
| Nuxt 文档 | https://nuxt.com/ |

---

## 🎉 恭喜完成 Vue 3 系统学习！

你已经完成了 **18 节 Vue 3 框架的系统学习**，从基础语法到工程化部署，涵盖了 Vue 3 生态的方方面面。

**下一步建议**：
1. **动手实践**：用所学知识完成一个真实项目（如博客系统、后台管理、电商前台）
2. **阅读源码**：深入理解 Vue 3 的响应式系统和编译器原理
3. **关注生态**：Vue 3.6+ 的 Vapor Mode 等新技术方向
4. **参与社区**：在 GitHub、Discord 参与 Vue 社区讨论

