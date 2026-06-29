# Dropbox 内容迁入 Docs 设计文档

## 概述

将 `dropbox/` 目录中 7 个技术学习笔记系列（共 ~83 个 .md 文件）迁入 `docs/` 目录，补充到 Rspress 站点现有分类体系中，确保 `npm run build` 通过。

## 目录映射

| dropbox 源目录 | docs 目标路径 | 归类依据 |
|---|---|---|
| `FastMCP/` | `docs/python/fastmcp/` | Python MCP 框架 |
| `Python 多线程/` | `docs/python/multithreading/` | Python 并发编程 |
| `agentscop/` | `docs/ai/agentscop/` | AI Agent 框架 |
| `honojs/` | `docs/nodejs/honojs/` | Node.js Web 框架 |
| `nodejs cli/` | `docs/nodejs/cli/` | Node.js CLI 开发 |
| `nodejs 多线程/` | `docs/nodejs/multithreading/` | Node.js 并发编程 |
| `vue3/` | `docs/vue/` | Vue 3 前端框架 |

## 文件命名规则

所有中文文件名改为英文 slug，规则：

- 第XX节大纲/概览文件 → `index.md`（充当 Rspress 目录索引页）
- 第XX节正文 → `XX-topic-slug.md`（如 `02-building-first-server.md`）
- 模块 X 正文 → `0X-topic-slug.md`（如 `01-cli-basics.md`）
- 保留原有数字序号，确保文件按自然顺序排列

## Frontmatter

每个文件顶部只添加 `title` 字段，值从原始中文文件名中提取：

```yaml
---
title: 构建第一个 MCP Server（基础篇）
---
```

不添加 `description`、`slug`、`draft` 等额外字段。

## 导航更新

`docs/_nav.json` 新增两个顶级分类：

```json
{
  "text": "Node.js",
  "items": [
    { "text": "HonoJS", "link": "/nodejs/honojs/" },
    { "text": "CLI 开发", "link": "/nodejs/cli/" },
    { "text": "多线程/并发", "link": "/nodejs/multithreading/" }
  ]
},
{
  "text": "Vue",
  "link": "/vue/"
}
```

同时在现有分类中补入新子目录（Python 下增加 fastmcp 和 multithreading，AI 下增加 agentscop）。

## 不做的事

- 不删除 dropbox 原始文件
- 不修改正文内容（保留对话式开头等原始文本）
- 不添加额外 frontmatter 字段
- 不修改已有文件

## 验证标准

- `npm run build` 退出码为 0
- 所有新页面在导航中可访问
- 无死链（Rspress 构建时自动检测）
