---
title: 性能优化
---

## 🎯 第13节：性能优化

Vue 3 在底层已经做了很多性能优化，但实际开发中不当的使用仍可能导致性能问题。本节将系统讲解 Vue 3 的性能优化策略，从组件级别到应用级别全面覆盖。

---

### 一、渲染优化：减少不必要的重渲染

#### 1. `v-if` vs `v-show` 的正确选择

| 指令 | 原理 | 适用场景 |
|------|------|----------|
| `v-if` | 条件不满足时销毁 DOM | 切换频率低的场景 |
| `v-show` | 切换 `display: none` | 频繁切换的场景 |

```vue
<template>
  <!-- 低频切换：v-if 更合适 -->
  <HeavyComponent v-if="showComponent" />

  <!-- 高频切换：v-show 更合适 -->
  <PopupModal v-show="isModalVisible" />
</template>
```



#### 2. `v-memo`：条件缓存模板片段

`v-memo` 是 Vue 3.2+ 引入的指令，用于**缓存模板片段**，只有当依赖变化时才重新渲染。

```vue
<template>
  <!-- 只有 item.id 或 item.status 变化时才重新渲染这一行 -->
  <li
    v-for="item in list"
    :key="item.id"
    v-memo="[item.id, item.status]"
  >
    {{ item.name }} —— 状态：{{ item.status }}
    <p>更多内容...</p>
  </li>
</template>
```

**适用场景**：
- 内容稳定、更新频率低的大列表
- 列表项渲染成本高的场景

**注意事项**：
- ❌ 不要和 `<transition-group>` 一起使用（会失效）
- ❌ 高频变动的列表慎用，可能适得其反
- ✅ 适合 1000+ 条数据的列表，可减少 70%+ 的重渲染时间



#### 3. `v-once`：一次性渲染

```vue
<template>
  <div>
    <!-- 静态内容只渲染一次，后续更新跳过 -->
    <span v-once>版权所有 © 2026</span>

    <!-- 动态内容正常更新 -->
    <span>{{ currentTime }}</span>
  </div>
</template>
```

> `v-once` 适合大型静态内容块（法律文本、文档、FAQ），Vue 编译器也会自动提升静态节点。

---

### 二、响应式系统优化

#### 1. `shallowRef` / `shallowReactive`：浅层响应式

对于大型对象或不需要深度追踪的数据，使用浅层响应式 API 减少性能开销。

```vue
<script setup>
import { shallowRef, triggerRef } from 'vue'

// ❌ 错误：大数据全响应式，性能开销大
const data = ref({
  list: Array.from({ length: 10000 }, (_, i) => ({ id: i, name: `Item ${i}` }))
})

// ✅ 正确：使用 shallowRef，只追踪 .value 的变化
const data = shallowRef({
  list: Array.from({ length: 10000 }, (_, i) => ({ id: i, name: `Item ${i}` }))
})

// 修改内部属性不触发更新
data.value.list[0].name = 'Updated'  // 不触发更新

// 需要时手动触发
triggerRef(data)
</script>
```

**适用场景**：
- 大型不可变数据结构（API 返回的列表）
- 第三方库实例（ECharts、Three.js、地图实例）
- 只读或极少更新的数据

#### 2. `markRaw`：标记对象不响应式

```javascript
import { markRaw } from 'vue'

// 标记对象永远不被代理
const chartInstance = markRaw(new echarts.init(dom))

// 即使放入 reactive 对象中也不会被代理
const state = reactive({
  chart: chartInstance  // chart 不会被代理
})
```



#### 3. 避免深层监听

```javascript
// ❌ 错误：深层监听开销大
watch(
  () => data.value,
  () => { /* 处理逻辑 */ },
  { deep: true }
)

// ✅ 正确：监听具体属性
watch(
  () => data.value.specificProp,
  () => { /* 处理逻辑 */ }
)

// ✅ 正确：使用多个 watch 监听不同属性
watch(() => data.value.propA, handleA)
watch(() => data.value.propB, handleB)
```



---

### 三、组件懒加载

使用 `defineAsyncComponent` 实现按需加载，减少首屏加载时间。

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// 路由级别懒加载
const routes = [
  {
    path: '/dashboard',
    component: () => import('@/views/Dashboard.vue')
  }
]

// 组件级别懒加载
const HeavyChart = defineAsyncComponent(() =>
  import('./components/HeavyChart.vue')
)

// 带加载状态和错误处理
const AsyncModal = defineAsyncComponent({
  loader: () => import('./components/HeavyModal.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,
  timeout: 10000
})
</script>

<template>
  <button @click="showModal = true">打开弹窗</button>
  <AsyncModal v-if="showModal" />
</template>
```

---

### 四、虚拟列表（Virtual Scrolling）

当列表数据量巨大时（1000+ 条），使用虚拟列表只渲染可见区域的内容，保持 DOM 节点数量恒定。

#### 使用 VueUse 的 `useVirtualList`

```vue
<script setup>
import { ref } from 'vue'
import { useVirtualList } from '@vueuse/core'

const items = ref(Array.from({ length: 100000 }, (_, i) => `Item ${i + 1}`))

const { list, containerProps, wrapperProps } = useVirtualList(items, {
  itemHeight: 50,  // 每项高度
  overscan: 10     // 缓冲区数量
})
</script>

<template>
  <div v-bind="containerProps" style="height: 300px; overflow-y: auto;">
    <div v-bind="wrapperProps">
      <div
        v-for="item in list"
        :key="item.index"
        style="height: 50px;"
      >
        {{ item.data }}
      </div>
    </div>
  </div>
</template>
```

#### 使用 `vue-virtual-scroller`

```bash
npm install vue-virtual-scroller
```

```vue
<script setup>
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'

const products = ref(Array.from({ length: 1000 }, (_, i) => ({
  id: i,
  name: `Product ${i}`
})))
</script>

<template>
  <RecycleScroller
    class="scroller"
    :items="products"
    :item-size="180"
    key-field="id"
    v-slot="{ item }"
  >
    <div class="product-card">
      <h3>{{ item.name }}</h3>
    </div>
  </RecycleScroller>
</template>
```

**优化效果**：
- DOM 节点数从 1000+ 降至约 20 个（视窗内可见项）
- 内存占用显著下降
- 滚动保持 60fps



---

### 五、`nextTick`：DOM 更新后执行

Vue 的 DOM 更新是**异步批处理**的，数据变化后不会立即更新 DOM。`nextTick` 用于等待 DOM 更新完成后执行回调。

```vue
<script setup>
import { ref, nextTick } from 'vue'

const count = ref(0)
const countRef = ref(null)

async function increment() {
  count.value++

  // ❌ 错误：此时 DOM 尚未更新
  console.log(countRef.value?.textContent)  // "0"

  // ✅ 正确：等待 DOM 更新
  await nextTick()
  console.log(countRef.value?.textContent)  // "1"

  // 或使用回调形式
  nextTick(() => {
    countRef.value?.focus()
  })
}
</script>

<template>
  <span ref="countRef">{{ count }}</span>
  <button @click="increment">+1</button>
</template>
```

**常见使用场景**：
- 数据变化后操作 DOM（聚焦、滚动、测量尺寸）
- 表单验证后自动聚焦错误字段
- 动画开始前的 DOM 准备

---

### 六、构建优化

#### 1. 代码分包

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // 将大型依赖单独打包
          vue: ['vue', 'vue-router', 'pinia'],
          ui: ['element-plus'],
          charts: ['echarts']
        }
      }
    }
  }
})
```

#### 2. Tree Shaking

Vite 默认支持 Tree Shaking，确保只打包使用到的代码：

```javascript
// ✅ 正确：按需导入
import { ref, computed } from 'vue'

// ❌ 错误：全量导入（增加包体积）
import Vue from 'vue'
```

#### 3. Gzip/Brotli 压缩

```typescript
import viteCompression from 'vite-plugin-compression'

export default defineConfig({
  plugins: [
    viteCompression({ algorithm: 'gzip' }),
    viteCompression({ algorithm: 'brotliCompress', ext: '.br' })
  ]
})
```



---

### 七、性能优化检查清单

| 优化点 | 措施 | 预期效果 |
|--------|------|----------|
| **首屏加载** | 路由懒加载、代码分包、Gzip 压缩 | 减少 50%+ 初始包体积 |
| **大列表** | 虚拟列表 + `v-memo` | 保持 60fps 滚动 |
| **响应式** | `shallowRef` / `markRaw` | 减少深度代理开销 |
| **渲染** | `v-once`、`v-memo`、计算属性缓存 | 减少 70%+ 重渲染 |
| **组件** | `defineAsyncComponent` | 按需加载非关键组件 |
| **DOM 操作** | `nextTick` | 确保 DOM 更新后操作 |
| **内存** | `onUnmounted` 清理资源 | 防止内存泄漏 |



---

### 八、本节总结

| 技术 | 作用 | 适用场景 |
|------|------|----------|
| `v-memo` | 条件缓存模板片段 | 大列表、稳定内容 |
| `v-once` | 一次性渲染 | 静态内容块 |
| `shallowRef` | 浅层响应式 | 大型对象、第三方实例 |
| `markRaw` | 标记不响应式 | 图表实例、地图 |
| 虚拟列表 | 只渲染可见项 | 1000+ 条数据列表 |
| `nextTick` | DOM 更新后执行 | 数据变化后操作 DOM |
| 懒加载 | 按需加载组件 | 非首屏组件 |

> 💡 **核心思想**：性能优化的原则是"先测量，后优化"。使用 Vue DevTools 的 Performance 面板和 Chrome DevTools 的 Lighthouse 找出瓶颈，再有针对性地应用优化技术。

---

**下一节预告**：第14节将讲解 **测试与调试**，包括 Vue Test Utils、Vitest、Vue DevTools 和调试技巧。

