---
title: TypeScript 集成
---

## 🎯 第11节：TypeScript 集成

Vue 3 的源码完全用 TypeScript 重写，提供了出色的类型推断和开发体验。本节将讲解如何在 Vue 3 项目中正确使用 TypeScript，实现类型安全。

---

### 一、项目设置

创建 Vue 3 + TypeScript 项目时，选择 TypeScript 选项：

```bash
npm create vue@latest my-app
# 选择 TypeScript 选项
```

或在 Vite 配置中启用：

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': '/src'
    }
  }
})
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "strict": true,
    "jsx": "preserve",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.vue"]
}
```



---

### 二、Props 类型定义

Vue 3 提供两种声明 Props 的方式：运行时声明和类型声明。**类型声明（泛型方式）是推荐做法**。

#### 1. 运行时声明（兼容 JS）

```vue
<script setup lang="ts">
import { type PropType } from 'vue'

interface User {
  id: number
  name: string
  email: string
}

const props = defineProps({
  user: {
    type: Object as PropType<User>,
    required: true
  },
  comments: {
    type: Array as PropType<Comment[]>,
    default: () => []
  },
  status: {
    type: String as PropType<'active' | 'inactive'>,
    default: 'active'
  }
})
</script>
```

#### 2. 类型声明（推荐）

```vue
<script setup lang="ts">
// 方式1：内联类型
const props = defineProps<{
  title: string
  count?: number
}>()

// 方式2：接口（推荐用于复杂类型）
interface Props {
  title: string
  count?: number
  user?: { name: string; age?: number }
}

const props = defineProps<Props>()

// 方式3：带默认值（Vue 3.4+ 解构语法）
const { title, count = 0, user = () => ({ name: '匿名' }) } = defineProps<Props>()

// 方式4：withDefaults（Vue 3.4 之前）
const props = withDefaults(defineProps<Props>(), {
  count: 0,
  user: () => ({ name: '匿名' })
})
</script>
```

> 使用类型声明时，Vue 编译器会自动推断运行时类型。`string` → `type: String`，`number` → `type: Number`，`boolean` → `type: Boolean`。

---

### 三、Emits 类型定义

```vue
<script setup lang="ts">
// Vue 3.3+ 简化语法
const emit = defineEmits<{
  update: [value: string]           // 一个参数
  delete: [id: number]             // 一个参数
  submit: [payload: { email: string; password: string }]
  change: [oldValue: number, newValue: number]  // 多个参数
  reset: []                        // 无参数
}>()

// 触发事件时自动类型检查
emit('update', 'hello')      // ✅
emit('update', 123)          // ❌ 类型错误
emit('delete')               // ❌ 缺少参数
</script>
```



---

### 四、ref 与 reactive 的类型

#### 1. ref 的类型推断

```typescript
import { ref } from 'vue'

// 自动推断为 Ref<number>
const count = ref(0)

// 显式指定类型
const name = ref<string>('Vue')

// 联合类型
const status = ref<'active' | 'inactive'>('active')

// 复杂类型
interface User {
  id: number
  name: string
}

const user = ref<User>({ id: 1, name: '张三' })

// 可选类型（包含 undefined）
const maybeUser = ref<User>()  // Ref<User | undefined>
```

#### 2. reactive 的类型

```typescript
import { reactive } from 'vue'

interface Book {
  title: string
  year?: number
}

// 方式1：通过接口注解
const book: Book = reactive({ title: 'Vue 3 Guide' })

// 方式2：通过泛型（不推荐，类型处理有差异）
const book2 = reactive<Book>({ title: 'Vue 3 Guide' })

// ❌ 错误：reactive 不能直接赋值新对象
book = { title: 'New' }  // 报错！
```



---

### 五、计算属性与侦听器的类型

```typescript
import { ref, computed, watch } from 'vue'

const count = ref(0)

// computed 自动推断返回类型
const double = computed(() => count.value * 2)  // ComputedRef<number>

// 可写计算属性
const writable = computed({
  get: (): number => count.value,
  set: (val: number) => { count.value = val }
})

// watch 自动推断类型
watch(count, (newVal, oldVal) => {
  // newVal: number, oldVal: number
})

// 监听多个源
watch([count, name], ([newCount, newName]) => {
  // newCount: number, newName: string
})
```

---

### 六、模板引用（Template Refs）的类型

Vue 3.5+ 支持自动推断模板引用类型。对于无法自动推断的场景，使用 `useTemplateRef` 的泛型参数。

```vue
<script setup lang="ts">
import { useTemplateRef } from 'vue'
import type { ComponentPublicInstance } from 'vue'
import MyInput from './MyInput.vue'

// DOM 元素引用（自动推断为 HTMLInputElement）
const inputRef = useTemplateRef('input')

// 组件引用（需显式指定类型）
const compRef = useTemplateRef<InstanceType<typeof MyInput>>('myComp')

// 通用组件引用（只包含公共实例属性）
const genericRef = useTemplateRef<ComponentPublicInstance>('generic')

onMounted(() => {
  // 访问 DOM 方法
  inputRef.value?.focus()

  // 访问组件暴露的方法
  compRef.value?.someExposedMethod()
})
</script>

<template>
  <input ref="input" />
  <MyInput ref="myComp" />
  <SomeComponent ref="generic" />
</template>
```

---

### 七、泛型组件

Vue 3.3+ 支持在单文件组件中声明泛型参数，实现类型安全的通用组件。

```vue
<!-- GenericList.vue -->
<script setup lang="ts" generic="T extends string | number">
defineProps<{
  items: T[]
  selected: T
}>()

const emit = defineEmits<{
  select: [item: T]
}>()
</script>

<template>
  <ul>
    <li
      v-for="item in items"
      :key="item"
      :class="{ active: item === selected }"
      @click="emit('select', item)"
    >
      {{ item }}
    </li>
  </ul>
</template>
```

**使用泛型组件**：

```vue
<script setup lang="ts">
import GenericList from './GenericList.vue'

const numbers = [1, 2, 3]
const selectedNum = ref(1)

const strings = ['a', 'b', 'c']
const selectedStr = ref('a')
</script>

<template>
  <!-- 使用数字类型 -->
  <GenericList :items="numbers" :selected="selectedNum" @select="selectedNum = $event" />

  <!-- 使用字符串类型 -->
  <GenericList :items="strings" :selected="selectedStr" @select="selectedStr = $event" />
</template>
```

**多泛型参数与约束**：

```vue
<script setup lang="ts" generic="T extends Item, U extends string">
import type { Item } from './types'

defineProps<{
  list: T[]
  label: U
}>()
</script>
```



---

### 八、最佳实践与军规

根据 Vue 3 2026 最佳实践总结：

| 军规 | 说明 |
|------|------|
| **禁用 `any`** | 使用 `unknown` 或定义精确类型 |
| **Props/Emits 必须泛型声明** | `defineProps<Props>()` / `defineEmits<Emits>()` |
| **类型与逻辑同步迭代** | 禁止先写逻辑后补类型 |
| **组件实例类型** | 使用 `ComponentPublicInstance` 或 `InstanceType<typeof Component>` |
| **复杂类型抽离** | 为复杂类型创建专门的 interface，放在独立类型文件中 |
| **合理使用泛型** | 提高组件复用性，但避免过度抽象 |

---

### 九、类型文件组织

```
src/
├── types/              # 全局类型定义
│   ├── user.ts
│   ├── api.ts
│   └── index.ts        # 统一导出
├── components/         # 组件
├── composables/        # 组合式函数
└── views/
```

```typescript
// types/user.ts
export interface User {
  id: number
  name: string
  email: string
  avatar?: string
}

export type UserStatus = 'active' | 'inactive' | 'banned'

// types/api.ts
export interface ApiResponse<T> {
  code: number
  data: T
  message: string
}

// 在组件中使用
import type { User, UserStatus } from '@/types'
import type { ApiResponse } from '@/types/api'

const props = defineProps<{
  user: User
  status: UserStatus
}>()

async function fetchUser(): Promise<ApiResponse<User>> {
  // ...
}
```



---

### 十、本节总结

| 概念 | 要点 |
|------|------|
| **defineProps<Props>()** | 类型声明方式定义 Props，编译器自动推断运行时类型 |
| **defineEmits<Emits>()** | 类型声明方式定义 Emits，触发时自动类型检查 |
| **withDefaults** | 为类型声明的 Props 提供默认值 |
| **泛型组件** | `generic="T"` 实现类型安全的通用组件 |
| **模板引用** | `useTemplateRef<InstanceType<typeof Comp>>()` |
| **最佳实践** | 禁用 `any`，类型与逻辑同步，复杂类型抽离 |

> 💡 **核心思想**：TypeScript 与 Vue 3 的组合式 API 天然契合。通过类型声明方式定义 Props 和 Emits，配合泛型组件，可以在编译时捕获大量错误，显著提升大型项目的可维护性。

---

**下一节预告**：第12节将讲解 **Vite 构建工具深入**，包括配置文件、路径别名、代理、插件生态和生产构建优化。

