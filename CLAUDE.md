# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
This is a personal programming note blog built with [Rspress](https://rspress.dev/), a modern static site generator for documentation sites. It contains technical notes covering .NET/C#, Python, AI, software design, and other programming-related topics.

## Common Commands
| Command | Description |
|---------|-------------|
| `npm install` | Install project dependencies |
| `npm run dev` | Start local development server (default port: 3000) |
| `npm run build` | Build production static site (outputs to `doc_build` directory) |
| `npm run preview` | Preview production build locally |
| `npm run check` | Run Biome linter and apply automatic fixes |
| `npm run format` | Run Biome formatter on all files |

## Code Architecture
```
├── docs/               # All documentation content (markdown files)
│   ├── ai/             # AI/LLM related notes
│   ├── dotnet/         # .NET/C# related notes (WebAPI, ORM, GRPC, etc.)
│   ├── guide/          # Rspress usage guides (auto-generated template)
│   ├── python/         # Python related notes
│   ├── software-design/ # Software design and engineering principles
│   └── index.md        # Site homepage
├── rspress.config.ts   # Rspress configuration file
├── biome.json          # Biome linter/formatter configuration
└── tsconfig.json       # TypeScript configuration
```

### Key Features
- Content is organized by technical domain in the `docs` directory
- Automatic `llms.txt` generation is enabled for AI crawlers
- Uses Biome for all code linting and formatting
- Built with Rspress (React-based, supports MDX, fast build speed)

## Important Notes
1. All new content should be added as .md or .mdx files under the appropriate subdirectory in `docs/`
2. Follow existing directory structure when adding new content categories
3. Run `npm run check` before committing to ensure code quality
4. The production build outputs to the `doc_build` directory which is gitignored

## Documentation Writing Guidelines

**All documentation content is written in Simplified Chinese**

### Style Requirements

- Use **technical documentation / tech blog style** - formal, precise, and informative
- Avoid colloquial language and overly casual expressions
- Keep content focused and concise
- Use active voice and clear explanations
- Prioritize readability and comprehension for developers

### Structure Requirements

- **Clear outline hierarchy** using Markdown heading levels (#, ##, ###, etc.)

- Each document should have a logical flow from introduction to conclusion

- Use sections and subsections to organize related content

- Important concepts should be highlighted with appropriate emphasis (bold, italic, or code formatting)

- Include summaries or key takeaways for complex topics

- **Every important concept must include code examples**

  - Examples should be **complete and runnable**

  - Use syntax highlighting with appropriate language tags

  - Include comments in code examples to explain key points

  - Keep examples focused on the specific concept being discussed

  - For .NET/C# code examples, follow idiomatic C# coding style

    Example:

```csharp
// 这是一个简单的 C# 代码示例
public class Example
{
    public void DisplayMessage()
    {
        // 使用 Console.WriteLine 输出消息
        Console.WriteLine("Hello, World!");
    }
}
```

### Metadata Requirements

All Markdown documents must include **YAML frontmatter metadata** at the beginning of the file. This metadata is used for routing, navigation, and content management.

#### Required Fields:

1. **title**: Document title (displayed in sidebar and page header)
2. **slug**: Unique document path (determines the URL route)
3. **draft**: Whether the document is a draft (default: true for new documents)

#### Example Metadata:

```yaml
---
title: "Func 和 Action"
slug: "dotnet/basic/func-and-action"
---
```

#### Metadata Guidelines:

- `slug` should follow the directory structure: `category/subcategory/document-slug`
- Use kebab-case for slugs (e.g., `func-and-action` instead of `FuncAndAction`)
- Set `draft: true` for work-in-progress documents to hide them from production
- Only set `draft: false` when the document is complete and ready for publication