---
title: Pinia 状态管理
---

## 🎯 第10节：Pinia 状态管理

Pinia 是 Vue 官方推荐的轻量级状态管理库，作为 Vuex 的继任者，它提供了更简洁的 API、更好的 TypeScript 支持和组合式 API 原生集成。

---

### 一、Pinia vs Vuex：核心区别

| 特性 | Vuex | Pinia |
|------|------|-------|
| **API 风格** | 选项式 API | 同时支持选项式和组合式 API |
| **Mutations** | 必须，用于同步修改 | ❌ 已移除，直接修改或通过 Action |
| **Actions** | 支持异步 | 同时支持同步和异步 |
| **Modules** | 需要手动命名空间 | 每个 Store 天然独立，无需 Module |
| **TypeScript** | 需要复杂类型包装 | 原生类型推导 |
| **体积** | 较大 | 更轻量（~1KB） |



---

### 二、安装与注册

```bash
npm install pinia
```

```javascript
// main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
const pinia = createPinia()

app.use(pinia)
app.mount('#app')
```

---

### 三、定义 Store：`defineStore`

Store 是保存状态和业务逻辑的实例，用 `defineStore()` 定义，返回一个以 `use` 开头的函数。

#### 1. Option Store（选项式）

与 Vue 的 Options API 类似，使用 `state`、`getters`、`actions`：

```javascript
// stores/counter.js
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  // state: 数据
  state: () => ({
    count: 0,
    name: 'Pinia'
  }),

  // getters: 计算属性
  getters: {
    doubleCount: (state) => state.count * 2,

    // 使用 this 访问其他 getter
    doublePlusOne() {
      return this.doubleCount + 1
    }
  },

  // actions: 方法（同步 + 异步）
  actions: {
    increment() {
      this.count++
    },

    async fetchUser() {
      const res = await fetch('/api/user')
      this.name = (await res.json()).name
    }
  }
})
```

#### 2. Setup Store（组合式，推荐）

与 Vue 的 `<script setup>` 风格一致，使用 `ref`、`computed`、`function`：

```javascript
// stores/counter.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  // state → ref
  const count = ref(0)
  const name = ref('Pinia')

  // getters → computed
  const doubleCount = computed(() => count.value * 2)
  const doublePlusOne = computed(() => doubleCount.value + 1)

  // actions → function
  function increment() {
    count.value++
  }

  async function fetchUser() {
    const res = await fetch('/api/user')
    name.value = (await res.json()).name
  }

  // 返回要暴露的属性和方法
  return { count, name, doubleCount, doublePlusOne, increment, fetchUser }
})
```



---

### 四、在组件中使用 Store

```vue
<script setup>
import { useCounterStore } from '@/stores/counter'
import { storeToRefs } from 'pinia'

const counter = useCounterStore()

// ❌ 直接解构会失去响应性
// const { count, doubleCount } = counter

// ✅ 使用 storeToRefs 保持响应性
const { count, doubleCount } = storeToRefs(counter)

// 方法可以直接解构
const { increment } = counter
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <p>Double: {{ doubleCount }}</p>
    <button @click="increment">+1</button>
    <button @click="counter.increment">+1（直接调用）</button>
  </div>
</template>
```

> `storeToRefs` 的作用类似于 `toRefs`，但只提取 state 和 getters，跳过 actions。

---

### 五、修改 State 的四种方式

```javascript
const counter = useCounterStore()

// 1. 直接修改（最简单）
counter.count++

// 2. 批量修改：$patch（对象形式）
counter.$patch({
  count: counter.count + 1,
  name: 'Updated'
})

// 3. 批量修改：$patch（函数形式，推荐用于集合操作）
counter.$patch((state) => {
  state.count++
  state.name = 'Updated'
})

// 4. 通过 Action 修改（推荐用于复杂逻辑）
counter.increment()
```

> `$patch` 的优势：一次修改多个属性只触发一次订阅，且对数组/对象操作更方便。

---

### 六、订阅 State 变化

```javascript
const counter = useCounterStore()

// 订阅 state 变化（类似 watch）
counter.$subscribe((mutation, state) => {
  console.log('mutation type:', mutation.type)  // 'direct' | 'patch object' | 'patch function'
  console.log('mutation storeId:', mutation.storeId)
  console.log('new state:', state)

  // 可在此持久化到 localStorage
  localStorage.setItem('counter', JSON.stringify(state))
})

// 订阅 action 执行
counter.$onAction(({ name, store, args, after, onError }) => {
  console.log(`Action "${name}" 开始执行，参数:`, args)

  after((result) => {
    console.log(`Action "${name}" 成功，结果:`, result)
  })

  onError((error) => {
    console.log(`Action "${name}" 失败:`, error)
  })
})
```

> `$subscribe` 在 `patch` 后只触发一次，比普通 `watch` 更高效。

---

### 七、Store 间相互调用

```javascript
// stores/user.js
import { defineStore } from 'pinia'
import { useCartStore } from './cart'

export const useUserStore = defineStore('user', () => {
  const cart = useCartStore()  // 在函数内部调用其他 store

  async function checkout() {
    if (cart.items.length === 0) return
    // 调用其他 store 的 action
    await cart.submitOrder()
    // ...
  }

  return { checkout }
})
```

---

### 八、持久化插件

页面刷新后 Pinia 的 state 会丢失，使用 `pinia-plugin-persistedstate` 实现持久化。

```bash
npm install pinia-plugin-persistedstate
```

```javascript
// main.js
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
```

```javascript
// stores/user.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useUserStore = defineStore(
  'user',
  () => {
    const token = ref('')
    const userInfo = ref(null)

    function login(userData) {
      token.value = userData.token
      userInfo.value = userData
    }

    return { token, userInfo, login }
  },
  {
    persist: true  // 启用持久化（默认 localStorage）
  }
)
```

**高级配置**：

```javascript
{
  persist: {
    storage: sessionStorage,        // 使用 sessionStorage
    paths: ['token'],               // 只持久化指定字段
    beforeRestore: (context) => {    // 恢复前钩子
      console.log('恢复前:', context)
    },
    afterRestore: (context) => {     // 恢复后钩子
      console.log('恢复后:', context)
    }
  }
}
```

> ⚠️ **安全提醒**：localStorage 中的数据不是私密的，不要存储敏感信息（如密码）。

---

### 九、项目目录结构

```
src/
├── stores/              # Pinia Store 目录
│   ├── index.js         # 统一导出
│   ├── counter.js       # 计数器 store
│   ├── user.js          # 用户 store
│   └── cart.js          # 购物车 store
├── components/
└── views/
```

```javascript
// stores/index.js
export { useCounterStore } from './counter'
export { useUserStore } from './user'
export { useCartStore } from './cart'
```

---

### 十、本节总结

| 概念 | 要点 |
|------|------|
| **Store** | 用 `defineStore()` 定义，返回 `useXxxStore` 函数 |
| **Option Store** | `state`/`getters`/`actions`，类似 Options API |
| **Setup Store** | `ref`/`computed`/`function`，推荐写法 |
| **storeToRefs** | 解构 state 和 getters 时保持响应性 |
| **$patch** | 批量修改 state，只触发一次更新 |
| **$subscribe** | 订阅 state 变化，适合持久化 |
| **持久化** | `pinia-plugin-persistedstate` 插件 |

> 💡 **核心思想**：Pinia 的设计哲学是"简单即美"。没有 Mutation、没有 Module 嵌套，每个 Store 都是独立的、自包含的状态单元，与 Vue 3 的组合式 API 天然契合。

---

**下一节预告**：第11节将讲解 **TypeScript 集成**，包括类型推断、Props 类型定义、泛型组件和类型安全最佳实践。

