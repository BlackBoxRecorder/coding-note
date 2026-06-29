---
title: 内容流式渲染与视觉反馈
---

# 模块 5：内容流式渲染与视觉反馈

CLI 工具的视觉体验直接影响用户感知。一个长时间运行的命令如果没有反馈，用户会怀疑程序是否卡死。本节将系统讲解 Node.js 中从原生流控制到现代视觉库的全套方案。

---

## 一、原生 stdout 流式输出控制

在引入任何库之前，理解底层机制至关重要。Node.js 的 `process.stdout` 是可写流，通过 ANSI 转义码可以实现行内更新、光标控制和清屏。

### 1. `process.stdout.write` 与 `console.log` 的区别

```javascript
// console.log 自动添加换行，不可用于行内更新
console.log('Loading...'); // 输出后光标移到下一行

// process.stdout.write 不添加换行，支持行内更新
process.stdout.write('Loading...');
```

### 2. 行内更新：覆盖当前行

```javascript
import { stdout } from 'node:process';

function updateLine(text) {
  // 光标移到行首，清除整行，写入新文本
  stdout.write(`\r\x1B[K${text}`);
}

let i = 0;
const interval = setInterval(() => {
  i++;
  updateLine(`Processing ${i}/100...`);
  if (i >= 100) {
    clearInterval(interval);
    stdout.write('\r\x1B[KDone!\n');
  }
}, 50);
```

**ANSI 转义码解析**：
- `\r`：回车，将光标移到行首
- `\x1B[K`（或 `\x1B[2K`）：清除从光标到行尾的内容
- `\x1B[2K\r`：清除整行并回到行首

### 3. 使用 `readline` 模块的辅助方法

Node.js 的 `readline` 模块提供了更友好的光标控制函数：

```javascript
import { cursorTo, clearLine, clearScreenDown } from 'node:readline';
import { stdout } from 'node:process';

// 光标移到指定位置
cursorTo(stdout, 0, 0); // 列 0, 行 0（左上角）

// 清除当前行
clearLine(stdout, 0); // 0=整行, 1=光标左侧, -1=光标右侧

// 清除光标以下的所有内容
clearScreenDown(stdout);
```

### 4. 多行更新与终端尺寸

```javascript
import { stdout } from 'node:process';

// 获取终端尺寸
const { columns, rows } = stdout;

// 保存光标位置
stdout.write('\x1B[s');

// 恢复光标位置
stdout.write('\x1B[u');

// 上移 N 行
stdout.write('\x1B[3A'); // 上移 3 行

// 下移 N 行
stdout.write('\x1B[3B');
```

**原生控制适用场景**：构建自定义加载动画、进度条、实时仪表盘。但对于大多数项目，使用成熟库更可靠。

---

## 二、加载动画：Ora / nanospinner / cli-spinners

### 1. Ora（~20M 周下载，功能最完整）

Ora 是 Node.js 生态中最流行的终端旋转器，由 sindresorhus 维护，支持 80+ 动画样式、Promise 包装、颜色控制和自动非 TTY 降级。

```bash
npm install ora
```

#### 基础用法

```javascript
import ora from 'ora';

const spinner = ora('Loading packages...').start();

await fetchPackages();

spinner.succeed('Loaded 1,234 packages');
// 输出: ✔ Loaded 1,234 packages
```

#### 状态方法

```javascript
const spinner = ora('Deploying...').start();

// 动态更新文本
spinner.text = 'Processing 500 packages...';
await processFirstBatch();
spinner.text = 'Processing remaining packages...';
await processRemaining();

// 结束状态
spinner.succeed('All done!');     // ✔ 绿色
spinner.fail('Deployment failed');  // ✖ 红色
spinner.warn('Peer warnings');      // ⚠ 黄色
spinner.info('Using cache');        // ℹ 蓝色
spinner.stop();                      // 停止，无符号
spinner.clear();                     // 清除当前行
```

#### Promise 包装（最常用模式）

```javascript
import ora from 'ora';

// 自动开始、成功时 succeed、失败时 fail
const packages = await ora.promise(fetchPackages(), {
  text: 'Fetching packages...',
  successText: 'Packages loaded!',
  failText: 'Failed to load packages',
});

// 或者自定义 spinner 样式
await ora.promise(deployToProduction(), {
  text: 'Deploying...',
  spinner: 'bouncingBar',
  color: 'cyan',
});
```

#### 自定义样式

```javascript
const spinner = ora({
  text: 'Building...',
  spinner: {
    interval: 80,
    frames: ['◐', '◓', '◑', '◒'],
  },
  color: 'magenta',
  prefixText: '[webpack]',
  discardStdin: true, // 旋转时不缓存 stdin
}).start();
```

**Ora 的依赖**：内部依赖 chalk、cli-spinners、cli-cursor 等，包体积约 15KB。

### 2. nanospinner（~8M 周下载，零依赖）

当你对包体积极度敏感时，nanospinner 是 Ora 的轻量替代，仅约 1KB，零依赖。

```bash
npm install nanospinner
```

```javascript
import { createSpinner } from 'nanospinner';

const spinner = createSpinner('Loading...').start();

await fetchData();

spinner.success({ text: 'Done!' });  // ✔
spinner.error({ text: 'Failed!' });  // ✖
spinner.warn({ text: 'Warning!' }); // ⚠

// 更新文本
spinner.update({ text: 'Processing...' });

// 自定义标记
const spinner2 = createSpinner('Deploying...', {
  color: 'cyan',
  mark: '🚀',
}).start();
```

**限制**：仅 1 种内置动画样式，无 Promise 包装器，无 prefix/suffix 选项。

### 3. cli-spinners（纯动画数据）

如果你要构建自己的旋转器渲染器，cli-spinners 提供 80+ 动画帧数据：

```javascript
import { dots, line, arrow3, earth } from 'cli-spinners';

console.log(dots);
// { interval: 80, frames: ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'] }
```

---

## 三、任务列表：Listr2

Listr2 是构建复杂 CLI 工作流的利器，支持顺序/并发任务、嵌套子任务、跳过、重试、回滚、进度提示等。被 Angular CLI、Prisma 等工具采用，周下载量约 1000 万。

```bash
npm install listr2
```

### 1. 基础任务列表

```javascript
import { Listr } from 'listr2';

const tasks = new Listr([
  {
    title: 'Installing dependencies',
    task: async () => {
      await exec('npm install');
    },
  },
  {
    title: 'Building project',
    task: async () => {
      await exec('npm run build');
    },
  },
  {
    title: 'Running tests',
    task: async () => {
      await exec('npm test');
    },
  },
]);

await tasks.run();
// 输出:
// ✔ Installing dependencies
// ✔ Building project
// ✔ Running tests
```

### 2. 并发子任务

```javascript
const tasks = new Listr([
  {
    title: 'Lint and test',
    task: () => new Listr([
      { title: 'ESLint', task: async () => await exec('eslint .') },
      { title: 'TypeScript', task: async () => await exec('tsc --noEmit') },
      { title: 'Vitest', task: async () => await exec('vitest run') },
    ], { concurrent: true }), // 三个任务并行
  },
  {
    title: 'Build',
    task: async () => await exec('npm run build'),
  },
]);

await tasks.run();
// 输出:
// ◼ Lint and test
//   ✔ ESLint
//   ✔ TypeScript
//   ✔ Vitest
// ✔ Build
```

### 3. 带上下文的类型安全任务

```javascript
import { Listr } from 'listr2';

interface Context {
  packages: string[];
  results: Map<string, boolean>;
}

const tasks = new Listr<Context>([
  {
    title: 'Discovering packages',
    task: async (ctx) => {
      ctx.packages = await findWorkspacePackages();
      ctx.results = new Map();
    },
  },
  {
    title: 'Building packages',
    task: (ctx, task) => {
      return task.newListr(
        ctx.packages.map((pkg) => ({
          title: `Building ${pkg}`,
          task: async () => {
            await buildPackage(pkg);
            ctx.results.set(pkg, true);
          },
        })),
        { concurrent: 3 }, // 最多 3 个并发
      );
    },
  },
  {
    title: 'Summary',
    task: (ctx, task) => {
      const success = [...ctx.results.values()].filter(Boolean).length;
      task.title = `Built ${success}/${ctx.packages.length} packages`;
    },
  },
]);

await tasks.run();
```

### 4. 跳过、重试与回滚

```javascript
const tasks = new Listr([
  {
    title: 'Check if migration needed',
    task: async (ctx, task) => {
      const needed = await checkMigrationStatus();
      if (!needed) {
        task.skip('Already up to date');
      }
    },
  },
  {
    title: 'Run database migration',
    task: async () => {
      await runMigration();
    },
    retry: 3, // 失败时最多重试 3 次
    rollback: async () => {
      await rollbackMigration(); // 重试全部失败后执行回滚
    },
  },
  {
    title: 'Seed data',
    enabled: (ctx) => ctx.environment === 'development', // 条件执行
    task: async () => {
      await seedDatabase();
    },
  },
]);
```

### 5. 任务输出与进度提示

```javascript
const tasks = new Listr([
  {
    title: 'Downloading large file',
    task: async (ctx, task) => {
      for (let i = 0; i <= 100; i += 10) {
        await delay(200);
        task.output = `Downloaded ${i}%`; // 实时更新输出
      }
    },
  },
]);
```

### 6. 渲染器选择（CI 兼容）

Listr2 自动检测 TTY 环境，在 CI 中自动降级为 `VerboseRenderer`（逐行输出，无 ANSI 转义码）：

```javascript
const tasks = new Listr([...], {
  renderer: process.stdout.isTTY ? 'default' : 'verbose',
  // 或 'silent' 完全静默
});
```

**Listr2 vs tasuku**：tasuku 是更轻量的替代（~3KB），API 极简，适合简单任务列表。但无子任务、无回滚、无 CI 渲染器。

---

## 四、进度条：cli-progress

对于需要精确百分比反馈的场景（文件下载、批量处理），cli-progress 是标准选择，支持单条/多条进度条、ETA 计算、自定义格式。周下载量约 500 万。

```bash
npm install cli-progress
```

### 1. 单条进度条

```javascript
import cliProgress from 'cli-progress';

const bar = new cliProgress.SingleBar({
  format: 'Progress |{bar}| {percentage}% | {value}/{total} | ETA: {eta}s',
  barCompleteChar: '\u2588', // █
  barIncompleteChar: '\u2591', // ░
  hideCursor: true,
  clearOnComplete: false,
  stopOnComplete: true,
});

bar.start(200, 0);

// 模拟进度更新
for (let i = 0; i <= 200; i++) {
  bar.update(i);
  await delay(20);
}

bar.stop();
```

### 2. 多条进度条（MultiBar）

```javascript
import cliProgress from 'cli-progress';

const multiBar = new cliProgress.MultiBar({
  format: '{filename} |{bar}| {percentage}% | {value}/{total} MB',
  barCompleteChar: '\u2588',
  barIncompleteChar: '\u2591',
  hideCursor: true,
});

const bar1 = multiBar.create(100, 0, { filename: 'file-a.zip' });
const bar2 = multiBar.create(200, 0, { filename: 'file-b.zip' });

// 并发更新
await Promise.all([
  (async () => {
    for (let i = 0; i <= 100; i++) {
      bar1.update(i);
      await delay(30);
    }
  })(),
  (async () => {
    for (let i = 0; i <= 200; i++) {
      bar2.update(i);
      await delay(20);
    }
  })(),
]);

multiBar.stop();
```

### 3. 自定义 Token 与 Payload

```javascript
const bar = new cliProgress.SingleBar({
  format: 'Downloading {filename} |{bar}| {percentage}% | Speed: {speed} MB/s',
});

bar.start(1000, 0, { filename: 'data.tar.gz', speed: 'N/A' });

// 更新时同时更新进度和 payload
bar.update(500, { speed: '12.5' });
```

### 4. ETA 精度调优

cli-progress 的 ETA 通过移动平均计算，默认 `etaBuffer: 10`。对于网络波动大的场景，建议增大缓冲：

```javascript
const bar = new cliProgress.SingleBar({
  etaBuffer: 50, // 更平滑的 ETA 估计
  etaAsynchronousUpdate: true, // 异步更新，避免阻塞渲染
});
```

### 5. 与 Listr2 结合

在 Listr2 任务中使用 cli-progress 是常见模式：

```javascript
{
  title: 'Downloading files',
  task: async (ctx, task) => {
    const bar = new cliProgress.SingleBar({
      format: '{bar} {percentage}% | {value}/{total} MB',
      stream: { write: (str) => { task.output = str.trim(); } },
    });
    bar.start(100, 0);
    // ... 更新逻辑
    bar.stop();
  },
}
```

---

## 五、终端颜色与样式：chalk / picocolors

### 1. chalk v5（~3.5 亿周下载，ESM-only）

chalk 是终端样式的事实标准，v5 起为纯 ESM，支持链式 API、RGB/Hex 颜色、自动检测终端颜色支持。

```bash
npm install chalk
```

```javascript
import chalk from 'chalk';

// 基础颜色
console.log(chalk.red('Error!'));
console.log(chalk.green('Success!'));
console.log(chalk.blue('Info'));

// 链式组合
console.log(chalk.bold.red('Critical Error'));
console.log(chalk.underline.bgYellow.black('Warning'));

// RGB / Hex
console.log(chalk.rgb(123, 45, 67).underline('Custom color'));
console.log(chalk.hex('#DEADED').bold('Hex color'));

// 嵌套
console.log(
  chalk.green('I am green ' + chalk.blue.underline('with blue underline') + ' and green again')
);

// 主题定义
const error = chalk.bold.red;
const warning = chalk.hex('#FFA500');
console.log(error('Fatal!'));
console.log(warning('Caution!'));
```

**chalk 的颜色等级自动检测**：
- 等级 0：无颜色（`NO_COLOR` 环境变量或管道输出）
- 等级 1：16 色
- 等级 2：256 色
- 等级 3：1600 万色（True Color）

可通过 `chalk.level` 查看或强制设置。

### 2. picocolors（零依赖，14x 更小）

当你对体积极度敏感时，picocolors 是 chalk 的轻量替代。仅约 2KB，零依赖，被 PostCSS、SVGO、Stylelint 等工具采用。比 chalk 快 2 倍，小 14 倍。

```bash
npm install picocolors
```

```javascript
import pc from 'picocolors';

console.log(pc.green('Success'));
console.log(pc.red('Error'));
console.log(pc.bold(pc.yellow('Warning')));

// 嵌套（不支持链式，需嵌套调用）
console.log(pc.red(pc.bold('Bold red')));

// 背景色
console.log(pc.bgBlue(pc.white('White on blue')));
```

**chalk vs picocolors 对比**：

| 特性 | chalk | picocolors |
|------|-------|------------|
| 体积 | ~15KB | ~2KB |
| 依赖 | 有 | 零 |
| 链式 API | `chalk.red.bold` | `pc.red(pc.bold(...))` |
| RGB/Hex | 支持 | 不支持 |
| 颜色等级检测 | 自动 | 基础 |
| 适用场景 | 通用 | 极简工具 |

**选型建议**：大多数项目直接使用 chalk；发布 npm 工具且对体积敏感时考虑 picocolors。

---

## 六、表格输出：cli-table3 / cmd-table

### 1. cli-table3（传统稳定）

cli-table3 是经典的终端表格库，支持 Unicode 边框、自定义样式、颜色。

```bash
npm install cli-table3
```

```javascript
import Table from 'cli-table3';

const table = new Table({
  head: ['Name', 'Role', 'Status'],
  colWidths: [15, 10, 12],
  style: { head: ['cyan'] },
});

table.push(
  ['Alice', 'Dev', chalk.green('Active')],
  ['Bob', 'PM', chalk.yellow('Away')],
  ['Charlie', 'QA', chalk.red('Offline')],
);

console.log(table.toString());
// 输出:
// ┌───────────────┬──────────┬────────────┐
// │ Name          │ Role     │ Status     │
// ├───────────────┼──────────┼────────────┤
// │ Alice         │ Dev      │ Active     │
// │ Bob           │ PM       │ Away       │
// │ Charlie       │ QA       │ Offline    │
// └───────────────┴──────────┴────────────┘
```

#### 自定义边框样式

```javascript
const table = new Table({
  chars: {
    'top': '═', 'top-mid': '╤', 'top-left': '╔', 'top-right': '╗',
    'bottom': '═', 'bottom-mid': '╧', 'bottom-left': '╚', 'bottom-right': '╝',
    'left': '║', 'left-mid': '╟', 'mid': '─', 'mid-mid': '┼',
    'right': '║', 'right-mid': '╢', 'middle': '│',
  },
});
```

### 2. cmd-table（2026 新兴，零依赖）

cmd-table 是 2026 年出现的新选择，TypeScript-first，零依赖，支持交互式 TUI、Sparklines、CSV/HTML 导出等现代特性。

```bash
npm install cmd-table
```

```javascript
import { Table } from 'cmd-table';

const table = new Table();
table.addColumn('Name');
table.addColumn('Role');
table.addColumn('Status');

table.addRow({ Name: 'Alice', Role: 'Dev', Status: 'Active' });
table.addRow({ Name: 'Bob', Role: 'PM', Status: 'Offline' });

console.log(table.render());
// 输出:
// ╭────────┬──────┬─────────╮
// │ Name   │ Role │ Status  │
// ├────────┼──────┼─────────┤
// │ Alice  │ Dev  │ Active  │
// │ Bob    │ PM   │ Offline │
// ╰────────┴──────┴─────────╯
```

**cmd-table 额外特性**：交互式浏览、Sparklines、树形视图、Diff 表格、CSV/HTML/Markdown 导出。适合需要丰富表格交互的 CLI 工具。

---

## 七、综合实战：构建一个带视觉反馈的部署 CLI

将本节所有内容整合到一个实际示例：

```javascript
#!/usr/bin/env node
import { Command } from 'commander';
import { Listr } from 'listr2';
import ora from 'ora';
import chalk from 'chalk';
import Table from 'cli-table3';
import { input, confirm, select } from '@inquirer/prompts';

const program = new Command();

program
  .command('deploy')
  .description('Deploy application with full visual feedback')
  .option('-e, --env <env>', 'Target environment')
  .option('--skip-tests', 'Skip test suite')
  .action(async (options) => {
    // 交互式补充缺失参数
    const env = options.env || await select({
      message: 'Target environment:',
      choices: ['staging', 'production'],
    });

    const skipTests = options.skipTests || !(await confirm({
      message: 'Run tests before deploy?',
      default: true,
    }));

    console.log(chalk.blue(`\n🚀 Starting deployment to ${chalk.bold(env)}\n`));

    const tasks = new Listr([
      {
        title: 'Linting code',
        task: async () => {
          const spinner = ora('Running ESLint...').start();
          await delay(1500);
          spinner.succeed('ESLint passed');
        },
      },
      {
        title: skipTests ? 'Skipping tests' : 'Running tests',
        enabled: () => !skipTests,
        task: async (ctx, task) => {
          const spinner = ora('Running test suite...').start();
          await delay(2000);
          spinner.succeed('All tests passed (42/42)');
        },
      },
      {
        title: 'Building application',
        task: async (ctx, task) => {
          const spinner = ora('Building...').start();
          await delay(2000);
          spinner.text = 'Optimizing assets...';
          await delay(1000);
          spinner.succeed('Build complete');
          ctx.buildTime = '3.2s';
        },
      },
      {
        title: 'Deploying to server',
        task: async (ctx, task) => {
          const spinner = ora(`Deploying to ${env}...`).start();
          await delay(2500);
          spinner.succeed(`Deployed to ${env}`);
          ctx.deployUrl = `https://${env}.example.com`;
        },
      },
    ], { concurrent: false });

    const context = await tasks.run();

    // 结果表格
    console.log(chalk.green('\n✅ Deployment successful!\n'));
    const table = new Table({
      style: { head: ['green'] },
      head: ['Metric', 'Value'],
    });
    table.push(
      ['Environment', env],
      ['Build Time', context.buildTime],
      ['URL', context.deployUrl],
      ['Tests', skipTests ? 'Skipped' : 'Passed'],
    );
    console.log(table.toString());
    console.log();
  });

function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

program.parse();
```

---

## 八、小结与检查清单

- **原生 stdout 控制**：`process.stdout.write` + `\r\x1B[K` 实现行内更新；`readline` 的 `cursorTo`/`clearLine` 提供更友好的 API
- **Ora**：功能最完整的旋转器，支持 Promise 包装、80+ 样式、颜色、自动非 TTY 降级。体积约 15KB
- **nanospinner**：Ora 的零依赖轻量替代，约 1KB，适合体积敏感场景
- **Listr2**：复杂任务列表的首选，支持并发、子任务、上下文传递、跳过/重试/回滚、CI 渲染器降级
- **cli-progress**：精确百分比进度条，支持单条/多条、ETA、自定义 Token
- **chalk**：终端样式标准，v5 ESM-only，支持链式 API 和 RGB/Hex
- **picocolors**：chalk 的零依赖轻量替代，14x 更小，2x 更快，无 RGB/Hex
- **cli-table3**：经典表格库，支持 Unicode 边框和自定义样式
- **cmd-table**：2026 新兴零依赖表格库，支持交互式 TUI 和多种导出格式

