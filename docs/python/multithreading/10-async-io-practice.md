---
title: 异步 IO 实战
---

## 第10节：异步 IO 实战

### 10.1 aiohttp 异步 HTTP 客户端

`aiohttp` 是 Python 中最流行的异步 HTTP 客户端/服务器库，完全基于 `asyncio` 构建。相比 `requests`，它在高并发场景下性能优势显著。

#### 安装

```bash
pip install aiohttp
# 可选：安装加速组件（DNS解析、Brotli压缩）
pip install aiohttp[speedups]
```

#### 基本请求流程

aiohttp 的核心是 `ClientSession`，它管理连接池并支持 `Keep-Alive`，避免为每个请求新建连接。

```python
import aiohttp
import asyncio

async def fetch(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            print(f"状态码: {response.status}")
            print(f"Content-Type: {response.headers['content-type']}")
            html = await response.text()
            return html[:200]

asyncio.run(fetch('https://example.com'))
```

**关键设计**：
- `async with ClientSession()`：确保会话正确关闭，释放连接
- `async with session.get()`：确保响应对象正确关闭
- `await response.text()`：读取响应体（协程，非阻塞）

#### 会话复用与并发请求

**强烈建议复用同一个 `ClientSession`**，这样可以利用连接池提高性能。

```python
import aiohttp
import asyncio

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    urls = [
        'https://api.github.com/events',
        'https://python.org',
        'https://httpbin.org/get',
    ]

    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)

        for url, result in zip(urls, results):
            print(f"{url}: {len(result)} bytes")

asyncio.run(main())
```

#### 请求参数与 Headers

```python
import aiohttp

async def advanced_request(session):
    # GET 请求带查询参数
    params = {'q': 'python', 'sort': 'stars'}
    async with session.get(
        'https://api.github.com/search/repositories',
        params=params,
        headers={'Accept': 'application/vnd.github.v3+json'}
    ) as resp:
        data = await resp.json()
        return data

    # POST 请求带 JSON 数据
    async with session.post(
        'https://httpbin.org/post',
        json={'name': 'John', 'age': 30},
        headers={'Custom-Header': 'value'}
    ) as resp:
        return await resp.json()

    # 设置 Cookie
    async with session.get(
        'https://httpbin.org/cookies',
        cookies={'session_id': 'abc123'}
    ) as resp:
        return await resp.json()
```

#### 超时处理

aiohttp **默认没有超时**，建议始终设置超时以避免请求无限挂起。

```python
import aiohttp

async def fetch_with_timeout():
    # 会话级别超时
    timeout = aiohttp.ClientTimeout(total=10, connect=5)
    async with aiohttp.ClientSession(timeout=timeout) as session:
        try:
            async with session.get('https://slow.example.com') as resp:
                return await resp.text()
        except asyncio.TimeoutError:
            print("请求超时!")
            return None

    # 单个请求级别超时
    async with session.get('https://example.com', timeout=5) as resp:
        pass
```

**ClientTimeout 参数**：
- `total`：整个请求的总超时
- `connect`：建立连接的超时
- `sock_read`：读取数据的超时
- `sock_connect`：套接字连接超时

#### 错误处理

aiohttp 默认不会因 HTTP 错误状态码（4xx/5xx）抛出异常，需要手动处理。

```python
import aiohttp

async def safe_fetch(session, url):
    try:
        async with session.get(url) as response:
            response.raise_for_status()  # 4xx/5xx 抛出 ClientResponseError
            return await response.json()
    except aiohttp.ClientResponseError as e:
        print(f"HTTP 错误: {e.status} - {e.message}")
        return None
    except aiohttp.ClientError as e:
        print(f"请求错误: {e}")
        return None

# 或者在会话级别统一处理
async with aiohttp.ClientSession(raise_for_status=True) as session:
    # 所有请求自动检查状态码
    pass
```

---

### 10.2 aiohttp 异步 Web 服务器

aiohttp 不仅可以作为客户端，还能构建高性能的异步 Web 服务器。

#### 基础服务器

```python
from aiohttp import web

async def hello(request):
    name = request.match_info.get('name', 'Anonymous')
    return web.Response(text=f"Hello, {name}")

async def json_handler(request):
    data = {'status': 'ok', 'items': [1, 2, 3]}
    return web.json_response(data)

app = web.Application()
app.add_routes([
    web.get('/', hello),
    web.get('/hello/{name}', hello),
    web.get('/api/data', json_handler),
])

if __name__ == '__main__':
    web.run_app(app, host='127.0.0.1', port=8080)
```

#### 路由系统

```python
from aiohttp import web

# 方式1：使用 add_routes
app = web.Application()
app.add_routes([
    web.get('/users', get_users),
    web.post('/users', create_user),
    web.get('/users/{id}', get_user),
    web.delete('/users/{id}', delete_user),
])

# 方式2：使用装饰器
routes = web.RouteTableDef()

@routes.get('/api/items')
async def get_items(request):
    return web.json_response([{'id': 1, 'name': 'Item 1'}])

app.add_routes(routes)
```

#### 中间件

中间件允许在请求处理前后执行代码，常用于日志、认证、错误处理。

```python
from aiohttp import web

@web.middleware
async def error_middleware(request, handler):
    try:
        response = await handler(request)
        return response
    except web.HTTPException as ex:
        return web.json_response(
            {'error': str(ex)},
            status=ex.status
        )
    except Exception:
        return web.json_response(
            {'error': 'Internal server error'},
            status=500
        )

app = web.Application(middlewares=[error_middleware])
```

---

### 10.3 aiofiles 异步文件读写

Python 标准库的 `open()` 是**同步阻塞**的，在异步代码中直接调用会阻塞整个事件循环。aiofiles 将文件操作封装为异步协程，解决这一问题。

#### 安装

```bash
pip install aiofiles
```

#### 基本读写

```python
import aiofiles
import asyncio

async def read_file(path):
    async with aiofiles.open(path, mode='r', encoding='utf-8') as f:
        contents = await f.read()
        return contents

async def write_file(path, data):
    async with aiofiles.open(path, mode='w', encoding='utf-8') as f:
        await f.write(data)

asyncio.run(write_file('test.txt', 'Hello, async world!'))
content = asyncio.run(read_file('test.txt'))
print(content)
```

#### 逐行读写（大文件处理）

对于大文件，逐行读取可以避免一次性加载全部内容到内存。

```python
import aiofiles

async def process_large_file(input_path, output_path):
    async with aiofiles.open(input_path, 'r', encoding='utf-8') as infile:
        async with aiofiles.open(output_path, 'w', encoding='utf-8') as outfile:
            async for line in infile:  # 异步迭代
                processed = line.strip().upper()
                await outfile.write(processed + '\n')

asyncio.run(process_large_file('input.log', 'output.log'))
```

**aiofiles 常用方法**：

| 方法 | 说明 |
|------|------|
| `aiofiles.open()` | 异步打开文件 |
| `await f.read()` | 异步读取全部内容 |
| `await f.readline()` | 异步读取一行 |
| `await f.readlines()` | 异步读取所有行 |
| `await f.write()` | 异步写入 |
| `await f.writelines()` | 异步写入多行 |
| `async for line in f` | 异步逐行迭代 |

#### 注意事项

- aiofiles 仅支持 Python 3.6+
- 暂不支持内存映射文件等高级操作
- 需配合 asyncio 框架使用才能发挥最大效能

---

### 10.4 异步数据库操作

Python 异步数据库生态已非常成熟，主流方案包括：

| 库 | 数据库 | 说明 |
|----|--------|------|
| `aiomysql` | MySQL | 基于 PyMySQL 的异步封装 |
| `asyncpg` | PostgreSQL | 原生异步，性能极高 |
| `databases` | 多数据库 | SQLAlchemy Core 之上的异步封装 |
| `SQLAlchemy 1.4+` | 多数据库 | 原生支持 async/await |

#### aiomysql 示例

```python
import aiomysql
import asyncio

async def main():
    # 创建连接池
    pool = await aiomysql.create_pool(
        host='localhost', port=3306,
        user='root', password='password',
        db='test_db', minsize=1, maxsize=10
    )

    async with pool.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("SELECT * FROM users WHERE id = %s", (1,))
            result = await cur.fetchall()
            for row in result:
                print(row)

    pool.close()
    await pool.wait_closed()

asyncio.run(main())
```

#### asyncpg 示例

```python
import asyncpg
import asyncio

async def main():
    conn = await asyncpg.connect(
        'postgresql://user:password@localhost/test_db'
    )

    # 执行查询
    rows = await conn.fetch('SELECT * FROM users WHERE age > $1', 18)
    for row in rows:
        print(row['name'], row['age'])

    # 执行插入
    await conn.execute('''
        INSERT INTO users(name, age) VALUES($1, $2)
    ''', 'Alice', 25)

    await conn.close()

asyncio.run(main())
```

#### SQLAlchemy 异步版本（推荐）

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from sqlalchemy.future import select

# 创建异步引擎（注意驱动前缀）
engine = create_async_engine(
    "postgresql+asyncpg://user:pass@localhost/db",
    echo=True
)

async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_users():
    async with async_session() as session:
        result = await session.execute(select(User).where(User.age > 18))
        users = result.scalars().all()
        return users
```

---

### 10.5 综合实战：异步爬虫

结合本节所学，实现一个并发网页爬虫：

```python
import aiohttp
import asyncio
from bs4 import BeautifulSoup

async def fetch_page(session, url):
    try:
        async with session.get(url, timeout=10) as response:
            response.raise_for_status()
            return await response.text()
    except Exception as e:
        print(f"Failed to fetch {url}: {e}")
        return None

async def parse_titles(html):
    soup = BeautifulSoup(html, 'html.parser')
    titles = [h2.get_text() for h2 in soup.find_all('h2')]
    return titles

async def crawl(urls, max_concurrent=5):
    semaphore = asyncio.Semaphore(max_concurrent)

    async def fetch_with_limit(session, url):
        async with semaphore:
            return await fetch_page(session, url)

    async with aiohttp.ClientSession() as session:
        tasks = [fetch_with_limit(session, url) for url in urls]
        htmls = await asyncio.gather(*tasks)

        results = []
        for url, html in zip(urls, htmls):
            if html:
                titles = await parse_titles(html)
                results.append({'url': url, 'titles': titles})

        return results

async def main():
    urls = [
        'https://example.com/page1',
        'https://example.com/page2',
        'https://example.com/page3',
    ]

    results = await crawl(urls, max_concurrent=2)
    for r in results:
        print(f"\nURL: {r['url']}")
        for t in r['titles']:
            print(f"  - {t}")

asyncio.run(main())
```

---

### 10.6 本节小结

| 工具/库 | 用途 | 核心要点 |
|---------|------|----------|
| `aiohttp` | 异步 HTTP 客户端/服务器 | `ClientSession` 复用连接，`async with` 管理资源 |
| `aiofiles` | 异步文件读写 | 避免同步 `open()` 阻塞事件循环 |
| `aiomysql` | 异步 MySQL | 连接池管理，兼容 PyMySQL API |
| `asyncpg` | 异步 PostgreSQL | 原生异步，性能最优 |
| `SQLAlchemy async` | 异步 ORM | 统一接口，支持多数据库 |

异步 IO 实战的核心原则是：**所有 I/O 操作（网络、文件、数据库）都应使用异步版本，避免在事件循环中调用同步阻塞 API**。

---

**下一节预告**：第11节将讲解异步与同步的桥接，包括 `run_in_executor`、`to_thread`、在同步代码中调用异步，以及 asyncio 与多线程/多进程的配合使用。

