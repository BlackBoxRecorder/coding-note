---
title: 综合实战项目 — 构建脚手架 CLI
---

# 模块 10：综合实战项目 — 构建 `create-modern-app` 脚手架 CLI

本节将整合前面 9 个模块的所有知识，构建一个生产级的项目脚手架 CLI 工具。这个工具将覆盖：参数解析、交互式 Prompts、流式渲染、视觉反馈、表格输出、工程化构建与测试。

---

## 一、项目概述

我们要构建的 CLI 名为 `create-modern-app`，功能类似于 `create-vite`，但专注于 Node.js 后端/全栈项目模板。它支持：

- `create-modern-app <project-name>`：创建新项目
- 交互式选择模板（Vanilla、Express、Fastify、NestJS）
- 交互式选择功能（TypeScript、ESLint、Prettier、Docker、CI/CD）
- 实时进度展示（下载模板、安装依赖、初始化 Git）
- 最终结果表格输出
- 完整的工程化配置（TypeScript、tsup、测试、npm 发布）

---

## 二、完整目录结构

```
create-modern-app/
├── src/
│   ├── cli.ts                 # 入口文件
│   ├── commands/
│   │   └── create.ts          # create 命令核心逻辑
│   ├── prompts/
│   │   ├── project.ts         # 项目信息提问
│   │   └── features.ts        # 功能选择提问
│   ├── tasks/
│   │   ├── downloadTemplate.ts
│   │   ├── installDependencies.ts
│   │   ├── setupGit.ts
│   │   └── renderConfig.ts
│   ├── utils/
│   │   ├── logger.ts          # 基于 chalk 的日志
│   │   └── spinner.ts         # Ora 包装器
│   └── types.ts               # 共享类型
├── templates/                   # 本地模板（可选）
├── test/
│   └── create.test.ts
├── package.json
├── tsconfig.json
├── tsup.config.ts
└── README.md
```

---

## 三、核心代码实现

### 1. `package.json`

```json
{
  "name": "create-modern-app",
  "version": "1.0.0",
  "description": "A modern project scaffolding CLI tool",
  "type": "module",
  "bin": {
    "create-modern-app": "./dist/cli.mjs"
  },
  "files": ["dist", "templates"],
  "scripts": {
    "build": "tsup",
    "dev": "tsx src/cli.ts",
    "test": "vitest run",
    "prepublishOnly": "npm run build"
  },
  "engines": {
    "node": ">=24.0.0"
  },
  "dependencies": {
    "commander": "^13.0.0",
    "@inquirer/prompts": "^7.0.0",
    "ora": "^8.0.0",
    "chalk": "^5.4.0",
    "cli-table3": "^0.6.5",
    "listr2": "^8.0.0",
    "fs-extra": "^11.0.0",
    "degit": "^2.8.4"
  },
  "devDependencies": {
    "typescript": "^5.7.0",
    "tsup": "^8.0.0",
    "tsx": "^4.0.0",
    "vitest": "^3.0.0",
    "@types/fs-extra": "^11.0.0",
    "@types/node": "^22.0.0"
  },
  "keywords": ["cli", "scaffold", "boilerplate", "node"],
  "license": "MIT"
}
```

### 2. `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2024"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "test"]
}
```

### 3. `tsup.config.ts`

```typescript
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/cli.ts'],
  format: ['esm'],
  dts: true,
  splitting: false,
  sourcemap: true,
  clean: true,
  banner: {
    js: '#!/usr/bin/env node',
  },
  external: ['degit'],
});
```

### 4. `src/types.ts`

```typescript
export type Template = 'vanilla' | 'express' | 'fastify' | 'nestjs';

export type Feature = 'typescript' | 'eslint' | 'prettier' | 'docker' | 'ci';

export interface ProjectConfig {
  name: string;
  template: Template;
  features: Feature[];
  packageManager: 'npm' | 'yarn' | 'pnpm';
  initializeGit: boolean;
}

export interface TaskContext {
  projectDir: string;
  config: ProjectConfig;
  installTime?: number;
}
```

### 5. `src/utils/logger.ts`

```typescript
import chalk from 'chalk';

export const logger = {
  info: (msg: string) => console.log(chalk.blue('ℹ'), msg),
  success: (msg: string) => console.log(chalk.green('✔'), msg),
  warn: (msg: string) => console.log(chalk.yellow('⚠'), msg),
  error: (msg: string) => console.log(chalk.red('✖'), msg),
  bold: (msg: string) => chalk.bold(msg),
  dim: (msg: string) => chalk.dim(msg),
};
```

### 6. `src/prompts/project.ts`

```typescript
import { input, select, confirm } from '@inquirer/prompts';
import type { Template } from '../types.js';

export async function promptProjectName(defaultName?: string): Promise<string> {
  return input({
    message: 'Project name:',
    default: defaultName || 'my-app',
    validate: (value) => {
      if (!value.trim()) return 'Project name is required';
      if (!/^[a-z0-9-_]+$/i.test(value)) {
        return 'Project name can only contain letters, numbers, hyphens and underscores';
      }
      return true;
    },
    filter: (value) => value.trim().toLowerCase(),
  });
}

export async function promptTemplate(defaultTemplate?: string): Promise<Template> {
  if (defaultTemplate) return defaultTemplate as Template;

  return select({
    message: 'Select a template:',
    choices: [
      { value: 'vanilla', name: 'Vanilla Node.js', description: 'Pure Node.js with no framework' },
      { value: 'express', name: 'Express', description: 'Fast, unopinionated web framework' },
      { value: 'fastify', name: 'Fastify', description: 'Fast and low overhead web framework' },
      { value: 'nestjs', name: 'NestJS', description: 'Progressive Node.js framework' },
    ],
    default: 'vanilla',
  });
}

export async function promptPackageManager(): Promise<'npm' | 'yarn' | 'pnpm'> {
  return select({
    message: 'Package manager:',
    choices: [
      { value: 'npm', name: 'npm' },
      { value: 'yarn', name: 'yarn' },
      { value: 'pnpm', name: 'pnpm' },
    ],
    default: 'npm',
  });
}

export async function promptInitializeGit(): Promise<boolean> {
  return confirm({
    message: 'Initialize a git repository?',
    default: true,
  });
}
```

### 7. `src/prompts/features.ts`

```typescript
import { checkbox } from '@inquirer/prompts';
import type { Feature } from '../types.js';

export async function promptFeatures(defaultFeatures?: string[]): Promise<Feature[]> {
  if (defaultFeatures && defaultFeatures.length > 0) {
    return defaultFeatures as Feature[];
  }

  return checkbox({
    message: 'Select features:',
    choices: [
      { value: 'typescript', name: 'TypeScript', checked: true },
      { value: 'eslint', name: 'ESLint', checked: true },
      { value: 'prettier', name: 'Prettier', checked: true },
      { value: 'docker', name: 'Docker', description: 'Dockerfile and docker-compose' },
      { value: 'ci', name: 'GitHub Actions CI', description: 'CI/CD workflow' },
    ],
    validate: (values) => values.length > 0 || 'Please select at least one feature',
  });
}
```

### 8. `src/tasks/downloadTemplate.ts`

```typescript
import degit from 'degit';
import ora from 'ora';
import { logger } from '../utils/logger.js';
import type { TaskContext } from '../types.js';

const templateRepos: Record<string, string> = {
  vanilla: 'github:examples/vanilla-node-template',
  express: 'github:examples/express-template',
  fastify: 'github:examples/fastify-template',
  nestjs: 'github:examples/nestjs-template',
};

export async function downloadTemplate(ctx: TaskContext): Promise<void> {
  const spinner = ora(`Downloading ${ctx.config.template} template...`).start();

  try {
    const emitter = degit(templateRepos[ctx.config.template], {
      cache: false,
      force: true,
    });

    await emitter.clone(ctx.projectDir);
    spinner.succeed(`Template downloaded to ${ctx.projectDir}`);
  } catch (error) {
    spinner.fail('Failed to download template');
    throw error;
  }
}
```

### 9. `src/tasks/installDependencies.ts`

```typescript
import { execa } from 'execa';
import ora from 'ora';
import type { TaskContext } from '../types.js';

export async function installDependencies(ctx: TaskContext): Promise<void> {
  const spinner = ora(`Installing dependencies with ${ctx.config.packageManager}...`).start();

  const startTime = Date.now();

  try {
    await execa(ctx.config.packageManager, ['install'], {
      cwd: ctx.projectDir,
      stdio: 'ignore',
    });

    ctx.installTime = Date.now() - startTime;
    spinner.succeed(`Dependencies installed in ${(ctx.installTime / 1000).toFixed(1)}s`);
  } catch (error) {
    spinner.fail('Failed to install dependencies');
    throw error;
  }
}
```

### 10. `src/tasks/setupGit.ts`

```typescript
import { execa } from 'execa';
import ora from 'ora';
import type { TaskContext } from '../types.js';

export async function setupGit(ctx: TaskContext): Promise<void> {
  if (!ctx.config.initializeGit) return;

  const spinner = ora('Initializing git repository...').start();

  try {
    await execa('git', ['init'], { cwd: ctx.projectDir, stdio: 'ignore' });
    await execa('git', ['add', '.'], { cwd: ctx.projectDir, stdio: 'ignore' });
    await execa('git', ['commit', '-m', 'init'], { cwd: ctx.projectDir, stdio: 'ignore' });
    spinner.succeed('Git repository initialized');
  } catch (error) {
    spinner.warn('Failed to initialize git (git may not be installed)');
  }
}
```

### 11. `src/tasks/renderConfig.ts`

```typescript
import { writeFile } from 'node:fs/promises';
import { join } from 'node:path';
import type { TaskContext } from '../types.js';

export async function renderConfigFiles(ctx: TaskContext): Promise<void> {
  const { features, name } = ctx.config;
  const { projectDir } = ctx;

  // 根据功能生成配置文件
  if (features.includes('eslint')) {
    const eslintConfig = {
      extends: ['eslint:recommended'],
      env: { node: true, es2024: true },
      parserOptions: { ecmaVersion: 2024, sourceType: 'module' },
    };
    await writeFile(
      join(projectDir, '.eslintrc.json'),
      JSON.stringify(eslintConfig, null, 2)
    );
  }

  if (features.includes('prettier')) {
    const prettierConfig = {
      semi: true,
      singleQuote: true,
      tabWidth: 2,
      trailingComma: 'es5',
    };
    await writeFile(
      join(projectDir, '.prettierrc'),
      JSON.stringify(prettierConfig, null, 2)
    );
  }

  if (features.includes('docker')) {
    const dockerfile = `FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]`;
    await writeFile(join(projectDir, 'Dockerfile'), dockerfile);
  }

  if (features.includes('ci')) {
    const ciYaml = `name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: npm ci
      - run: npm test`;
    await writeFile(join(projectDir, '.github', 'workflows', 'ci.yml'), ciYaml);
  }

  // 更新 package.json 名称
  const pkgPath = join(projectDir, 'package.json');
  const pkg = JSON.parse(await Bun.file(pkgPath).text());
  pkg.name = name;
  await writeFile(pkgPath, JSON.stringify(pkg, null, 2));
}
```

### 12. `src/commands/create.ts`

```typescript
import { Command } from 'commander';
import { join } from 'node:path';
import { mkdir } from 'node:fs/promises';
import { Listr } from 'listr2';
import Table from 'cli-table3';
import chalk from 'chalk';
import { logger } from '../utils/logger.js';
import { promptProjectName, promptTemplate, promptPackageManager, promptInitializeGit } from '../prompts/project.js';
import { promptFeatures } from '../prompts/features.js';
import { downloadTemplate } from '../tasks/downloadTemplate.js';
import { installDependencies } from '../tasks/installDependencies.js';
import { setupGit } from '../tasks/setupGit.js';
import { renderConfigFiles } from '../tasks/renderConfig.js';
import type { ProjectConfig, TaskContext } from '../types.js';

export function createCommand(): Command {
  return new Command('create')
    .description('Create a new project')
    .argument('[project-name]', 'Project name')
    .option('-t, --template <type>', 'Project template (vanilla|express|fastify|nestjs)')
    .option('-f, --features <items...>', 'Features to include')
    .option('--skip-install', 'Skip dependency installation')
    .option('--skip-git', 'Skip git initialization')
    .option('--pm <manager>', 'Package manager (npm|yarn|pnpm)')
    .action(async (nameArg, options) => {
      // 1. 收集配置（参数优先，缺失时交互）
      const name = nameArg || await promptProjectName();
      const template = options.template || await promptTemplate();
      const features = options.features || await promptFeatures();
      const packageManager = options.pm || await promptPackageManager();
      const initializeGit = options.skipGit ? false : await promptInitializeGit();

      const config: ProjectConfig = {
        name,
        template: template as ProjectConfig['template'],
        features: features as ProjectConfig['features'],
        packageManager,
        initializeGit,
      };

      const projectDir = join(process.cwd(), name);
      await mkdir(projectDir, { recursive: true });

      const ctx: TaskContext = { projectDir, config };

      // 2. 使用 Listr2 执行创建任务
      const tasks = new Listr([
        {
          title: 'Download template',
          task: () => downloadTemplate(ctx),
        },
        {
          title: 'Render configuration files',
          task: () => renderConfigFiles(ctx),
        },
        {
          title: 'Install dependencies',
          skip: () => options.skipInstall,
          task: () => installDependencies(ctx),
        },
        {
          title: 'Initialize git',
          skip: () => !config.initializeGit,
          task: () => setupGit(ctx),
        },
      ], {
        concurrent: false,
        rendererOptions: {
          collapseErrors: false,
        },
      });

      console.log();
      logger.info(`Creating project in ${chalk.cyan(projectDir)}...\n`);

      try {
        await tasks.run();

        // 3. 结果表格输出
        console.log();
        logger.success(`${chalk.bold('Project created successfully!')}\n`);

        const table = new Table({
          style: { head: ['cyan'] },
          head: ['Property', 'Value'],
        });

        table.push(
          ['Name', config.name],
          ['Template', config.template],
          ['Features', config.features.join(', ')],
          ['Package Manager', config.packageManager],
          ['Git', config.initializeGit ? 'Initialized' : 'Skipped'],
          ['Location', projectDir],
        );

        if (ctx.installTime) {
          table.push(['Install Time', `${(ctx.installTime / 1000).toFixed(1)}s`]);
        }

        console.log(table.toString());
        console.log();

        // 4. 下一步提示
        console.log(chalk.bold('Next steps:'));
        console.log(`  cd ${config.name}`);
        if (options.skipInstall) {
          console.log(`  ${config.packageManager} install`);
        }
        console.log(`  ${config.packageManager} run dev`);
        console.log();

      } catch (error) {
        logger.error('Failed to create project');
        console.error(error);
        process.exit(1);
      }
    });
}
```

### 13. `src/cli.ts`（入口）

```typescript
#!/usr/bin/env node
import { Command } from 'commander';
import { createCommand } from './commands/create.js';

const program = new Command();

program
  .name('create-modern-app')
  .description('A modern project scaffolding CLI tool')
  .version('1.0.0')
  .addCommand(createCommand())
  .parse();
```

---

## 四、测试示例

### `test/create.test.ts`

```typescript
import { describe, it, expect } from 'vitest';
import { execa } from 'execa';

describe('create-modern-app', () => {
  it('shows help', async () => {
    const { stdout } = await execa('node', ['dist/cli.mjs', '--help']);
    expect(stdout).toContain('create-modern-app');
  });

  it('shows create command help', async () => {
    const { stdout } = await execa('node', ['dist/cli.mjs', 'create', '--help']);
    expect(stdout).toContain('Create a new project');
  });
});
```

---

## 五、构建与发布

```bash
# 1. 安装依赖
npm install

# 2. 开发模式测试
npm run dev -- create my-test-app

# 3. 构建
npm run build

# 4. 本地测试构建产物
node dist/cli.mjs create my-test-app --template=express

# 5. 发布到 npm
npm publish
```

---

## 六、运行效果预览

```bash
$ npx create-modern-app my-awesome-api

? Select a template: Express
? Select features: TypeScript, ESLint, Prettier, Docker
? Package manager: pnpm
? Initialize a git repository? Yes

Creating project in /Users/dev/projects/my-awesome-api...

✔ Download template
✔ Render configuration files
✔ Install dependencies
✔ Initialize git

✔ Project created successfully!

┌─────────────────┬─────────────────────────────┐
│ Property        │ Value                       │
├─────────────────┼─────────────────────────────┤
│ Name            │ my-awesome-api              │
│ Template        │ express                     │
│ Features        │ typescript, eslint, prettier│
│ Package Manager │ pnpm                        │
│ Git             │ Initialized                 │
│ Location        │ /Users/dev/projects/my-...  │
│ Install Time    │ 2.3s                        │
└─────────────────┴─────────────────────────────┘

Next steps:
  cd my-awesome-api
  pnpm run dev
```

---

## 七、技术栈回顾

| 模块 | 本实战使用的技术 |
|------|----------------|
| 参数解析 | Commander.js |
| 交互 Prompts | @inquirer/prompts |
| 流式渲染 | Listr2（任务列表）+ Ora（spinner） |
| 颜色样式 | chalk |
| 表格输出 | cli-table3 |
| 模板下载 | degit |
| 子进程 | execa |
| 构建工具 | tsup |
| 测试 | Vitest + execa |
| 类型 | TypeScript + Zod（通过 @inquirer/prompts 间接） |

---

## 八、扩展方向

1. **添加 Ink TUI**：在 `create` 命令中增加 `--tui` 标志，使用 Ink 渲染实时仪表盘
2. **模板缓存**：使用 `degit` 的缓存机制加速重复创建
3. **自定义模板源**：支持 `--from <git-url>` 使用用户自定义模板
4. **更新检查**：集成 `update-notifier` 提醒用户有新版本
5. **配置文件**：支持 `~/.create-modern-app/config.json` 保存用户偏好
6. **插件系统**：迁移到 oclif 架构，支持第三方扩展

---

## 学习计划总结

至此，我们已完成 10 个模块的学习，覆盖了现代 Node.js 命令行程序构建的完整链路：

1. **Node.js 24 CLI 基础**：进程 I/O、环境变量、ESM、权限模型
2. **参数解析**：util.parseArgs、Commander、Yargs、minimist
3. **readline 基础**：交互式会话、Tab 补全、REPL
4. **高级 Prompts**：Inquirer、Enquirer、条件提问、自定义 prompt
5. **流式渲染**：Ora、Listr2、cli-progress、chalk、表格
6. **TUI — Ink**：React 组件模型、Hooks、@inkjs/ui
7. **TUI 框架 — Pastel**：文件系统路由、Zod 类型安全
8. **传统 TUI — Blessed**：widget 系统、布局、事件
9. **工程化**：oclif、测试、Shell 补全、打包、安全
10. **综合实战**：完整脚手架 CLI 项目

