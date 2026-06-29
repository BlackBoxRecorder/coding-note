---
title: 测试与调试
---

## 🎯 第14节：测试与调试

Vue 3 官方推荐的测试栈是 **Vitest + Vue Test Utils**，配合 Vue DevTools 进行调试。本节将系统讲解单元测试的编写和调试技巧。

---

### 一、测试类型概览

| 类型 | 范围 | 工具 | 速度 | 置信度 |
|------|------|------|------|--------|
| **单元测试** | 单个函数/组件 | Vitest + Vue Test Utils | ⚡ 快 | ⭐⭐⭐ |
| **集成测试** | 多个组件交互 | Vitest + Vue Test Utils | ⚡ 较快 | ⭐⭐⭐⭐ |
| **E2E 测试** | 完整用户流程 | Cypress / Playwright | 🐢 慢 | ⭐⭐⭐⭐⭐ |



---

### 二、环境搭建

#### 1. 安装依赖

```bash
npm install -D vitest @vue/test-utils jsdom @vitest/ui
```

#### 2. 配置 Vitest

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    environment: 'jsdom',    // 浏览器模拟环境
    globals: true,            // 全局测试函数
    setupFiles: './vitest.setup.ts'  // 可选：全局配置
  }
})
```

```typescript
// vitest.setup.ts（可选）
import { expect } from 'vitest'
import matchers from '@testing-library/jest-dom/matchers'

expect.extend(matchers)
```

#### 3. 添加测试脚本

```json
// package.json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage"
  }
}
```



---

### 三、Vue Test Utils 核心 API

| API | 作用 |
|-----|------|
| `mount(Component, options)` | 完整挂载组件（渲染子组件） |
| `shallowMount(Component, options)` | 浅挂载（子组件自动 stub） |
| `wrapper.find(selector)` | 查找单个元素 |
| `wrapper.findAll(selector)` | 查找多个元素 |
| `wrapper.get(selector)` | 查找元素（不存在时抛出错误） |
| `wrapper.trigger(event)` | 触发 DOM 事件 |
| `wrapper.setValue(value)` | 设置表单值 |
| `wrapper.emitted()` | 获取已发射的事件 |
| `wrapper.html()` | 获取渲染的 HTML |
| `wrapper.text()` | 获取渲染的文本 |



---

### 四、实战测试案例

#### 1. 基础组件测试

```vue
<!-- Counter.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
const increment = () => count.value++
</script>

<template>
  <div>
    <p data-testid="count">Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>
```

```typescript
// Counter.spec.ts
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import Counter from './Counter.vue'

describe('Counter.vue', () => {
  it('renders initial count', () => {
    const wrapper = mount(Counter)
    expect(wrapper.text()).toContain('Count: 0')
  })

  it('increments count when button clicked', async () => {
    const wrapper = mount(Counter)

    // 触发点击事件（需要 await）
    await wrapper.find('button').trigger('click')

    // 断言更新后的状态
    expect(wrapper.get('[data-testid="count"]').text()).toBe('Count: 1')
  })
})
```



#### 2. Props 测试

```vue
<!-- StatusMessage.vue -->
<script setup lang="ts">
defineProps<{
  status: 'success' | 'error'
}>()
</script>

<template>
  <p v-if="status === 'success'" class="success">成功</p>
  <p v-else class="error">失败</p>
</template>
```

```typescript
// StatusMessage.spec.ts
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import StatusMessage from './StatusMessage.vue'

describe('StatusMessage.vue', () => {
  it('renders success message', () => {
    const wrapper = mount(StatusMessage, {
      props: { status: 'success' }
    })
    expect(wrapper.text()).toContain('成功')
    expect(wrapper.classes()).toContain('success')
  })

  it('renders error message', () => {
    const wrapper = mount(StatusMessage, {
      props: { status: 'error' }
    })
    expect(wrapper.text()).toContain('失败')
    expect(wrapper.classes()).toContain('error')
  })
})
```



#### 3. 事件发射测试

```vue
<!-- UserForm.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  submit: [payload: { name: string }]
}>()

const name = ref('')

const submitForm = () => {
  emit('submit', { name: name.value })
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <input v-model="name" placeholder="Enter name" />
    <button type="submit">Submit</button>
  </form>
</template>
```

```typescript
// UserForm.spec.ts
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import UserForm from './UserForm.vue'

describe('UserForm.vue', () => {
  it('emits submit event with correct payload', async () => {
    const wrapper = mount(UserForm)

    // 设置输入值
    await wrapper.get('input').setValue('张三')

    // 触发表单提交
    await wrapper.get('form').trigger('submit')

    // 断言事件
    const events = wrapper.emitted('submit')
    expect(events).toBeTruthy()
    expect(events).toHaveLength(1)
    expect(events![0]).toEqual([{ name: '张三' }])
  })
})
```



#### 4. 插槽测试

```vue
<!-- BaseCard.vue -->
<template>
  <div class="card">
    <header><slot name="header" /></header>
    <main><slot /></main>
  </div>
</template>
```

```typescript
// BaseCard.spec.ts
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import BaseCard from './BaseCard.vue'

describe('BaseCard.vue', () => {
  it('renders slots correctly', () => {
    const wrapper = mount(BaseCard, {
      slots: {
        header: '<h1>标题</h1>',
        default: '<p>内容</p>'
      }
    })

    expect(wrapper.text()).toContain('标题')
    expect(wrapper.text()).toContain('内容')
  })
})
```



#### 5. 异步逻辑测试

```vue
<!-- UserProfile.vue -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { fetchUser } from '../services/api'

const loading = ref(true)
const user = ref<{ name: string } | null>(null)

onMounted(async () => {
  user.value = await fetchUser()
  loading.value = false
})
</script>

<template>
  <p v-if="loading">Loading...</p>
  <p v-else>{{ user?.name }}</p>
</template>
```

```typescript
// UserProfile.spec.ts
import { mount } from '@vue/test-utils'
import { describe, it, expect, vi } from 'vitest'
import { flushPromises } from '@vue/test-utils'
import UserProfile from './UserProfile.vue'
import { fetchUser } from '../services/api'

// Mock API 模块
vi.mock('../services/api', () => ({
  fetchUser: vi.fn()
}))

describe('UserProfile.vue', () => {
  it('shows loading state initially', () => {
    vi.mocked(fetchUser).mockResolvedValue({ name: '张三' })

    const wrapper = mount(UserProfile)
    expect(wrapper.text()).toContain('Loading...')
  })

  it('renders user after fetch', async () => {
    vi.mocked(fetchUser).mockResolvedValue({ name: '张三' })

    const wrapper = mount(UserProfile)

    // 等待所有 Promise 完成
    await flushPromises()

    expect(wrapper.text()).toContain('张三')
  })

  it('handles fetch error', async () => {
    vi.mocked(fetchUser).mockRejectedValue(new Error('Network error'))

    const wrapper = mount(UserProfile)
    await flushPromises()

    expect(wrapper.text()).toContain('Failed')
  })
})
```



---

### 五、组件隔离：`mount` vs `shallowMount`

| 方法 | 行为 | 适用场景 |
|------|------|----------|
| `mount` | 完整渲染，包含子组件 | 集成测试 |
| `shallowMount` | 渲染组件，子组件自动 stub | 纯单元测试 |

```typescript
import { shallowMount } from '@vue/test-utils'
import ConfirmDialog from './ConfirmDialog.vue'

// shallowMount 会自动 stub 所有子组件
const wrapper = shallowMount(ConfirmDialog)

// 手动控制 stub 行为
shallowMount(ConfirmDialog, {
  global: {
    stubs: {
      BaseButton: {
        template: '<button class="stubbed"><slot /></button>'
      },
      RouterLink: true,  // 使用默认 stub
      FontAwesomeIcon: true
    }
  }
})
```



---

### 六、Vue DevTools 调试技巧

Vue DevTools 是 Vue 官方提供的浏览器扩展，用于调试 Vue 应用。

#### 1. 安装

- Chrome 商店搜索 "Vue.js devtools"
- 或访问 [Chrome 扩展商店](https://chrome.google.com/webstore/detail/vuejs-devtools)

#### 2. 核心功能

| 面板 | 功能 |
|------|------|
| **Components** | 查看组件树、Props、Data、Computed、Events |
| **Timeline** | 性能分析、组件渲染时间 |
| **Pinia** | 查看 Store 状态、时间旅行调试 |
| **Router** | 查看路由历史、导航记录 |
| **Performance** | 性能分析、火焰图 |

#### 3. 调试技巧

```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)
const double = computed(() => count.value * 2)

// 在 DevTools 中查看时，给 ref 命名更易识别
const userName = ref('张三')  // 而不是 const name = ref('张三')
</script>
```

**常用调试操作**：
- **时间旅行**：在 Pinia 面板中回退/前进状态
- **编辑状态**：直接在 DevTools 中修改组件数据
- **事件追踪**：查看组件发射的事件和参数
- **性能分析**：识别渲染瓶颈

---

### 七、测试最佳实践

| 原则 | 说明 |
|------|------|
| **测试接口而非实现** | 关注组件的输入（Props）和输出（DOM/Events） |
| **使用 data-testid** | 比 CSS 选择器更稳定 |
| **保持测试独立** | 每个测试不依赖其他测试的状态 |
| **Mock 外部依赖** | API 调用、第三方库应被 Mock |
| **断言具体行为** | 避免过于宽泛的断言 |
| **使用 `async/await`** | Vue 的 DOM 更新是异步的 |



---

### 八、本节总结

| 工具/技术 | 用途 |
|-----------|------|
| **Vitest** | 测试运行器，Vite 原生支持 |
| **Vue Test Utils** | 组件挂载和交互工具 |
| **jsdom** | 浏览器环境模拟 |
| **mount/shallowMount** | 组件挂载方式 |
| **vi.mock** | 模块 Mock |
| **flushPromises** | 等待异步操作完成 |
| **Vue DevTools** | 浏览器调试工具 |

> 💡 **核心思想**：测试是代码质量的保障。优先写单元测试覆盖核心逻辑，配合 Vue DevTools 进行调试，能显著提升开发效率和代码可靠性。

---

**下一节预告**：第15节将讲解 **渲染机制深入**，包括虚拟 DOM、Diff 算法、渲染函数 `h()` 和 JSX 支持。

