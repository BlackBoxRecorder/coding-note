---
title: Resources（资源）与 Prompts（提示模板）
---

## 第四节：Resources（资源）与 Prompts（提示模板）

### 1. Resources 概述

Resources 是 MCP 中的**只读数据原语**。与 Tools（执行动作）不同，Resources 用于为 AI 客户端提供上下文数据。每个资源通过唯一的 URI 标识，类似 Web 中的 URL。

**Resources vs Tools 的核心区别：**

| 特性 | Resources | Tools |
|------|-----------|-------|
| 用途 | 提供只读数据 | 执行动作（可能有副作用） |
| 调用方式 | 客户端主动读取 | AI 模型决定是否调用 |
| 典型场景 | 配置文件、文档、数据库记录 | 创建工单、发送邮件、修改数据 |
| 返回值 | 数据内容 | 操作结果 |

### 2. 静态资源（Static Resources）

静态资源使用固定 URI，适合不经常变化的数据：

```python
import json
from fastmcp import FastMCP

mcp = FastMCP(name="DataServer")

@mcp.resource("resource://greeting")
def get_greeting() -> str:
    """Provides a simple greeting message."""
    return "Hello from FastMCP Resources!"

@mcp.resource("data://config")
def get_config() -> str:
    """Provides application configuration as JSON."""
    return json.dumps({
        "theme": "dark",
        "version": "1.2.0",
        "features": ["tools", "resources"],
    })
```

**关键概念：** 被装饰的函数采用**懒加载**模式，只有在客户端通过 `resources/read` 请求该 URI 时才会执行。

### 3. 动态资源模板（Resource Templates）

当数据需要参数化时，使用 URI 模板。在 URI 中使用 `{param}` 占位符，函数签名中对应同名参数：

```python
@mcp.resource("weather://{city}/current")
def get_weather(city: str) -> str:
    """Provides weather information for a specific city."""
    return json.dumps({
        "city": city.capitalize(),
        "temperature": 22,
        "condition": "Sunny",
        "unit": "celsius"
    })

@mcp.resource("repos://{owner}/{repo}/info")
def get_repo_info(owner: str, repo: str) -> str:
    """Retrieves information about a GitHub repository."""
    return json.dumps({
        "owner": owner,
        "name": repo,
        "full_name": f"{owner}/{repo}",
        "stars": 120,
        "forks": 48
    })
```

客户端可以请求：
- `weather://london/current` → 获取伦敦天气
- `repos://PrefectHQ/fastmcp/info` → 获取仓库信息

### 4. 查询参数（Query Parameters）

FastMCP 支持 RFC 6570 风格的查询参数，使用 `{?param}` 语法。路径参数对应必填函数参数，查询参数对应可选函数参数：

```python
@mcp.resource("data://{id}{?format}")
def get_data(id: str, format: str = "json") -> str:
    """Retrieve data in specified format."""
    if format == "xml":
        return f"<data id='{id}' />"
    return f'{{"id": "{id}"}}'

@mcp.resource("api://{endpoint}{?version,limit,offset}")
def call_api(endpoint: str, version: int = 1, limit: int = 10, offset: int = 0) -> dict:
    """Call API endpoint with pagination."""
    return {
        "endpoint": endpoint,
        "version": version,
        "limit": limit,
        "offset": offset,
        "results": fetch_results(endpoint, version, limit, offset)
    }
```

示例请求：
- `data://123` → 使用默认格式 json
- `data://123?format=xml` → 使用 xml 格式
- `api://users?version=2&limit=50` → 分页查询

**参数规则：** 必填函数参数必须出现在 URI 路径中；查询参数必须是带默认值的可选参数。

### 5. 资源装饰器参数

可以自定义资源的元数据：

```python
@mcp.resource(
    uri="data://app-status",
    name="ApplicationStatus",
    description="Provides the current status of the application.",
    mime_type="application/json",
    tags={"monitoring", "status"},
    meta={"version": "2.1", "team": "infrastructure"}
)
def get_application_status() -> str:
    """Internal function description (ignored if description is provided above)."""
    return json.dumps({"status": "ok", "uptime": 12345})
```

**注意：** 由于 FastMCP 的 docstring 解析存在限制，建议始终显式提供 `description` 参数，确保客户端能正确显示资源描述。

### 6. 资源类（Resource Classes）

对于静态内容或文件，可以直接使用资源类，无需定义函数：

```python
from pathlib import Path
from fastmcp.resources import FileResource, TextResource, DirectoryResource

# 暴露本地文件
readme_path = Path("./README.md").resolve()
if readme_path.exists():
    readme_resource = FileResource(
        uri=f"file://{readme_path.as_posix()}",
        path=readme_path,
        name="README File",
        description="The project's README.",
        mime_type="text/markdown",
        tags={"documentation"}
    )
    mcp.add_resource(readme_resource)

# 暴露纯文本
notice = TextResource(
    uri="resource://notice",
    name="Important Notice",
    text="System maintenance scheduled for Sunday.",
    tags={"notification"}
)
mcp.add_resource(notice)

# 暴露目录列表
data_dir = Path("./app_data").resolve()
if data_dir.is_dir():
    listing = DirectoryResource(
        uri="resource://data-files",
        path=data_dir,
        name="Data Directory Listing",
        recursive=False
    )
    mcp.add_resource(listing)  # 返回 JSON 格式的文件列表
```

常用资源类：
- `TextResource`：纯文本内容
- `BinaryResource`：二进制内容
- `FileResource`：从本地文件读取（自动处理编码）
- `HttpResource`：从 HTTP(S) URL 获取（需要 httpx）
- `DirectoryResource`：目录文件列表

### 7. 资源注解（Annotations）

注解帮助客户端理解资源的行为特征，不消耗 token：

```python
@mcp.resource(
    "data://config",
    annotations={
        "readOnlyHint": True,      # 资源只读，无副作用
        "idempotentHint": True     # 重复读取结果相同
    }
)
def get_config() -> str:
    """Get application configuration."""
    return json.dumps({"version": "1.0", "debug": False})
```

### 8. Prompts（提示模板）

Prompts 是可复用的提示模板，用于指导 AI 交互。使用 `@mcp.prompt()` 装饰器定义：

```python
@mcp.prompt()
def ask_about_topic(topic: str) -> str:
    """Ask for an explanation of a specific topic."""
    return f"请详细解释「{topic}」的概念、原理和应用场景。"

@mcp.prompt()
def code_review(language: str, code: str) -> str:
    """Generate a code review prompt."""
    return f"""请对以下 {language} 代码进行审查，关注：
1. 安全性问题
2. 性能优化空间
3. 代码可读性
4. 边界情况处理

代码：
```{language}
{code}
```
"""
```

Prompts 与 Tools 的区别：
- **Prompts**：由用户或客户端主动调用，生成提示文本
- **Tools**：由 AI 模型根据上下文决定是否调用，执行动作

### 9. 安全注意事项

暴露文件系统资源时，必须验证路径防止目录遍历攻击：

```python
from pathlib import Path

BASE_DIR = Path("/allowed/path").resolve()

@mcp.resource("file://project/{file_path}")
def read_project_file(file_path: str) -> str:
    """Read a file within the project directory."""
    target = (BASE_DIR / file_path).resolve()

    # 安全检查
    if not str(target).startswith(str(BASE_DIR)):
        raise ValueError("Access denied: path outside project root")

    if not target.exists():
        raise ValueError(f"File not found: {file_path}")

    return target.read_text(encoding="utf-8")
```

### 10. 完整示例：文档服务器

```python
import json
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.resources import FileResource, DirectoryResource

mcp = FastMCP(name="DocServer")
DOCS_DIR = Path("./docs").resolve()

# 静态资源：服务器信息
@mcp.resource("info://server")
def get_server_info() -> str:
    """Server metadata and capabilities."""
    return json.dumps({
        "name": "DocServer",
        "version": "1.0.0",
        "resources": ["docs", "api-reference", "guides"]
    })

# 动态资源模板：读取具体文档
@mcp.resource(
    "docs://{category}/{filename}",
    mime_type="text/markdown",
    annotations={"readOnlyHint": True}
)
def read_doc(category: str, filename: str) -> str:
    """Read a documentation file by category and filename."""
    target = (DOCS_DIR / category / filename).resolve()

    if not str(target).startswith(str(DOCS_DIR)):
        raise ValueError("Access denied")

    if not target.exists():
        raise ValueError(f"Document not found: {category}/{filename}")

    return target.read_text(encoding="utf-8")

# 目录资源：列出可用文档
if DOCS_DIR.is_dir():
    mcp.add_resource(DirectoryResource(
        uri="resource://doc-list",
        path=DOCS_DIR,
        name="Documentation Index",
        recursive=True
    ))

# 提示模板：生成文档摘要
@mcp.prompt()
def summarize_doc(doc_title: str) -> str:
    """Generate a prompt to summarize a document."""
    return f"请阅读文档「{doc_title}」并生成一份简洁的摘要，包含核心要点和关键结论。"

if __name__ == "__main__":
    mcp.run()
```

---

### 本节小结

- **Resources** 是只读数据端点，通过 URI 访问；**Tools** 是可执行动作
- 静态资源使用固定 URI，动态资源使用 `{param}` 模板
- 查询参数使用 `{?param}` 语法，必须是可选函数参数
- 始终显式提供 `description` 参数，避免 docstring 解析问题
- 暴露文件系统时必须验证路径，防止目录遍历
- **Prompts** 是可复用提示模板，由客户端主动调用
