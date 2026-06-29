---
title: 命令行参数解析
---

# 模块 2：命令行参数解析（Argument Parsing）

参数解析是 CLI 工具的"门面"——它决定了用户如何与你的程序交互，以及程序如何理解用户意图。Node.js 生态提供了从原生零依赖到功能丰富的多种选择。本节将逐一深入讲解。

---

## 一、原生方案：`util.parseArgs`（Node.js 18.3+）

`util.parseArgs` 是 Node.js 内置的 API，无需安装任何依赖。对于简单到中等复杂度的 CLI，它是首选的原生方案。

### 基本用法

```javascript
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  options: {
    name: { type: 'string', short: 'n' },
    verbose: { type: 'boolean', short: 'v' },
    port: { type: 'string', short: 'p' },
  },
  allowPositionals: true,
});

console.log(values);      // { name: 'Budgie', verbose: true, port: '3000' }
console.log(positionals); // ['build']
```

```bash
$ node cli.js build --name Budgie -v -p 3000
```

### 配置选项详解

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `options` | `object` | 定义每个选项的名称、类型（`string` / `boolean`）、短别名（`short`） |
| `allowPositionals` | `boolean` | 是否允许位置参数（非 `--` 开头的参数） |
| `strict` | `boolean` | 是否严格模式，遇到未知选项时报错（默认 `true`） |
| `tokens` | `boolean` | 返回详细的 token 解析信息，用于自定义处理 |
| `allowNegative` | `boolean` | 是否支持 `--no-xxx` 形式的否定选项 |

### 高级：否定选项与 Token 重处理

`util.parseArgs` 原生不支持 `--no-color` 自动映射为 `color: false`，但可通过 `tokens: true` 自定义实现：

```javascript
import { parseArgs } from 'node:util';

const options = {
  color: { type: 'boolean' },
  'no-color': { type: 'boolean' },
  logfile: { type: 'string' },
  'no-logfile': { type: 'boolean' },
};

const { values, tokens } = parseArgs({ options, tokens: true });

// 重处理 token，将 --no-xxx 映射为 xxx: false
tokens
  .filter((token) => token.kind === 'option')
  .forEach((token) => {
    if (token.name.startsWith('no-')) {
      const positiveName = token.name.slice(3);
      values[positiveName] = false;
      delete values[token.name];
    } else {
      values[token.name] = token.value ?? true;
    }
  });

const color = values.color;
const logfile = values.logfile ?? 'default.log';

console.log({ logfile, color });
```

```bash
$ node negate.js --no-logfile --no-color
# { logfile: false, color: false }

$ node negate.js --logfile=test.log --color --no-color
# { logfile: 'test.log', color: false }  // 后者覆盖前者
```

### util.parseArgs 的局限性

- 不支持自动生成 `--help` 和 `--version`
- 不支持子命令（subcommands）
- 不支持选项默认值（需手动处理）
- 不支持类型自动转换（`type: 'number'` 不存在，数字仍是字符串）
- 不支持中间件、验证钩子

**适用场景**：内部脚本、简单工具、对零依赖有严格要求的场景。对于需要子命令或丰富帮助信息的 CLI，应使用第三方库。

---

## 二、Commander.js（最流行，零依赖）

Commander.js 是 Node.js 生态中使用最广泛的 CLI 解析库，周下载量约 3.79 亿次（2026 年 5 月数据），零依赖，被 Vue CLI、Create React App 等大量项目采用。

### 安装

```bash
npm install commander
```

### 基础示例

```javascript
import { Command } from 'commander';

const program = new Command();

program
  .name('my-tool')
  .description('A useful CLI tool')
  .version('1.0.0');

program
  .command('deploy')
  .description('Deploy to production')
  .argument('<environment>', 'Target environment (staging|production)')
  .option('-f, --force', 'Force deploy without confirmation')
  .option('-t, --timeout <seconds>', 'Deployment timeout', '60')
  .action((environment, options) => {
    console.log(`Deploying to ${environment}...`);
    if (options.force) console.log('Forcing deployment');
    console.log(`Timeout: ${options.timeout}s`);
  });

program.parse();
```

```bash
$ my-tool deploy --help
Usage: my-tool deploy [options] <environment>

Deploy to production

Arguments:
  environment  Target environment (staging|production)

Options:
  -f, --force              Force deploy without confirmation
  -t, --timeout <seconds>  Deployment timeout (default: "60")
  -h, --help               display help for command
```

### 核心 API 详解

#### 1. 选项定义

```javascript
// 布尔选项
.option('-v, --verbose', 'Enable verbose output', false)

// 带值的字符串选项（默认值）
.option('-c, --config <path>', 'Config file path', './config.json')

// 必填选项
.requiredOption('-k, --api-key <key>', 'API key is required')

// 选项解析函数（类型转换）
.option('-p, --port <number>', 'Port number', (value) => parseInt(value, 10), 3000)

// 选项变体
.addOption(new Option('-s, --size <size>', 'Component size').choices(['small', 'medium', 'large']))
```

#### 2. 参数定义

```javascript
// 必填参数
.argument('<name>', 'Project name')

// 可选参数
.argument('[env]', 'Environment', 'development')

// 可变参数
.argument('<files...>', 'Source files')
```

#### 3. 子命令

```javascript
import { Command } from 'commander';

const program = new Command();

program
  .command('init <name>')
  .description('Initialize a new project')
  .option('-t, --template <type>', 'Project template', 'basic')
  .action((name, options) => {
    console.log(`Initializing ${name} with ${options.template} template`);
  });

program
  .command('build')
  .description('Build the project')
  .option('-w, --watch', 'Watch mode')
  .action((options) => {
    console.log('Building...', options.watch ? '(watch mode)' : '');
  });

program.parse();
```

#### 4. 自定义帮助与版本

```javascript
program
  .version('1.2.3', '-v, --version', 'Output the current version')
  .helpOption('-h, --help', 'Display help for command')
  .addHelpText('before', '=== My CLI Tool ===\n')
  .addHelpText('after', '\nFor more info: https://example.com/docs');
```

#### 5. TypeScript 支持（v8+）

Commander v8+ 提供了完整的 TypeScript 类型定义，但需注意：选项定义中的 `<number>` 不会自动转换为数字类型，仍需手动转换。

```typescript
import { Command } from 'commander';

interface ServerOptions {
  port: number;
  host: string;
  ssl: boolean;
}

const program = new Command();
program
  .option('-p, --port <number>', 'Port to listen on', '3000')
  .option('-H, --host <string>', 'Hostname', 'localhost')
  .option('--ssl', 'Enable SSL', false)
  .action(() => {
    const opts = program.opts<ServerOptions>();
    // 注意：opts.port 仍是 string，需要 parseInt
    const port = parseInt(opts.port, 10);
  });
```

### Commander 的优缺点

| 优势 | 劣势 |
|------|------|
| 零依赖，包体积极小 | 不自动进行类型转换（数字仍是字符串） |
| API 简洁直观，学习曲线平缓 | 内置验证较弱（如 choices 需手动） |
| 社区最大，文档丰富 | 子命令文件加载需手动实现 |
| 优秀的 TypeScript 类型支持 | 无内置 Shell 补全生成 |

---

## 三、Yargs（功能丰富，内置验证）

Yargs 是另一大主流选择，周下载量约 1.8 亿次。它的设计哲学是"开箱即用的用户体验"——自动生成详细的帮助文本、内置验证、Shell 补全、中间件模式。

### 安装

```bash
npm install yargs
```

### 基础示例

```javascript
import yargs from 'yargs/yargs';
import { hideBin } from 'yargs/helpers';

yargs(hideBin(process.argv))
  .scriptName('my-tool')
  .usage('$0 <cmd> [args]')
  .command(
    'deploy <environment>',
    'Deploy to production',
    (yargs) => {
      yargs
        .positional('environment', {
          describe: 'Target environment',
          choices: ['staging', 'production'],
          type: 'string',
        })
        .option('force', {
          alias: 'f',
          type: 'boolean',
          description: 'Force deploy without confirmation',
          default: false,
        })
        .option('timeout', {
          alias: 't',
          type: 'number',
          default: 60,
          description: 'Deployment timeout in seconds',
        });
    },
    (argv) => {
      console.log(`Deploying to ${argv.environment}...`);
      console.log(`Timeout: ${argv.timeout}s`);
      if (argv.force) console.log('Forcing!');
    }
  )
  .demandCommand(1, 'Please specify a command')
  .help()
  .argv;
```

### 核心特性详解

#### 1. 自动验证

Yargs 在解析时自动执行验证：

```javascript
yargs(hideBin(process.argv))
  .option('port', {
    type: 'number',
    demandOption: true,           // 必填
    describe: 'Server port',
  })
  .option('env', {
    choices: ['dev', 'staging', 'prod'], // 自动验证选项值
  })
  .check((argv) => {
    // 自定义交叉验证：如果部署到生产环境，必须指定非 latest 标签
    if (argv.env === 'prod' && argv.tag === 'latest') {
      throw new Error('Cannot deploy "latest" to production. Specify a version tag.');
    }
    return true;
  })
  .parse();
```

#### 2. 中间件（Middleware）

Yargs 支持 Express 风格的中间件链，在命令处理前执行通用逻辑：

```javascript
yargs(hideBin(process.argv))
  .middleware((argv) => {
    // 加载配置文件并合并到 argv
    const config = loadConfig(argv.config);
    return { ...config, ...argv };
  })
  .middleware((argv) => {
    // 验证认证令牌
    if (!argv.token) {
      throw new Error('Authentication required');
    }
    return argv;
  })
  .command('deploy', 'Deploy app', () => {}, (argv) => {
    // 此时 argv 已包含配置和验证结果
    console.log('Deploying with token:', argv.token);
  })
  .parse();
```

#### 3. 自动 Shell 补全

```javascript
yargs(hideBin(process.argv))
  .command('deploy', 'Deploy the app')
  .command('rollback', 'Rollback deployment')
  .option('env', { choices: ['dev', 'staging', 'prod'] })
  .completion('completion', 'Generate shell completion script')
  .parse();
```

生成补全脚本：
```bash
$ my-tool completion >> ~/.bashrc
# 或
$ my-tool completion zsh >> ~/.zshrc
```

#### 4. 子命令目录加载

对于大型 CLI，Yargs 可以自动从目录加载子命令：

```javascript
yargs(hideBin(process.argv))
  .commandDir('commands')  // 自动加载 ./commands/ 下的所有模块
  .demandCommand()
  .help()
  .parse();
```

`commands/deploy.js`：
```javascript
export const command = 'deploy <env>';
export const describe = 'Deploy to environment';
export const builder = (yargs) => {
  yargs.positional('env', { choices: ['staging', 'production'] });
};
export const handler = (argv) => {
  console.log(`Deploying to ${argv.env}`);
};
```

#### 5. TypeScript 类型推断

Yargs 提供了 `InferredOptionTypes` 工具类型，可从配置对象自动推断参数类型：

```typescript
import yargs, { InferredOptionTypes } from 'yargs';

const optionsConfig = {
  env: { type: 'string' as const, choices: ['dev', 'staging', 'prod'] as const, demandOption: true },
  port: { type: 'number' as const, default: 3000 },
  verbose: { type: 'boolean' as const, default: false },
} as const;

type Options = InferredOptionTypes<typeof optionsConfig>;
// Options = { env: 'dev' | 'staging' | 'prod'; port: number; verbose: boolean }

const argv = yargs(process.argv.slice(2))
  .options(optionsConfig)
  .parseSync() as Options;
```

### Yargs 的优缺点

| 优势 | 劣势 |
|------|------|
| 自动生成详细的帮助文本（含类型、默认值） | 有 3 个依赖，包体积略大 |
| 内置验证（choices、类型、必填、自定义 check） | API 相对复杂，学习曲线较陡 |
| 中间件模式支持通用逻辑复用 | 对于简单 CLI 可能"过度设计" |
| 自动 Shell 补全生成 | |
| 子命令目录自动加载 | |

---

## 四、minimist（极简快速）

minimist 是一个极轻量的参数解析库，周下载量约 1.17 亿次。它只做一件事：把 `process.argv` 解析为对象，没有任何帮助生成、验证或命令路由功能。

### 安装

```bash
npm install minimist
```

### 用法

```javascript
import minimist from 'minimist';

const args = minimist(process.argv.slice(2), {
  string: ['output', 'env'],
  boolean: ['verbose', 'force'],
  alias: {
    v: 'verbose',
    o: 'output',
    f: 'force',
    e: 'env',
  },
  default: {
    output: './dist',
    env: 'development',
    verbose: false,
  },
});

console.log('Parsed:', args);
console.log('Positional:', args._);
```

```bash
$ node cli.js build --verbose -o ./out file.js
# Parsed: { verbose: true, output: './out', env: 'development', force: false, _: ['build', 'file.js'] }
# Positional: ['build', 'file.js']
```

### 特点

- 体积极小（约 2KB），零依赖
- 支持短选项分组（`-abc` 等价于 `-a -b -c`）
- 支持 `--` 终止符（`--` 后的内容全部作为位置参数）
- 不支持帮助生成、子命令、验证

**适用场景**：超轻量脚本、对包体积极度敏感的场景、作为其他框架的底层解析器。

---

## 五、其他轻量选择

### 1. cac（~10M 周下载，Vite 生态）

由 Vite/Vitest 作者开发，支持子命令、选项、帮助生成，体积极小（~3KB）。

```javascript
import { cac } from 'cac';

const cli = cac('my-tool');

cli
  .command('build [root]', 'Build project')
  .option('--outDir <dir>', 'Output directory')
  .action((root, options) => {
    console.log('Building', root, 'to', options.outDir);
  });

cli.parse();
```

### 2. meow（~8M 周下载，Sindre Sorhus）

基于字符串模板的 CLI 助手，自动从帮助文本解析选项定义。

```javascript
import meow from 'meow';

const cli = meow(`
  Usage
    $ my-tool <input>

  Options
    --verbose, -v  Verbose output
    --port, -p     Port number

  Examples
    $ my-tool file.js --port 3000
`, {
  importMeta: import.meta,
  flags: {
    verbose: { type: 'boolean', shortFlag: 'v' },
    port: { type: 'number', shortFlag: 'p', default: 3000 },
  },
});

console.log(cli.flags);
```

### 3. arg（~10M 周下载，零依赖）

比 minimist 更严格的解析器，支持类型强制转换和严格模式。

```javascript
import arg from 'arg';

const args = arg({
  '--port': Number,
  '--verbose': Boolean,
  '--name': String,
  '-p': '--port',
  '-v': '--verbose',
  '-n': '--name',
}, {
  argv: process.argv.slice(2),
});
```

---

## 六、选型决策矩阵

| 场景 | 推荐方案 | 理由 |
|------|----------|------|
| 简单脚本，1-2 个标志 | `util.parseArgs` | 零依赖，原生支持，无需安装 |
| 简单 CLI，需要 `--help` / `--version` | `Commander.js` | 零依赖，API 简洁，社区最大 |
| 复杂 CLI，多子命令，需要验证/补全 | `Yargs` | 内置验证、中间件、Shell 补全、目录加载 |
| 超轻量，仅解析无其他功能 | `minimist` / `arg` | 体积极小，只做解析 |
| Vite 生态工具 | `cac` | 与 Vite/Vitest 一致，支持子命令 |
| 快速原型，字符串模板驱动 | `meow` | 帮助文本即配置，快速上手 |

### 一个实用的组合策略

现代 CLI 开发中，一个常见的模式是：**用 Commander 或 Yargs 解析参数，结合 Inquirer 处理缺失的交互式输入**：

```javascript
import { Command } from 'commander';
import { input, select } from '@inquirer/prompts';

const program = new Command();

program
  .command('init')
  .option('--name <n>', 'Project name')
  .option('--template <t>', 'Template type')
  .action(async (options) => {
    // 如果参数未提供，则交互式询问
    const name = options.name || await input({ message: 'Project name:' });
    const template = options.template || await select({
      message: 'Choose template:',
      choices: ['basic', 'typescript', 'react'],
    });

    console.log(`Creating ${name} with ${template}...`);
  });

program.parse();
```

---

## 七、小结与检查清单

- `util.parseArgs` 是 Node.js 内置的零依赖方案，适合简单场景，但不支持子命令和自动生成帮助
- `Commander.js` 是生态最成熟的方案，零依赖、API 简洁，适合绝大多数 CLI 工具
- `Yargs` 在验证、中间件、Shell 补全、子命令自动加载方面更强，适合复杂 CLI
- `minimist` / `arg` / `cac` / `meow` 是轻量替代方案，各有特定适用场景
- 类型安全方面，Yargs 的 `InferredOptionTypes` 和 Commander 的泛型 `opts<T>()` 都能提供良好的 TypeScript 支持
- 实际项目中，参数解析常与交互式 Prompts 结合使用（参数优先，缺失时交互询问）

