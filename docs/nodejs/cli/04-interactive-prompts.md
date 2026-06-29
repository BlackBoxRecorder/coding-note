---
title: 高级交互式 Prompts
---

# 模块 4：高级交互式 Prompts（Inquirer / Enquirer）

在掌握了原生 `readline` 之后，我们进入现代 CLI 交互的核心层。Inquirer.js 和 Enquirer 是 Node.js 生态中两大交互式 Prompts 库，它们提供了 select、checkbox、password、editor 等丰富的 UI 组件，让命令行体验接近图形界面。

---

## 一、现代 Inquirer 生态：`@inquirer/prompts`（推荐）

Inquirer.js 是传统 `inquirer` 包的演进。从 v9 开始，官方推荐采用模块化的 `@inquirer/prompts`，它提供了更现代、更符合人体工程学的 API，支持 Tree Shaking，且与 ESM 完美配合。

### 安装

```bash
npm install @inquirer/prompts
```

### 核心 Prompt 类型

`@inquirer/prompts` 将每个 prompt 类型导出为独立函数，按需导入：

```javascript
import {
  input,
  number,
  confirm,
  select,
  rawlist,
  expand,
  checkbox,
  password,
  editor,
} from '@inquirer/prompts';
```

#### 1. input — 文本输入

```javascript
import { input } from '@inquirer/prompts';

const name = await input({
  message: 'Project name:',
  default: 'my-app',
  validate: (value) => value.length >= 2 || 'Name must be at least 2 characters',
  filter: (value) => value.trim(), // 自动去除首尾空格
});
```

#### 2. number — 数字输入

```javascript
import { number } from '@inquirer/prompts';

const port = await number({
  message: 'Server port:',
  default: 3000,
  min: 1024,
  max: 65535,
  // 内置数字验证，非数字输入会自动提示
});
```

#### 3. confirm — 确认（Yes/No）

```javascript
import { confirm } from '@inquirer/prompts';

const useTypeScript = await confirm({
  message: 'Use TypeScript?',
  default: true, // 默认 Y/n
});
// 返回布尔值
```

#### 4. select — 单选列表（对应传统 `list`）

```javascript
import { select } from '@inquirer/prompts';

const template = await select({
  message: 'Choose a project template:',
  choices: [
    { value: 'vanilla', name: 'Vanilla JavaScript', description: 'Plain JS setup' },
    { value: 'react', name: 'React', description: 'React + Vite' },
    { value: 'vue', name: 'Vue', description: 'Vue 3 + Vite' },
    { value: 'svelte', name: 'Svelte', description: 'SvelteKit' },
    // 禁用某项
    { value: 'angular', name: 'Angular', disabled: 'Coming soon' },
  ],
  default: 'vanilla',
});
```

#### 5. rawlist — 带索引的单选

与 `select` 类似，但显示数字索引，适合选项较多时快速键入数字选择：

```javascript
import { rawlist } from '@inquirer/prompts';

const region = await rawlist({
  message: 'Select AWS region:',
  choices: [
    { value: 'us-east-1', name: 'US East (N. Virginia)' },
    { value: 'us-west-2', name: 'US West (Oregon)' },
    { value: 'eu-west-1', name: 'EU (Ireland)' },
    { value: 'ap-southeast-1', name: 'Asia Pacific (Singapore)' },
  ],
});
```

#### 6. expand — 可展开选项（快捷键驱动）

适合选项少但需要快速键盘操作的场景：

```javascript
import { expand } from '@inquirer/prompts';

const action = await expand({
  message: 'Conflict in package.json. What do you want to do?',
  choices: [
    { key: 'y', name: 'Overwrite', value: 'overwrite' },
    { key: 'n', name: 'Do not overwrite', value: 'skip' },
    { key: 'a', name: 'Overwrite this and all others', value: 'overwrite_all' },
    { key: 'd', name: 'Show differences', value: 'diff' },
  ],
  default: 'y',
});
```

用户会看到 `(yndh)` 提示，按 `y` 直接选择 Overwrite，按 `h` 展开帮助列表。

#### 7. checkbox — 多选

```javascript
import { checkbox } from '@inquirer/prompts';

const features = await checkbox({
  message: 'Select features to include:',
  choices: [
    { value: 'eslint', name: 'ESLint', checked: true }, // 默认选中
    { value: 'prettier', name: 'Prettier', checked: true },
    { value: 'vitest', name: 'Vitest (Testing)' },
    { value: 'storybook', name: 'Storybook', disabled: 'Not available for this template' },
    { value: 'ci', name: 'GitHub Actions CI' },
  ],
  validate: (values) => values.length > 0 || 'Please select at least one feature',
  // 支持 min/max 限制选择数量
  required: true,
});
// 返回选中值的数组，如 ['eslint', 'prettier', 'vitest']
```

交互方式：空格选择/取消，`a` 全选，`i` 反选，回车确认。

#### 8. password — 密码输入

```javascript
import { password } from '@inquirer/prompts';

const apiKey = await password({
  message: 'Enter your API key:',
  mask: '*', // 用 * 掩盖输入；设为 false 则完全不显示
  validate: (value) => value.length > 0 || 'API key is required',
});
```

#### 9. editor — 外部编辑器输入

适合需要输入多行文本或 Markdown 的场景：

```javascript
import { editor } from '@inquirer/prompts';

const description = await editor({
  message: 'Enter project description:',
  default: '# Project Name\n\nDescribe your project here...\n',
  postfix: '.md', // 临时文件后缀，让编辑器识别为 Markdown
  waitForUseInput: true, // 按回车后启动编辑器，而非直接启动
});
```

默认读取 `$EDITOR` 或 `$VISUAL` 环境变量，未设置则使用系统默认编辑器（macOS/Linux 为 vim，Windows 为 notepad）。

### 高级特性

#### 条件提问（when）

根据前面答案动态决定是否提问：

```javascript
const answers = {
  useTypeScript: await confirm({ message: 'Use TypeScript?' }),
  tsConfig: await select({
    message: 'TSConfig strictness:',
    choices: ['strict', 'recommended', 'loose'],
    // 只有选择 TypeScript 时才问这个问题
    when: (answers) => answers.useTypeScript,
  }),
};
```

#### 动态 Choices

`choices` 可以是函数，接收当前已收集的答案：

```javascript
const db = await select({
  message: 'Database:',
  choices: (answers) => {
    if (answers.useTypeScript) {
      return ['PostgreSQL', 'MySQL', 'SQLite', 'Prisma'];
    }
    return ['MongoDB', 'Redis', 'SQLite'];
  },
});
```

#### 分隔符（Separator）

在列表中插入不可选的分隔线：

```javascript
import { Separator } from '@inquirer/prompts';

const choices = [
  { value: 'react', name: 'React' },
  { value: 'vue', name: 'Vue' },
  new Separator(), // 分隔线
  { value: 'vanilla', name: 'Vanilla JS' },
];
```

#### 国际化（i18n）

`@inquirer/i18n` 是 `@inquirer/prompts` 的 drop-in 替代，自动检测系统语言：

```javascript
import { input, confirm, select } from '@inquirer/i18n';
// 自动根据 LANG / LC_ALL 等环境变量选择语言
// 支持中文、英文、法文、西班牙文、葡萄牙文等
```

也可固定语言：

```javascript
import { input, confirm } from '@inquirer/i18n/zh'; // 强制中文
```



#### 自定义 Prompt

通过 `@inquirer/core` 构建完全自定义的 prompt：

```javascript
import { createPrompt, useKeypress, useState, isEnterKey } from '@inquirer/core';

const starRating = createPrompt((config, done) => {
  const [rating, setRating] = useState(0);
  const [status, setStatus] = useState('pending');

  useKeypress((key) => {
    if (isEnterKey(key)) {
      setStatus('done');
      done(rating);
    } else if (key.name === 'up' && rating < 5) {
      setRating(rating + 1);
    } else if (key.name === 'down' && rating > 0) {
      setRating(rating - 1);
    }
  });

  const message = chalk.cyan('?');
  const stars = '★'.repeat(rating) + '☆'.repeat(5 - rating);
  return `${message} ${config.message} ${stars}`;
});
```

### 测试支持

`@inquirer/testing` 提供 `render()` 用于单元测试单个 prompt，以及 E2E 测试工具：

```javascript
import { render } from '@inquirer/testing';
import { input } from '@inquirer/prompts';

const { answer, events, getScreen } = render(input, {
  message: 'Your name:',
});

events.type('Alice');
events.keypress('enter');

await expect(answer).resolves.toEqual('Alice');
```



---

## 二、Enquirer：轻量、高性能、可扩展

Enquirer 是另一大主流选择，由 jonschlinkert 创建。它的设计哲学是"对话式交互"，加载速度极快（约 4ms），只有一个依赖（`ansi-colors`），同时提供了 15+ 种 prompt 类型。

### 安装

```bash
npm install enquirer
```

### 两种使用模式

#### 模式 1：通用 `prompt` 函数（类似 Inquirer）

```javascript
import { prompt } from 'enquirer';

const response = await prompt([
  {
    type: 'input',
    name: 'username',
    message: 'What is your username?',
  },
  {
    type: 'password',
    name: 'password',
    message: 'Enter password:',
  },
]);

console.log(response); // { username: '...', password: '...' }
```

#### 模式 2：实例化特定 Prompt 类（更灵活）

```javascript
import { Confirm, Input } from 'enquirer';

const prompt = new Confirm({
  name: 'question',
  message: 'Did you like enquirer?',
});

const answer = await prompt.run();
console.log('Answer:', answer); // true / false
```

### Enquirer 独有的高级类型

#### 1. Autocomplete — 可搜索的列表

这是 Enquirer 相比 Inquirer 原生最大的优势之一：

```javascript
import { prompt } from 'enquirer';

const { pkg } = await prompt({
  type: 'autocomplete',
  name: 'pkg',
  message: 'Search for a package',
  choices: ['react', 'vue', 'angular', 'svelte', 'solid-js', 'qwik', 'preact'],
  suggest(input, choices) {
    return choices.filter((choice) =>
      choice.value.toLowerCase().includes(input.toLowerCase())
    );
  },
});
```

#### 2. Scale — 评分/量表

```javascript
const { ratings } = await prompt({
  type: 'scale',
  name: 'ratings',
  message: 'Rate these factors:',
  choices: [
    { name: 'performance', message: 'Performance' },
    { name: 'dx', message: 'Developer Experience' },
    { name: 'docs', message: 'Documentation' },
  ],
  scale: [
    { name: '1', message: 'Poor' },
    { name: '3', message: 'Average' },
    { name: '5', message: 'Excellent' },
  ],
});
```

#### 3. MultiSelect — 多选（带 min/max 限制）

```javascript
const { features } = await prompt({
  type: 'multiselect',
  name: 'features',
  message: 'Select features:',
  choices: ['auth', 'database', 'email', 'payments', 'file-uploads'],
  min: 1,
  max: 3, // 限制最多选 3 项
});
```

#### 4. Numeral — 数字输入（带范围限制）

```javascript
const { threshold } = await prompt({
  type: 'numeral',
  name: 'threshold',
  message: 'Alert threshold (%):',
  min: 1,
  max: 100,
  initial: 20,
});
```

### 自定义样式

Enquirer 支持全局和单 prompt 级别的样式覆盖：

```javascript
import Enquirer from 'enquirer';
import chalk from 'chalk';

const enquirer = new Enquirer({
  styles: {
    em: chalk.italic.cyan,
    heading: chalk.bold.underline,
    key: chalk.yellow,
    muted: chalk.dim,
    pending: chalk.cyan,
    submitted: chalk.cyan,
  },
});

const { confirm } = await enquirer.prompt({
  type: 'confirm',
  name: 'confirm',
  message: 'Deploy to production?',
  prefix: '!',
  symbols: {
    indicator: { on: '●', off: '○' },
  },
});
```

### 自定义 Prompt 扩展

Enquirer 的扩展模型非常简洁，通过继承基类实现：

```javascript
import { Input } from 'enquirer';

class EmailPrompt extends Input {
  constructor(options) {
    super({ ...options, name: 'email' });
  }

  validate(value) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(value) || 'Please enter a valid email address';
  }
}
```

---

## 三、选型对比：@inquirer/prompts vs Enquirer vs @clack/prompts

| 特性 | @inquirer/prompts | Enquirer | @clack/prompts |
|------|-------------------|----------|----------------|
| 周下载量 | ~5000 万 | ~500 万 | ~50 万 |
| 包体积 | 中等 | ~100KB | ~2KB |
| ESM 支持 | 原生 | 警告（CJS 为主） | 原生 |
| TypeScript | 原生类型 | @types | 原生 |
| 核心类型 | 9 种 | 15+ 种 | 8 种 |
| Autocomplete | 需插件 | 内置 | 无 |
| Scale/Rating | 无 | 内置 | 无 |
| Date Picker | 需插件 | 内置 | 无 |
| 自定义样式 | 有限 | 非常丰富 | 内置美观 |
| 自定义 Prompt | @inquirer/core | 类继承 | 不支持 |
| 国际化 | @inquirer/i18n | 无 | 无 |
| 测试工具 | @inquirer/testing | 无 | 无 |

**选型建议**：

- **@inquirer/prompts**：现代项目的默认选择。ESM 原生、TypeScript 完善、API 清晰、生态活跃（i18n、testing、core）。适合绝大多数 CLI 工具。
- **Enquirer**：当你需要 autocomplete、scale、date picker 等高级类型，或需要深度自定义样式和行为时。性能极快，但 CJS 为主，在纯 ESM 项目中需谨慎。
- **@clack/prompts**：2026 年新兴的现代极简库，体积仅 2KB，内置美观样式，适合对包体积极度敏感的工具（如 `create-vite` 风格脚手架）。但类型较少，无 autocomplete。

---

## 四、与参数解析库结合（实战模式）

在实际项目中，最常见的模式是：**命令行参数优先，缺失时通过交互式 Prompts 询问用户**。这是构建优雅 CLI 的黄金法则。

### Commander + @inquirer/prompts 完整示例

```javascript
#!/usr/bin/env node
import { Command } from 'commander';
import { input, select, confirm, checkbox } from '@inquirer/prompts';
import { mkdir } from 'node:fs/promises';
import { join } from 'node:path';

const program = new Command();

program
  .name('create-app')
  .description('Create a new application')
  .version('1.0.0');

program
  .command('init [name]')
  .description('Initialize a new project')
  .option('-t, --template <type>', 'Project template')
  .option('--ts, --typescript', 'Use TypeScript', false)
  .option('-f, --features <items...>', 'Features to include')
  .action(async (name, options) => {
    // 1. 项目名称：参数缺失时交互询问
    const projectName = name || await input({
      message: 'Project name:',
      validate: (v) => v.length > 0 || 'Name is required',
      filter: (v) => v.trim(),
    });

    // 2. 模板选择：参数缺失时交互询问
    const template = options.template || await select({
      message: 'Choose a template:',
      choices: [
        { value: 'vanilla', name: 'Vanilla' },
        { value: 'react', name: 'React' },
        { value: 'vue', name: 'Vue' },
      ],
    });

    // 3. TypeScript：参数缺失时交互询问
    const useTypeScript = options.typescript || await confirm({
      message: 'Use TypeScript?',
      default: true,
    });

    // 4. 功能选择：参数缺失时交互询问
    const features = options.features || await checkbox({
      message: 'Select features:',
      choices: [
        { value: 'eslint', name: 'ESLint', checked: true },
        { value: 'prettier', name: 'Prettier', checked: true },
        { value: 'vitest', name: 'Vitest' },
      ],
    });

    // 5. 执行创建逻辑
    const projectDir = join(process.cwd(), projectName);
    await mkdir(projectDir, { recursive: true });

    console.log(`\nCreating ${projectName}...`);
    console.log(`  Template: ${template}`);
    console.log(`  TypeScript: ${useTypeScript}`);
    console.log(`  Features: ${features.join(', ')}`);
    console.log(`  Location: ${projectDir}`);
  });

program.parse();
```

### 使用技巧

1. **参数优先级**：始终让命令行参数覆盖交互式输入，方便脚本化和 CI 环境使用
2. **非交互环境检测**：在 CI 或管道中跳过 prompts，直接报错或使用默认值

```javascript
import { isInteractive } from '@inquirer/core';

// 或使用简单检测
const isCI = !process.stdin.isTTY || process.env.CI;

if (isCI && !options.template) {
  console.error('Error: --template is required in non-interactive environments');
  process.exit(1);
}
```

3. **批量提问**：使用对象解构一次性收集多个答案

```javascript
const answers = {
  name: await input({ message: 'Name:' }),
  email: await input({ message: 'Email:' }),
  role: await select({
    message: 'Role:',
    choices: ['admin', 'user', 'guest'],
  }),
};
```

---

## 五、小结与检查清单

- `@inquirer/prompts` 是现代项目的首选，提供 input、number、confirm、select、rawlist、expand、checkbox、password、editor 9 种核心类型
- `validate` 用于输入验证，`filter` 用于数据清洗，`when` 用于条件提问
- `choices` 支持字符串、对象（含 disabled、checked、description）、函数动态生成
- `@inquirer/i18n` 提供开箱即用的国际化支持
- Enquirer 在 autocomplete、scale、numeral 等高级类型和样式自定义方面更强，但 CJS 为主
- `@clack/prompts` 是 2026 年极简现代风的新兴选择，体积极小
- 实际项目中，参数解析（Commander/Yargs）+ Prompts（Inquirer）的组合是最常见的架构模式

