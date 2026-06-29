---
title: Vue 3 系统学习大纲
---

## 📚 Vue 3 系统学习大纲（共 18 节）

### **第一阶段：基础入门**
| 节次 | 主题 | 核心内容 |
|------|------|----------|
| **第1节** | **Vue 3 概览与环境搭建** | Vue 3 新特性总览、create-vue 脚手架、Vite 构建工具、项目结构 |
| **第2节** | **模板语法与指令** | 插值表达式、v-bind、v-on、v-if/v-show、v-for、v-model、事件修饰符 |
| **第3节** | **响应式系统基础** | ref()、reactive()、.value 解包、响应式原理（Proxy vs Object.defineProperty） |
| **第4节** | **计算属性与侦听器** | computed()、watch()、watchEffect()、computed 的 getter/setter |

### **第二阶段：组件化开发**
| 节次 | 主题 | 核心内容 |
|------|------|----------|
| **第5节** | **组件基础** | 单文件组件(SFC)、Props、Emits、Slots、组件通信方式 |
| **第6节** | **Composition API 核心** | setup() 函数、script setup 语法糖、生命周期钩子（onMounted 等） |
| **第7节** | **组合式函数 Composables** | 自定义 Hooks 编写、逻辑复用最佳实践、命名规范 |
| **第8节** | **组件进阶** | 动态组件、异步组件(defineAsyncComponent)、Teleport、Suspense |

### **第三阶段：生态系统**
| 节次 | 主题 | 核心内容 |
|------|------|----------|
| **第9节** | **Vue Router 4** | 路由配置、动态路由、嵌套路由、导航守卫、编程式导航 |
| **第10节** | **Pinia 状态管理** | Store 定义、State/Getter/Action、组合式 Store、持久化插件 |
| **第11节** | **TypeScript 集成** | 类型推断、Props 类型定义、泛型组件、类型安全最佳实践 |

### **第四阶段：工程化与优化**
| 节次 | 主题 | 核心内容 |
|------|------|----------|
| **第12节** | **Vite 构建工具深入** | 配置文件、别名、代理、插件生态、生产构建优化 |
| **第13节** | **性能优化** | shallowRef/shallowReactive、v-memo、懒加载、虚拟列表、nextTick |
| **第14节** | **测试与调试** | Vue Test Utils、Vitest、Vue DevTools、调试技巧 |

### **第五阶段：高级特性与实战**
| 节次 | 主题 | 核心内容 |
|------|------|----------|
| **第15节** | **渲染机制深入** | 虚拟 DOM、Diff 算法、渲染函数(h)、JSX 支持 |
| **第16节** | **自定义指令与插件** | 自定义指令编写、插件开发、全局属性扩展 |
| **第17节** | **服务端渲染(SSR)** | Nuxt 3 简介、SSR 原理、 hydration、SEO 优化 |
| **第18节** | **实战项目整合** | 综合应用：Vue 3 + Vite + Pinia + Router + TS 完整项目架构 |

---

## 🎯 第1节：Vue 3 概览与环境搭建

### 1. Vue 3 的核心改进

Vue 3 于 2020 年 9 月正式发布，相比 Vue 2 带来了**三大核心改进**：

| 改进点 | 说明 |
|--------|------|
| **Composition API** | 全新的组合式 API，替代 Options API，让逻辑复用更灵活 |
| **性能提升** | 重写虚拟 DOM，包体积减小 41%，初始化渲染快 55%，更新快 133% |
| **TypeScript 原生支持** | 源码用 TS 重写，提供更好的类型推断和开发体验 |

其他重要特性：
- **Proxy 响应式系统**：替代 Object.defineProperty，支持 Map/Set 等新增数据结构
- **Fragment 多根节点**：组件模板可以有多个根元素
- **Teleport**：将组件渲染到 DOM 其他位置（如弹窗到 body）
- **Suspense**：异步组件加载状态处理
- **Tree-shaking**：按需引入，减少打包体积

### 2. 环境搭建：使用 create-vue

Vue 官方推荐使用 `create-vue` 脚手架创建项目（替代旧版 Vue CLI）：

```bash
# 创建项目
npm create vue@latest my-vue-app

# 进入目录
cd my-vue-app

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

创建时会提示选择功能：
- ✅ TypeScript（推荐）
- ✅ JSX Support
- ✅ Vue Router（路由）
- ✅ Pinia（状态管理）
- ✅ Vitest（单元测试）
- ✅ Cypress / Playwright（E2E 测试）
- ✅ ESLint + Prettier（代码规范）

### 3. 项目结构解析

```
my-vue-app/
├── public/              # 静态资源（不经过构建）
├── src/
│   ├── assets/          # 样式、图片等资源
│   ├── components/      # 公共组件
│   ├── App.vue          # 根组件
│   └── main.js / main.ts   # 应用入口
├── index.html           # HTML 模板
├── vite.config.js       # Vite 配置
├── package.json
└── tsconfig.json        # TypeScript 配置（如启用）
```

### 4. 应用入口 main.ts

```typescript
import { createApp } from 'vue'
import App from './App.vue'

// 创建应用实例
const app = createApp(App)

// 挂载到 DOM
app.mount('#app')
```

对比 Vue 2 的 `new Vue()`，Vue 3 使用 `createApp()` 工厂函数，每个应用都是独立的实例，避免全局配置污染。

### 5. 单文件组件(SFC) 结构

```vue
<script setup>
// 组合式 API 逻辑
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div class="hello">
    <h1>Hello Vue 3!</h1>
    <button @click="count++">Count: {{ count }}</button>
  </div>
</template>

<style scoped>
/* scoped 样式只作用于当前组件 */
.hello {
  color: #42b883;
}
</style>
```

**`<script setup>`** 是 Vue 3.2+ 引入的语法糖，让 Composition API 的代码更简洁，无需手动 `return` 变量。

---

以上就是 **第1节：Vue 3 概览与环境搭建** 的全部内容。

**下一节预告**：第2节将讲解 **模板语法与指令**，包括插值表达式、v-bind、v-on、条件渲染、列表渲染等核心语法。

