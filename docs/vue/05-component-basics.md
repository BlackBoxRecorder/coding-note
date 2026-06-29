---
title: 组件基础
---

## 🎯 第5节：组件基础

组件是 Vue 应用的核心构建单元。Vue 3 通过 `<script setup>` 语法糖和编译器宏（`defineProps`、`defineEmits` 等），让组件开发更加简洁、类型安全。

---

### 一、单文件组件(SFC) 结构

Vue 的单文件组件将模板、逻辑和样式封装在一个 `.vue` 文件中：

```vue
<!-- UserCard.vue -->
<script setup>
// 组合式 API 逻辑
import { ref } from 'vue'

const props = defineProps({
  name: String,
  age: Number
})

const emit = defineEmits(['follow'])

const isFollowing = ref(false)

function handleFollow() {
  isFollowing.value = !isFollowing.value
  emit('follow', props.name)
}
</script>

<template>
  <div class="user-card">
    <h3>{{ name }}</h3>
    <p>{{ age }} 岁</p>
    <button @click="handleFollow">
      {{ isFollowing ? '已关注' : '关注' }}
    </button>
  </div>
</template>

<style scoped>
/* scoped 样式只作用于当前组件 */
.user-card {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
}
</style>
```

---

### 二、Props：父组件向子组件传递数据

Props 是 Vue 中最基础的组件通信方式，遵循**单向数据流**原则：数据只能从父组件流向子组件，子组件不能直接修改 props。

#### 1. 使用 `defineProps` 声明 Props

```vue
<!-- Child.vue -->
<script setup>
// 运行时声明（带验证）
const props = defineProps({
  title: {
    type: String,
    required: true
  },
  count: {
    type: Number,
    default: 0
  },
  user: {
    type: Object,
    // 对象/数组默认值必须用工厂函数
    default: () => ({ name: '匿名' })
  },
  tags: {
    type: Array,
    validator: (value) => value.every(tag => typeof tag === 'string')
  }
})

console.log(props.title)  // 访问 props
</script>

<template>
  <div>
    <h2>{{ title }}</h2>
    <p>数量: {{ count }}</p>
  </div>
</template>
```

#### 2. TypeScript 类型声明（推荐）

```vue
<script setup lang="ts">
// 纯类型声明（Vue 3.2+）
interface Props {
  title: string
  count?: number
  user?: { name: string; age?: number }
}

const props = defineProps<Props>()

// 带默认值（配合 withDefaults）
const props = withDefaults(defineProps<Props>(), {
  count: 0,
  user: () => ({ name: '匿名' })
})
</script>
```

#### 3. 父组件使用

```vue
<!-- Parent.vue -->
<script setup>
import { ref } from 'vue'
import Child from './Child.vue'

const user = ref({ name: '张三', age: 25 })
</script>

<template>
  <!-- 传递 props -->
  <Child
    title="用户信息"
    :count="10"
    :user="user"
  />
</template>
```

> ⚠️ **重要**：Props 在子组件中是**只读**的，不应直接修改。如果需要修改，应通过 emits 通知父组件修改。

---

### 三、Emits：子组件向父组件发送事件

Emits 用于子组件向父组件发送消息，实现"子传父"的通信。

#### 1. 使用 `defineEmits` 声明事件

```vue
<!-- Child.vue -->
<script setup>
// 运行时声明
const emit = defineEmits(['update', 'delete', 'submit'])

function handleUpdate() {
  emit('update', { id: 1, status: 'active' })
}

function handleDelete() {
  emit('delete', 1)
}
</script>

<template>
  <button @click="handleUpdate">更新</button>
  <button @click="handleDelete">删除</button>
</template>
```

#### 2. TypeScript 类型声明（推荐）

```vue
<script setup lang="ts">
// 类型声明（Vue 3.3+ 简化语法）
const emit = defineEmits<{
  update: [payload: { id: number; status: string }]
  delete: [id: number]
  submit: []  // 无参数事件
}>()

// 触发事件时 TypeScript 会检查参数类型
emit('update', { id: 1, status: 'active' })  // ✅
emit('update', { id: '1' })                   // ❌ 类型错误
</script>
```

#### 3. 父组件监听事件

```vue
<!-- Parent.vue -->
<script setup>
import Child from './Child.vue'

function handleUpdate(payload) {
  console.log('更新:', payload)
}

function handleDelete(id) {
  console.log('删除 ID:', id)
}
</script>

<template>
  <Child
    @update="handleUpdate"
    @delete="handleDelete"
  />
</template>
```

#### 4. 事件校验

```vue
<script setup>
const emit = defineEmits({
  // 无校验
  click: null,

  // 带校验函数
  submit: (payload) => {
    if (payload.email && payload.password) {
      return true  // 校验通过
    }
    console.warn('submit 事件参数不完整')
    return false  // 校验失败，开发环境会报警告
  }
})
</script>
```



---

### 四、Slots：插槽——组件的内容分发

插槽允许父组件向子组件传递内容，实现组件的灵活性和可复用性。

#### 1. 默认插槽

```vue
<!-- Card.vue (子组件) -->
<template>
  <div class="card">
    <div class="card-header">
      <slot>默认标题</slot>  <!-- 默认内容 -->
    </div>
    <div class="card-body">
      <slot name="content">默认内容</slot>
    </div>
  </div>
</template>
```

```vue
<!-- Parent.vue (父组件) -->
<template>
  <Card>
    <!-- 填充默认插槽 -->
    自定义标题

    <!-- 填充命名插槽 -->
    <template #content>
      <p>这是自定义内容</p>
      <button>操作按钮</button>
    </template>
  </Card>
</template>
```

#### 2. 作用域插槽（子传数据给父）

子组件通过插槽向父组件传递数据，让父组件自定义渲染逻辑：

```vue
<!-- List.vue (子组件) -->
<script setup>
const items = [
  { id: 1, name: '苹果', price: 5 },
  { id: 2, name: '香蕉', price: 3 },
  { id: 3, name: '橙子', price: 4 }
]
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <!-- 将数据通过插槽传递给父组件 -->
      <slot :item="item" :index="item.id">
        <!-- 默认渲染 -->
        {{ item.name }} - ¥{{ item.price }}
      </slot>
    </li>
  </ul>
</template>
```

```vue
<!-- Parent.vue (父组件) -->
<template>
  <List v-slot="{ item, index }">
    <!-- 自定义渲染 -->
    <span class="item-name">{{ item.name }}</span>
    <span class="item-price">¥{{ item.price }}</span>
    <button @click="addToCart(item)">加入购物车</button>
  </List>
</template>
```

#### 3. 插槽简写语法

```vue
<!-- 完整写法 -->
<template v-slot:header>标题</template>

<!-- 简写 -->
<template #header>标题</template>

<!-- 作用域插槽完整写法 -->
<template v-slot:default="{ item }">{{ item.name }}</template>

<!-- 作用域插槽简写 -->
<template #default="{ item }">{{ item.name }}</template>
```

---

### 五、组件通信方式总结

Vue 3 提供了多种组件通信方式，适用于不同场景：

| 方式 | 方向 | 适用场景 | 推荐度 |
|------|------|----------|--------|
| **Props/Emits** | 父↔子 | 父子组件通信 | ⭐⭐⭐⭐⭐ |
| **v-model** | 父↔子 | 双向绑定（表单组件） | ⭐⭐⭐⭐⭐ |
| **Provide/Inject** | 祖先↔后代 | 跨层级依赖注入（主题、配置） | ⭐⭐⭐⭐ |
| **Pinia** | 全局 | 全局状态、跨模块共享 | ⭐⭐⭐⭐⭐ |
| **Composables** | 逻辑复用 | 逻辑复用，非 UI 状态 | ⭐⭐⭐⭐⭐ |
| **Ref/Expose** | 父→子 | 父组件直接调用子组件方法 | ⭐⭐⭐ |
| **Attrs** | 父→子 | 属性透传 | ⭐⭐⭐ |
| **Event Bus (mitt)** | 任意 | 遗留系统兼容，新项目禁用 | ⭐ |

---

### 六、高级：组件暴露 `defineExpose`

默认情况下，`<script setup>` 组件是**关闭的**，父组件无法通过模板 ref 访问子组件的内部状态。使用 `defineExpose` 显式暴露需要公开的属性和方法。

```vue
<!-- Child.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
const message = ref('内部消息')

function reset() {
  count.value = 0
}

function increment() {
  count.value++
}

// 显式暴露给父组件
defineExpose({
  count,      // 暴露响应式数据（只读）
  reset,      // 暴露方法
  increment
})
</script>

<template>
  <div>Count: {{ count }}</div>
</template>
```

```vue
<!-- Parent.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import Child from './Child.vue'

const childRef = ref(null)

function handleReset() {
  // 调用子组件暴露的方法
  childRef.value?.reset()
}

function handleIncrement() {
  childRef.value?.increment()
}

onMounted(() => {
  // 访问子组件暴露的数据
  console.log(childRef.value?.count)
})
</script>

<template>
  <Child ref="childRef" />
  <button @click="handleReset">重置</button>
  <button @click="handleIncrement">+1</button>
</template>
```

---

### 七、组件设计最佳实践

#### 1. 单一职责原则

> **军规**：一个组件只做一件事，要么负责 UI 渲染，要么负责数据编排。**超过 150 行 script 的组件必须拆分**，逻辑抽离为 `useXxx` composable。

#### 2. Props 设计原则

```vue
<script setup lang="ts">
interface Props {
  // 必填项放前面
  title: string

  // 可选项放后面，用 ? 标记
  disabled?: boolean
  size?: 'small' | 'medium' | 'large'

  // 复杂类型提供合理的默认值
  user?: { name: string; avatar?: string }
}

const props = withDefaults(defineProps<Props>(), {
  disabled: false,
  size: 'medium',
  user: () => ({ name: '匿名' })
})
</script>
```

#### 3. 避免过度封装

> **Rule of Three**：同一模式出现 3 次才抽取组件。不要为了复用而提前抽象。基础组件保持无状态，业务组件负责编排。

---

### 八、本节总结

| 概念 | 作用 | 关键语法 |
|------|------|----------|
| **Props** | 父→子传数据 | `defineProps()` |
| **Emits** | 子→父发事件 | `defineEmits()` |
| **Slots** | 内容分发 | `<slot>` / `#name` |
| **Expose** | 暴露组件接口 | `defineExpose()` |
| **编译器宏** | 编译时处理 | 无需导入，自动可用 |

> 💡 **核心思想**：Vue 组件遵循"单向数据流 + 事件驱动"模式。父组件通过 props 控制子组件，子组件通过 emits 反馈交互结果，保持数据流向清晰、易于调试。

---

**下一节预告**：第6节将讲解 **Composition API 核心**，深入理解 `setup()` 函数、`script setup` 语法糖，以及生命周期钩子在组合式 API 中的使用。

