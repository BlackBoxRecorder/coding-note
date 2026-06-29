---
title: 计算属性与侦听器
---

## 🎯 第4节：计算属性与侦听器

Vue 3 中，`computed`、`watch` 和 `watchEffect` 是响应式系统的"左膀右臂"，分别负责**派生计算**、**精确侦听**和**自动追踪**。理解它们的区别和使用场景是写出高效 Vue 代码的关键。

---

### 一、计算属性 `computed`

#### 1. 基本用法

`computed` 用于**基于现有响应式数据派生新数据**，并自动缓存结果，只有依赖变化时才重新计算。

```vue
<script setup>
import { ref, computed } from 'vue'

const quantity = ref(2)
const price = ref(100)

// 只读计算属性
const totalPrice = computed(() => {
  return quantity.value * price.value
})

// 修改 quantity 或 price，totalPrice 自动更新
quantity.value = 3  // totalPrice 变为 300
</script>

<template>
  <p>数量: {{ quantity }}</p>
  <p>单价: {{ price }}</p>
  <p>总价: {{ totalPrice }}</p>
</template>
```

#### 2. 可写计算属性（getter + setter）

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

// 可写计算属性
const fullName = computed({
  get() {
    return firstName.value + ' ' + lastName.value
  },
  set(newValue) {
    const parts = newValue.split(' ')
    firstName.value = parts[0]
    lastName.value = parts[1]
  }
})

// 修改 fullName 会自动更新 firstName 和 lastName
fullName.value = '李 四'  // firstName='李', lastName='四'
</script>
```

#### 3. 缓存机制：`computed` vs `方法`

| 特性 | `computed` | 普通方法 |
|------|-----------|----------|
| **缓存** | ✅ 依赖不变时返回缓存值 | ❌ 每次调用都重新执行 |
| **适用场景** | 派生数据、需要缓存的计算 | 每次都需要重新计算 |
| **性能** | 高（避免重复计算） | 低（重复计算） |

```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)

// ❌ 不推荐：方法每次调用都重新计算
function expensiveCalculation() {
  console.log('方法被调用')
  return count.value * 2
}

// ✅ 推荐：computed 只在依赖变化时计算
const doubled = computed(() => {
  console.log('computed 重新计算')
  return count.value * 2
})
</script>

<template>
  <!-- 每次渲染都会调用方法 -->
  <p>{{ expensiveCalculation() }}</p>
  <p>{{ expensiveCalculation() }}</p>

  <!-- 依赖不变时返回缓存值 -->
  <p>{{ doubled }}</p>
  <p>{{ doubled }}</p>
</template>
```



---

### 二、侦听器 `watch`

`watch` 用于**侦听特定响应式数据的变化**，并在变化时执行副作用（如发送请求、操作 DOM、同步数据等）。

#### 1. 基本用法

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

// 侦听单个 ref
watch(count, (newValue, oldValue) => {
  console.log(`count 从 ${oldValue} 变为 ${newValue}`)
})

// 默认懒侦听：首次进入页面不会执行
</script>

<template>
  <button @click="count++">Count: {{ count }}</button>
</template>
```

#### 2. 侦听多个数据源

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)
const name = ref('Vue')

// 侦听多个 ref
watch([count, name], ([newCount, newName], [oldCount, oldName]) => {
  console.log(`count: ${oldCount} → ${newCount}`)
  console.log(`name: ${oldName} → ${newName}`)
})
</script>
```

#### 3. 侦听 `reactive` 对象

```vue
<script setup>
import { reactive, watch } from 'vue'

const user = reactive({
  name: '张三',
  age: 25,
  profile: { city: '北京' }
})

// 侦听整个 reactive 对象（隐式深度侦听）
watch(user, (newValue, oldValue) => {
  console.log('user 变化了')
  // ⚠️ 注意：newValue === oldValue（因为是同一个对象引用）
})

// 侦听单个属性（使用 getter 函数）
watch(() => user.name, (newValue, oldValue) => {
  console.log(`name: ${oldValue} → ${newValue}`)
})

// 侦听嵌套对象属性（需开启 deep）
watch(() => user.profile, (newValue, oldValue) => {
  console.log('profile 变化了')
}, { deep: true })
</script>
```



#### 4. `watch` 配置选项

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `immediate` | `boolean` | `false` | 是否在创建时立即执行一次回调 |
| `deep` | `boolean` | `false` | 是否深度侦听对象属性 |
| `flush` | `'pre' \| 'post' \| 'sync'` | `'pre'` | 回调执行时机 |

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)
const msgRef = ref(null)

// immediate: 创建时立即执行
watch(count, (newValue, oldValue) => {
  console.log('立即执行 + 变化时执行')
}, { immediate: true })

// flush: 'post' - 在组件更新后执行（可获取最新 DOM）
watch(count, () => {
  console.log('DOM 内容:', msgRef.value?.innerText)
}, { flush: 'post' })

// flush: 'sync' - 同步触发（谨慎使用，可能影响性能）
watch(count, () => {
  console.log('同步执行')
}, { flush: 'sync' })
</script>
```



#### 5. 停止侦听

`watch` 返回一个停止函数，可在不需要时手动停止：

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

const stopWatch = watch(count, (newValue) => {
  console.log('count:', newValue)
  if (newValue >= 5) {
    stopWatch()  // 当 count >= 5 时停止侦听
    console.log('侦听器已停止')
  }
})
</script>
```

---

### 三、自动追踪侦听器 `watchEffect`

`watchEffect` 是 Vue 3 新增的 API，它会**自动追踪回调函数中用到的所有响应式依赖**，无需手动指定侦听源。

#### 1. 基本用法

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const count = ref(0)
const name = ref('Vue')

// 自动追踪 count 和 name
watchEffect(() => {
  console.log(`count: ${count.value}, name: ${name.value}`)
})
// 首次立即执行，输出: count: 0, name: Vue
// 修改 count 或 name 都会重新执行
</script>
```

#### 2. 清除副作用

`watchEffect` 支持返回清理函数，在重新执行前或停止时调用：

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const id = ref(1)

watchEffect(async (onCleanup) => {
  const { response, cancel } = await fetchUser(id.value)

  // 注册清理函数：id 变化时取消之前的请求
  onCleanup(() => {
    cancel()
  })

  const data = await response
  console.log('用户数据:', data)
})
</script>
```



---

### 四、`watch` vs `watchEffect` 核心对比

| 特性 | `watch` | `watchEffect` |
|------|---------|---------------|
| **依赖追踪** | 手动指定数据源 | 自动追踪回调中的响应式依赖 |
| **初始执行** | 懒执行（默认） | 立即执行 |
| **获取旧值** | ✅ `newValue`, `oldValue` | ❌ 无法获取旧值 |
| **控制粒度** | 高（精确控制侦听哪些数据） | 低（自动追踪所有用到的数据） |
| **适用场景** | 需要新旧值比较、精确控制 | 自动追踪、副作用清理 |
| **代码简洁度** | 需要声明数据源 | 更简洁 |



**类比**：`watch` 像**手动挡汽车**，你需要明确指定观察什么；`watchEffect` 像**自动挡汽车**，它会自动追踪所有用到的响应式数据。

#### 实战对比示例

```vue
<script setup>
import { ref, watch, watchEffect } from 'vue'

const count = ref(0)
const name = ref('Vue')

// === watch 写法 ===
watch([count, name], ([newCount, newName], [oldCount, oldName]) => {
  console.log('watch:', newCount, newName)
}, { immediate: true })

// === watchEffect 等价写法 ===
watchEffect(() => {
  console.log('watchEffect:', count.value, name.value)
})
</script>
```

---

### 五、`computed` vs `watch`：如何选择？

这是 Vue 开发中最常见的困惑之一。记住这个**黄金法则**：

> **能用 `computed` 的地方，不要用 `watch`！**

| 场景 | 推荐 | 原因 |
|------|------|------|
| 派生新数据（基于现有数据计算） | `computed` | 自动缓存、声明式、无副作用 |
| 数据变化时执行副作用（发送请求、操作 DOM） | `watch` / `watchEffect` | 专门用于副作用 |
| 需要新旧值比较 | `watch` | 提供 `oldValue` |
| 需要自动追踪多个依赖 | `watchEffect` | 无需手动声明 |

#### ❌ 错误：用 `watch` 替代 `computed`

```vue
<script setup>
import { ref, watch } from 'vue'

const firstName = ref('张')
const lastName = ref('三')
const fullName = ref('')

// ❌ 错误：用 watch 计算派生数据
watch([firstName, lastName], ([f, l]) => {
  fullName.value = f + ' ' + l
}, { immediate: true })
</script>
```

#### ✅ 正确：用 `computed`

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

// ✅ 正确：computed 自动缓存、更简洁
const fullName = computed(() => firstName.value + ' ' + lastName.value)
</script>
```



---

### 六、高级技巧

#### 1. `watch` 的 `flush` 与 DOM 更新

```vue
<script setup>
import { ref, watch, watchEffect, nextTick } from 'vue'

const message = ref('Hello')
const msgRef = ref(null)

// 默认 flush: 'pre' - 回调在组件更新前执行
watch(message, () => {
  console.log('pre:', msgRef.value?.innerText)  // "Hello"（旧值）
})

// flush: 'post' - 回调在组件更新后执行
watch(message, () => {
  console.log('post:', msgRef.value?.innerText)  // "World"（新值）
}, { flush: 'post' })

// watchEffect 同理
watchEffect(() => {
  console.log('effect:', msgRef.value?.innerText)
}, { flush: 'post' })
</script>

<template>
  <p ref="msgRef">{{ message }}</p>
  <button @click="message = 'World'">修改</button>
</template>
```



#### 2. 侦听器中的异步操作

```vue
<script setup>
import { ref, watch } from 'vue'

const searchQuery = ref('')
const results = ref([])

// 防抖搜索
let timeout = null
watch(searchQuery, (newQuery) => {
  clearTimeout(timeout)
  timeout = setTimeout(async () => {
    if (newQuery.trim()) {
      results.value = await fetchSearchResults(newQuery)
    } else {
      results.value = []
    }
  }, 300)
})
</script>
```

---

### 七、本节总结

| API | 核心作用 | 自动追踪依赖 | 获取旧值 | 缓存 | 适用场景 |
|-----|----------|-------------|---------|------|----------|
| `computed` | 派生新数据 | ✅ | ❌ | ✅ | 基于现有数据计算新值 |
| `watch` | 侦听变化执行副作用 | ❌（手动指定） | ✅ | ❌ | 精确控制、需要旧值 |
| `watchEffect` | 自动追踪执行副作用 | ✅ | ❌ | ❌ | 自动追踪、副作用清理 |

> 💡 **核心思想**：`computed` 用于**计算**，`watch`/`watchEffect` 用于**侦听**。优先使用 `computed`，需要副作用时才用 `watch`。

---

