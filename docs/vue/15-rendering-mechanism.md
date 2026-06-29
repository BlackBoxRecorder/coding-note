---
title: 渲染机制深入
---

## 🎯 第15节：渲染机制深入

Vue 3 的渲染机制由编译器、虚拟 DOM 和渲染器三个核心部分组成。理解这套机制有助于写出更高效的代码，并能在需要时使用渲染函数和 JSX 实现更灵活的组件。

---

### 一、渲染管线：从模板到真实 DOM

Vue 3 的渲染流程分为三个阶段：

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   编译器     │ → │   渲染器     │ → │   真实 DOM   │
│ (Compiler)  │    │ (Renderer)  │    │  (Real DOM) │
└─────────────┘    └─────────────┘    └─────────────┘
       ↓                  ↓                  ↓
  模板 → 渲染函数      虚拟 DOM 树        实际页面
```

**完整流程**：

1. **编译阶段**：`.vue` 模板被编译为渲染函数（`render()`），在构建时完成
2. **挂载阶段**：渲染器调用渲染函数，生成虚拟 DOM 树，创建真实 DOM
3. **更新阶段**：数据变化时重新执行渲染函数，生成新虚拟 DOM，Diff 后更新真实 DOM



---

### 二、虚拟 DOM（VNode）

虚拟 DOM 是 JavaScript 对象，用于描述真实 DOM 的结构。Vue 3 的 VNode 结构如下：

```typescript
interface VNode {
  type: string | Component | typeof Text | typeof Comment | typeof Fragment
  props: Record<string, any> | null
  children: VNodeNormalizedChildren
  component: ComponentInternalInstance | null
  el: Node | null  // 对应的真实 DOM 节点
  key: string | number | symbol | null
  // ... 其他内部属性
}
```

**VNode 示例**：

```javascript
// 模板
<div id="app" class="container">
  <p>Hello Vue</p>
</div>

// 编译后的 VNode（简化）
{
  type: 'div',
  props: { id: 'app', class: 'container' },
  children: [
    {
      type: 'p',
      props: null,
      children: 'Hello Vue',
      el: null
    }
  ],
  el: null
}
```



---

### 三、渲染函数 `h()`

`h()` 函数（hyperscript 的缩写）用于创建 VNode，是 Vue 3 渲染函数的核心。

#### 基本语法

```javascript
import { h } from 'vue'

// h(type, props?, children?)
h('div')                                    // 无属性无子节点
h('div', 'Hello')                           // 文本子节点
h('div', { id: 'foo' }, 'Hello')           // 带属性
h('div', { class: 'bar', onClick: () => {} }, 'Hello')  // 事件
h('div', [h('span', 'A'), h('span', 'B')]) // 子节点数组
```

#### 在组件中使用渲染函数

```vue
<script setup>
import { ref, h } from 'vue'

const count = ref(0)

// 方式1：setup 返回渲染函数
const render = () => h('div', [
  h('p', `Count: ${count.value}`),
  h('button', { onClick: () => count.value++ }, '+1')
])

// 方式2：在 <script setup> 中定义组件
const MyComp = {
  props: ['msg'],
  setup(props) {
    return () => h('div', props.msg)
  }
}
</script>

<template>
  <render />
  <MyComp msg="Hello" />
</template>
```



#### 用渲染函数实现模板指令

```javascript
import { h } from 'vue'

// v-if → 三元表达式
h('div', condition ? h('p', 'Yes') : h('p', 'No'))

// v-for → 数组 map
h('ul', items.map(item => h('li', item.name)))

// v-on → onXxx 属性
h('button', { onClick: handleClick }, 'Click')

// v-model → 手动绑定
h('input', {
  value: text.value,
  onInput: (e) => text.value = e.target.value
})

// 事件修饰符
import { withModifiers } from 'vue'
h('div', { onClick: withModifiers(handler, ['stop', 'prevent']) })
```



---

### 四、Diff 算法与 Patch 机制

Vue 3 的 Diff 算法用于比较新旧虚拟 DOM 树，找出最小差异并更新真实 DOM。

#### 核心优化策略

| 优化 | 说明 |
|------|------|
| **静态提升** | 编译时标记静态节点，跳过 Diff |
| **Patch Flags** | 标记动态绑定的属性，只对比变化的部分 |
| **Block Tree** | 将动态节点收集到数组，跳过静态子树 |
| **靶向更新** | 只更新标记为动态的部分 |

#### Patch Flags 类型

Vue 3 编译器会在 VNode 上添加 Patch Flag，标记需要动态更新的部分：

```javascript
const PatchFlags = {
  TEXT: 1,           // 动态文本
  CLASS: 2,          // 动态 class
  STYLE: 4,          // 动态 style
  PROPS: 8,          // 动态 props（不包括 class/style）
  FULL_PROPS: 16,    // 动态 key 或需要完整 diff props
  HYDRATE_EVENTS: 32,// 需要挂载事件
  STABLE_FRAGMENT: 64,// 子节点顺序不变
  KEYED_FRAGMENT: 128,// 有 key 的子节点
  UNKEYED_FRAGMENT: 256,// 无 key 的子节点
  NEED_PATCH: 512,   // 组件需要 patch
  DYNAMIC_SLOTS: 1024,// 动态插槽
  DEV_ROOT_FRAGMENT: 2048,// 开发环境根 Fragment
  HOISTED: -1,       // 静态提升
  BAIL: -2           // 退出优化模式
}
```



#### Diff 算法核心逻辑

```javascript
// 简化版 Diff 逻辑
function patch(n1, n2, container) {
  if (n1 === n2) return  // 同一节点，跳过

  if (n1 && !isSameVNodeType(n1, n2)) {
    // 类型不同，卸载旧节点
    unmount(n1)
    n1 = null
  }

  if (n2.type === Text) {
    // 文本节点
    processText(n1, n2, container)
  } else if (typeof n2.type === 'string') {
    // 元素节点
    processElement(n1, n2, container)
  } else if (isObject(n2.type)) {
    // 组件节点
    processComponent(n1, n2, container)
  }
}

function processElement(n1, n2, container) {
  if (!n1) {
    // 挂载新元素
    mountElement(n2, container)
  } else {
    // 更新元素
    patchElement(n1, n2)
  }
}

function patchElement(n1, n2) {
  const el = n2.el = n1.el

  // 根据 Patch Flag 进行靶向更新
  const { patchFlag } = n2
  if (patchFlag !== null) {
    if (patchFlag & PatchFlags.TEXT) {
      // 只更新文本
      if (n1.children !== n2.children) {
        hostSetText(el, n2.children)
      }
    }
    if (patchFlag & PatchFlags.CLASS) {
      // 只更新 class
      hostPatchProp(el, 'class', null, n2.props.class)
    }
    // ... 其他靶向更新
  } else {
    // 无 Patch Flag，完整 diff props
    patchProps(el, n2, n1.props, n2.props)
  }

  // 更新子节点
  patchChildren(n1, n2, el)
}
```



---

### 五、JSX 支持

Vue 3 支持 JSX 语法，让渲染函数更接近模板风格。需要安装 `@vitejs/plugin-vue-jsx`。

```bash
npm install -D @vitejs/plugin-vue-jsx
```

```typescript
// vite.config.ts
import vueJsx from '@vitejs/plugin-vue-jsx'

export default defineConfig({
  plugins: [vue(), vueJsx()]
})
```

```vue
<script setup lang="tsx">
import { ref } from 'vue'

const count = ref(0)

// JSX 渲染函数
const Counter = () => (
  <div>
    <p>Count: {count.value}</p>
    <button onClick={() => count.value++}>+1</button>
  </div>
)

// 在单文件组件中使用 JSX
const list = [1, 2, 3]
</script>

<template>
  <Counter />
  <ul>
    {list.map(item => <li key={item}>{item}</li>)}
  </ul>
</template>
```

> Vue 的 JSX 与 React 的 JSX 有细微差别，如事件绑定使用 `onClick` 而非 `onClick={}`，属性使用 `class` 而非 `className`。

---

### 六、Vue 3.6+ Vapor Mode（未来方向）

Vue 3.6 引入了 **Vapor Mode**，这是一种编译时优化模式，跳过运行时虚拟 DOM，直接将模板编译为原生 DOM 操作代码，实现更高效的渲染性能。

```
传统模式：模板 → 渲染函数 → 虚拟 DOM → Diff → 真实 DOM
Vapor Mode：模板 → 原生 DOM 操作代码 → 真实 DOM
```

**Vapor Mode 核心特性**：
- 无虚拟 DOM 开销
- 更小的运行时体积
- 更快的更新性能
- 完全兼容现有 Vue 3 API

> Vapor Mode 目前处于实验阶段，未来可能成为 Vue 的默认渲染模式。

---

### 七、本节总结

| 概念 | 作用 |
|------|------|
| **编译器** | 将模板编译为渲染函数 |
| **渲染函数 `h()`** | 创建虚拟 DOM 节点 |
| **虚拟 DOM** | JavaScript 对象描述 DOM 结构 |
| **Diff 算法** | 比较新旧虚拟 DOM，找出最小差异 |
| **Patch Flags** | 标记动态部分，实现靶向更新 |
| **JSX** | 类模板的 JavaScript 语法 |
| **Vapor Mode** | 编译时优化，跳过虚拟 DOM |

> 💡 **核心思想**：Vue 3 的渲染机制通过编译时优化（静态提升、Patch Flags）和运行时高效 Diff，在保持声明式开发体验的同时实现了接近原生 DOM 的性能。理解这套机制有助于在需要时使用渲染函数实现更灵活的组件。

---

**下一节预告**：第16节将讲解 **自定义指令与插件**，学习如何编写自定义指令和开发 Vue 插件。

