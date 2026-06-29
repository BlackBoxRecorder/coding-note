---
title: 构建第一个 MCP Server（基础篇）
---

## 第二节：构建第一个 MCP Server（基础篇）

### 1. 创建 FastMCP 服务器实例

创建服务器的第一步是实例化 `FastMCP` 类，传入一个名称：

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo 🚀")
```

这个名称会在 MCP 协议中暴露，帮助客户端识别你的服务器。

### 2. 使用 `@mcp.tool()` 装饰器定义工具

FastMCP 的核心哲学是：**声明一个 Python 函数，schema、验证、文档全部自动生成。**

```python
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b
```

当你用 `@mcp.tool()` 装饰一个函数时，FastMCP 会自动完成以下工作：

| 自动生成的内容 | 来源 |
|--------------|------|
| **工具名称** | 函数名（如 `add`） |
| **工具描述** | 函数的 docstring |
| **参数 schema** | 函数的类型注解（`a: int`, `b: int`） |
| **参数验证** | 根据类型注解自动验证输入 |
| **返回值序列化** | 根据返回类型注解处理输出 |

**关键限制：** 不支持 `*args` 或 `**kwargs`，因为 FastMCP 需要生成完整的参数 schema。

### 3. Docstring 的规范写法

AI 客户端依赖 docstring 来理解工具的用途。推荐格式：

```python
@mcp.tool()
def get_weather(city: str, days: int = 1) -> str:
    """
    查询指定城市的天气信息。

    Args:
        city: 城市名称，如 "北京"、"Shanghai"
        days: 预报天数，默认为 1 天

    Returns:
        天气信息的文本描述
    """
    return f"{city} 未来 {days} 天天气：晴天，22°C"
```

FastMCP 会解析 `Args:` 部分，为每个参数生成描述。

### 4. 装饰器参数：覆盖自动生成

你可以通过装饰器参数覆盖自动推断的值：

```python
@mcp.tool(
    name="find_products",           # 自定义工具名
    description="搜索产品目录",      # 自定义描述
    tags={"catalog", "search"},     # 标签，用于组织/过滤
    timeout=30.0,                   # 执行超时（秒）
    version="1.2",                # 版本号
)
def search_products(query: str, category: str | None = None) -> list[dict]:
    """内部函数描述（当 description 参数存在时被忽略）"""
    return [{"id": 1, "name": "Product A"}]
```

### 5. 运行服务器

```python
if __name__ == "__main__":
    mcp.run()  # 默认 stdio 传输
```

`mcp.run()` 支持多种传输方式：

| 传输方式 | 用法 | 适用场景 |
|---------|------|---------|
| **stdio**（默认） | `mcp.run()` 或 `mcp.run(transport="stdio")` | 本地桌面集成（Claude Desktop、Cursor） |
| **SSE** | `mcp.run(transport="sse", port=8000)` | 流式 HTTP 通信 |
| **Streamable HTTP** | `mcp.run(transport="streamable-http", port=8000)` | 生产环境远程部署 |

### 6. 完整示例：文件工具箱

```python
from fastmcp import FastMCP
import os

mcp = FastMCP("文件工具箱")

@mcp.tool()
def read_file(path: str) -> str:
    """读取指定路径的文件内容"""
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read()
    except Exception as e:
        return f"读取失败：{str(e)}"

@mcp.tool()
def list_files(directory: str) -> list[str]:
    """列出指定目录下的所有文件名"""
    try:
        return os.listdir(directory)
    except Exception as e:
        return [f"错误：{str(e)}"]

if __name__ == "__main__":
    mcp.run()
```

STDIO 模式下，服务器启动后不会输出任何信息（静默等待 JSON-RPC 请求），按 `Ctrl+C` 退出。

### 7. 调试与测试：MCP Inspector

开发阶段强烈建议使用 Inspector 验证工具逻辑，再接入真实 AI 客户端。

```bash
# 方式一：FastMCP 内置开发模式（推荐）
fastmcp dev server.py

# 方式二：直接运行后手动测试
python server.py
```

`fastmcp dev` 会启动一个交互式 Web 界面（通常在 `http://localhost:5173`），你可以：

- 查看所有已注册的工具、资源、提示模板
- 测试每个工具的输入输出
- 验证参数验证是否生效
- 查看服务器日志

如果你的 `FastMCP` 实例变量名不是 `mcp`、`server` 或 `app`，需要用 `file:object` 语法指定：

```bash
fastmcp dev my_module.py:my_mcp_instance
```

### 8. 集成到 Claude Desktop

验证无误后，安装到 Claude Desktop：

```bash
fastmcp install server.py --name "我的工具"
```

这会自动生成配置文件。也可以手动在 `claude_desktop_config.json` 中添加：

```json
{
  "mcpServers": {
    "文件工具箱": {
      "command": "python",
      "args": ["/绝对路径/to/server.py"]
    }
  }
}
```

**注意：** `args` 中的路径必须是**绝对路径**，相对路径会因客户端工作目录不确定而找不到文件。

### 9. STDIO 模式下的日志输出

STDIO 模式使用标准输入输出作为通信通道，`print()` 输出的内容会被客户端误认为 JSON-RPC 消息，导致解析报错。

```python
import sys

# 正确：日志输出到 stderr
print("调试信息", file=sys.stderr)

# 错误：输出到 stdout 会干扰协议通信
print("调试信息")  # 不要这样做！
```

---

### 本节小结

- 用 `FastMCP("名称")` 创建服务器实例
- 用 `@mcp.tool()` 装饰器注册工具，类型注解和 docstring 自动生成 schema
- `mcp.run()` 默认使用 stdio 传输，适合本地桌面集成
- `fastmcp dev server.py` 是开发调试的神器
- STDIO 模式下日志必须输出到 stderr
