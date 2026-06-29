---
title: 自定义指令与插件
---

## 🎯 第16节：自定义指令与插件

自定义指令和插件是 Vue 3 扩展框架能力的两种重要方式。自定义指令用于底层 DOM 操作，插件用于全局功能扩展。

---

### 一、自定义指令（Custom Directives）

自定义指令主要用于**重用涉及普通元素的底层 DOM 访问逻辑**。当内置指令无法满足需求时，自定义指令是最佳选择。

#### 1. 生命周期钩子

Vue 3 的自定义指令钩子与组件生命周期对齐：

| 钩子 | 触发时机 |
|------|----------|
| `created` | 元素创建后，属性和事件尚未生效 |
| `beforeMount` | 指令第一次绑定到元素时 |
| `mounted` | 元素被插入父元素时 |
| `beforeUpdate` | 绑定元素的父组件更新前 |
| `updated` | 绑定元素的父组件及子节点都更新后 |
| `beforeUnmount` | 绑定元素的父组件卸载前 |
| `unmounted` | 指令从元素上解绑后 |



#### 2. 钩子参数

每个钩子接收以下参数：

| 参数 | 说明 |
|------|------|
| `el` | 指令绑定的 DOM 元素 |
| `binding` | 包含 `value`、`oldValue`、`arg`、`modifiers`、`instance`、`dir` 的对象 |
| `vnode` | 绑定元素的底层 VNode |
| `prevVnode` | 更新前的 VNode（仅在 `beforeUpdate` 和 `updated` 中可用） |

```javascript
const myDirective = {
  mounted(el, binding, vnode, prevVnode) {
    console.log('值:', binding.value)      // 指令绑定的值
    console.log('参数:', binding.arg)       // v-directive:arg 中的 arg
    console.log('修饰符:', binding.modifiers)  // v-directive.modifier
    console.log('组件实例:', binding.instance)   // 当前组件实例
  }
}
```



#### 3. 局部注册（组件内）

```vue
<script setup>
// <script setup> 中，以 v 开头的驼峰命名变量自动成为自定义指令
const vFocus = {
  mounted: (el) => el.focus()
}

const vHighlight = {
  mounted(el, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  },
  updated(el, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  }
}
</script>

<template>
  <input v-focus />
  <p v-highlight="'lightblue'">高亮文本</p>
</template>
```

#### 4. 全局注册

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)

// 全局注册自定义指令
app.directive('focus', {
  mounted(el) {
    el.focus()
  }
})

app.directive('highlight', {
  mounted(el, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  },
  updated(el, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  }
})

app.mount('#app')
```



#### 5. 实战案例

**v-click-outside：点击外部关闭**

```javascript
// directives/clickOutside.js
export default {
  mounted(el, binding) {
    el._clickOutside = (event) => {
      if (!(el === event.target || el.contains(event.target))) {
        binding.value(event)
      }
    }
    document.addEventListener('click', el._clickOutside)
  },
  unmounted(el) {
    document.removeEventListener('click', el._clickOutside)
    delete el._clickOutside
  }
}
```

```vue
<template>
  <div v-click-outside="closeDropdown" class="dropdown">
    <button @click="toggle">菜单</button>
    <ul v-show="isOpen">
      <li>选项1</li>
      <li>选项2</li>
    </ul>
  </div>
</template>
```

**v-resize：监听元素尺寸变化**

```javascript
// directives/resize.js
export default {
  mounted(el, binding) {
    const observer = new ResizeObserver((entries) => {
      const { width, height } = entries[0].contentRect
      binding.value({ width, height })
    })
    observer.observe(el)
    el._resizeObserver = observer
  },
  unmounted(el) {
    el._resizeObserver?.disconnect()
    delete el._resizeObserver
  }
}
```

```vue
<template>
  <div v-resize="onResize" class="container">
    宽度: {{ width }}px, 高度: {{ height }}px
  </div>
</template>
```

**v-lazy：图片懒加载**

```javascript
// directives/lazy.js
export default {
  mounted(el, binding) {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          el.src = binding.value
          observer.unobserve(el)
        }
      })
    })
    observer.observe(el)
    el._lazyObserver = observer
  },
  unmounted(el) {
    el._lazyObserver?.disconnect()
  }
}
```

```vue
<template>
  <img v-lazy="imageUrl" :alt="alt" />
</template>
```



---

### 二、插件（Plugins）

Vue 插件是一个包含 `install` 方法的对象，用于扩展 Vue 的全局功能。

#### 1. 插件基本结构

```javascript
// plugins/myPlugin.js
export default {
  install(app, options) {
    // app: Vue 应用实例
    // options: 用户传入的选项

    // 1. 注册全局组件
    app.component('GlobalComp', GlobalComp)

    // 2. 注册全局指令
    app.directive('my-directive', myDirective)

    // 3. 注册全局属性（不推荐）
    app.config.globalProperties.$http = axios

    // 4. 提供全局依赖（推荐）
    app.provide('api', apiInstance)

    // 5. 添加全局 mixin
    app.mixin({
      mounted() {
        console.log('全局 mixin mounted')
      }
    })
  }
}
```

#### 2. 使用插件

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'
import MyPlugin from './plugins/myPlugin'

const app = createApp(App)

// 使用插件（可传入选项）
app.use(MyPlugin, { apiBaseUrl: 'https://api.example.com' })

app.mount('#app')
```

#### 3. 实战：Toast 通知插件

```javascript
// plugins/toast.js
import { createApp, h, ref } from 'vue'
import ToastComponent from './Toast.vue'

export default {
  install(app) {
    // 创建 Toast 容器
    const toastContainer = document.createElement('div')
    document.body.appendChild(toastContainer)

    // 创建 Toast 应用实例
    const toastApp = createApp({
      setup() {
        const toasts = ref([])

        const add = (message, type = 'info', duration = 3000) => {
          const id = Date.now()
          toasts.value.push({ id, message, type })
          setTimeout(() => {
            toasts.value = toasts.value.filter(t => t.id !== id)
          }, duration)
        }

        return { toasts, add }
      },
      render() {
        return h('div', { class: 'toast-container' },
          this.toasts.map(toast =>
            h(ToastComponent, {
              key: toast.id,
              message: toast.message,
              type: toast.type
            })
          )
        )
      }
    })

    toastApp.mount(toastContainer)

    // 暴露全局方法
    app.config.globalProperties.$toast = {
      success: (msg, duration) => toastApp._instance.exposed.add(msg, 'success', duration),
      error: (msg, duration) => toastApp._instance.exposed.add(msg, 'error', duration),
      info: (msg, duration) => toastApp._instance.exposed.add(msg, 'info', duration)
    }
  }
}
```

```vue
<!-- 组件中使用 -->
<script setup>
import { getCurrentInstance } from 'vue'

const { proxy } = getCurrentInstance()
proxy.$toast.success('操作成功！')
</script>
```

---

### 三、自定义指令 vs 组件 vs Composables

| 方式 | 用途 | 适用场景 |
|------|------|----------|
| **组件** | UI 复用 | 需要模板、样式、逻辑的完整 UI 单元 |
| **Composables** | 有状态逻辑复用 | 跨组件的状态管理和业务逻辑 |
| **自定义指令** | 底层 DOM 操作 | 聚焦、高亮、懒加载、事件监听等 DOM 相关行为 |

> 💡 **原则**：只有当功能**只能通过直接 DOM 操作实现**时，才使用自定义指令。优先使用组件和 Composables。

---

### 四、本节总结

| 概念 | 要点 |
|------|------|
| **自定义指令** | 重用底层 DOM 访问逻辑，以 `v-` 前缀使用 |
| **生命周期钩子** | `created` → `beforeMount` → `mounted` → `beforeUpdate` → `updated` → `beforeUnmount` → `unmounted` |
| **全局注册** | `app.directive('name', directiveObj)` |
| **局部注册** | `<script setup>` 中以 `v` 开头的驼峰变量 |
| **插件** | 包含 `install(app, options)` 方法的对象 |
| **插件功能** | 注册全局组件、指令、属性、mixin、provide |

> 💡 **核心思想**：自定义指令和插件是 Vue 3 的扩展机制。自定义指令专注于 DOM 操作，插件专注于全局功能注入。合理使用它们可以让代码更加模块化和可复用。

---

**下一节预告**：第17节将讲解 **服务端渲染（SSR）**，包括 Nuxt 3 简介、SSR 原理、hydration 和 SEO 优化。

