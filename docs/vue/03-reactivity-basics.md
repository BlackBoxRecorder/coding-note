---
title: 响应式系统基础
---

## 🎯 第3节：响应式系统基础

Vue 3 的响应式系统是其最核心的特性，相比 Vue 2 的 `Object.defineProperty`，Vue 3 使用 ES6 的 `Proxy` 对象重写，带来了更强大、更灵活的响应式能力。

---

### 一、为什么从 `Object.defineProperty` 换成 `Proxy`？

Vue 2 的响应式系统存在几个**根本性限制**：

| 限制 | Vue 2 (`Object.defineProperty`) | Vue 3 (`Proxy`) |
|------|--------------------------------|-----------------|
| **新增属性** | 无法监听，需用 `Vue.set()` | 自动监听 |
| **删除属性** | 无法监听，需用 `Vue.delete()` | 自动监听 |
| **数组索引** | 需特殊处理（重写数组方法） | 原生支持 |
| **拦截能力** | 仅 `get`/`set` | 13 种操作（`has`、`delete`、`in` 等） |
| **性能** | 递归遍历所有属性 | 懒代理（访问时才递归） |



---

### 二、Proxy 与 Reflect 基础

#### 1. Proxy 基本用法

`Proxy` 是 ES6 引入的元编程特性，可以代理对象的所有操作：

```javascript
const target = { name: 'Vue', version: 3 }

const proxy = new Proxy(target, {
  // 拦截读取操作
  get(target, key, receiver) {
    console.log('get:', key)
    return Reflect.get(target, key, receiver)
  },

  // 拦截设置操作
  set(target, key, value, receiver) {
    console.log('set:', key, '=', value)
    return Reflect.set(target, key, value, receiver)
  },

  // 拦截 in 操作符
  has(target, key) {
    console.log('has:', key)
    return Reflect.has(target, key)
  },

  // 拦截 delete 操作
  deleteProperty(target, key) {
    console.log('delete:', key)
    return Reflect.deleteProperty(target, key)
  }
})

proxy.name           // get: name → 'Vue'
proxy.version = 4    // set: version = 4 → true
'name' in proxy      // has: name → true
delete proxy.version // delete: version → true
```

#### 2. Reflect 的作用

`Reflect` 提供了一套与 Proxy 处理器对应的方法，确保 `this` 指向正确：

```javascript
const obj = {
  _value: 0,
  get value() {
    return this._value  // this 指向问题
  }
}

const proxy = new Proxy(obj, {
  get(target, key, receiver) {
    // receiver 是 proxy 本身
    // 使用 Reflect.get 确保 getter 中的 this 指向 proxy
    return Reflect.get(target, key, receiver)
  }
})
```



---

### 三、核心 API：`ref()` 与 `reactive()`

Vue 3 提供了两种创建响应式数据的方式，各有适用场景。

#### 1. `ref()` — 值的响应式引用

`ref` 用于将**任意类型**（基本类型或对象）包装成响应式引用：

```vue
<script setup>
import { ref } from 'vue'

// 基本类型
const count = ref(0)
const name = ref('Vue')

// 对象（内部会自动用 reactive 转换）
const user = ref({ name: '张三', age: 25 })

// 访问值：必须通过 .value
console.log(count.value)     // 0
count.value++                // 修改值
console.log(user.value.name) // '张三'
</script>

<template>
  <!-- 模板中自动解包，不需要 .value -->
  <p>Count: {{ count }}</p>
  <p>Name: {{ name }}</p>
  <p>User: {{ user.name }}</p>
  <button @click="count++">+1</button>
</template>
```

**`ref` 的内部原理**（简化版）：

```javascript
class RefImpl {
  constructor(value) {
    this._value = toReactive(value)  // 对象转为 reactive
    this._rawValue = value
  }

  get value() {
    trackRefValue(this)  // 收集依赖
    return this._value
  }

  set value(newVal) {
    if (hasChanged(newVal, this._rawValue)) {
      this._rawValue = newVal
      this._value = toReactive(newVal)
      triggerRefValue(this)  // 触发更新
    }
  }
}
```



#### 2. `reactive()` — 对象的响应式代理

`reactive` 用于将**对象**转换为响应式代理：

```vue
<script setup>
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  user: {
    name: '张三',
    profile: { age: 25 }
  }
})

// 直接访问属性，不需要 .value
state.count++
state.user.name = '李四'
state.user.profile.age = 26  // 嵌套对象也是响应式的
</script>

<template>
  <p>Count: {{ state.count }}</p>
  <p>Name: {{ state.user.name }}</p>
</template>
```

**`reactive` 的内部原理**（简化版）：

```javascript
const reactiveMap = new WeakMap()  // 缓存已创建的代理

function reactive(target) {
  if (!isObject(target)) return target

  // 检查是否已有代理
  if (reactiveMap.has(target)) {
    return reactiveMap.get(target)
  }

  // 创建 Proxy 代理
  const proxy = new Proxy(target, {
    get(target, key, receiver) {
      track(target, key)  // 收集依赖
      const result = Reflect.get(target, key, receiver)
      // 懒代理：只在访问时才递归
      if (isObject(result)) {
        return reactive(result)
      }
      return result
    },
    set(target, key, value, receiver) {
      const oldValue = target[key]
      const result = Reflect.set(target, key, value, receiver)
      if (oldValue !== value) {
        trigger(target, key)  // 触发更新
      }
      return result
    }
  })

  reactiveMap.set(target, proxy)
  return proxy
}
```



---

### 四、`ref` vs `reactive`：如何选择？

这是 Vue 3 中最常见的困惑之一。以下是社区的主流实践：

| 场景 | 推荐 | 原因 |
|------|------|------|
| **基本类型**（string/number/boolean） | `ref` | `reactive` 不支持基本类型 |
| **单一对象/数组** | `ref` 或 `reactive` | 两者都可以 |
| **需要重新赋值** | `ref` | `reactive` 重新赋值会失去响应性 |
| **模板引用**（`ref="xxx"`） | `ref` | `reactive` 无法重新赋值 |
| **Map/Set 等特殊对象** | `reactive` | `ref` 不会自动转换这些类型 |
| **组合式函数返回值** | `ref` | 统一 API，避免解构问题 |

**社区推荐策略**（来自 Vue 核心团队成员）：

> **Eduardo（Pinia 作者）**："我个人只在集合类型（Map、Set 等）之外使用 `reactive`，其他情况都用 `ref`。"
>
> **Daniel Roe（Nuxt 团队负责人）**："`ref` 是合理的默认行为，但对于概念上的状态单元，我会用 `reactive`。"
>
> **Markus Oberlehner**："`ref()` 可以用于**任何**场景，`reactive()` 不行。我更喜欢一致性。"



**最佳实践建议**：

```javascript
// 1. 默认使用 ref（最灵活、最一致）
const count = ref(0)
const user = ref({ name: '张三' })

// 2. 需要分组相关状态时，用 reactive
const form = reactive({
  username: '',
  password: '',
  email: ''
})

// 3. 从 reactive 解构时，用 toRefs 保持响应性
import { toRefs } from 'vue'
const { username, password } = toRefs(form)  // 解构后仍是 ref
```

---

### 五、浅层响应式：`shallowRef` 与 `shallowReactive`

当处理**大型数据结构**或**性能敏感场景**时，可以使用浅层响应式 API，只对**顶层属性**做响应式代理，嵌套对象不做递归代理。

#### 1. `shallowRef`

只对 `.value` 的**引用变化**做响应式追踪，内部属性变化不触发更新：

```javascript
import { shallowRef, triggerRef } from 'vue'

const state = shallowRef({
  count: 1,
  nested: { value: 2 }
})

// ❌ 不触发更新（内部属性变化）
state.value.count = 2
state.value.nested.value = 3

// ✅ 触发更新（引用变化）
state.value = { count: 2, nested: { value: 3 } }

// 💡 手动触发更新（修改内部属性后强制刷新）
state.value.count = 2
triggerRef(state)  // 手动触发
```

**适用场景**：
- 大型不可变数据结构（如从 API 获取的列表数据）
- 第三方库实例（ECharts、Three.js）
- 动态组件切换

```vue
<script setup>
import { shallowRef } from 'vue'
import CompA from './CompA.vue'
import CompB from './CompB.vue'

const currentComp = shallowRef(CompA)
</script>

<template>
  <button @click="currentComp = CompB">切换组件</button>
  <component :is="currentComp" />
</template>
```



#### 2. `shallowReactive`

只代理对象的**根属性**，嵌套对象不代理：

```javascript
import { shallowReactive } from 'vue'

const state = shallowReactive({
  theme: 'light',
  collapsed: false,
  user: {
    name: '张三',
    profile: { age: 25 }
  }
})

// ✅ 触发更新（根属性变化）
state.theme = 'dark'
state.collapsed = true

// ❌ 不触发更新（嵌套属性变化）
state.user.name = '李四'
state.user.profile.age = 26
```

**适用场景**：
- 大型、只读或极少更新的数据结构
- 与第三方库集成时的"黑盒"处理
- 性能敏感型组件的精细优化



---

### 六、四大响应式 API 对比总结

| API | 响应式层级 | 适用类型 | 访问方式 | 重新赋值 |
|-----|-----------|----------|----------|----------|
| `ref` | 深响应式 | 任意类型 | `.value` | ✅ 支持 |
| `reactive` | 深响应式 | 仅对象 | 直接访问 | ❌ 不支持（会丢失响应性） |
| `shallowRef` | 仅顶层 | 任意类型 | `.value` | ✅ 支持 |
| `shallowReactive` | 仅根属性 | 仅对象 | 直接访问 | ❌ 不支持 |

---

### 七、响应式系统的核心机制

Vue 3 响应式系统的运作可以概括为四个步骤：

```
┌─────────────────────────────────────────┐
│           用户代码 (Component)           │
├─────────────────────────────────────────┤
│  reactive() │  ref() │  computed()      │
├─────────────────────────────────────────┤
│         Proxy 代理对象 (Handlers)        │
├─────────────────────────────────────────┤
│      依赖收集 (track) / 触发更新 (trigger) │
├─────────────────────────────────────────┤
│         Effect 副作用函数队列            │
└─────────────────────────────────────────┘
```

**核心流程**：
1. **`track`**：当读取响应式数据时，收集当前正在执行的 `effect`（如组件渲染函数）作为依赖
2. **`trigger`**：当修改响应式数据时，通知所有收集到的 `effect` 重新执行
3. **`effect`**：副作用函数，如组件的渲染函数、watch 回调等



---

### 八、常见陷阱与注意事项

#### ❌ 陷阱 1：`reactive` 重新赋值丢失响应性

```javascript
const state = reactive({ count: 0 })

// ❌ 错误：直接赋值会丢失响应性
state = { count: 1 }  // 报错！const 不能重新赋值

// 即使使用 let，也会丢失响应性
let state2 = reactive({ count: 0 })
state2 = { count: 1 }  // 新对象不是响应式的！

// ✅ 正确：修改属性
state.count = 1

// ✅ 正确：使用 ref
const count = ref(0)
count.value = 1  // 始终响应式
```

#### ❌ 陷阱 2：解构 `reactive` 对象丢失响应性

```javascript
const state = reactive({ count: 0, name: 'Vue' })

// ❌ 错误：解构后不再是响应式
const { count, name } = state
count++  // 不会触发更新！

// ✅ 正确：使用 toRefs
import { toRefs } from 'vue'
const { count, name } = toRefs(state)
count.value++  // 会触发更新
```

#### ❌ 陷阱 3：在 `reactive` 数组中使用 `push` 等方法

```javascript
const list = reactive([1, 2, 3])

// ✅ 正确：数组方法可以正常使用
list.push(4)
list[0] = 10

// ⚠️ 注意：直接赋值整个数组会丢失响应性
list = [4, 5, 6]  // 错误！
```

---

### 九、本节总结

| 概念 | 要点 |
|------|------|
| **Proxy** | Vue 3 响应式的底层机制，替代 Object.defineProperty |
| **ref** | 包装任意值为响应式引用，通过 `.value` 访问 |
| **reactive** | 将对象转为响应式代理，直接访问属性 |
| **shallowRef/shallowReactive** | 浅层响应式，用于性能优化 |
| **track/trigger** | 依赖收集与触发更新的核心机制 |
| **最佳实践** | 默认用 `ref`，分组状态用 `reactive` |

> 💡 **核心思想**：Vue 3 的响应式系统通过 Proxy 拦截对象操作，在读取时收集依赖，在修改时触发更新，实现数据与视图的自动同步。

---

**下一节预告**：第4节将讲解 **计算属性与侦听器**，深入理解 `computed()`、`watch()`、`watchEffect()` 的使用方法与原理。

