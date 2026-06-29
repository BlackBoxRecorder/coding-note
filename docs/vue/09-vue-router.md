---
title: Vue Router 4
---

## 🎯 第9节：Vue Router 4

Vue Router 4 是 Vue 3 的官方路由管理器，它深度集成 Vue 3 的响应式系统和组合式 API，提供了声明式导航、动态路由匹配、导航守卫等强大功能。

---

### 一、安装与基础配置

#### 1. 安装

```bash
npm install vue-router@4
```

#### 2. 创建路由配置

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/about',
    name: 'About',
    component: () => import('../views/About.vue') // 懒加载
  }
]

const router = createRouter({
  history: createWebHistory(),  // HTML5 History 模式
  routes
})

export default router
```

#### 3. 挂载到应用

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(router)
app.mount('#app')
```

#### 4. 在模板中使用

```vue
<template>
  <nav>
    <!-- 声明式导航 -->
    <router-link to="/">首页</router-link>
    <router-link :to="{ name: 'About' }">关于</router-link>

    <!-- 激活状态样式 -->
    <router-link to="/" active-class="active-link">首页</router-link>
  </nav>

  <!-- 路由出口：匹配到的组件渲染在这里 -->
  <router-view></router-view>
</template>
```



---

### 二、组合式 API 中的路由操作

在 `<script setup>` 中，使用 `useRouter` 和 `useRoute` 替代 Vue 2 的 `this.$router` 和 `this.$route`。

```vue
<script setup>
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

// 编程式导航
function goToAbout() {
  router.push('/about')
}

// 使用命名路由 + 参数
function goToUser(userId) {
  router.push({
    name: 'User',
    params: { id: userId }
  })
}

// 替换当前路由（不保留历史记录）
function replaceToHome() {
  router.replace('/')
}

// 前进/后退
function goBack() {
  router.back()
}

// 获取当前路由信息
console.log('当前路径:', route.path)
console.log('路由参数:', route.params)
console.log('查询参数:', route.query)
console.log('路由元信息:', route.meta)
</script>
```

> `route` 对象是**响应式**的，可以直接在模板中使用，也可以通过 `watch` 监听其属性变化。

---

### 三、动态路由匹配

动态路由用于匹配包含变量的路径，如用户详情页 `/user/123`。

#### 1. 定义动态路由

```javascript
const routes = [
  {
    path: '/user/:id',        // :id 是动态参数
    name: 'User',
    component: () => import('../views/User.vue'),
    props: true                // 将路由参数作为 props 传递给组件
  },
  {
    path: '/post/:id(\\d+)',  // 正则匹配：只匹配数字
    component: () => import('../views/Post.vue')
  },
  {
    path: '/files/:path(.*)*', // 贪婪匹配：匹配所有路径
    component: () => import('../views/Files.vue')
  }
]
```

#### 2. 在组件中获取参数

```vue
<script setup>
import { useRoute, watch } from 'vue-router'

const route = useRoute()

// 方式1：直接使用 route.params
console.log(route.params.id)

// 方式2：通过 props 接收（推荐）
const props = defineProps(['id'])

// 方式3：监听参数变化（组件复用时）
watch(
  () => route.params.id,
  async (newId) => {
    userData.value = await fetchUser(newId)
  }
)
</script>
```

> 当从 `/user/1` 跳转到 `/user/2` 时，组件实例会被**复用**，不会触发 `onMounted`，因此需要通过 `watch` 监听参数变化。

---

### 四、嵌套路由

嵌套路由用于构建具有层级关系的页面结构，如后台管理系统的侧边栏布局。

```javascript
const routes = [
  {
    path: '/users',
    component: () => import('@/views/users/UserLayout.vue'), // 父布局
    children: [
      {
        path: '',              // 默认子路由 /users
        name: 'UserList',
        component: () => import('@/views/users/UserList.vue')
      },
      {
        path: ':id',           // /users/123
        name: 'UserDetail',
        component: () => import('@/views/users/UserDetail.vue')
      },
      {
        path: ':id/edit',      // /users/123/edit
        name: 'UserEdit',
        component: () => import('@/views/users/UserEdit.vue')
      }
    ]
  }
]
```

父组件布局：

```vue
<!-- UserLayout.vue -->
<template>
  <div class="user-layout">
    <aside class="sidebar">
      <h2>用户管理</h2>
      <nav>
        <router-link to="/users">用户列表</router-link>
      </nav>
    </aside>

    <main class="content">
      <!-- 子路由渲染在这里 -->
      <router-view />
    </main>
  </div>
</template>
```

---

### 五、导航守卫

导航守卫用于控制路由访问权限、执行预处理逻辑。Vue Router 4 提供三类守卫。

#### 1. 全局守卫

```javascript
// src/router/index.js

// 全局前置守卫：导航触发时执行
router.beforeEach((to, from) => {
  // to: 目标路由对象
  // from: 离开的路由对象

  const isAuthenticated = checkUserAuth()

  // 需要登录但未登录
  if (to.meta.requiresAuth && !isAuthenticated) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }

  // 返回 true 或 undefined 表示放行
  return true
})

// 全局解析守卫：导航确认前执行
router.beforeResolve((to, from) => {
  // 所有组件内守卫和异步组件解析完成后调用
})

// 全局后置钩子：导航完成后执行（不能改变导航）
router.afterEach((to, from) => {
  // 修改页面标题
  document.title = to.meta.title || '默认标题'
})
```

#### 2. 路由独享守卫

```javascript
const routes = [
  {
    path: '/admin',
    component: Admin,
    meta: { requiresAuth: true, roles: ['admin'] },
    beforeEnter: (to, from) => {
      // 只在进入该路由时触发
      const userRole = getUserRole()
      if (!to.meta.roles.includes(userRole)) {
        return { path: '/unauthorized' }
      }
    }
  }
]
```

#### 3. 组件级守卫（组合式 API）

```vue
<script setup>
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'

// 离开当前路由前
onBeforeRouteLeave((to, from) => {
  const answer = window.confirm('您有未保存的更改，确定要离开吗？')
  if (!answer) return false  // 取消导航
})

// 当前路由改变但组件复用时（如 /user/1 → /user/2）
onBeforeRouteUpdate(async (to, from) => {
  // 根据新参数重新获取数据
  userData.value = await fetchUser(to.params.id)
})
</script>
```

> 注意：组合式 API 中没有 `onBeforeRouteEnter`，因为 `setup` 在组件创建前执行。如需在进入前获取数据，可在 `beforeEnter` 路由守卫中处理。

#### 4. 完整的导航解析流程

```
① 导航被触发
    ↓
② 调用失活组件的 beforeRouteLeave
    ↓
③ 调用全局 beforeEach
    ↓
④ 调用重用组件的 beforeRouteUpdate
    ↓
⑤ 调用路由独享的 beforeEnter
    ↓
⑥ 解析异步路由组件
    ↓
⑦ 调用激活组件的 beforeRouteEnter
    ↓
⑧ 调用全局 beforeResolve
    ↓
⑨ 导航被确认（URL 改变）
    ↓
⑩ 调用全局 afterEach
    ↓
⑪ 触发 DOM 更新
    ↓
⑫ 执行 beforeRouteEnter 中 next 的回调
```



---

### 六、动态路由（运行时添加/删除）

动态路由用于根据用户权限或后端数据在运行时添加路由，是后台管理系统的核心功能。

```javascript
// 定义所有可用路由
const asyncRoutes = [
  {
    path: '/user-management',
    name: 'UserManagement',
    component: () => import('../views/admin/UserManagement.vue'),
    meta: { roles: ['admin', 'superadmin'] }
  },
  {
    path: '/system-settings',
    name: 'SystemSettings',
    component: () => import('../views/admin/SystemSettings.vue'),
    meta: { roles: ['superadmin'] }
  }
]

// 根据用户角色筛选路由
function filterAsyncRoutes(routes, roles) {
  return routes.filter(route => {
    if (route.meta?.roles) {
      return roles.some(role => route.meta.roles.includes(role))
    }
    return true
  })
}

// 登录后动态添加路由
export function generateRoutes(userRoles) {
  const accessedRoutes = filterAsyncRoutes(asyncRoutes, userRoles)
  accessedRoutes.forEach(route => {
    router.addRoute(route)  // 动态添加路由
  })
  return accessedRoutes
}

// 删除路由
router.removeRoute('UserManagement')

// 检查路由是否存在
console.log(router.hasRoute('UserManagement'))

// 获取所有路由记录
console.log(router.getRoutes())
```



---

### 七、路由元信息 `meta`

`meta` 字段用于存储路由的额外信息，如标题、权限、是否缓存等。

```javascript
const routes = [
  {
    path: '/dashboard',
    component: Dashboard,
    meta: {
      title: '仪表盘',
      requiresAuth: true,
      roles: ['admin'],
      keepAlive: true,
      icon: 'dashboard'
    }
  }
]
```

在守卫中使用：

```javascript
router.beforeEach((to, from) => {
  // 设置页面标题
  document.title = to.meta.title || '默认标题'

  // 权限验证
  if (to.meta.requiresAuth && !isLoggedIn()) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }
})
```

---

### 八、登录鉴权实战

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  { path: '/', name: 'Home', component: () => import('@/views/Home.vue') },
  { path: '/login', name: 'Login', component: () => import('@/views/Login.vue') },
  {
    path: '/profile',
    name: 'Profile',
    component: () => import('@/views/Profile.vue'),
    meta: { requiresAuth: true }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// 白名单
const whiteList = ['/login', '/register']

router.beforeEach((to, from) => {
  const token = localStorage.getItem('token')

  if (token) {
    // 已登录
    if (to.path === '/login') {
      return { path: '/' }  // 已登录访问登录页，重定向到首页
    }
    return true
  } else {
    // 未登录
    if (whiteList.includes(to.path)) {
      return true  // 白名单放行
    }
    return {
      path: '/login',
      query: { redirect: to.fullPath }  // 携带原目标地址
    }
  }
})

// 登录成功后跳回原页面
// Login.vue
function handleLogin() {
  // ... 登录逻辑
  const redirect = route.query.redirect || '/'
  router.replace(redirect)
}
```



---

### 九、本节总结

| 概念 | 要点 |
|------|------|
| **createRouter** | 创建路由实例，需指定 history 模式 |
| **useRouter/useRoute** | 组合式 API 中获取路由实例和当前路由 |
| **动态路由** | `path: '/user/:id'`，组件复用时需监听参数 |
| **嵌套路由** | `children` 配置，父组件需包含 `<router-view>` |
| **导航守卫** | `beforeEach`/`beforeEnter`/`onBeforeRouteLeave` |
| **动态添加路由** | `router.addRoute()` / `router.removeRoute()` |
| **路由元信息** | `meta` 存储标题、权限、缓存等额外信息 |

> 💡 **核心思想**：Vue Router 4 与 Vue 3 的组合式 API 深度集成，通过 `useRouter` 和 `useRoute` 实现响应式路由操作，导航守卫提供完整的权限控制链路。

---

**下一节预告**：第10节将讲解 **Pinia 状态管理**，包括 Store 定义、State/Getter/Action、组合式 Store 和持久化插件。

