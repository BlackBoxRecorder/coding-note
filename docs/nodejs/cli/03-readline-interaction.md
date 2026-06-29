---
title: 内置 readline 与基础交互
---

# 模块 3：内置 readline 与基础交互

`readline` 是 Node.js 原生模块，无需任何外部依赖即可构建交互式命令行会话。在 Node.js 24 中，它获得了更严格的关闭后验证和 Unicode 行分隔符修复，稳定性进一步提升。

---

## 一、Node.js 24 中 readline 的关键改进

Node.js 24 对 `readline` 模块做了两项重要的可靠性增强：

1. **更严格的关闭后验证**：在接口已关闭后调用 `question()` 等方法会抛出错误，而非静默失败，帮助开发者更早发现资源管理问题。
2. **Unicode 行分隔符修复**：现在正确识别 Unicode 行分隔符（如 `U+2028`），不再被忽略，提升了跨平台文本处理的准确性。

此外，从 Node.js 22 开始，`readline` 实例支持 `Symbol.dispose`，可与 `using` 关键字配合实现自动资源释放。

---

## 二、两种 API 模式：Callback vs Promises

Node.js 提供两个入口：

| 入口 | 用途 | 推荐场景 |
|------|------|----------|
| `node:readline` | 回调式 API | 事件驱动、流式处理 |
| `node:readline/promises` | 基于 Promise 的 API | 异步/await 链、顺序提问 |

### Promises API（推荐用于现代 CLI）

```javascript
import * as readline from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

const rl = readline.createInterface({ input: stdin, output: stdout });

const answer = await rl.question('What do you think of Node.js? ');
console.log(`Thank you for your valuable feedback: ${answer}`);

rl.close();
```

### Callback API

```javascript
import * as readline from 'node:readline';
import { stdin, stdout } from 'node:process';

const rl = readline.createInterface({ input: stdin, output: stdout });

rl.question('What do you think of Node.js? ', (answer) => {
  console.log(`Thank you for your valuable feedback: ${answer}`);
  rl.close();
});
```

**重要**：`rl.close()` 必须被调用，否则进程会因等待输入流而挂起。

---

## 三、`createInterface` 配置详解

```javascript
const rl = readline.createInterface({
  input: process.stdin,           // 必需：可读流
  output: process.stdout,         // 可选：可写流
  prompt: 'CLI> ',                // 提示符前缀，默认 '> '
  terminal: true,                 // 是否启用 TTY 特性（颜色、光标控制）
  historySize: 100,               // 历史记录最大条数，默认 30，设 0 禁用
  removeHistoryDuplicates: true,  // 去除重复历史记录
  completer: myCompleter,         // Tab 自动补全函数
  crlfDelay: Infinity,            // 处理 \r\n 的延迟阈值，Infinity 始终视为单个换行
  escapeCodeTimeout: 500,         // 转义序列等待超时（毫秒）
});
```

- `terminal` 默认根据 `output.isTTY` 自动检测。如果处理文件流（非 TTY），应显式设为 `false` 以提升性能。
- `crlfDelay: Infinity` 是读取 Windows 风格文本文件（`\r\n`）时的推荐设置。

---

## 四、`rl.question()` 与 Promise 封装

### 基础用法

```javascript
import * as readline from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

const rl = readline.createInterface({ input: stdin, output: stdout });

const name = await rl.question('Project name: ');
const confirm = await rl.question('Confirm (yes/no): ');

rl.close();
```

### 使用 AbortController 取消提问（Node.js 24 支持）

这是构建超时或可被外部信号中断的 CLI 的关键能力：

```javascript
import * as readline from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

const rl = readline.createInterface({ input: stdin, output: stdout });

// 方式 1：超时自动取消
const signal = AbortSignal.timeout(10_000);
signal.addEventListener('abort', () => {
  console.log('\nQuestion timed out after 10 seconds.');
}, { once: true });

try {
  const answer = await rl.question('What is your favorite food? ', { signal });
  console.log(`Your favorite food is ${answer}`);
} catch (err) {
  if (err.name === 'AbortError') {
    console.log('Question was aborted.');
  }
} finally {
  rl.close();
}
```

### 方式 2：响应 Ctrl+C 优雅取消

```javascript
import * as readline from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

const rl = readline.createInterface({ input: stdin, output: stdout });
const ac = new AbortController();

process.on('SIGINT', () => {
  ac.abort();
  rl.close();
});

try {
  const answer = await rl.question('Enter deployment target: ', { signal: ac.signal });
  console.log(`Deploying to ${answer}`);
} catch (err) {
  if (err.name === 'AbortError') {
    console.log('\nDeployment cancelled by user.');
    process.exit(130);
  }
}
```



---

## 五、Tab 自动补全（Completer）

`completer` 是 `readline` 最强大的交互特性之一，接收当前输入行，返回匹配建议数组。

### 同步补全

```javascript
function completer(line) {
  const commands = ['help', 'exit', 'list', 'clear', 'info', 'version', 'history'];
  const hits = commands.filter((c) => c.startsWith(line));
  // 如果没有匹配，显示全部命令
  return [hits.length ? hits : commands, line];
}

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  prompt: 'myapp> ',
  completer,
});
```

### 异步补全（支持文件系统或网络查询）

```javascript
import { readdir } from 'node:fs/promises';

async function completer(linePartial) {
  // 模拟异步操作：从文件系统读取建议
  if (linePartial.startsWith('load ')) {
    const dir = linePartial.slice(5) || '.';
    try {
      const files = await readdir(dir);
      return [files.map((f) => `load ${f}`), linePartial];
    } catch {
      return [[], linePartial];
    }
  }

  const commands = ['load', 'save', 'delete', 'list', 'quit'];
  const hits = commands.filter((c) => c.startsWith(linePartial));
  return [hits.length ? hits : commands, linePartial];
}

// 使用 callback API 的异步 completer
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  completer: (line, callback) => {
    completer(line).then((result) => callback(null, result));
  },
});
```

### 多级补全：命令 + 参数

```javascript
import { readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';

const commands = ['help', 'exit', 'list', 'clear'];

function completer(line) {
  if (!line.includes(' ')) {
    // 第一级：命令补全
    const hits = commands.filter((c) => c.startsWith(line));
    return [hits.length ? hits : commands, line];
  }

  if (line.startsWith('list ')) {
    // 第二级：文件路径补全
    const dir = line.split(' ')[1] || '.';
    try {
      let completions = readdirSync(dir);
      completions = completions.map((file) => {
        const fullPath = join(dir, file);
        return statSync(fullPath).isDirectory() ? file + '/' : file;
      });
      const partial = line.split(' ')[1] || '';
      const hits = completions.filter((c) => c.startsWith(partial));
      return [hits.length ? hits : completions, partial];
    } catch {
      return [[], line];
    }
  }

  return [[], line];
}
```



---

## 六、历史记录管理

`readline` 自动维护输入历史（仅当 `terminal: true` 时）。你可以通过配置和事件精细控制：

```javascript
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  historySize: 50,              // 保留最近 50 条
  removeHistoryDuplicates: true, // 新输入与旧记录重复时删除旧记录
});

// 手动添加历史记录（常用于预填充或脚本化输入）
rl.history.unshift('pre-filled-command');

// 监听历史记录变化
rl.on('history', (history) => {
  console.log(`History updated: ${history.length} entries`);
});
```

**注意**：`history` 数组在 `Interface` 实例上可直接访问，但直接修改需谨慎，建议仅通过配置选项控制行为。

---

## 七、异步迭代器：`for await...of`

对于需要逐行处理大量输入（如管道数据、日志文件）的场景，`readline` 支持异步迭代：

```javascript
import { createInterface } from 'node:readline';
import { createReadStream } from 'node:fs';

async function processLineByLine() {
  const fileStream = createReadStream('big-file.txt');

  const rl = createInterface({
    input: fileStream,
    crlfDelay: Infinity,
  });

  for await (const line of rl) {
    // 每一行依次到达
    console.log(`Line: ${line}`);
  }

  console.log('File processed.');
}

processLineByLine();
```

**性能提示**：`for await...of` 比 `'line'` 事件 API 略慢。如果性能敏感且需要 async/await 流程，可以混合使用：

```javascript
import { once } from 'node:events';
import { createReadStream } from 'node:fs';
import { createInterface } from 'node:readline';

(async function () {
  const rl = createInterface({
    input: createReadStream('big-file.txt'),
    crlfDelay: Infinity,
  });

  rl.on('line', (line) => {
    // 高性能处理每一行
    processLine(line);
  });

  await once(rl, 'close');
  console.log('Done.');
})();
```



---

## 八、构建一个完整的 REPL 式 CLI

结合以上所有特性，构建一个带提示符、命令路由、Tab 补全和优雅退出的微型 CLI：

```javascript
#!/usr/bin/env node
import { createInterface } from 'node:readline';
import { exit, stdin, stdout } from 'node:process';

const commands = ['hello', 'status', 'deploy', 'exit', 'quit'];

function completer(line) {
  const hits = commands.filter((c) => c.startsWith(line.trim()));
  return [hits.length ? hits : commands, line.trim()];
}

const rl = createInterface({
  input: stdin,
  output: stdout,
  prompt: 'myapp> ',
  completer,
  historySize: 20,
  removeHistoryDuplicates: true,
});

console.log('Welcome to MyApp CLI. Type "help" for commands, or "exit" to quit.\n');

rl.prompt();

rl.on('line', (line) => {
  const input = line.trim();

  switch (input) {
    case 'hello':
      console.log('world!');
      break;
    case 'status':
      console.log('All systems operational.');
      break;
    case 'deploy':
      console.log('Deploying... done.');
      break;
    case 'help':
      console.log('Available commands:', commands.join(', '));
      break;
    case 'exit':
    case 'quit':
      console.log('Goodbye!');
      rl.close();
      return;
    default:
      console.log(`Unknown command: "${input}". Type "help" for available commands.`);
  }

  rl.prompt();
}).on('close', () => {
  console.log('\nHave a great day!');
  exit(0);
});
```

运行效果：

```bash
$ node repl-cli.js
Welcome to MyApp CLI. Type "help" for commands, or "exit" to quit.

myapp> he<TAB>          # 自动补全为 hello
myapp> hello
world!
myapp> status
All systems operational.
myapp> exit
Goodbye!

Have a great day!
```



---

## 九、使用 `using` 自动释放资源（Node.js 22+）

结合 `Symbol.dispose` 和 `using` 关键字，可以避免忘记调用 `rl.close()`：

```javascript
import { createInterface } from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

// 包装为可 dispose 的资源
function createPrompt() {
  const rl = createInterface({ input: stdin, output: stdout });
  return Object.assign(rl, {
    [Symbol.dispose]() {
      rl.close();
      console.log('(readline closed automatically)');
    },
  });
}

{
  using rl = createPrompt();
  const name = await rl.question('Name: ');
  const email = await rl.question('Email: ');
  console.log(`Hello, ${name} <${email}>`);
  // 块结束时自动调用 rl[Symbol.dispose]()
}
```



---

## 十、小结与 readline 的适用边界

### readline 能做什么
- 单行文本输入与提问
- Tab 自动补全（命令、文件路径、动态数据）
- 历史记录（上下箭头浏览）
- 异步迭代逐行处理（文件、管道）
- 基于 `'line'` 事件的 REPL 构建
- 通过 `AbortController` 实现超时和取消

### readline 的局限性
- **无内置的 select/checkbox/password 等高级 UI**：这些需要 Inquirer/Enquirer（下一模块）
- **无颜色/样式控制**：需配合 `chalk` 或 ANSI 转义码
- **无进度条/加载动画**：需 Ora/Listr2（模块 5）
- **无布局系统**：无法构建复杂 TUI（需 Ink/Blessed，模块 6-8）

### 何时使用 readline
- 简单的问答式交互（"请输入项目名称："）
- 需要 Tab 补全的命令行工具（如数据库 CLI、Shell 工具）
- 逐行处理大文件或流数据
- 作为更高级库（如 Inquirer）的底层依赖

