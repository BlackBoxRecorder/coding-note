---
title: 测试与调试
---

## 第十节：测试与调试

### 1. MCP 测试的特殊性

MCP 服务器测试与普通 API 测试有本质区别：

1. **双向协议**：MCP 使用 JSON-RPC 2.0，包含初始化握手、能力协商和生命周期管理。单独工作的工具在完整协议流程中可能失败。
2. **不确定的调用者**：LLM 可能幻觉工具名、传递错误参数类型或发送畸形 JSON，服务器必须优雅处理。
3. **下游依赖链**：工具通常包装第三方 API，单独测试工具会遗漏分页、速率限制和认证刷新等集成故障。

**关键数据：** 73% 的 MCP 生产故障起源于传输/协议层，但这是最常被忽视的测试面。

### 2. 测试金字塔

```
        ┌─────────────┐
        │  E2E Tests  │  ← 完整 Agent + 真实 MCP + 真实 API（预发布）
       ┌┴─────────────┴┐
       │ Integration    │  ← 真实 MCP + Mock 下游 API
      ┌┴───────────────┴┐
      │ Contract Tests   │  ← Schema 验证、协议合规
     ┌┴─────────────────┴┐
     │ Unit Tests          │  ← 内存 FastMCP Client、工具逻辑隔离
     └─────────────────────┘
```

大部分测试应集中在底层——快速、确定性、每次提交可运行。

### 3. 内存单元测试：最快路径

FastMCP Client 支持直接连接服务器实例，无需子进程或网络端口，完整测试协议栈（序列化、工具注册、参数验证）但无外部依赖。

**配置 pytest：**

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

这消除了每个测试都需要 `@pytest.mark.asyncio` 的繁琐。

**基础测试夹具：**

```python
# test_server.py
import pytest
from fastmcp import FastMCP, Client

@pytest.fixture
def server():
    """为每个测试创建全新的服务器实例"""
    mcp = FastMCP("TestServer")

    @mcp.tool()
    def calculate(x: int, y: int) -> int:
        return x + y

    @mcp.tool()
    def lookup_user(email: str) -> dict:
        if "@" not in email:
            raise ValueError("Invalid email format")
        return {"name": "Test User", "email": email}

    return mcp

@pytest.fixture
async def client(server):
    async with Client(server) as c:
        yield c
```

**工具发现测试：**

```python
async def test_tool_discovery(client: Client):
    """验证所有工具已注册且可发现"""
    tools = await client.list_tools()
    tool_names = [t.name for t in tools]
    assert "calculate" in tool_names
    assert "lookup_user" in tool_names
    assert len(tools) == 2
```

**参数化测试：**

```python
import pytest

@pytest.mark.parametrize(
    "x, y, expected",
    [
        (1, 2, 3),
        (-1, 1, 0),
        (0, 0, 0),
        (100, 200, 300),
        (-5, -7, -12),
    ],
)
async def test_calculate_variants(x, y, expected, client: Client):
    result = await client.call_tool("calculate", {"x": x, "y": y})
    assert result.data == expected
```

**错误处理测试：**

```python
async def test_invalid_input_validation(client: Client):
    """缺少必需参数应引发验证错误"""
    with pytest.raises(Exception) as exc:
        await client.call_tool("calculate", {})
    assert "required" in str(exc.value).lower()

async def test_invalid_email_format(client: Client):
    """工具内部业务逻辑验证"""
    with pytest.raises(Exception) as exc:
        await client.call_tool("lookup_user", {"email": "notanemail"})
    assert "invalid email" in str(exc.value).lower()

async def test_wrong_parameter_types(client: Client):
    """字符串传入整数位置应失败"""
    with pytest.raises(Exception) as exc:
        await client.call_tool("calculate", {"x": "abc", "y": 2})
```

**快照测试（复杂返回类型）：**

```bash
pip install inline-snapshot
```

```python
from inline_snapshot import snapshot

async def test_lookup_user_snapshot(client: Client):
    result = await client.call_tool(
        "lookup_user", {"email": "test@example.com"}
    )
    parsed = json.loads(result.content[0].text)
    assert parsed == snapshot({
        "name": "Test User",
        "email": "test@example.com"
    })
```

运行 `pytest --inline-snapshot=fix,create` 自动填充首次运行的快照值。

### 4. 集成测试：多轮工作流

测试工具链交互和上下文保持：

```python
import pytest
from fastmcp import FastMCP, Client

@pytest.fixture
def pipeline_server():
    """创建数据处理流水线服务器"""
    mcp = FastMCP("PipelineServer")

    @mcp.tool()
    def fetch_data(source: str) -> dict:
        return {"data_id": "123", "records": 1000, "source": source}

    @mcp.tool()
    def process(data_id: str, operation: str) -> dict:
        return {
            "process_id": "p456",
            "data_id": data_id,
            "operation": operation,
            "status": "success"
        }

    @mcp.tool()
    def validate(process_id: str) -> dict:
        return {
            "process_id": process_id,
            "status": "success",
            "context_preserved": True
        }

    return mcp

async def test_data_pipeline(pipeline_server):
    """测试完整的数据处理流水线"""
    async with Client(pipeline_server) as client:
        # 步骤 1：获取数据
        fetch_result = await client.call_tool(
            "fetch_data", {"source": "database"}
        )
        data_id = fetch_result.data["data_id"]

        # 步骤 2：处理数据
        process_result = await client.call_tool(
            "process", {"data_id": data_id, "operation": "transform"}
        )

        # 步骤 3：验证上下文保持
        validate_result = await client.call_tool(
            "validate", {"process_id": process_result.data["process_id"]}
        )

        assert validate_result.data["status"] == "success"
        assert validate_result.data["context_preserved"] is True
```

**并发请求测试：**

```python
import asyncio

async def test_concurrent_operations(pipeline_server):
    """测试并发请求无竞态条件"""
    async with Client(pipeline_server) as client:
        tasks = [
            client.call_tool("fetch_data", {"source": f"source_{i}"})
            for i in range(10)
        ]

        results = await asyncio.gather(*tasks)

        assert len(results) == 10
        ids = [r.data["data_id"] for r in results]
        assert len(set(ids)) == 10  # 所有 ID 唯一，无交叉污染
```

### 5. MCP Inspector：交互式调试

FastMCP 内置 MCP Inspector，提供 Web 界面测试所有服务器组件。

```bash
# 启动 Inspector（自动打开浏览器，通常 http://127.0.0.1:6274）
fastmcp dev server.py

# 如果实例变量名不是 mcp/server/app
fastmcp dev my_module.py:my_mcp_instance
```

**Inspector 测试工作流：**

1. **连接**：点击 "Connect" 建立服务器通信
2. **工具测试**：用各种输入参数测试每个工具
3. **资源验证**：验证资源访问和动态参数处理
4. **提示预览**：用不同参数值预览提示模板
5. **错误场景**：用无效输入测试错误处理

**CLI 模式（无浏览器）：**

```bash
# 使用 Inspector CLI 进行无头测试
npx -y @modelcontextprotocol/inspector --cli \
    python server.py --method tools/list \
    | jq -e '.tools | length > 0'
```

### 6. 安装到 Claude Desktop 测试

验证无误后，安装到真实环境：

```bash
fastmcp install server.py --name "我的工具"
```

重启 Claude Desktop 后，MCP 服务器即可使用。可以要求 Claude 执行工具调用，验证端到端流程。

### 7. 常见故障排查

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| `Connection refused` | 子进程启动竞争条件 | 使用内存测试模式 `Client(server)`，避免子进程 |
| `Timeout waiting for response` | 异步操作问题或无限循环 | Mock 慢操作，或配置更长超时 `Client(server, timeout=30)` |
| `Schema validation failed` | 参数类型不匹配 | 检查工具的类型注解和客户端传入的参数类型 |
| `Tool not found` | 工具名拼写错误或注册失败 | 使用 `list_tools()` 确认工具名，检查装饰器是否正确应用 |
| `stdout 污染` | stdio 模式下使用 `print()` | 日志输出到 `stderr`，`print("debug", file=sys.stderr)` |

### 8. CI/CD 流水线集成

完整的四阶段 CI 流水线：

```yaml
# .github/workflows/mcp-server-tests.yml
name: MCP Server Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-and-contract:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install -e ".[dev]"
          pip install pytest pytest-asyncio fastmcp inline-snapshot hypothesis hypothesis-jsonschema

      - name: Unit tests (in-memory, no network)
        run: pytest tests/unit/ -v --timeout=30 -x

      - name: Schema contract validation
        run: |
          npx -y @modelcontextprotocol/inspector --cli \
            python server.py --method tools/list \
            | jq -e '.tools | length > 0'

      - name: Integration tests (mocked downstream)
        run: |
          docker run -d --name wiremock -p 8089:8089 \
            -v ${{ github.workspace }}/tests/fixtures:/home/wiremock \
            wiremock/wiremock:latest
          pytest tests/integration/ -v --timeout=60 -x
          docker stop wiremock

      - name: Fuzz tests
        run: pytest tests/fuzz/ -v --timeout=120
```

**关键原则：** Mock 所有外部 API 依赖，真实 API 调用会导致因速率限制、网络问题和数据污染而产生的不稳定失败。Mock 测试套件比真实 API 测试快 3 倍——5 分钟 vs 40 分钟。

### 9. 综合测试示例：完整笔记应用

```python
# test_notes.py
import pytest
from fastmcp import Client
from fastmcp.exceptions import ToolError
from server import mcp, init_db

@pytest.fixture(autouse=True)
async def setup_db(tmp_path, monkeypatch):
    """每个测试使用临时数据库"""
    db_path = str(tmp_path / "test_notes.db")
    monkeypatch.setattr("server.DB_PATH", db_path)
    await init_db()

@pytest.fixture
async def client():
    async with Client(mcp) as c:
        yield c

async def test_add_and_search(client):
    """测试创建笔记并搜索"""
    result = await client.call_tool(
        "add_note",
        {"title": "会议记录", "content": "讨论 Q1 路线图"},
    )
    assert "会议记录" in str(result)

    results = await client.call_tool(
        "search_notes", {"query": "路线图"}
    )
    assert "Q1 路线图" in str(results)

async def test_delete_nonexistent(client):
    """删除不存在的笔记应返回错误"""
    with pytest.raises(ToolError, match="not found"):
        await client.call_tool(
            "delete_note", {"note_id": "doesnotexist"}
        )

async def test_list_tools(client):
    """验证所有预期工具已注册"""
    tools = await client.list_tools()
    tool_names = {t.name for t in tools}
    assert "add_note" in tool_names
    assert "search_notes" in tool_names
    assert "delete_note" in tool_names
```

---

### 本节小结

- MCP 测试需要验证 JSON-RPC 协议合规、工具 Schema 正确性、错误恢复和下游集成
- 使用 `Client(server)` 进行内存单元测试，最快最可靠，无子进程开销
- 使用 `fastmcp dev server.py` 启动 Inspector 进行交互式调试
- 集成测试验证多轮工作流和并发请求
- CI/CD 四阶段流水线：单元测试 → 契约验证 → 集成测试 → 模糊测试
- Mock 所有外部 API，避免真实调用导致的不稳定失败
