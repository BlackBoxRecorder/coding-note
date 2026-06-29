---
title: Node.js 24 CLI 基础环境
---

# 模块 1：Node.js 24 CLI 基础环境

本节是整个 CLI 构建之旅的基石。我们将深入理解 Node.js 24 中与命令行开发密切相关的核心特性，掌握进程 I/O、环境变量、模块系统等基础机制，并建立一个符合现代标准的 CLI 项目骨架。

---

## 一、Node.js 24 与 CLI 开发相关的关键新特性

Node.js 24（V8 13.6，npm 11）在 2026 年已成为活跃 LTS，它带来了多项直接影响 CLI 工具开发体验的特性：

### 1. 内置 TypeScript 类型剥离（Stable）

Node.js 24 将类型剥离标记为**稳定功能**。你可以直接运行 `.ts` 文件，Node 会在执行时自动移除类型注解，无需预编译。

```bash
node scripts/deploy.ts
```

```typescript
// scripts/deploy.ts
const targetEnv: string = "production";
const port: number = 3000;
console.log(`Deploying to ${targetEnv} on port ${port}`);
```

**重要限制**：这只是类型剥离，**不做类型检查**。装饰器、路径别名等仍需 tsc 或 bundler。建议在 CI 中保留 `tsc --noEmit` 进行类型检查，但本地开发和脚本执行可直接使用原生支持。

### 2. 全局 `URLPattern`

无需导入即可使用，对 CLI 工具中处理路由匹配、URL 解析非常实用：

```javascript
const pattern = new URLPattern({ pathname: "/api/:resource/:id" });
const match = pattern.exec("https://example.com/api/users/123");
console.log(match.pathname.groups); // { resource: 'users', id: '123' }
```

### 3. `require(esm)` 完全稳定

Node.js 24 中 `require()` 加载 ESM 模块已稳定。这降低了迁移成本，但**新 CLI 项目仍应优先使用 ESM**（`"type": "module"`），仅在需要兼容旧代码时作为过渡桥梁。

### 4. 权限模型（Permission Model）演进

从 Node.js 20 的实验性 `--experimental-permission` 简化为 `--permission`，更加成熟。对于 CLI 工具，这意味着你可以发布带有最小权限约束的安全工具：

```bash
# 限制 CLI 只能读取当前目录、访问特定网络
node --permission --allow-fs-read=. --allow-net=api.example.com ./my-cli.js
```

运行时可通过 `process.permission.has('fs.read', '/etc/passwd')` 查询权限。

### 5. 原生 `.env` 支持（已成熟）

Node.js 20.6 引入的 `--env-file` 在 Node.js 24 中已完全可用于生产。这是 CLI 工具处理环境变量的首选方式。

---

## 二、进程 I/O 核心：`process` 对象

CLI 程序的本质是与操作系统进程直接交互。`process` 是全局对象，无需导入。

### 1. `process.argv` — 命令行参数入口

`process.argv` 是一个字符串数组，包含启动 Node.js 进程时的命令行参数：

```javascript
// cli.js
console.log(process.argv);
```

```bash
$ node cli.js build --target=production --verbose
```

输出：
```javascript
[
  '/usr/local/bin/node',      // argv[0]: Node.js 可执行文件路径
  '/path/to/cli.js',          // argv[1]: 被执行的脚本路径
  'build',                     // argv[2]: 第一个用户参数
  '--target=production',       // argv[3]
  '--verbose'                  // argv[4]
]
```

**实践要点**：
- 真正的用户参数从 `process.argv[2]` 开始
- 需要手动分割 `key=value` 格式，这正是后续模块中引入解析库的原因
- 使用 `process.argv0` 可获取原始 `argv[0]`（不受 Node.js 重写影响）

### 2. `process.stdin`、`process.stdout`、`process.stderr`

这三个是标准的流（Stream）对象：

| 流 | 用途 | 说明 |
|---|---|---|
| `process.stdin` | 标准输入 | 可读流，接收用户输入或管道数据 |
| `process.stdout` | 标准输出 | 可写流，正常输出内容 |
| `process.stderr` | 标准错误 | 可写流，输出错误和诊断信息 |

```javascript
// 从 stdin 读取数据（管道输入）
process.stdin.on('data', (chunk) => {
  process.stdout.write(`Received: ${chunk}`);
});

// 使用 console 的底层就是 process.stdout
console.log = (msg) => process.stdout.write(msg + '\n');
```

**关键区别**：`stdout` 和 `stderr` 是独立的流。在 Unix 哲学中，正常输出走 stdout，错误/日志走 stderr，这样用户可以通过重定向分离它们：

```bash
$ my-cli generate > output.txt 2> error.log
```

### 3. 退出码与进程生命周期

#### 退出码（Exit Codes）

```javascript
process.exit(0);  // 成功退出（默认）
process.exit(1);  // 通用错误
process.exit(2);  // 误用命令（Bash 内置）
process.exit(130); // 被 Ctrl+C 中断（SIGINT，128 + 2）
```

**最佳实践**：不要在异步操作完成前调用 `process.exit()`，它会立即终止事件循环，可能导致资源未释放。应让程序自然结束，或通过 `process.exitCode = 1` 设置退出码后自然退出。

#### 信号处理（Signal Handling）

CLI 工具必须优雅处理用户中断：

```javascript
// 处理 Ctrl+C
process.on('SIGINT', () => {
  console.log('\nInterrupted by user. Cleaning up...');
  // 执行清理：关闭数据库连接、删除临时文件等
  process.exit(130);
});

// 处理 kill 命令（如 systemd stop）
process.on('SIGTERM', () => {
  console.log('Received SIGTERM, shutting down gracefully...');
  process.exit(0);
});
```

Node.js 24 中，Windows 上的信号处理已大幅改善，跨平台一致性更好。

---

## 三、环境变量与原生 `.env` 支持

### 1. `process.env`

`process.env` 是一个包含用户环境变量的对象，所有值都是字符串：

```javascript
const apiKey = process.env.API_KEY;
const debug = process.env.DEBUG === 'true'; // 注意：全是字符串，需手动转换
```

**Node.js 24 的 `.env` 原生支持**：

命令行方式（推荐用于 CLI 工具）：
```bash
# 加载单个文件
node --env-file=.env ./cli.js

# 加载多个文件（后面的覆盖前面的）
node --env-file=.env.local --env-file=.env ./cli.js

# 文件不存在时不报错
node --env-file-if-exists=.env.local ./cli.js
```

**加载优先级**：环境变量 > 后加载的 `.env` 文件 > 先加载的 `.env` 文件。

编程方式加载（在代码内部）：
```javascript
import { loadEnvFile } from 'node:process';

// 在运行时加载（注意：启动相关的变量如 NODE_OPTIONS 此时已无法生效）
loadEnvFile('./config/.env');
```

**何时使用 dotenv**：仅在需要变量展开、多行值、自定义加载逻辑或运行时条件加载时，才引入 `dotenv` 依赖。对于标准场景，原生支持已足够。

---

## 四、ESM vs CommonJS：现代 CLI 的模块选择

### 1. 推荐配置：纯 ESM

在 `package.json` 中设置：

```json
{
  "type": "module",
  "engines": {
    "node": ">=24.0.0"
  }
}
```

**ESM 优势**：
- 顶层 `await`：CLI 入口可以直接 `await` 异步操作
- 静态分析：更好的 Tree Shaking 和类型推断
- 符合现代生态趋势（Commander 9+、Chalk 5+、Ink 等均为 ESM-only）
- 与 Node.js 24 内置 TypeScript 支持天然配合

```javascript
// cli.js (ESM)
#!/usr/bin/env node
import { readFile } from 'node:fs/promises';

const config = await readFile('./config.json', 'utf-8'); // 顶层 await
console.log(JSON.parse(config));
```

### 2. `require(esm)` 作为迁移桥梁

Node.js 24 中 `require(esm)` 稳定，允许 CJS 代码同步加载 ESM 模块。但这**不应作为新项目的默认选择**，仅用于逐步迁移旧代码库。

### 3. 互操作注意事项

- ESM 中无法使用 `__dirname` 和 `__filename`，需使用 `import.meta.dirname`（Node.js 20.11+）和 `import.meta.filename`
- ESM 中 `require` 不存在，需使用 `createRequire(import.meta.url)` 在必要时访问 CJS 模块

```javascript
import { fileURLToPath } from 'node:url';
import { dirname } from 'node:path';

// Node.js 20.11+ 推荐方式
const __dirname = import.meta.dirname;
const __filename = import.meta.filename;
```

---

## 五、CLI 项目结构与 `package.json` 配置

### 1. 标准目录结构

```
my-cli/
├── package.json
├── bin/
│   └── my-cli.js          # 入口文件（含 shebang）
├── src/
│   ├── commands/            # 各子命令实现
│   │   ├── init.js
│   │   └── build.js
│   ├── utils/               # 工具函数
│   │   └── logger.js
│   └── config.js            # 配置管理
├── templates/               # 项目模板（如脚手架工具）
├── tests/
│   └── cli.test.js
├── .env.example
└── README.md
```

### 2. `package.json` 的 `bin` 字段

这是将 Node.js 脚本注册为全局命令的核心：

```json
{
  "name": "my-cli",
  "version": "1.0.0",
  "type": "module",
  "bin": {
    "my-cli": "./bin/my-cli.js"
  },
  "files": ["bin", "src", "templates"],
  "engines": {
    "node": ">=24.0.0"
  }
}
```

### 3. Shebang 与入口文件

`bin/my-cli.js` 必须以 shebang 开头，并确保可执行：

```javascript
#!/usr/bin/env node
// ^ 必须放在文件第一行，告诉系统使用 node 执行

import { main } from '../src/index.js';

// 捕获未处理的 Promise 拒绝
process.on('unhandledRejection', (err) => {
  console.error('Unhandled rejection:', err);
  process.exit(1);
});

await main();
```

安装后本地测试：
```bash
chmod +x bin/my-cli.js
npm link        # 创建全局符号链接
my-cli --help   # 全局测试
```

---

## 六、Node.js 24 权限模型在 CLI 中的应用

对于分发给其他用户的 CLI 工具，权限模型可以显著降低安全风险：

```bash
# 创建一个受限的 CLI 运行环境
node --permission \
  --allow-fs-read=. \
  --allow-fs-write=./output \
  --allow-net=registry.npmjs.org \
  --allow-child-process \
  ./my-cli.js install
```

在代码中检查权限：
```javascript
if (process.permission && !process.permission.has('fs.read', '/etc/passwd')) {
  console.error('Insufficient permissions to read system files');
  process.exit(1);
}
```

**注意**：权限模型初始化后，原生模块、Worker Threads、Inspector 等会受到限制。对于需要完整功能的 CLI（如开发工具），需谨慎使用。

---

## 七、小结与检查清单

在继续学习下一模块之前，确保你已理解：

1. `process.argv` 的数组结构，用户参数从索引 2 开始
2. `stdout` 用于正常输出，`stderr` 用于错误/日志，两者应分离
3. `process.exitCode` 优于 `process.exit()`，信号处理必须优雅
4. Node.js 24 原生 `.env` 支持已可替代 `dotenv` 用于大多数场景
5. 新 CLI 项目应使用 ESM（`"type": "module"`），配合 `import.meta.dirname`
6. `package.json` 的 `bin` 字段 + shebang 是发布全局 CLI 的标准方式
7. Node.js 24 的权限模型可用于构建高安全要求的受限 CLI

