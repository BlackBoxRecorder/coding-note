---
title: 模板语法与指令
---

## 🎯 第2节：模板语法与指令

Vue 3 的模板语法基于标准 HTML，通过**指令**（Directives）实现声明式数据绑定。指令是带有 `v-` 前缀的特殊属性，用于在 DOM 上执行响应式更新。

---

### 一、文本插值（Text Interpolation）

#### 1. `{{ }}` 插值表达式

最常用的语法，用于将数据渲染到标签体中：

```vue
<template>
  <p>{{ message }}</p>
  <p>{{ count + 1 }}</p>
  <p>{{ ok ? 'YES' : 'NO' }}</p>
  <p>{{ message.split('').reverse().join('') }}</p>
</template>

<script setup>
import { ref } from 'vue'
const message = ref('Hello Vue 3!')
const count = ref(0)
const ok = ref(true)
</script>
```

**注意**：
- 插值内支持**JavaScript 表达式**，但不支持语句（如 `if`、`for`）
- 不能访问用户自定义的全局变量，只能访问 Vue 暴露的白名单全局对象（如 `Math`、`Date`）
- 每次组件更新时都会重新求值，应避免在插值中写复杂逻辑

#### 2. `v-text` 指令

与 `{{ }}` 等效，但会**替换整个元素的文本内容**：

```vue
<h1 v-text="title"></h1>
<!-- 等价于 -->
<h1>{{ title }}</h1>
```

#### 3. `v-html` 指令

用于输出原始 HTML（慎用，有 XSS 风险）：

```vue
<script setup>
import { ref } from 'vue'
const rawHtml = ref('<span style="color: red">红色文字</span>')
</script>

<template>
  <div v-html="rawHtml"></div>
  <!-- 渲染结果：<div><span style="color: red">红色文字</span></div> -->
</template>
```

---

### 二、属性绑定 `v-bind`

用于动态绑定 HTML 属性或组件 Props。

#### 1. 基础语法

```vue
<!-- 完整写法 -->
<a v-bind:href="url">链接</a>
<img v-bind:src="imagePath" v-bind:alt="description">

<!-- 简写（强烈推荐） -->
<a :href="url">链接</a>
<img :src="imagePath" :alt="description">
```

#### 2. 绑定多个属性

使用**无参 `v-bind`** 绑定整个对象：

```vue
<script setup>
const attrs = {
  id: 'unique-id',
  class: 'container',
  style: 'color: blue'
}
</script>

<template>
  <div v-bind="attrs"></div>
  <!-- 等价于 -->
  <div id="unique-id" class="container" style="color: blue"></div>
</template>
```

#### 3. Vue 3.4+ 的简写增强

当属性名和变量名**相同**时，可以进一步简写：

```vue
<!-- Vue 3.4 之前 -->
<img :src="src" :alt="alt">

<!-- Vue 3.4+ 简写 -->
<img :src :alt>
```

#### 4. 动态属性名

使用方括号绑定动态属性：

```vue
<a :[attributeName]="url">链接</a>
<!-- 如果 attributeName = 'href'，则等价于 :href="url" -->
```

---

### 三、Class 与 Style 绑定

Vue 对 `class` 和 `style` 做了特殊增强，支持对象和数组语法。

#### 1. 绑定 Class

**对象语法**（根据布尔值切换）：

```vue
<script setup>
import { ref } from 'vue'
const isActive = ref(true)
const hasError = ref(false)
</script>

<template>
  <!-- 对象语法 -->
  <div :class="{ active: isActive, 'text-danger': hasError }"></div>

  <!-- 可以绑定一个对象变量 -->
  <div :class="classObject"></div>
</template>
```

**数组语法**（应用多个 class）：

```vue
<template>
  <div :class="['card', status === 1 ? 'success' : 'error', { active: isActive }]"></div>
</template>
```

#### 2. 绑定 Style

```vue
<template>
  <!-- 对象语法 -->
  <div :style="{ color: textColor, fontSize: fontSize + 'px' }"></div>

  <!-- 数组语法（多个样式对象合并） -->
  <div :style="[baseStyles, overrideStyles]"></div>
</template>
```

---

### 四、条件渲染

#### 1. `v-if`、`v-else-if`、`v-else`

根据条件**创建或销毁** DOM 元素：

```vue
<template>
  <div v-if="status === 1">启用</div>
  <div v-else-if="status === 2">禁用</div>
  <div v-else>未知状态</div>
</template>
```

#### 2. `v-show`

通过切换 `display: none` 控制显示/隐藏，**DOM 始终存在**：

```vue
<template>
  <div v-show="visible">弹窗内容</div>
</template>
```

#### 3. `v-if` vs `v-show` 对比

| 特性 | `v-if` | `v-show` |
|------|--------|----------|
| **原理** | 条件不满足时销毁 DOM | 切换 `display: none` |
| **初始渲染** | 条件为 false 时不渲染 | 始终渲染 |
| **切换开销** | 高（DOM 创建/销毁） | 低（仅 CSS 切换） |
| **适用场景** | 条件很少变化 | 频繁切换显示/隐藏 |

**建议**：需要频繁切换时用 `v-show`，条件很少变化时用 `v-if`。

---

### 五、列表渲染 `v-for`

用于遍历数组、对象、数字范围。

#### 1. 遍历数组

```vue
<script setup>
import { ref } from 'vue'
const userList = ref([
  { id: 1, name: '张三', age: 25 },
  { id: 2, name: '李四', age: 30 },
  { id: 3, name: '王五', age: 28 }
])
</script>

<template>
  <ul>
    <li v-for="item in userList" :key="item.id">
      {{ item.name }} - {{ item.age }}岁
    </li>
  </ul>
</template>
```

#### 2. 获取索引

```vue
<li v-for="(item, index) in userList" :key="item.id">
  {{ index + 1 }}. {{ item.name }}
</li>
```

#### 3. 遍历对象

```vue
<script setup>
const user = ref({ name: '张三', age: 25, city: '北京' })
</script>

<template>
  <ul>
    <li v-for="(value, key, index) in user" :key="key">
      {{ index }}. {{ key }}: {{ value }}
    </li>
  </ul>
</template>
```

#### 4. 遍历数字范围

```vue
<span v-for="n in 5" :key="n">{{ n }}</span>
<!-- 输出：1 2 3 4 5 -->
```

#### 5. 关于 `key` 的重要性

**`key` 是 `v-for` 的必需属性**，用于 Vue 的 Diff 算法识别节点：

```vue
<!-- ✅ 推荐：使用唯一标识 -->
<li v-for="item in list" :key="item.id">

<!-- ❌ 不推荐：使用 index 作为 key（列表增删改排序时会出问题） -->
<li v-for="(item, index) in list" :key="index">
```

> ⚠️ **重要**：当列表会**增删改排序**时，绝对不要用 `index` 作为 `key`，否则会导致状态错乱和渲染性能问题。

---

### 六、事件处理 `v-on`

#### 1. 基础语法

```vue
<!-- 完整写法 -->
<button v-on:click="handleClick">点击</button>

<!-- 简写（强烈推荐） -->
<button @click="handleClick">点击</button>

<!-- 直接写表达式 -->
<button @click="count++">+1</button>

<!-- 传参 -->
<button @click="handleClick('参数')">传参</button>

<!-- 同时访问事件对象 -->
<button @click="handleClick('参数', $event)">传参+事件</button>
```

#### 2. 事件修饰符

Vue 提供了丰富的事件修饰符，让事件处理更简洁：

| 修饰符 | 作用 | 示例 |
|--------|------|------|
| `.stop` | 阻止事件冒泡 | `@click.stop="handler"` |
| `.prevent` | 阻止默认行为 | `@submit.prevent="onSubmit"` |
| `.capture` | 使用事件捕获模式 | `@click.capture="handler"` |
| `.self` | 只有点击元素本身才触发 | `@click.self="handler"` |
| `.once` | 只触发一次 | `@click.once="handler"` |
| `.passive` | 不阻止默认行为（提升滚动性能） | `@scroll.passive="handler"` |

**修饰符可以链式组合**：

```vue
<!-- 阻止冒泡且阻止默认行为 -->
<a @click.stop.prevent="handleClick">链接</a>

<!-- 按键修饰符 -->
<input @keyup.enter="submit" />
<input @keyup.esc="cancel" />
```

#### 3. 按键修饰符

```vue
<!-- 常用按键 -->
<input @keyup.enter="submit" />     <!-- 回车 -->
<input @keyup.esc="cancel" />       <!-- ESC -->
<input @keyup.space="jump" />       <!-- 空格 -->

<!-- 系统修饰符 -->
<button @click.ctrl="handleCtrlClick">Ctrl + 点击</button>
<button @click.shift="handleShiftClick">Shift + 点击</button>
<button @click.meta="handleCmdClick">Cmd/Ctrl + 点击</button>

<!-- 精确修饰符（只有指定按键按下时才触发） -->
<button @click.ctrl.exact="handleExact">仅 Ctrl 点击</button>
```

---

### 七、双向绑定 `v-model`

`v-model` 是 Vue 最强大的指令，实现表单输入和应用状态之间的**双向绑定**。

#### 1. 基本原理

`v-model` 本质上是以下两个操作的**语法糖**：

```vue
<!-- v-model 简写 -->
<input v-model="message" />

<!-- 等价于 -->
<input
  :value="message"
  @input="message = $event.target.value"
/>
```

#### 2. 不同表单元素的使用

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')
const checked = ref(false)
const selected = ref('')
const picked = ref('one')
const checkedNames = ref([])
</script>

<template>
  <!-- 文本输入 -->
  <input v-model="message" placeholder="输入内容" />

  <!-- 复选框（布尔值） -->
  <input type="checkbox" v-model="checked" />

  <!-- 复选框（数组） -->
  <input type="checkbox" value="Jack" v-model="checkedNames" />
  <input type="checkbox" value="John" v-model="checkedNames" />

  <!-- 单选按钮 -->
  <input type="radio" value="one" v-model="picked" />
  <input type="radio" value="two" v-model="picked" />

  <!-- 下拉选择 -->
  <select v-model="selected">
    <option disabled value="">请选择</option>
    <option>A</option>
    <option>B</option>
    <option>C</option>
  </select>
</template>
```

#### 3. `v-model` 修饰符

| 修饰符 | 作用 | 示例 |
|--------|------|------|
| `.lazy` | 失去焦点后同步（替代 input 事件） | `v-model.lazy="msg"` |
| `.number` | 自动转为数字类型 | `v-model.number="age"` |
| `.trim` | 自动去除首尾空格 | `v-model.trim="name"` |

#### 4. 组件上的 `v-model`

Vue 3 中组件的 `v-model` 默认绑定 `modelValue` prop：

```vue
<!-- 父组件 -->
<Child v-model="count" />

<!-- 等价于 -->
<Child :modelValue="count" @update:modelValue="count = $event" />
```

子组件中使用 `defineModel()`（Vue 3.4+）：

```vue
<!-- 子组件 Child.vue -->
<script setup>
const modelValue = defineModel()  // 自动处理 modelValue 和 update:modelValue
</script>

<template>
  <input v-model="modelValue" />
</template>
```

也可以自定义 `v-model` 名称：

```vue
<!-- 父组件 -->
<Child v-model:title="pageTitle" />

<!-- 子组件 -->
<script setup>
const title = defineModel('title')
</script>
```

---

### 八、其他常用指令

| 指令 | 作用 | 示例 |
|------|------|------|
| `v-once` | 只渲染一次，后续更新跳过 | `<span v-once>{{ msg }}</span>` |
| `v-pre` | 跳过编译，显示原始 Mustache 标签 | `<span v-pre>{{ 不会被编译 }}</span>` |
| `v-cloak` | 配合 CSS 隐藏未编译的 Mustache | `<div v-cloak>{{ msg }}</div>` |
| `v-memo` | 条件缓存子树（性能优化） | `<div v-memo="[valueA, valueB]">...</div>` |

---

### 九、本节总结

| 概念 | 关键语法 | 用途 |
|------|----------|------|
| **文本插值** | `{{ }}`、`v-text`、`v-html` | 显示数据 |
| **属性绑定** | `v-bind:` 或 `:` | 动态绑定属性 |
| **条件渲染** | `v-if`、`v-show` | 控制显示/隐藏 |
| **列表渲染** | `v-for` + `:key` | 遍历数据 |
| **事件处理** | `@事件` + 修饰符 | 处理用户交互 |
| **双向绑定** | `v-model` + 修饰符 | 表单数据同步 |

> 💡 **核心思想**：Vue 模板语法的本质是将**数据**与**DOM**建立声明式绑定，数据变化时视图自动更新。

---

**下一节预告**：第3节将讲解 **响应式系统基础**，深入理解 `ref()`、`reactive()` 的原理与使用场景，以及 Vue 3 基于 Proxy 的响应式机制。

