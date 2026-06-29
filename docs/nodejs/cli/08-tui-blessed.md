---
title: 传统 TUI — Blessed / Neo-blessed
---

# 模块 8：传统 TUI — Blessed / Neo-blessed

Blessed 是 Node.js 生态中最早的高级别终端界面库，提供了一套完整的 widget 系统（Screen、Box、List、Form、Table、ProgressBar 等），让你像构建 GUI 一样构建 TUI。虽然原项目维护已放缓，但其分支 neo-blessed 和新兴替代方案仍在延续这一范式。

---

## 一、Blessed 的历史与现状

### 原项目（chjj/blessed）

Blessed 由 Christopher Jeffrey 创建，是 Node.js 生态中最全面的 TUI 库之一。它提供了：

- **丰富的 Widget 集合**：Box、List、Form、Table、ProgressBar、Log、Image、Terminal 等
- **完整的布局系统**：绝对定位、百分比、网格、自动边距
- **事件系统**：键盘、鼠标、焦点、悬停
- **样式系统**：颜色、属性、透明度、阴影、边框
- **高级特性**：多屏幕、 artificial cursor、截图、剪贴板

**现状**：原 blessed 项目已多年未维护，存在 Node.js 新版本兼容性问题。

### Neo-blessed

Neo-blessed 是社区维护的分支，修复了原 blessed 的兼容性 bug，支持更新的 Node.js 版本。API 与原 blessed 基本保持一致，是现有 blessed 项目的推荐迁移目标。

```bash
# 原 blessed（不推荐新项目使用）
npm install blessed

# 推荐：neo-blessed
npm install neo-blessed
```

### 现代替代：@unblessed/core

2025 年出现的新项目，基于 TypeScript 重写，采用依赖注入架构，目标是成为"平台无关的 TUI 核心"。目前处于 alpha 阶段，但代表了 blessed 范式的未来方向。

---

## 二、核心架构：Screen → Element → Widget

Blessed 的架构是经典的 GUI 框架模式：

```
Screen（画布/根容器）
  └── Element（所有可视元素的基类）
        ├── Box（基础容器）
        │     ├── Text（文本）
        │     ├── Line（线条）
        │     └── BigText（大字）
        ├── List（列表）
        │     ├── ListTable（表格列表）
        │     ├── FileManager（文件管理器）
        │     └── Listbar（横向菜单）
        ├── Form（表单）
        │     ├── Textarea（多行输入）
        │     ├── Textbox（单行输入）
        │     ├── Button（按钮）
        │     ├── Checkbox（复选框）
        │     └── RadioSet / RadioButton（单选）
        ├── ProgressBar（进度条）
        ├── Log（日志）
        ├── Table（表格）
        └── Prompt / Question / Message / Loading（弹窗）
```

### 1. Screen — 根画布

`Screen` 是所有 blessed 应用的入口，代表整个终端窗口：

```javascript
import blessed from 'neo-blessed';

const screen = blessed.screen({
  smartCSR: true,        // 智能屏幕重绘优化
  title: 'My Dashboard', // 终端窗口标题
  autoPadding: true,     // 自动考虑 border/padding 定位子元素
  dockBorders: true,     // 自动对接相邻边框
  fullUnicode: true,     // 支持东亚双宽字符
});

// 全局退出键
screen.key(['escape', 'q', 'C-c'], () => {
  process.exit(0);
});

// 渲染
screen.render();
```

**Screen 关键配置**：

| 选项 | 说明 |
|------|------|
| `smartCSR` | 对所有元素执行 CSR 优化，减少闪烁 |
| `fastCSR` | 仅对屏幕边缘 20 列内的元素执行 CSR，更快但可能闪烁 |
| `useBCE` | 利用终端的 back_color_erase 优化（背景色清除） |
| `autoPadding` | 子元素定位时自动考虑父元素的 border 和 padding |
| `dockBorders` | 相邻元素的边框自动对接（┼ 而非 重叠） |
| `fullUnicode` | 支持双宽字符、UTF-16 代理对、组合字符 |
| `cursor.artificial` | 使用 blessed 自定义光标（隐藏终端原生光标） |
| `sendFocus` | 发送焦点事件（需要终端支持 focus 协议） |

### 2. Box — 基础容器

`Box` 是所有容器 widget 的基类，支持边框、内边距、内容、样式：

```javascript
const box = blessed.box({
  top: 'center',
  left: 'center',
  width: '50%',
  height: '50%',
  content: 'Hello {bold}world{/bold}!',
  tags: true, // 启用内容标签解析
  border: {
    type: 'line',
  },
  style: {
    fg: 'white',
    bg: 'blue',
    border: {
      fg: '#f0f0f0',
    },
    hover: {
      bg: 'green',
    },
  },
});

screen.append(box);
screen.render();
```

**定位方式**：

```javascript
// 绝对像素
top: 5, left: 10

// 百分比
top: '10%', left: '20%', width: '60%', height: '80%'

// 居中
top: 'center', left: 'center'

// 右下对齐
right: 2, bottom: 1

// 混合
top: 1, left: 'center', width: 'shrink', height: 3
```

**shrink**：根据内容自动调整尺寸。

### 3. 样式系统

Blessed 的样式系统非常强大，支持颜色、属性、透明度、阴影：

```javascript
style: {
  fg: 'blue',           // 前景色（16 色名、256 色索引、hex）
  bg: 'black',          // 背景色
  bold: true,
  underline: false,
  blink: false,
  inverse: false,       // 反色
  invisible: false,
  transparent: true,    // 50% 透明度（通过颜色混合算法）
  shadow: true,         // 右下角半透明阴影
  border: {
    fg: 'blue',
    bg: 'red',
  },
  scrollbar: {
    bg: 'blue',
  },
  focus: {              // 聚焦时样式
    bg: 'red',
    border: { fg: 'green' },
  },
  hover: {              // 悬停时样式（需启用鼠标）
    bg: 'red',
  },
}
```

**颜色值**：
- 16 色名：`black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white` 及 `light-*` 变体
- 256 色索引：`196`
- Hex：`#ff0000`

---

## 三、列表与交互组件

### 1. List — 可选择列表

```javascript
const list = blessed.list({
  parent: screen, // 或 screen.append(list)
  top: 3,
  left: 3,
  width: 30,
  height: 10,
  items: ['React', 'Vue', 'Svelte', 'Angular', 'Solid'],
  keys: true,      // 启用方向键导航
  vi: true,        // 启用 vi 键（j/k 上下）
  mouse: true,     // 启用鼠标点击
  style: {
    selected: {
      bg: 'blue',
      fg: 'white',
      bold: true,
    },
    item: {
      fg: 'white',
    },
  },
  border: {
    type: 'line',
  },
  label: ' Frameworks ',
});

list.on('select', (item, index) => {
  console.log(`Selected: ${item.getText()} at index ${index}`);
  screen.destroy();
  process.exit(0);
});

list.focus();
screen.render();
```

**List 事件**：
- `select`：选中项时触发
- `cancel`：按 Esc 取消时触发
- `action`：select 或 cancel 时触发

### 2. ListTable — 表格列表

```javascript
const table = blessed.listtable({
  top: 'center',
  left: 'center',
  data: [
    ['Name', 'Age', 'Role'],
    ['Alice', '28', 'Dev'],
    ['Bob', '34', 'PM'],
    ['Charlie', '25', 'QA'],
  ],
  border: {
    type: 'line',
  },
  style: {
    header: {
      fg: 'blue',
      bold: true,
    },
    cell: {
      fg: 'white',
    },
  },
  align: 'left',
});

screen.append(table);
screen.render();
```

### 3. FileManager — 文件管理器

```javascript
const fm = blessed.filemanager({
  cwd: process.cwd(),
  border: {
    type: 'line',
  },
  style: {
    selected: { bg: 'blue' },
  },
  keys: true,
  vi: true,
});

fm.on('file', (file) => {
  console.log(`Selected file: ${file}`);
});

screen.append(fm);
fm.refresh();
screen.render();
```

---

## 四、表单组件

### 1. Form — 表单容器

```javascript
const form = blessed.form({
  parent: screen,
  keys: true,
  vi: true,
  border: {
    type: 'line',
  },
  title: 'Login',
});

const username = blessed.textbox({
  parent: form,
  top: 1,
  left: 2,
  height: 1,
  name: 'username',
  input: true,
  inputOnFocus: true,
  content: 'username',
  style: {
    focus: { bg: 'blue' },
  },
});

const password = blessed.textbox({
  parent: form,
  top: 3,
  left: 2,
  height: 1,
  name: 'password',
  censor: true, // 用 * 掩盖
  inputOnFocus: true,
  content: 'password',
});

const submit = blessed.button({
  parent: form,
  top: 5,
  left: 2,
  height: 1,
  content: 'Submit',
  style: {
    bg: 'green',
    focus: { bg: 'red' },
  },
});

submit.on('press', () => {
  form.submit();
});

form.on('submit', (data) => {
  console.log('Submitted:', data);
  // data: { username: '...', password: '...' }
});

username.focus();
screen.render();
```

### 2. Checkbox 与 RadioButton

```javascript
const checkbox = blessed.checkbox({
  parent: form,
  top: 7,
  left: 2,
  text: 'Remember me',
  checked: true,
});

checkbox.on('check', () => console.log('Checked'));
checkbox.on('uncheck', () => console.log('Unchecked'));

const radioSet = blessed.radioset({
  parent: form,
  top: 9,
  left: 2,
});

['Option A', 'Option B', 'Option C'].forEach((text, i) => {
  blessed.radiobutton({
    parent: radioSet,
    top: i,
    text: text,
  });
});
```

---

## 五、数据展示组件

### 1. ProgressBar — 进度条

```javascript
const progress = blessed.progressbar({
  top: '80%',
  left: 'center',
  width: '80%',
  height: 1,
  style: {
    bar: {
      bg: 'green',
    },
  },
  pch: ' ', // 填充字符
});

screen.append(progress);

// 更新进度
progress.setProgress(50); // 50%
progress.progress(10);    // 增加 10%
screen.render();
```

### 2. Log — 自动滚动日志

```javascript
const log = blessed.log({
  top: 0,
  left: 0,
  width: '100%',
  height: '80%',
  border: {
    type: 'line',
  },
  label: ' Logs ',
  scrollback: 100,      // 保留 100 行历史
  scrollOnInput: false, // 用户向上滚动时，新输入不自动回到底部
  style: {
    fg: 'green',
  },
});

screen.append(log);

// 添加日志
log.log('Server started on port 3000');
log.log('Client connected: 192.168.1.1');
log.add('New request received');
```

### 3. Table — 数据表格

```javascript
const table = blessed.table({
  top: 'center',
  left: 'center',
  data: [
    ['Header1', 'Header2', 'Header3'],
    ['Data1', 'Data2', 'Data3'],
    ['Data4', 'Data5', 'Data6'],
  ],
  border: {
    type: 'line',
  },
  style: {
    header: { fg: 'blue', bold: true },
    cell: { fg: 'white' },
  },
  fillCellBorders: true, // 填充单元格边框颜色
});

screen.append(table);
screen.render();
```

---

## 六、Prompt 弹窗组件

Blessed 内置了多种弹窗，适合快速实现确认/输入对话框：

### 1. Prompt — 输入提示

```javascript
const prompt = blessed.prompt({
  parent: screen,
  top: 'center',
  left: 'center',
  height: 'shrink',
  width: 'shrink',
  border: 'line',
});

prompt.input('Enter your name:', '', (err, value) => {
  console.log(`Hello, ${value}`);
});
```

### 2. Question — 确认对话框

```javascript
const question = blessed.question({
  parent: screen,
  border: 'line',
  height: 'shrink',
  width: 'shrink',
  top: 'center',
  left: 'center',
});

question.ask('Are you sure you want to quit?', (err, value) => {
  if (value) {
    process.exit(0);
  }
});
```

### 3. Message — 消息提示

```javascript
const message = blessed.message({
  parent: screen,
  top: 'center',
  left: 'center',
  height: 'shrink',
  width: 'shrink',
  border: 'line',
});

message.log('Operation completed successfully', 3, () => {
  // 3 秒后自动消失
});
```

### 4. Loading — 加载动画

```javascript
const loading = blessed.loading({
  parent: screen,
  top: 'center',
  left: 'center',
  height: 'shrink',
  width: 'shrink',
  border: 'line',
});

loading.load('Processing...');
// 执行异步操作
setTimeout(() => {
  loading.stop();
  screen.render();
}, 3000);
```

---

## 七、布局系统

### 1. 绝对定位与百分比

```javascript
const sidebar = blessed.box({
  top: 0,
  left: 0,
  width: 20,
  height: '100%',
  border: 'line',
  label: ' Sidebar ',
});

const main = blessed.box({
  top: 0,
  left: 20,
  width: 'fill', // 或 '100%-20'
  height: '100%',
  border: 'line',
  label: ' Main Content ',
});
```

### 2. Layout — 自动布局

```javascript
const layout = blessed.layout({
  parent: screen,
  top: 'center',
  left: 'center',
  width: '90%',
  height: '90%',
  layout: 'grid', // 或 'inline'
});

// 自动排列子元素
for (let i = 0; i < 9; i++) {
  blessed.box({
    parent: layout,
    width: '30%',
    height: '30%',
    border: 'line',
    content: `Box ${i + 1}`,
  });
}
```

### 3. 边框对接（Dock Borders）

```javascript
const screen = blessed.screen({
  dockBorders: true, // 相邻边框自动对接
});

const box1 = blessed.box({
  top: 0,
  left: 0,
  width: '50%',
  height: '100%',
  border: 'line',
});

const box2 = blessed.box({
  top: 0,
  left: '50%',
  width: '50%',
  height: '100%',
  border: 'line',
});

// 两个 box 的相邻边框会自动连接为 ┼ 而非重叠
```

---

## 八、事件与交互

### 1. 键盘事件

```javascript
// 全局按键
screen.key(['a', 'b', 'C-c'], (ch, key) => {
  console.log(`Pressed: ${ch}`, key);
});

// 元素按键
box.key(['enter', 'space'], (ch, key) => {
  console.log('Box activated');
});

// 按键详情
// key.name: 'return', 'escape', 'tab', 'left', 'right', 'up', 'down'
// key.ctrl: true/false
// key.shift: true/false
// key.meta: true/false
```

### 2. 鼠标事件

```javascript
const screen = blessed.screen({
  mouse: true, // 启用鼠标支持
});

box.on('mouse', (data) => {
  console.log('Mouse event:', data.action, data.button, data.x, data.y);
});

box.on('click', (data) => {
  console.log('Clicked at:', data.x, data.y);
});

box.on('scroll', (data) => {
  console.log('Scrolled:', data);
});
```

### 3. 焦点管理

```javascript
// 手动聚焦
box.focus();

// 焦点切换
screen.focusNext();
screen.focusPrevious();
screen.focusOffset(2);

// 焦点历史
screen.focusPush(element);
screen.focusPop();
screen.saveFocus();
screen.restoreFocus();

// 监听焦点事件
box.on('focus', () => {
  box.style.border.fg = 'green';
  screen.render();
});

box.on('blur', () => {
  box.style.border.fg = 'white';
  screen.render();
});
```

### 4. 事件冒泡

Blessed 支持类似 DOM 的事件冒泡：

```javascript
box.on('element click', (el) => {
  console.log('Child clicked:', el);
});
```

---

## 九、高级特性

### 1. 多屏幕

```javascript
const screen1 = blessed.screen();
const screen2 = blessed.screen();

// 切换屏幕
screen1.leave();
screen2.enter();
```

### 2. 截图

```javascript
const screenshot = screen.screenshot();
// 返回包含 ANSI 转义码的字符串，可直接在终端中显示
```

### 3. 剪贴板（iTerm2）

```javascript
screen.copyToClipboard('Hello from blessed');
```

### 4. 终端内嵌

```javascript
const terminal = blessed.terminal({
  parent: screen,
  shell: process.env.SHELL || 'bash',
  args: [],
  cursor: 'block',
  border: 'line',
});

terminal.focus();
```

### 5. 图像显示

```javascript
const image = blessed.image({
  parent: screen,
  file: './logo.png',
  type: 'ansi', // 或 'overlay'（需要 w3m）
  scale: 0.5,
});
```

---

## 十、Blessed 与 Ink 的对比

| 维度 | Blessed / Neo-blessed | Ink |
|------|----------------------|-----|
| **编程模型** | 命令式（类 jQuery/DOM） | 声明式（React 组件） |
| **布局方式** | 绝对定位、百分比、网格 | Flexbox |
| **组件生态** | 内置 20+ widget | 社区扩展（@inkjs/ui 等） |
| **学习曲线** | 陡峭（专有 API） | 平缓（React 开发者友好） |
| **渲染性能** | 手动优化（CSR、BCE） | React 协调自动优化 |
| **类型安全** | 弱（JS 为主，类型定义不完善） | 强（TypeScript + React） |
| **维护状态** | 原项目停滞，neo-blessed 社区维护 | 活跃（Vadim Demedes 维护） |
| **适用场景** | 复杂仪表盘、监控工具、文件管理器 | 现代 CLI TUI、React 团队 |
| **包体积** | 较大（~200KB） | 较大（React + Ink ~100KB） |

### 选型建议

- **选择 Ink**：如果你或你的团队熟悉 React，需要现代开发体验、类型安全、活跃的生态，或构建与 Web 前端共享组件逻辑的工具。
- **选择 Blessed/Neo-blessed**：如果你需要内置的丰富 widget（表格、表单、文件管理器、日志、进度条、图像），或构建类似 `htop`、`ncdu` 的复杂仪表盘，且团队偏好命令式 API。

---

## 十一、一个完整的 Dashboard 示例

```javascript
import blessed from 'neo-blessed';

const screen = blessed.screen({
  smartCSR: true,
  title: 'System Monitor',
  dockBorders: true,
});

// 退出键
screen.key(['escape', 'q', 'C-c'], () => process.exit(0));

// 顶部状态栏
const header = blessed.box({
  top: 0,
  left: 0,
  width: '100%',
  height: 3,
  content: ' {bold}System Monitor{/bold} | CPU: 45% | Memory: 60% ',
  tags: true,
  style: { bg: 'blue', fg: 'white' },
  border: { type: 'line' },
});

// 左侧日志
const logBox = blessed.log({
  top: 3,
  left: 0,
  width: '60%',
  height: '100%-6',
  label: ' Logs ',
  border: { type: 'line' },
  scrollback: 50,
  style: { fg: 'green' },
});

// 右侧进程列表
const processList = blessed.list({
  top: 3,
  left: '60%',
  width: '40%',
  height: '100%-6',
  label: ' Processes ',
  border: { type: 'line' },
  keys: true,
  vi: true,
  mouse: true,
  items: ['node app.js', 'nginx', 'postgres', 'redis-server'],
  style: {
    selected: { bg: 'blue', fg: 'white' },
  },
});

// 底部进度条
const progress = blessed.progressbar({
  bottom: 0,
  left: 0,
  width: '100%',
  height: 3,
  label: ' Disk Usage ',
  border: { type: 'line' },
  style: { bar: { bg: 'green' } },
  filled: 65,
});

screen.append(header);
screen.append(logBox);
screen.append(processList);
screen.append(progress);

// 模拟日志
let count = 0;
setInterval(() => {
  logBox.log(`[${new Date().toISOString()}] Request #${++count} processed`);
  progress.setProgress(Math.min(100, 65 + count));
  screen.render();
}, 1000);

processList.focus();
screen.render();
```

---

## 十二、小结与检查清单

- Blessed 是 Node.js 最早的完整 TUI 库，提供 20+ 内置 widget
- Neo-blessed 是原项目的社区维护分支，修复了兼容性问题
- 核心架构：`Screen`（根画布）→ `Element`（基类）→ 各类 Widget
- 定位支持：绝对像素、百分比、`center`、`shrink`、`fill`
- 样式系统：16/256/hex 颜色、属性、透明度、阴影、hover/focus 状态
- 交互组件：List、ListTable、FileManager、Form、Textbox、Textarea、Button、Checkbox、RadioButton
- 数据组件：ProgressBar、Log、Table
- 弹窗组件：Prompt、Question、Message、Loading
- 事件系统：键盘、鼠标、焦点、冒泡
- 高级特性：多屏幕、截图、剪贴板、终端内嵌、图像显示
- 与 Ink 相比：命令式 vs 声明式，内置 widget 丰富 vs React 生态，适合复杂仪表盘 vs 现代 CLI TUI

