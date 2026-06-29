---
title: 认证与安全
---

## 第七节：认证与安全

### 1. MCP 安全威胁模型

MCP 面临的核心风险是**混淆副手攻击（Confused Deputy Attack）**：AI 模型被欺骗使用其工具调用权限执行恶意操作。

主要威胁包括：
- 路径遍历（读取 `/etc/passwd` 等敏感文件）
- SQL 注入（通过工具参数执行破坏性 SQL）
- 命令注入（通过 `subprocess` 等执行任意命令）
- 提示注入（通过恶意输入操控 AI 行为）

### 2. 输入验证与路径安全

暴露文件系统或执行命令时，必须严格验证输入。

**路径遍历防护：**

```python
import os
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("安全文件服务")

# 定义允许访问的目录白名单
ALLOWED_DIRS = [Path("/tmp").resolve(), Path.home() / "Documents"]

def is_safe_path(user_input: str) -> Path:
    """验证路径是否在允许范围内"""
    try:
        # 解析并规范化路径
        target = Path(user_input).resolve()

        # 检查是否在白名单目录内
        for allowed in ALLOWED_DIRS:
            if str(target).startswith(str(allowed)):
                return target

        raise ToolError(f"路径越界：{user_input}")
    except Exception:
        raise ToolError(f"无效路径：{user_input}")

@mcp.tool()
def read_file(filepath: str) -> str:
    """安全读取文件"""
    safe_path = is_safe_path(filepath)

    if not safe_path.exists():
        raise ToolError(f"文件不存在：{filepath}")

    if not safe_path.is_file():
        raise ToolError(f"路径不是文件：{filepath}")

    return safe_path.read_text(encoding="utf-8")
```

**关键原则：** 使用 `resolve()` 获取绝对路径，然后检查是否以允许目录开头。不要依赖简单的字符串匹配（如检查 `..`），因为存在多种绕过方式。

### 3. SQL 注入防护

永远不要将用户输入直接拼接到 SQL 语句中。

```python
import sqlite3
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("安全数据库")

@mcp.tool()
def query_database(table_name: str, column: str, value: str) -> list[dict]:
    """
    安全查询数据库。

    Args:
        table_name: 表名（仅允许白名单中的表）
        column: 列名（仅允许白名单中的列）
        value: 查询值
    """
    # 白名单验证
    ALLOWED_TABLES = {"users", "orders", "products"}
    ALLOWED_COLUMNS = {"id", "name", "email", "status"}

    if table_name not in ALLOWED_TABLES:
        raise ToolError(f"不允许的表名：{table_name}")

    if column not in ALLOWED_COLUMNS:
        raise ToolError(f"不允许的列名：{column}")

    # 使用参数化查询
    conn = sqlite3.connect("app.db")
    try:
        cursor = conn.cursor()
        # 表名和列名使用白名单（硬编码），值使用参数化
        query = f"SELECT * FROM {table_name} WHERE {column} = ?"
        cursor.execute(query, (value,))  # 值通过参数传递，自动转义
        columns = [desc[0] for desc in cursor.description]
        return [dict(zip(columns, row)) for row in cursor.fetchall()]
    finally:
        conn.close()
```

**规则：** 表名和列名使用白名单硬编码，只有值使用参数化查询。

### 4. Bearer Token 认证

FastMCP 支持 Bearer Token 认证，适合简单的 API Key 场景。

**开发阶段：静态 Token**

```python
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import StaticTokenVerifier

# 定义开发 Token 及其权限
verifier = StaticTokenVerifier(
    tokens={
        "dev-alice-token": {
            "client_id": "alice@company.com",
            "scopes": ["read:data", "write:data", "admin:users"]
        },
        "dev-guest-token": {
            "client_id": "guest-user",
            "scopes": ["read:data"]
        }
    },
    required_scopes=["read:data"]
)

mcp = FastMCP(name="开发服务器", auth=verifier)
```

**警告：** `StaticTokenVerifier` 以明文存储 Token，仅用于开发和测试，**绝对不要用于生产环境。**

**生产阶段：JWT Token**

```python
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import JWTVerifier

# 使用 JWT 验证器，支持 RS256 签名
verifier = JWTVerifier(
    jwks_url="https://auth.yourcompany.com/.well-known/jwks.json",
    issuer="https://auth.yourcompany.com",
    audience="mcp-server",
    required_scopes=["mcp:access"]
)

mcp = FastMCP(name="生产服务器", auth=verifier)
```

客户端需要在请求头中携带 `Authorization: Bearer <token>`。

### 5. OAuth 2.1 + PKCE 集成

FastMCP 支持完整的 OAuth 2.1 授权码流程，包括动态客户端注册和 PKCE 保护。

**服务器端配置（使用 OAuth Proxy）：**

```python
from fastmcp import FastMCP
from fastmcp.server.auth.providers.oauth import OAuthProxy
from fastmcp.server.auth.providers.jwt import JWTVerifier

# 创建 Token 验证器
token_verifier = JWTVerifier(
    jwks_url="https://your-server.com/.well-known/jwks",
    issuer="https://your-server.com",
    audience="mcp-resource"
)

# 配置 OAuth Proxy（用于不支持 DCR 的传统 OAuth 提供商）
auth = OAuthProxy(
    upstream_authorization_endpoint="https://github.com/login/oauth/authorize",
    upstream_token_endpoint="https://github.com/login/oauth/access_token",
    upstream_client_id="your-github-client-id",
    upstream_client_secret="your-github-client-secret",
    token_verifier=token_verifier,
    base_url="https://your-server.com/api",
    forward_pkce=True,  # 转发 PKCE 到上游
)

mcp = FastMCP(name="OAuth 服务", auth=auth)
```

**OAuth Proxy 工作流程：**

1. **注册阶段**：客户端调用 `/register`，Proxy 返回预配置的上游凭证
2. **授权阶段**：Proxy 存储客户端的 PKCE 参数，生成自己的 PKCE 参数，转发到上游
3. **回调阶段**：上游回调到 Proxy 的固定 URL，Proxy 验证后转发到客户端的动态回调 URL
4. **Token 交换**：客户端与 Proxy 交换 Token，Proxy 签发 FastMCP JWT Token

**客户端配置：**

```python
from fastmcp import Client
from fastmcp.client.auth import OAuth

oauth = OAuth(scopes=["user"])

async with Client("https://your-server.com/mcp", auth=oauth) as client:
    await client.ping()
```

客户端会自动处理完整的 OAuth 流程：发现端点、动态注册、浏览器授权、Token 缓存和刷新。

### 6. 安全最佳实践清单

根据威胁模型，以下是完整的 MCP 安全审计清单：

**认证与授权：**
- 执行工具前验证调用者身份（OAuth 2.0 / API Key）
- 使用作用域权限控制——每个客户端只获得所需工具
- 绝不在工具描述中嵌入密钥（模型会看到这些描述）
- 远程服务器使用 HTTPS + TLS 1.3

**输入验证：**
- 根据 JSON Schema 验证所有工具输入
- 净化文件路径，防止目录遍历（`../../etc/passwd`）
- 限制查询大小和 API 调用速率
- SQL 工具使用参数化查询，绝不拼接原始字符串

**进程隔离：**
- 以最小 OS 权限运行 MCP 服务器
- 敏感操作考虑使用容器或 VM
- 设置资源限制（CPU、内存、文件句柄）
- 读写操作分离到不同服务器

**提示注入防御：**
- 将工具输出视为不可信数据，绝不直接注入系统提示
- 验证工具响应是否符合预期 Schema
- 记录所有工具调用的输入输出用于审计
- 实施工具调用预算防止失控 Agent

**传输安全：**
- STDIO：确保子进程只继承所需环境变量
- HTTP：每个请求都要求认证头
- 使用白名单限制可连接远程 MCP 服务器的主机

### 7. 综合示例：安全的数据库工具

```python
import sqlite3
import re
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from fastmcp.server.auth.providers.jwt import JWTVerifier

# 生产环境认证
verifier = JWTVerifier(
    jwks_url="https://auth.company.com/.well-known/jwks.json",
    issuer="https://auth.company.com",
    audience="mcp-db-server",
    required_scopes=["db:read"]
)

mcp = FastMCP(name="安全数据库", auth=verifier)

# 白名单
ALLOWED_TABLES = {"users", "orders", "products"}
ALLOWED_COLUMNS = {"id", "name", "email", "status", "created_at"}
MAX_LIMIT = 100

@mcp.tool()
def safe_query(
    table: str,
    columns: list[str] | None = None,
    where_column: str | None = None,
    where_value: str | None = None,
    limit: int = 10
) -> list[dict]:
    """
    安全查询数据库。

    Args:
        table: 表名
        columns: 要查询的列列表，None 表示全部
        where_column: 过滤列名
        where_value: 过滤值
        limit: 返回条数上限，最大 100
    """
    # 验证表名
    if table not in ALLOWED_TABLES:
        raise ToolError(f"不允许的表：{table}")

    # 验证列名
    if columns:
        for col in columns:
            if col not in ALLOWED_COLUMNS:
                raise ToolError(f"不允许的列：{col}")
        select_cols = ", ".join(columns)
    else:
        select_cols = "*"

    # 验证 limit
    if limit < 1 or limit > MAX_LIMIT:
        raise ToolError(f"limit 必须在 1-{MAX_LIMIT} 之间")

    # 构建查询
    query = f"SELECT {select_cols} FROM {table}"
    params = []

    if where_column and where_value:
        if where_column not in ALLOWED_COLUMNS:
            raise ToolError(f"不允许的过滤列：{where_column}")
        query += f" WHERE {where_column} = ?"
        params.append(where_value)

    query += f" LIMIT ?"
    params.append(limit)

    # 执行参数化查询
    conn = sqlite3.connect("app.db")
    try:
        cursor = conn.cursor()
        cursor.execute(query, params)
        columns = [desc[0] for desc in cursor.description]
        return [dict(zip(columns, row)) for row in cursor.fetchall()]
    finally:
        conn.close()
```

---

### 本节小结

- MCP 的核心安全威胁是混淆副手攻击，需要多层防御
- 文件路径使用 `resolve()` + 白名单前缀检查，防止目录遍历
- SQL 查询使用参数化，表名列名使用白名单硬编码
- FastMCP 支持 Bearer Token（开发）和 OAuth 2.1 + PKCE（生产）
- OAuth Proxy 解决传统 OAuth 提供商不支持动态客户端注册的问题
- 遵循完整的安全清单：认证授权、输入验证、进程隔离、提示注入防御、传输安全
