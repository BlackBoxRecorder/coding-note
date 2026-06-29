---
title: 终端用户界面 — Ink
---

# 模块 6：终端用户界面（TUI）— Ink（React 方案）

Ink 是 Node.js 生态中最成熟的 TUI 框架，它将 React 的组件模型引入终端，让你用声明式 JSX 构建复杂的交互式命令行界面。Vercel CLI、Gatsby、Parcel 以及 Claude Code 等重量级工具均采用 Ink 构建其终端界面。

---

## 一、Ink 核心概念与架构

Ink 是一个**自定义 React 渲染器**，它将 React 组件树渲染为 ANSI 转义码而非 DOM 节点。这意味着你使用熟悉的 React 模式（状态、Effect、Context、Hooks）来构建终端 UI。

### 安装

```bash
npm install ink react
# TypeScript 项目
npm install -D @types/react
```

### 最小可运行示例

```tsx
import React from 'react';
import { render, Box, Text, useInput, useApp } from 'ink';

const App = () => {
  const { exit } = useApp();

  useInput((input, key) => {
    if (input === 'q') {
      exit();
    }
  });

  return (
    <Box flexDirection="column" gap={1}>
      <Text bold color="cyan">Ink TUI Demo</Text>
      <Text dimColor>Press 'q' to quit</Text>
    </Box>
  );
};

render(<App />);
```

**运行**：
```bash
npx tsx app.tsx
```

---

## 二、核心组件

### 1. `<Text>` — 样式文本

Ink 3 将 `<Color>` 组件合并进 `<Text>`，统一了样式声明：

```tsx
import { Text } from 'ink';

<Text bold color="green">Success</Text>
<Text color="#005cc5">Custom hex</Text>
<Text color="rgb(232, 131, 136)">RGB color</Text>
<Text backgroundColor="blue" color="white">White on blue</Text>
<Text italic underline>Decorated</Text>
<Text wrap="truncate">Very long text that will be truncated...</Text>
<Text dimColor>Faded text</Text>
```

### 2. `<Box>` — Flexbox 布局容器

`<Box>` 实现了 CSS Flexbox 的子集，是 Ink 布局系统的核心：

```tsx
import { Box, Text } from 'ink';

<Box flexDirection="row" gap={2} justifyContent="center" alignItems="center">
  <Box borderStyle="round" padding={1}>
    <Text>Left Panel</Text>
  </Box>
  <Box borderStyle="single" padding={1} width={30}>
    <Text>Right Panel (fixed width)</Text>
  </Box>
</Box>
```

**常用 Box 属性**：

| 属性 | 说明 | 示例 |
|------|------|------|
| `flexDirection` | 排列方向 | `"row"` / `"column"` |
| `gap` | 子元素间距 | `1`, `2` |
| `justifyContent` | 主轴对齐 | `"flex-start"`, `"center"`, `"space-between"` |
| `alignItems` | 交叉轴对齐 | `"flex-start"`, `"center"`, `"stretch"` |
| `padding` / `paddingX` / `paddingY` | 内边距 | `1`, `2` |
| `margin` / `marginX` / `marginY` | 外边距 | `1`, `2` |
| `width` / `height` | 固定尺寸 | `30`, `"50%"` |
| `flexGrow` | 扩展比例 | `1` |
| `borderStyle` | 边框样式 | `"single"`, `"double"`, `"round"`, `"bold"` |
| `borderColor` | 边框颜色 | `"green"`, `"#fff"` |

### 3. `<Static>` — 静态输出（性能关键）

`<Static>` 是 Ink 中最重要的性能优化组件。它渲染的内容**不会被更新**，适合日志、已完成任务列表等只增不减的内容。这避免了 React 对大量不可变内容的重复 diff 计算。

```tsx
import { Static, Text } from 'ink';

<Static items={completedTests}>
  {(test, index) => (
    <Text key={index} color="green">
      ✔ {test.name} ({test.duration}ms)
    </Text>
  )}
</Static>
```

Jest 的终端输出就是基于 `<Static>` 实现的。

### 4. `<Newline>` 与 `<Spacer>`

```tsx
import { Newline, Spacer } from 'ink';

<Text>
  Line 1
  <Newline />
  Line 2
</Text>

<Box flexDirection="row">
  <Text>Left</Text>
  <Spacer />  {/* 占据剩余空间 */}
  <Text>Right</Text>
</Box>
```

### 5. `<Transform>` — 文本变换

```tsx
import { Transform } from 'ink';

<Transform transform={(output) => output.toUpperCase()}>
  <Text>hello world</Text>
</Transform>
// 输出: HELLO WORLD
```

---

## 三、核心 Hooks

### 1. `useApp()` — 应用生命周期

```tsx
import { useApp } from 'ink';

const { exit, waitUntilRenderFlush } = useApp();

// 退出应用
exit();           // 正常退出
exit(new Error('fail')); // 以错误退出
exit('result');   // 带返回值退出

// 等待渲染刷新（用于测试或串行命令）
await waitUntilRenderFlush();
```

### 2. `useInput()` — 键盘输入处理

这是 Ink 中最常用的交互 Hook：

```tsx
import { useInput } from 'ink';

useInput((input, key) => {
  // input: 输入的字符（如 'a', 'q'）
  // key: 修饰键状态对象

  if (input === 'q') {
    exit();
  }

  if (key.return) {
    console.log('Enter pressed');
  }

  if (key.ctrl && input === 'c') {
    console.log('Ctrl+C');
  }

  if (key.leftArrow) {
    console.log('Left arrow');
  }

  if (key.tab) {
    console.log('Tab pressed');
  }

  if (key.shift && key.tab) {
    console.log('Shift+Tab');
  }
}, { isActive: true }); // isActive 控制是否监听输入
```

**`key` 对象包含的属性**：
- `leftArrow`, `rightArrow`, `upArrow`, `downArrow`
- `return`, `escape`, `tab`, `backspace`, `delete`
- `ctrl`, `shift`, `meta`

### 3. `useStdout()` / `useStderr()` — 直接写入流

当需要在 Ink 渲染区域外写入内容时（如外部库的日志输出）：

```tsx
import { useStdout } from 'ink';

const { stdout, write } = useStdout();

useEffect(() => {
  // 写入 stdout，不会与 Ink 的渲染冲突
  write('External log message\n');
}, []);

// 获取终端尺寸
const columns = stdout.columns;
const rows = stdout.rows;
```

### 4. `useFocus()` / `useFocusManager()` — 焦点管理

构建表单或多面板界面时，焦点管理至关重要：

```tsx
import { useFocus, useFocusManager } from 'ink';

const InputField = () => {
  const { isFocused } = useFocus({ id: 'username' });

  return (
    <Box borderStyle={isFocused ? 'bold' : 'single'}>
      <Text color={isFocused ? 'cyan' : 'white'}>
        {isFocused ? '> ' : '  '}Username:
      </Text>
    </Box>
  );
};

const App = () => {
  const { focus, focusNext, focusPrevious, activeId } = useFocusManager();

  useInput((input) => {
    if (input === 'j') focusNext();
    if (input === 'k') focusPrevious();
    if (input === '1') focus('username');
    if (input === '2') focus('password');
  });

  return (
    <Box flexDirection="column" gap={1}>
      <InputField />
      {/* 其他可聚焦组件 */}
    </Box>
  );
};
```

### 5. `useStdin()` — 原始输入模式

```tsx
import { useStdin } from 'ink';

const { isRawModeSupported, setRawMode } = useStdin();

// 进入原始模式（逐字符接收，不等待回车）
if (isRawModeSupported) {
  setRawMode(true);
}
```

### 6. `useWindowSize()` — 终端尺寸响应

```tsx
import { useWindowSize } from 'ink';

const { width, height } = useWindowSize();

// 响应式布局
<Box width={width} height={height}>
  {/* 内容 */}
</Box>
```

---

## 四、@inkjs/ui — 官方现成组件库

`@inkjs/ui` 是 Ink 官方维护的组件库，提供开箱即用的交互组件，避免重复造轮子。

```bash
npm install @inkjs/ui
```

### 1. Select — 单选列表

```tsx
import { Select } from '@inkjs/ui';
import { useState } from 'react';

const [value, setValue] = useState('');

<Select
  options={[
    { label: 'React', value: 'react' },
    { label: 'Vue', value: 'vue' },
    { label: 'Svelte', value: 'svelte' },
  ]}
  onChange={(newValue) => setValue(newValue)}
  defaultValue="react"
/>
```

### 2. MultiSelect — 多选

```tsx
import { MultiSelect } from '@inkjs/ui';

const [selected, setSelected] = useState<string[]>([]);

<MultiSelect
  options={[
    { label: 'ESLint', value: 'eslint' },
    { label: 'Prettier', value: 'prettier' },
    { label: 'Vitest', value: 'vitest' },
  ]}
  onChange={setSelected}
/>
// selected: ["eslint", "vitest"]
```

### 3. Spinner — 加载动画

```tsx
import { Spinner } from '@inkjs/ui';

<Spinner label="Loading packages..." />
// 完成后可切换为：
<Spinner label="Done!" variant="success" />
```

### 4. ProgressBar — 进度条

```tsx
import { ProgressBar } from '@inkjs/ui';

const [progress, setProgress] = useState(0);

<ProgressBar value={progress} />
// value: 0 ~ 100
```

### 5. Badge — 状态徽章

```tsx
import { Badge } from '@inkjs/ui';

<Badge color="green">Pass</Badge>
<Badge color="red">Fail</Badge>
<Badge color="yellow">Warn</Badge>
<Badge color="blue">Info</Badge>
```

### 6. StatusMessage — 状态消息

```tsx
import { StatusMessage } from '@inkjs/ui';

<StatusMessage variant="success">
  New version deployed to production
</StatusMessage>
<StatusMessage variant="error">
  Failed to deploy
</StatusMessage>
<StatusMessage variant="warning">
  Health checks not configured
</StatusMessage>
<StatusMessage variant="info">
  This version is already deployed
</StatusMessage>
```

### 7. TextInput — 文本输入

```tsx
import { TextInput } from '@inkjs/ui';
import { useState } from 'react';

const [value, setValue] = useState('');

<TextInput
  placeholder="Enter your name..."
  value={value}
  onChange={setValue}
  onSubmit={(submittedValue) => console.log(submittedValue)}
/>
```

---

## 五、Ink 生态组件

除了 `@inkjs/ui`，社区提供了丰富的扩展组件：

### 1. ink-select-input — 选择列表

```bash
npm install ink-select-input
```

```tsx
import SelectInput from 'ink-select-input';

const items = [
  { label: 'First', value: 'first' },
  { label: 'Second', value: 'second' },
];

<SelectInput
  items={items}
  onSelect={(item) => console.log(item.value)}
  indicatorComponent={<Text color="cyan">❯</Text>}
  highlightTextColor="cyan"
/>
```

### 2. ink-text-input — 文本输入框

```bash
npm install ink-text-input
```

```tsx
import { useState } from 'react';
import TextInput from 'ink-text-input';

const [value, setValue] = useState('');

<TextInput
  value={value}
  onChange={setValue}
  onSubmit={() => console.log('Submitted:', value)}
  placeholder="Type here..."
  mask="*"  // 密码模式
/>
```

### 3. ink-use-stdout-dimensions — 终端尺寸监听

```bash
npm install ink-use-stdout-dimensions
```

```tsx
import useStdoutDimensions from 'ink-use-stdout-dimensions';

const [columns, rows] = useStdoutDimensions();

// 响应式布局
<Box width={columns} height={rows}>
  <Text>Terminal: {columns}x{rows}</Text>
</Box>
```

### 4. ink-virtual-list — 虚拟列表（大数据量）

```bash
npm install ink-virtual-list
```

```tsx
import { VirtualList } from 'ink-virtual-list';

<VirtualList
  items={largeArray}
  itemHeight={1}
  height={20}
  renderItem={(item, index) => <Text>{item}</Text>}
/>
```

### 5. ink-gradient — 渐变文字

```bash
npm install ink-gradient
```

```tsx
import Gradient from 'ink-gradient';
import BigText from 'ink-big-text';

<Gradient name="rainbow">
  <BigText text="Hello World" />
</Gradient>
```

### 6. ink-link — 终端可点击链接

```bash
npm install ink-link
```

```tsx
import Link from 'ink-link';

<Link url="https://example.com">Click here</Link>
// 在支持超链接的终端中可点击
```

---

## 六、与 CLI 框架结合：Commander + Ink

实际项目中，通常用 Commander 解析参数，在特定子命令中启动 Ink TUI：

```tsx
// cli.tsx
#!/usr/bin/env node
import React from 'react';
import { Command } from 'commander';
import { render } from 'ink';
import Dashboard from './components/Dashboard.js';

const program = new Command();

program
  .command('dashboard')
  .description('Launch interactive dashboard')
  .option('-p, --port <port>', 'Server port', '3000')
  .action((options) => {
    // 在特定命令中启动 Ink TUI
    render(<Dashboard port={parseInt(options.port, 10)} />);
  });

program
  .command('deploy')
  .description('Deploy application')
  .option('-e, --env <env>', 'Environment', 'staging')
  .action(async (options) => {
    // 传统 CLI 输出
    console.log(`Deploying to ${options.env}...`);
  });

program.parse();
```

---

## 七、性能优化与最佳实践

### 1. 使用 `<Static>` 避免重复渲染

已完成的内容（日志、测试结果）应放入 `<Static>`，Ink 不会对其执行 diff：

```tsx
<Static items={logs}>
  {(log, index) => <Text key={index}>{log}</Text>}
</Static>
<Box>
  {/* 动态内容 */}
</Box>
```

### 2. 批量状态更新

频繁的状态更新（如 50ms 间隔的动画）会导致大量重渲染。使用 `useMemo` 和 `useCallback` 减少不必要的计算：

```tsx
const memoizedData = useMemo(() => processData(rawData), [rawData]);
```

### 3. 增量渲染（`incrementalRendering`）

对于高频更新的 UI，可在 `render()` 中启用增量渲染：

```tsx
render(<App />, {
  // 默认行为，通常无需修改
  patchConsole: true,
});
```

### 4. Windows Terminal 性能注意事项

Ink 在每次状态变化时会重渲染整个屏幕缓冲区。在 Windows Terminal 的 ConPTY 层中，ANSI 序列处理速度较慢，高频重渲染可能导致输入冻结。

**缓解措施**：
- 降低动画频率（如 spinner 从 50ms 改为 200ms）
- 使用 `<Static>` 减少动态区域
- 减少 `useInterval` 的数量
- 考虑为 Windows 用户提供 `--no-animation` 标志

### 5. 项目结构建议

```
src/
  cli.tsx              # 入口（Commander + render()）
  app.tsx              # 根 App 组件
  components/
    Header.tsx
    Sidebar.tsx
    LogPanel.tsx
    StatusBar.tsx
  screens/
    Dashboard.tsx      # 主仪表盘
    Settings.tsx       # 设置页
  hooks/
    useApiData.ts
    useKeyboardNav.ts
  types/
    index.ts
```

---

## 八、React DevTools 调试

Ink 支持 React DevTools，可以在运行时检查和修改组件属性：

```bash
DEV=true npx tsx app.tsx
# 另开终端
npx react-devtools
```

这在调试复杂 TUI 时非常有用，可以实时查看组件树和状态。

---

## 九、实际项目案例

### Claude Code（Anthropic）

Claude Code 是 Anthropic 的 AI 编程助手 CLI，使用 React + Ink 构建 TUI，包含 140+ UI 组件，512,000+ 行 TypeScript 代码。其架构包括：
- REPL 交互界面
- 多屏幕导航（Dashboard、Settings）
- 实时流式输出（AI 响应）
- 焦点管理和键盘导航

### SHINRAI（AI SSH 管理器）

使用 Ink + React 构建终端界面，包含：
- 交互式模型选择
- 实时命令输出流
- 设置向导
- 命令历史导航

### OLLM-CLI

使用 Ink 6 + React 19 构建本地 LLM 命令行界面，结合 yargs 进行参数解析。

---

## 十、小结与检查清单

- Ink 是 React 的自定义渲染器，将 JSX 编译为 ANSI 转义码
- `<Text>` 处理样式，`<Box>` 处理 Flexbox 布局，`<Static>` 处理静态内容（性能关键）
- `useInput` 处理键盘输入，`useApp` 控制生命周期，`useFocus` / `useFocusManager` 管理焦点
- `@inkjs/ui` 提供 Select、MultiSelect、Spinner、ProgressBar、Badge、StatusMessage、TextInput 等现成组件
- 生态丰富：ink-select-input、ink-text-input、ink-virtual-list、ink-gradient、ink-link 等
- 与 Commander 结合：参数解析用 Commander，TUI 渲染用 Ink
- 性能优化：使用 `<Static>`、批量状态更新、注意 Windows Terminal 的 ConPTY 性能限制
- 支持 React DevTools 实时调试

