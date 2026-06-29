---
title: 组合式函数 Composables
---

## 🎯 第7节：组合式函数 Composables

Composables 是 Vue 3 Composition API 的灵魂，它们是**封装和复用有状态逻辑**的函数。通过 Composables，我们可以将组件中的逻辑提取为可复用的独立单元，实现"逻辑复用"而非"UI 复用"。

---

### 一、什么是 Composable？

Composable 是一个**利用 Vue Composition API 封装有状态逻辑的函数**。任何使用响应式 API（`ref`、`reactive`、`computed`、`watch` 等）的代码都可以提取为 Composable。

**核心特征**：
- 函数名以 `use` 开头（命名约定）
- 内部使用 Vue 响应式 API
- 返回包含响应式状态和方法的对象
- 可调用其他 Composables（嵌套组合）

---

### 二、从组件到 Composable：提取逻辑

#### 原始组件中的逻辑

```vue
<!-- MouseTracker.vue -->
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const x = ref(0)
const y = ref(0)

function update(event) {
  x.value = event.pageX
  y.value = event.pageY
}

onMounted(() => window.addEventListener('mousemove', update))
onUnmounted(() => window.removeEventListener('mousemove', update))
</script>

<template>
  Mouse position: {{ x }}, {{ y }}
</template>
```

#### 提取为 Composable

```javascript
// composables/useMouse.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(event) {
    x.value = event.pageX
    y.value = event.pageY
  }

  // 生命周期钩子自动绑定到调用该 composable 的组件
  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}
```

#### 在组件中使用

```vue
<!-- MouseTracker.vue -->
<script setup>
import { useMouse } from './composables/useMouse.js'

const { x, y } = useMouse()
</script>

<template>
  Mouse position: {{ x }}, {{ y }}
</template>
```

> 💡 每个组件实例调用 `useMouse()` 都会创建独立的 `x` 和 `y` 状态，互不干扰。

---

### 三、Composables 嵌套：组合的力量

Composables 可以调用其他 Composables，形成**组合式逻辑链**。这是 Composition API 命名的由来。

```javascript
// composables/useEventListener.js
import { onMounted, onUnmounted } from 'vue'

export function useEventListener(target, event, callback) {
  onMounted(() => target.addEventListener(event, callback))
  onUnmounted(() => target.removeEventListener(event, callback))
}
```

```javascript
// composables/useMouse.js（重构后）
import { ref } from 'vue'
import { useEventListener } from './useEventListener'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  useEventListener(window, 'mousemove', (event) => {
    x.value = event.pageX
    y.value = event.pageY
  })

  return { x, y }
}
```

---

### 四、实战：useFetch Composable

数据获取是最常见的 Composable 场景。下面是一个支持响应式 URL、自动重试、请求取消的 `useFetch`。

```javascript
// composables/useFetch.js
import { ref, shallowRef, watchEffect, toValue } from 'vue'

export function useFetch(url) {
  const data = shallowRef(null)
  const error = shallowRef(null)
  const isLoading = shallowRef(false)
  const isFinished = shallowRef(false)

  let controller = null

  const execute = async () => {
    // 取消之前的请求
    controller?.abort()
    controller = new AbortController()

    isLoading.value = true
    isFinished.value = false
    error.value = null
    data.value = null

    try {
      const response = await fetch(toValue(url), {
        signal: controller.signal
      })

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }

      data.value = await response.json()
    } catch (err) {
      if (err.name !== 'AbortError') {
        error.value = err
      }
    } finally {
      isLoading.value = false
      isFinished.value = true
    }
  }

  // 当 URL 变化时自动重新获取
  watchEffect(() => {
    execute()
  })

  return {
    data,
    error,
    isLoading,
    isFinished,
    execute,      // 手动重新执行
    abort: () => controller?.abort()
  }
}
```

**使用方式**：

```vue
<script setup>
import { ref } from 'vue'
import { useFetch } from './composables/useFetch.js'

const userId = ref(1)

// URL 是响应式的，userId 变化时自动重新获取
const { data: user, isLoading, error } = useFetch(
  () => `https://api.example.com/users/${userId.value}`
)

function nextUser() {
  userId.value++
}
</script>

<template>
  <div v-if="isLoading">加载中...</div>
  <div v-else-if="error">错误: {{ error.message }}</div>
  <div v-else>
    <h2>{{ user?.name }}</h2>
    <p>{{ user?.email }}</p>
    <button @click="nextUser">下一个用户</button>
  </div>
</template>
```

> `toValue()` 是 Vue 3.3+ 提供的工具，用于统一处理 `ref`、`getter` 和普通值。

---

### 五、命名规范与最佳实践

#### 1. 命名约定

| 前缀 | 用途 | 示例 |
|------|------|------|
| `use` | 标准 Composable | `useMouse`, `useFetch`, `useCounter` |
| `create` | 工厂函数（返回 Composable） | `createSharedState`, `createEventHook` |
| `on` | 事件监听 Composable | `onClickOutside`, `onKeyStroke` |
| `try` | 安全操作（静默失败） | `tryOnMounted`, `tryOnCleanup` |



#### 2. 参数设计

```javascript
// 1. 必须参数放前面
export function useCounter(initialValue = 0) { }

// 2. 可选配置用 options 对象
export function useFetch(url, options = {}) {
  const {
    method = 'GET',
    headers = {},
    immediate = true,
    timeout = 5000
  } = options
  // ...
}

// 3. 支持 ref 和 getter 作为输入
import { toValue, type MaybeRefOrGetter } from 'vue'

export function useFeature(input: MaybeRefOrGetter<string>) {
  const value = toValue(input)  // 自动解包 ref 或执行 getter
}
```



#### 3. 返回值设计

**对象返回**（推荐，支持解构且保持响应性）：

```javascript
export function useCounter(initialValue = 0) {
  const count = shallowRef(initialValue)
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = toValue(initialValue)

  return { count, increment, decrement, reset }
}

// 使用
const { count, increment } = useCounter()
```

**元组返回**（顺序重要时）：

```javascript
export function useToggle(initialValue = false) {
  const state = shallowRef(initialValue)
  const toggle = (value) => {
    state.value = value ?? !state.value
  }
  return [state, toggle]  // 元组返回
}

// 使用
const [isOpen, toggleOpen] = useToggle()
```



#### 4. 使用 `shallowRef` 优化性能

对于原始值（数字、字符串、布尔值），使用 `shallowRef` 而非 `ref`，避免不必要的深层响应式转换：

```javascript
import { shallowRef } from 'vue'

export function useCounter(initialValue = 0) {
  const count = shallowRef(initialValue)  // 原始值用 shallowRef 更高效
  // ...
}
```

---

### 六、项目目录结构

```
src/
├── components/          # UI 组件
├── composables/         # 组合式函数
│   ├── useMouse/
│   │   ├── index.ts     # 主实现
│   │   └── index.test.ts # 单元测试
│   ├── useFetch/
│   │   ├── index.ts
│   │   └── index.test.ts
│   └── index.ts         # 统一导出
├── views/               # 页面组件
├── stores/              # Pinia 状态管理
└── utils/               # 纯工具函数（无状态）
```



**统一导出**：

```typescript
// composables/index.ts
export { useMouse } from './useMouse'
export { useFetch } from './useFetch'
export type { UseMouseReturn, UseFetchOptions } from './useMouse'
```

---

### 七、常见陷阱

#### ❌ 陷阱 1：在异步函数后调用 Composable

```vue
<script setup>
// ❌ 错误：await 之后调用 composable，setup 上下文已清除
const data = await fetchData()
const { x, y } = useMouse()  // 警告：没有活跃的组件实例
</script>
```

```vue
<script setup>
// ✅ 正确：先同步调用所有 composables
const { x, y } = useMouse()
const { data } = useFetch('/api/data')
</script>
```

#### ❌ 陷阱 2：返回 `reactive` 对象导致解构丢失响应性

```javascript
// ❌ 错误：返回 reactive 对象
export function useFeature() {
  return reactive({ count: ref(0), increment: () => {} })
}

// 解构后丢失响应性
const { count } = useFeature()  // count 不再是 ref！

// ✅ 正确：返回包含 ref 的普通对象
export function useFeature() {
  const count = ref(0)
  return { count, increment: () => {} }
}

const { count } = useFeature()  // count 仍是响应式 ref
```



---

### 八、VueUse：官方推荐的 Composables 库

[VueUse](https://vueuse.org/) 是 Vue 社区维护的 Composables 集合，包含 200+ 实用函数，是 Vue 3 项目的"标准库"。

**常用 Composables**：

| Composable | 功能 |
|-----------|------|
| `useMouse` | 追踪鼠标位置 |
| `useFetch` | 数据获取 |
| `useStorage` | localStorage/sessionStorage 响应式 |
| `useClipboard` | 剪贴板操作 |
| `useFullscreen` | 全屏控制 |
| `useMediaQuery` | 响应式媒体查询 |
| `useIntersectionObserver` | 元素可见性检测 |
| `useTitle` | 动态修改页面标题 |
| `useDark` | 深色模式切换 |
| `useBluetooth` | Web Bluetooth API |

```bash
npm install @vueuse/core
```

```vue
<script setup>
import { useMouse, useClipboard, useTitle } from '@vueuse/core'

const { x, y } = useMouse()
const { text, copy, copied } = useClipboard()
const title = useTitle('Vue 3 App')
</script>
```

---

### 九、本节总结

| 概念 | 要点 |
|------|------|
| **Composable** | 封装有状态逻辑的函数，以 `use` 开头 |
| **核心优势** | 逻辑复用、代码组织、测试友好 |
| **嵌套组合** | Composables 可调用其他 Composables |
| **返回值** | 返回包含 ref 的普通对象，支持解构 |
| **参数设计** | 支持 `MaybeRefOrGetter`，使用 `toValue` 解包 |
| **VueUse** | 官方推荐的 200+ Composables 库 |

> 💡 **核心思想**：Composables 是 Vue 3 的"逻辑组件"，让代码按**功能**而非**组件**组织。当同一逻辑在多个组件中重复出现时，就该提取为 Composable。

---

**下一节预告**：第8节将讲解 **组件进阶**，包括动态组件、异步组件、Teleport 和 Suspense 等高级特性。

