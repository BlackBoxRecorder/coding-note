---
title: 组件进阶
---

## 🎯 第8节：组件进阶

Vue 3 引入了多个强大的内置组件和 API，让组件开发更加灵活。本节将讲解动态组件、异步组件、Teleport 和 Suspense 等高级特性。

---

### 一、动态组件 `<component :is>`

动态组件允许你根据数据动态切换渲染的组件，是构建 Tab 页、多步骤表单等场景的核心工具。

#### 1. 基本用法

```vue
<script setup>
import { ref, shallowRef } from 'vue'
import Home from './Home.vue'
import Posts from './Posts.vue'
import Archive from './Archive.vue'

const currentTab = shallowRef('Home')

const tabs = {
  Home,
  Posts,
  Archive
}
</script>

<template>
  <div class="tabs">
    <button
      v-for="(_, tab) in tabs"
      :key="tab"
      :class="['tab-button', { active: currentTab === tab }]"
      @click="currentTab = tab"
    >
      {{ tab }}
    </button>

    <!-- 动态组件：根据 currentTab 的值切换组件 -->
    <component :is="tabs[currentTab]" class="tab-content"></component>
  </div>
</template>
```

#### 2. 使用字符串组件名

```vue
<script setup>
import { ref } from 'vue'

const currentView = ref('Home')
</script>

<template>
  <!-- 传入组件名字符串（需全局注册） -->
  <component :is="currentView"></component>
</template>
```

#### 3. 动态组件绑定 Props 和事件

```vue
<template>
  <component
    :is="currentComp"
    :user-id="123"
    :editable="true"
    @save="handleSave"
    @cancel="handleCancel"
  />
</template>
```

---

### 二、`<KeepAlive>` 缓存组件状态

当动态切换组件时，默认会销毁旧组件并创建新组件。使用 `<KeepAlive>` 可以**缓存组件实例**，保持其状态，避免重复渲染。

#### 1. 基本用法

```vue
<template>
  <KeepAlive>
    <component :is="currentTab"></component>
  </KeepAlive>
</template>
```

#### 2. 控制缓存行为

```vue
<template>
  <!-- include: 只有匹配的组件会被缓存 -->
  <KeepAlive :include="['Home', 'Settings']">
    <component :is="currentTab"></component>
  </KeepAlive>

  <!-- exclude: 匹配的组件不会被缓存 -->
  <KeepAlive :exclude="['AdminPanel']">
    <component :is="currentTab"></component>
  </KeepAlive>

  <!-- max: 最多缓存 10 个组件实例（LRU 策略） -->
  <KeepAlive :max="10">
    <component :is="currentTab"></component>
  </KeepAlive>
</template>
```

#### 3. 生命周期钩子

被 `<KeepAlive>` 缓存的组件会触发特殊的生命周期钩子：

```vue
<script setup>
import { onActivated, onDeactivated } from 'vue'

// 组件被激活时调用（从缓存中恢复）
onActivated(() => {
  console.log('组件被激活')
  // 恢复滚动位置、重新连接 WebSocket 等
})

// 组件被停用时调用（进入缓存）
onDeactivated(() => {
  console.log('组件被停用')
  // 暂停动画、断开连接等
})
</script>
```

> 注意：`onActivated` 在组件首次挂载时也会调用，`onDeactivated` 在组件卸载时也会调用。

---

### 三、异步组件 `defineAsyncComponent`

异步组件在需要时才加载，实现**代码分割**和**按需加载**，是大型应用性能优化的关键手段。

#### 1. 基本用法

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// 简单用法：直接传入返回 Promise 的函数
const AsyncComp = defineAsyncComponent(() =>
  import('./components/AsyncComp.vue')
)
</script>

<template>
  <AsyncComp />
</template>
```

#### 2. 完整配置选项

```vue
<script setup>
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'
import ErrorDisplay from './ErrorDisplay.vue'

const AsyncComp = defineAsyncComponent({
  // 加载函数（必须返回 Promise）
  loader: () => import('./components/AsyncComp.vue'),

  // 加载中显示的组件
  loadingComponent: LoadingSpinner,

  // 加载失败显示的组件
  errorComponent: ErrorDisplay,

  // 显示 loading 前的延迟（避免短暂加载导致的闪烁）
  delay: 200,

  // 加载超时时间
  timeout: 3000,

  // 是否 suspensible（与 Suspense 配合）
  suspensible: false
})
</script>
```

#### 3. 全局注册异步组件

```javascript
// main.js
import { createApp, defineAsyncComponent } from 'vue'
import App from './App.vue'

const app = createApp(App)

// 全局注册异步组件
app.component('AsyncComp', defineAsyncComponent(() =>
  import('./components/AsyncComp.vue')
))

app.mount('#app')
```

#### 4. Vue 3.5+ 服务端渲染激活控制

```javascript
import { defineAsyncComponent, hydrateOnIdle } from 'vue'

const AsyncComp = defineAsyncComponent({
  loader: () => import('./Comp.vue'),
  hydrate: hydrateOnIdle()  // 浏览器空闲时激活
})

// 其他激活策略
// hydrateOnVisible()      // 元素可见时激活
// hydrateOnMediaQuery('(min-width: 768px)')  // 媒体查询匹配时
// hydrateOnUserInteraction('click')  // 用户交互时激活
```



---

### 四、`<Teleport>` 传送组件

`<Teleport>` 允许你将组件的模板内容渲染到 DOM 中的其他位置，而不受组件层级限制。常用于模态框、通知、工具提示等需要"跳出"父容器的场景。

#### 1. 基本用法

```vue
<!-- Modal.vue -->
<template>
  <button @click="open = true">打开模态框</button>

  <!-- 将内容传送到 body 标签下 -->
  <Teleport to="body">
    <div v-if="open" class="modal">
      <div class="modal-content">
        <h2>模态框标题</h2>
        <p>这里是模态框内容</p>
        <button @click="open = false">关闭</button>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { ref } from 'vue'
const open = ref(false)
</script>

<style scoped>
.modal {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}
</style>
```

#### 2. 传送到指定元素

```vue
<Teleport to="#app">       <!-- 传送到 id="app" 的元素 -->
<Teleport to=".container"> <!-- 传送到 class="container" 的元素 -->
<Teleport to="[data-modal]"> <!-- 传送到属性选择器匹配的元素 -->
```

#### 3. 禁用传送（条件控制）

```vue
<Teleport to="body" :disabled="isMobile">
  <!-- disabled 为 true 时，内容渲染在原位置 -->
  <ModalContent />
</Teleport>
```

#### 4. 多个 Teleport 共享同一目标

```vue
<!-- 多个组件的 Teleport 可以指向同一个目标 -->
<Teleport to="#modals">
  <div>模态框 A</div>
</Teleport>

<Teleport to="#modals">
  <div>模态框 B</div>
</Teleport>

<!-- 最终 #modals 中会包含两个 div -->
```

---

### 五、`<Suspense>` 异步依赖等待

`<Suspense>` 用于在组件树中协调异步依赖，在异步组件加载期间显示 fallback 内容，加载完成后自动切换。

#### 1. 基本用法

```vue
<template>
  <Suspense>
    <!-- 默认插槽：异步内容 -->
    <template #default>
      <AsyncDashboard />
    </template>

    <!-- fallback 插槽：加载中显示的内容 -->
    <template #fallback>
      <div class="loading">加载中...</div>
    </template>
  </Suspense>
</template>

<script setup>
import { defineAsyncComponent } from 'vue'

const AsyncDashboard = defineAsyncComponent(() =>
  import('./Dashboard.vue')
)
</script>
```

#### 2. 配合异步 setup

`<Suspense>` 也能捕获组件中 `async setup()` 的异步操作：

```vue
<!-- UserProfile.vue -->
<script setup>
import { ref } from 'vue'

const user = ref(null)

// 顶层 await（需在 Suspense 中包裹）
const res = await fetch(`/api/users/${props.id}`)
user.value = await res.json()
</script>

<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <template #default>
      <UserProfile :id="1" />
    </template>
    <template #fallback>
      <SkeletonLoader />
    </template>
  </Suspense>
</template>
```

#### 3. 事件处理

```vue
<template>
  <Suspense
    @pending="handlePending"      <!-- 开始等待时触发 -->
    @resolve="handleResolve"      <!-- 解析完成时触发 -->
    @fallback="handleFallback"   <!-- fallback 显示时触发 -->
  >
    <template #default>
      <AsyncComponent />
    </template>
    <template #fallback>
      <Loading />
    </template>
  </Suspense>
</template>
```

#### 4. 与 `<Transition>` 和 `<KeepAlive>` 组合

```vue
<template>
  <RouterView v-slot="{ Component }">
    <template v-if="Component">
      <Transition mode="out-in">
        <KeepAlive>
          <Suspense>
            <!-- 主要内容 -->
            <component :is="Component"></component>

            <!-- 加载状态 -->
            <template #fallback>
              <div>页面加载中...</div>
            </template>
          </Suspense>
        </KeepAlive>
      </Transition>
    </template>
  </RouterView>
</template>
```

> 这是 Vue Router + Suspense + KeepAlive + Transition 的标准组合模式。

#### 5. 错误处理

`<Suspense>` 本身不提供错误处理，需配合 `onErrorCaptured` 或 `errorCaptured`：

```vue
<script setup>
import { onErrorCaptured } from 'vue'

onErrorCaptured((err, instance, info) => {
  console.error('捕获到错误:', err)
  // 返回 false 阻止错误继续向上传播
  return false
})
</script>

<template>
  <Suspense>
    <AsyncComponent />
    <template #fallback>
      <Loading />
    </template>
  </Suspense>
</template>
```

---

### 六、Fragment 多根节点

Vue 3 支持组件模板拥有**多个根节点**，无需额外的包裹元素。

```vue
<template>
  <!-- Vue 3 支持多根节点 -->
  <header>头部</header>
  <main>主要内容</main>
  <footer>底部</footer>
</template>
```

> Vue 2 中必须使用单个根元素包裹，Vue 3 不再有此限制。

---

### 七、本节总结

| 特性 | 作用 | 关键语法 |
|------|------|----------|
| **动态组件** | 根据数据切换组件 | `<component :is="Comp">` |
| **KeepAlive** | 缓存组件状态 | `<KeepAlive :include="['A']">` |
| **异步组件** | 按需加载，代码分割 | `defineAsyncComponent(() => import(...))` |
| **Teleport** | 将内容渲染到 DOM 其他位置 | `<Teleport to="body">` |
| **Suspense** | 统一处理异步加载状态 | `<Suspense><template #fallback>` |
| **Fragment** | 多根节点支持 | 无需包裹元素 |

> 💡 **核心思想**：Vue 3 的进阶组件特性让开发者能更灵活地控制组件的渲染时机、位置和状态，是构建大型、高性能应用的基础。

---

**下一节预告**：第9节将讲解 **Vue Router 4**，包括路由配置、动态路由、嵌套路由、导航守卫和编程式导航。

