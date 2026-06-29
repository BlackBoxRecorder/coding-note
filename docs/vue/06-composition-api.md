---
title: Composition API 核心
---

## 🎯 第6节：Composition API 核心

Vue 3 的 Composition API 是其最重要的特性革新，它通过 `setup` 函数和 `<script setup>` 语法糖，让组件逻辑更加灵活、可复用。本节将深入讲解其工作机制和生命周期管理。

---

### 一、Composition API 的核心优势

相比 Vue 2 的 Options API，Composition API 解决了以下问题：

| Options API 痛点 | Composition API 解决方案 |
|-----------------|------------------------|
| 逻辑分散在 data、methods、computed 中 | 按功能组织代码，逻辑内聚 |
| mixins 命名冲突、来源不明 | Composables 显式导入，命名清晰 |
| this 指向复杂，TS 类型推导困难 | 纯函数 + 本地变量，天然类型友好 |
| 大型组件难以维护 | 代码可按功能拆分为独立函数 |



---

### 二、`setup()` 函数

`setup()` 是 Composition API 的入口，在组件实例初始化时执行，**替代了 Vue 2 的 `beforeCreate` 和 `created`**。

#### 1. 基本用法

```vue
<script>
import { ref, onMounted } from 'vue'

export default {
  // 接收 props 作为第一个参数
  setup(props, context) {
    // 1. 定义响应式状态
    const count = ref(0)

    // 2. 定义方法
    function increment() {
      count.value++
    }

    // 3. 注册生命周期钩子
    onMounted(() => {
      console.log('组件已挂载')
    })

    // 4. 返回模板需要使用的数据和方法
    return {
      count,
      increment
    }
  }
}
</script>

<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

#### 2. `setup` 的参数

| 参数 | 说明 |
|------|------|
| `props` | 组件接收的 props（响应式，不可解构） |
| `context` | 上下文对象，包含 `attrs`、`slots`、`emit`、`expose` |

```javascript
setup(props, context) {
  // props 是响应式的，不能解构
  console.log(props.title)

  // context 可以解构
  const { attrs, slots, emit, expose } = context

  // 发射事件
  function handleClick() {
    emit('update', 123)
  }

  // 暴露给父组件
  expose({
    reset: () => { count.value = 0 }
  })
}
```

#### 3. `setup` 的执行时机

```
组件实例化
    ↓
setup() 执行（此时无 DOM，组件未挂载）
    ↓
模板编译
    ↓
onBeforeMount
    ↓
DOM 挂载
    ↓
onMounted
```

> ⚠️ **关键**：`setup()` 在组件挂载前执行，此时无法访问 DOM 元素。DOM 操作必须在 `onMounted` 等钩子中进行。

---

### 三、`<script setup>` 语法糖（强烈推荐）

Vue 3.2+ 引入的语法糖，让 Composition API 代码更简洁，是**现代 Vue 开发的标准写法**。

#### 1. 对比：`setup()` vs `<script setup>`

```vue
<!-- ❌ 传统 setup() 写法 -->
<script>
import { ref, onMounted } from 'vue'

export default {
  setup() {
    const count = ref(0)
    const increment = () => count.value++

    onMounted(() => console.log('mounted'))

    return { count, increment }
  }
}
</script>
```

```vue
<!-- ✅ script setup 写法（更简洁） -->
<script setup>
import { ref, onMounted } from 'vue'

// 直接定义，无需 return
const count = ref(0)
const increment = () => count.value++

onMounted(() => console.log('mounted'))
</script>

<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

#### 2. `<script setup>` 的核心特性

| 特性 | 说明 |
|------|------|
| **自动暴露** | 顶层变量/函数自动暴露给模板，无需 `return` |
| **编译器宏** | `defineProps`、`defineEmits`、`defineExpose` 等无需导入 |
| **更好的类型推断** | 对 TypeScript 支持更友好 |
| **更小的打包体积** | 编译后代码更简洁 |

#### 3. 编译器宏（无需导入）

```vue
<script setup>
// defineProps、defineEmits、defineExpose、defineOptions、defineSlots
// 这些都是编译器宏，不需要 import！

const props = defineProps({
  title: String
})

const emit = defineEmits(['update'])

defineExpose({
  reset: () => { /* ... */ }
})

defineOptions({
  name: 'MyComponent',
  inheritAttrs: false
})
</script>
```

---

### 四、生命周期钩子（Composition API 版本）

Vue 3 的生命周期钩子在组合式 API 中以 `on` 前缀的函数形式提供，**必须在 `setup` 或 `<script setup>` 中同步调用**。

#### 1. 完整生命周期对照表

| 阶段 | Options API | Composition API | 触发时机 |
|------|-------------|-----------------|----------|
| 创建 | `beforeCreate` | —（`setup` 替代） | 实例初始化 |
| 创建 | `created` | —（`setup` 替代） | 实例创建完成 |
| 挂载 | `beforeMount` | `onBeforeMount` | 挂载前，DOM 未创建 |
| 挂载 | `mounted` | `onMounted` | 挂载后，DOM 已就绪 |
| 更新 | `beforeUpdate` | `onBeforeUpdate` | 更新前，数据已变 |
| 更新 | `updated` | `onUpdated` | 更新后，DOM 已更新 |
| 卸载 | `beforeUnmount` | `onBeforeUnmount` | 卸载前，实例仍完整 |
| 卸载 | `unmounted` | `onUnmounted` | 卸载后，实例已销毁 |
| 错误 | `errorCaptured` | `onErrorCaptured` | 子组件抛出错误时 |



#### 2. 核心钩子详解

**`onMounted` — 最常用的钩子**

组件挂载到 DOM 后执行，适合进行 DOM 操作、API 请求、第三方库初始化。

```vue
<script setup>
import { ref, onMounted } from 'vue'

const chartContainer = ref(null)
const users = ref([])

onMounted(async () => {
  // 1. 获取数据
  const res = await fetch('/api/users')
  users.value = await res.json()

  // 2. 操作 DOM（此时 DOM 已就绪）
  console.log('DOM 元素:', chartContainer.value)

  // 3. 初始化第三方库
  // new Chart(chartContainer.value, { data })

  // 4. 添加全局事件监听
  window.addEventListener('resize', handleResize)
})
</script>

<template>
  <div ref="chartContainer"></div>
</template>
```

**`onUnmounted` — 资源清理**

组件卸载时执行，必须在此清理定时器、事件监听、订阅等，防止内存泄漏。

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const count = ref(0)
let timer = null
let websocket = null

onMounted(() => {
  // 启动定时器
  timer = setInterval(() => count.value++, 1000)

  // 建立 WebSocket
  websocket = new WebSocket('ws://localhost:8080')

  // 添加全局监听
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  // ❗ 必须清理所有资源
  clearInterval(timer)
  timer = null

  websocket?.close()
  websocket = null

  window.removeEventListener('resize', handleResize)
})
</script>
```

**`onBeforeUnmount` — 卸载前准备**

在组件完全销毁前执行，适合保存临时数据、停止动画等。

```vue
<script setup>
import { onBeforeUnmount } from 'vue'

onBeforeUnmount(() => {
  // 保存未提交的表单数据
  localStorage.setItem('draft', JSON.stringify(formData))

  // 停止正在播放的动画
  animation.pause()
})
</script>
```

#### 3. 生命周期执行顺序

```
父组件 setup()
    ↓
子组件 setup()
    ↓
子组件 onBeforeMount()
    ↓
父组件 onBeforeMount()
    ↓
子组件 onMounted()
    ↓
父组件 onMounted()
```

> 注意：组合式 API 的钩子按**注册顺序**执行，而选项式 API 按固定顺序执行。建议统一使用组合式 API 避免混合使用。

---

### 五、重要注意事项

#### ❌ 陷阱 1：在异步函数后调用生命周期钩子

生命周期钩子必须在 `setup` 的**同步执行阶段**注册，不能在 `await` 之后调用。

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue'

// ✅ 正确：同步注册
onMounted(() => {
  console.log('正确注册')
})

// ❌ 错误：await 之后注册
onMounted(async () => {
  await fetchData()  // await 之后 setup 上下文已清除

  onUnmounted(() => {  // 警告：没有活跃的组件实例
    console.log('错误注册')
  })
})
</script>
```

#### ❌ 陷阱 2：在 `setup` 中访问 DOM

```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputRef = ref(null)

// ❌ 错误：setup 中 DOM 还未创建
console.log(inputRef.value)  // null

onMounted(() => {
  // ✅ 正确：onMounted 中 DOM 已就绪
  console.log(inputRef.value)  // <input>
  inputRef.value.focus()
})
</script>

<template>
  <input ref="inputRef" />
</template>
```

---

### 六、组件组织：按功能而非选项

Composition API 的最大优势是**按功能组织代码**，而非按选项类型：

```vue
<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// ========== 功能 A：用户列表 ==========
const users = ref([])
const loading = ref(false)
const userCount = computed(() => users.value.length)

async function fetchUsers() {
  loading.value = true
  users.value = await fetch('/api/users').then(r => r.json())
  loading.value = false
}

// ========== 功能 B：倒计时 ==========
const seconds = ref(60)
let timer = null

function startTimer() {
  timer = setInterval(() => {
    seconds.value--
    if (seconds.value <= 0) clearInterval(timer)
  }, 1000)
}

// ========== 功能 C：窗口尺寸 ==========
const windowWidth = ref(window.innerWidth)

function handleResize() {
  windowWidth.value = window.innerWidth
}

// ========== 生命周期 ==========
onMounted(() => {
  fetchUsers()
  startTimer()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  clearInterval(timer)
  window.removeEventListener('resize', handleResize)
})
</script>
```

> 对比 Options API，所有相关逻辑分散在不同选项中；Composition API 让同一功能的代码聚集在一起，更易维护。

---

### 七、本节总结

| 概念 | 要点 |
|------|------|
| `setup()` | Composition API 入口，替代 beforeCreate/created |
| `<script setup>` | 语法糖，自动暴露、更简洁、推荐写法 |
| 编译器宏 | `defineProps`、`defineEmits` 等无需导入 |
| `onMounted` | DOM 就绪后执行，最常用的钩子 |
| `onUnmounted` | 组件卸载时清理资源，防止内存泄漏 |
| 同步注册 | 生命周期钩子必须在 setup 同步阶段调用 |

> 💡 **核心思想**：Composition API 让代码按**功能**而非**选项类型**组织，配合 `<script setup>` 语法糖，是现代 Vue 开发的标准模式。

---

**下一节预告**：第7节将讲解 **组合式函数 Composables**，学习如何编写自定义 Hooks 实现逻辑复用，以及命名规范和最佳实践。

