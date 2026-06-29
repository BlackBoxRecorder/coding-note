---
title: TUI 框架层 — Pastel
---

# 模块 7：TUI 框架层 — Pastel

Pastel 是由 Ink 作者 vadimdemedes 开发的框架，它将 Next.js 的文件系统路由理念引入 CLI 开发。你只需在 `commands/` 目录中创建文件，Pastel 会自动将其映射为命令，同时通过 Zod 提供类型安全的参数验证。Vercel CLI 的架构就是基于这种思路构建的。

---

## 一、Pastel 是什么

Pastel 是一个**基于 Ink 的 CLI 框架**，解决了 Ink 本身不处理命令路由和参数解析的问题。它的核心设计哲学：

- **文件即路由**：`commands/` 目录中的每个文件自动成为一个命令
- **Zod 类型安全**：通过 `export const options` 定义参数，获得完整的 TypeScript 类型推断
- **底层 Commander**：参数解析和 help 生成由 Commander 处理，稳定可靠
- **React 组件即命令**：每个命令导出一个 React 组件，由 Ink 渲染

> 注意：Pastel 在 2024-2025 年经历了维护低谷期，但在 2025-2026 年完成了 2.0 重写，目前（2026 年 3 月）已恢复活跃维护。

---

## 二、项目初始化与目录结构

### 安装

```bash
npm install pastel ink react zod
npm install -D @types/react typescript
```

### 标准目录结构

```
my-cli/
├── package.json
├── tsconfig.json
├── commands/              # 文件系统路由目录
│   ├── index.tsx          # 默认命令（无子命令时执行）
│   ├── login.tsx          # login 命令
│   ├── logout.tsx         # logout 命令
│   ├── deploy.tsx         # deploy 命令
│   └── config/            # 子命令目录
│       ├── index.tsx      # config 命令
│       ├── set.tsx        # config set 命令
│       └── get.tsx        # config get 命令
├── components/            # 共享 Ink 组件
│   ├── Header.tsx
│   └── StatusBar.tsx
└── utils/
    └── api.ts
```

### package.json 配置

```json
{
  "name": "my-cli",
  "version": "1.0.0",
  "type": "module",
  "bin": {
    "my-cli": "./dist/cli.js"
  },
  "scripts": {
    "build": "tsc",
    "dev": "tsx cli.ts"
  },
  "dependencies": {
    "pastel": "^2.0.0",
    "ink": "^5.0.0",
    "react": "^19.0.0",
    "zod": "^3.24.0"
  },
  "engines": {
    "node": ">=24.0.0"
  }
}
```

### 入口文件 cli.ts

```typescript
#!/usr/bin/env node
import { run } from 'pastel';

await run({
  name: 'my-cli',
  description: 'A modern CLI tool built with Pastel',
  version: '1.0.0',
});
```

---

## 三、文件系统路由

Pastel 的路由规则与 Next.js 高度相似：

| 文件路径 | 对应命令 |
|----------|----------|
| `commands/index.tsx` | `my-cli`（无参数时的默认命令） |
| `commands/login.tsx` | `my-cli login` |
| `commands/logout.tsx` | `my-cli logout` |
| `commands/deploy.tsx` | `my-cli deploy` |
| `commands/config/index.tsx` | `my-cli config` |
| `commands/config/set.tsx` | `my-cli config set` |
| `commands/config/get.tsx` | `my-cli config get` |

### 示例：基础命令

```tsx
// commands/login.tsx
import React from 'react';
import { Text } from 'ink';

export default function Login() {
  return <Text color="green">Logging in...</Text>;
}
```

```bash
$ my-cli login
Logging in...
```

### 示例：嵌套子命令

```tsx
// commands/config/set.tsx
import React from 'react';
import { Text } from 'ink';

export default function ConfigSet() {
  return <Text>Setting configuration...</Text>;
}
```

```bash
$ my-cli config set
Setting configuration...
```

### 示例：默认命令（Index Command）

```tsx
// commands/index.tsx
import React from 'react';
import { Box, Text } from 'ink';

export default function Index() {
  return (
    <Box flexDirection="column">
      <Text bold>Welcome to my-cli!</Text>
      <Text dimColor>Run `my-cli --help` for available commands</Text>
    </Box>
  );
}
```

```bash
$ my-cli
Welcome to my-cli!
Run `my-cli --help` for available commands
```

---

## 四、Zod 选项定义与类型安全

Pastel 的核心创新在于使用 **Zod schema** 定义命令参数，自动获得类型推断、验证和 help 生成。

### 1. 字符串选项

```tsx
// commands/greet.tsx
import React from 'react';
import { Text } from 'ink';
import { z } from 'zod';

export const options = z.object({
  name: z.string().describe('Name of the person to greet'),
});

type Props = {
  options: z.infer<typeof options>;
};

export default function Greet({ options }: Props) {
  return <Text>Hello, {options.name}!</Text>;
}
```

```bash
$ my-cli greet --name=Alice
Hello, Alice!

$ my-cli greet --help
Usage: my-cli greet [options]

Options:
  --name <string>  Name of the person to greet
  -h, --help       display help for command
```

### 2. 数字选项

```tsx
// commands/server.tsx
import { z } from 'zod';

export const options = z.object({
  port: z.number().describe('Server port'),
});

type Props = {
  options: z.infer<typeof options>;
};

export default function Server({ options }: Props) {
  return <Text>Server starting on port {options.port}...</Text>;
}
```

```bash
$ my-cli server --port=3000
Server starting on port 3000...
```

### 3. 布尔选项

```tsx
import { z } from 'zod';

export const options = z.object({
  verbose: z.boolean().describe('Enable verbose logging'),
});
```

```bash
$ my-cli deploy --verbose
# options.verbose = true
```

### 4. 枚举选项

```tsx
import { z } from 'zod';

export const options = z.object({
  env: z.enum(['development', 'staging', 'production'])
    .describe('Target environment'),
});
```

```bash
$ my-cli deploy --env=production
# options.env = 'production' (类型安全，只能是这三个值之一)
```

### 5. 数组选项（可重复）

```tsx
import { z } from 'zod';

export const options = z.object({
  tag: z.array(z.string()).describe('Tags to apply'),
});
```

```bash
$ my-cli deploy --tag=frontend --tag=production
# options.tag = ['frontend', 'production']
```

### 6. 集合选项（去重数组）

```tsx
import { z } from 'zod';

export const options = z.object({
  tag: z.set(z.string()).describe('Unique tags'),
});
```

```bash
$ my-cli deploy --tag=app --tag=production --tag=production
# options.tag = Set { 'app', 'production' } (自动去重)
```

---

## 五、选项别名（Alias）

使用 `pastel` 提供的 `option` 辅助函数定义短别名：

```tsx
// commands/deploy.tsx
import React from 'react';
import { Text } from 'ink';
import { z } from 'zod';
import { option } from 'pastel';

export const options = z.object({
  force: z.boolean().describe(
    option({
      description: 'Force deploy without confirmation',
      alias: 'f',
    }),
  ),
  env: z.string().describe(
    option({
      description: 'Target environment',
      alias: 'e',
    }),
  ),
});

type Props = {
  options: z.infer<typeof options>;
};

export default function Deploy({ options }: Props) {
  return (
    <Text>
      Deploying to {options.env}
      {options.force ? ' (forced)' : ''}
    </Text>
  );
}
```

```bash
$ my-cli deploy -e production -f
Deploying to production (forced)

$ my-cli deploy --env=staging
Deploying to staging
```

---

## 六、位置参数（Arguments）

Pastel 支持通过文件名约定和 Zod schema 定义位置参数：

```tsx
// commands/deploy/[environment].tsx
import React from 'react';
import { Text } from 'ink';
import { z } from 'zod';

export const args = z.tuple([
  z.string().describe('Target environment'),
]);

export const options = z.object({
  tag: z.string().optional().describe('Deployment tag'),
});

type Props = {
  args: z.infer<typeof args>;
  options: z.infer<typeof options>;
};

export default function Deploy({ args, options }: Props) {
  const [environment] = args;
  return (
    <Text>
      Deploying to {environment}
      {options.tag ? ` with tag ${options.tag}` : ''}
    </Text>
  );
}
```

```bash
$ my-cli deploy production --tag=v1.2.3
Deploying to production with tag v1.2.3
```

---

## 七、与 Ink 组件深度结合

Pastel 的真正威力在于将 Ink 的 TUI 能力与框架层的路由/参数解析无缝结合。

### 实战：带交互式仪表盘的部署命令

```tsx
// commands/deploy.tsx
import React, { useState, useEffect } from 'react';
import { Box, Text, useApp, useInput } from 'ink';
import { Spinner, ProgressBar } from '@inkjs/ui';
import { z } from 'zod';
import { option } from 'pastel';

export const options = z.object({
  env: z.string().describe(
    option({ description: 'Target environment', alias: 'e' }),
  ),
  watch: z.boolean().describe(
    option({ description: 'Watch mode', alias: 'w' }),
  ),
});

type Props = {
  options: z.infer<typeof options>;
};

export default function Deploy({ options }: Props) {
  const { exit } = useApp();
  const [stage, setStage] = useState<'building' | 'testing' | 'deploying' | 'done'>('building');
  const [progress, setProgress] = useState(0);

  useInput((input) => {
    if (input === 'q') {
      exit();
    }
  });

  useEffect(() => {
    const stages = [
      { name: 'building' as const, duration: 2000 },
      { name: 'testing' as const, duration: 1500 },
      { name: 'deploying' as const, duration: 2500 },
    ];

    let current = 0;
    const totalDuration = stages.reduce((sum, s) => sum + s.duration, 0);

    const interval = setInterval(() => {
      setProgress((prev) => {
        const next = prev + 100 / (totalDuration / 100);
        if (next >= 100) {
          setStage('done');
          clearInterval(interval);
          return 100;
        }

        // 根据进度切换阶段
        const elapsed = (next / 100) * totalDuration;
        let accumulated = 0;
        for (const s of stages) {
          accumulated += s.duration;
          if (elapsed <= accumulated) {
            setStage(s.name);
            break;
          }
        }

        return next;
      });
    }, 100);

    return () => clearInterval(interval);
  }, []);

  const stageLabels = {
    building: 'Building project...',
    testing: 'Running tests...',
    deploying: 'Deploying to server...',
    done: 'Deployment complete!',
  };

  return (
    <Box flexDirection="column" gap={1}>
      <Text bold>Deploying to {options.env}</Text>
      {options.watch && <Text color="yellow">Watch mode enabled</Text>}

      <Box gap={1}>
        {stage !== 'done' ? (
          <Spinner label={stageLabels[stage]} />
        ) : (
          <Text color="green">✔ {stageLabels[stage]}</Text>
        )}
      </Box>

      <Box width={40}>
        <ProgressBar value={progress} />
      </Box>

      <Text dimColor>Press 'q' to quit</Text>
    </Box>
  );
}
```

```bash
$ my-cli deploy --env=production --watch
# 显示实时部署仪表盘，带进度条和阶段切换
```

---

## 八、共享布局与组件

### 1. 布局组件

```tsx
// components/Layout.tsx
import React from 'react';
import { Box, Text } from 'ink';

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <Box flexDirection="column" padding={1}>
      <Box marginBottom={1}>
        <Text bold color="cyan">My CLI Tool</Text>
      </Box>
      {children}
      <Box marginTop={1}>
        <Text dimColor>v1.0.0</Text>
      </Box>
    </Box>
  );
}
```

### 2. 在命令中使用布局

```tsx
// commands/status.tsx
import React from 'react';
import { Text } from 'ink';
import Layout from '../components/Layout.js';

export default function Status() {
  return (
    <Layout>
      <Text>All systems operational</Text>
    </Layout>
  );
}
```

---

## 九、与 oclif 的对比和选型建议

Pastel 和 oclif 代表了两种截然不同的 CLI 架构哲学：

| 维度 | Pastel | oclif |
|------|--------|-------|
| **渲染层** | Ink（React 组件） | 传统 stdout 输出 |
| **路由方式** | 文件系统路由 | 显式类注册 |
| **参数定义** | Zod schema（函数式） | 类属性装饰器（面向对象） |
| **类型安全** | Zod 推断（运行时+编译时） | TypeScript 泛型（编译时） |
| **插件系统** | 无内置 | 一等公民（Heroku/Salesforce 模式） |
| **包体积** | 较小（Ink + React） | 较大（~8MB） |
| **启动时间** | 200-500ms | 200-500ms |
| **适用场景** | TUI 丰富的工具、React 团队 | 企业级多团队 CLI、插件生态 |

### 何时选择 Pastel

- 你的 CLI 需要**丰富的终端 UI**（仪表盘、实时进度、交互式选择）
- 你的团队熟悉 **React** 开发模式
- 你不需要**插件架构**（或可以自行实现轻量插件）
- 你希望**文件系统路由**带来的自动发现和简洁组织

### 何时选择 oclif

- 你需要**插件生态系统**（外部团队独立扩展 CLI）
- 你的 CLI 有**数十个命令**、多团队维护
- 你需要**自动更新**、Shell 补全生成等高级功能
- 你的团队偏好**面向对象**的类架构

> 一个实用的混合模式：使用 oclif 处理命令路由和插件，在特定命令中调用 `render(<InkComponent />)` 渲染 TUI。Vercel CLI 和许多大型工具采用这种架构。

---

## 十、实际项目参考：shardmind

shardmind 是一个使用 Pastel 构建的完整项目，其技术栈展示了 Pastel 在实际生产中的用法：

| 层级 | 技术 |
|------|------|
| 框架 | Pastel（文件系统路由、Zod 参数解析、Commander 底层） |
| TUI | Ink + @inkjs/ui（Select、TextInput、Spinner、ProgressBar、DiffView） |
| 验证 | Zod（共享 CLI 参数和 schema 验证） |
| 模板 | Nunjucks |

这种架构证明了 Pastel 在真实场景中的可行性。

---

## 十一、小结与检查清单

- Pastel 是**基于 Ink 的 Next.js-like CLI 框架**，采用文件系统路由
- `commands/` 目录中的文件自动映射为命令，子目录映射为子命令
- `index.tsx` 是默认命令（无子命令时执行）
- 通过 `export const options = z.object({...})` 使用 Zod 定义参数，获得类型安全和自动验证
- 支持 `string`、`number`、`boolean`、`enum`、`array`、`set` 类型
- 使用 `option({ description, alias })` 定义选项别名
- 位置参数通过 `export const args = z.tuple([...])` 定义
- 每个命令导出一个 React 组件，由 Ink 渲染
- 适合 TUI 丰富的工具，不适合需要复杂插件架构的企业级 CLI
- 与 oclif 的混合模式是大型项目的常见架构

