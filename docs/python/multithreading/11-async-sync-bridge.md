---
title: 异步与同步的桥接
---

## 第11节：异步与同步的桥接

### 11.1 为什么需要桥接

在实际开发中，异步代码和同步代码的混合使用是不可避免的。常见场景包括：

- 遗留项目中有大量同步代码，需要逐步迁移到异步
- 第三方库只有同步版本（如 `requests`、`sqlite3`、`pandas`）
- 异步代码中需要执行 CPU 密集型计算
- 同步框架（如 Flask、Django）中想使用异步库

**核心问题**：同步阻塞调用（如 `time.sleep()`、`requests.get()`）会**阻塞整个事件循环**，导致其他协程无法执行，完全丧失异步并发的优势。

```python
import asyncio
import time

async def bad_example():
    # 直接调用同步阻塞函数，事件循环被卡住 2 秒
    time.sleep(2)
    return "Done"

async def main():
    # 两个任务看似并发，实际串行执行
    await asyncio.gather(bad_example(), bad_example())
    # 总耗时约 4 秒，而非 2 秒

asyncio.run(main())
```

---

### 11.2 asyncio.to_thread()（推荐，Python 3.9+）

`asyncio.to_thread()` 是 Python 3.9 引入的高级 API，它通过线程池将同步函数包装为可 `await` 的协程，是处理同步阻塞代码的**首选方案**。

#### 基本用法

```python
import asyncio
import time

def blocking_task(n):
    time.sleep(n)  # 同步阻塞操作
    return f"阻塞了 {n} 秒"

async def main():
    # 将同步函数放入线程池执行，不阻塞事件循环
    result = await asyncio.to_thread(blocking_task, 2)
    print(result)

asyncio.run(main())
```

#### 并发执行多个同步任务

```python
import asyncio
import requests  # 同步 HTTP 库

def fetch_sync(url):
    """同步请求函数"""
    response = requests.get(url, timeout=5)
    return {
        "url": url,
        "status": response.status_code,
        "length": len(response.text)
    }

async def main():
    urls = [
        "https://www.baidu.com",
        "https://www.taobao.com",
        "https://github.com",
    ]

    # 并发执行同步请求，每个请求在独立线程中运行
    tasks = [asyncio.to_thread(fetch_sync, url) for url in urls]
    results = await asyncio.gather(*tasks)

    for r in results:
        print(f"{r['url']}: {r['status']} ({r['length']} bytes)")

asyncio.run(main())
```

#### to_thread 的核心机制

| 特性 | 说明 |
|------|------|
| 线程池 | 自动使用 `ThreadPoolExecutor`（默认大小 `min(32, os.cpu_count() + 4)`） |
| 返回值 | 返回协程对象，需 `await` |
| 参数传递 | 同步函数的参数直接跟在函数名后面传递 |
| 上下文变量 | 自动复制当前上下文变量到线程中 |

---

### 11.3 loop.run_in_executor()（传统方式）

`asyncio.to_thread()` 的底层实现就是 `loop.run_in_executor()`。对于 Python 3.8 及以下版本，需要手动使用这种方式。

#### 基本用法

```python
import asyncio
import time

def blocking_io(n):
    time.sleep(n)
    return f"blocking {n}s"

async def main():
    loop = asyncio.get_running_loop()

    # 使用默认线程池（第一个参数传 None）
    result = await loop.run_in_executor(None, blocking_io, 2)
    print(result)

asyncio.run(main())
```

#### 自定义线程池

```python
import asyncio
import concurrent.futures
import time

def blocking_task(n):
    time.sleep(n)
    return f"Result {n}"

async def main():
    loop = asyncio.get_running_loop()

    # 自定义线程池，控制并发数量
    with concurrent.futures.ThreadPoolExecutor(max_workers=3) as pool:
        tasks = [
            loop.run_in_executor(pool, blocking_task, i)
            for i in [1, 2, 3, 4, 5]
        ]
        results = await asyncio.gather(*tasks)
        for r in results:
            print(r)

asyncio.run(main())
```

#### to_thread 与 run_in_executor 对比

| 特性 | `asyncio.to_thread()` | `loop.run_in_executor()` |
|------|----------------------|--------------------------|
| Python 版本 | 3.9+ | 3.4+ |
| 代码简洁度 | 一行搞定，无需获取 loop | 需获取 loop，参数较多 |
| 线程池管理 | 自动使用默认线程池 | 可自定义线程池 |
| 语义清晰度 | 高，一看就知道放线程执行 | 较低，需理解 executor 概念 |
| 推荐程度 | 首选 | 兼容旧版本或需要自定义线程池时使用 |

---

### 11.4 在同步代码中调用异步

#### 场景1：同步函数中调用单个异步函数

使用 `asyncio.run()` 是最直接的方式，但它会创建新的事件循环并阻塞当前线程直到完成。

```python
import asyncio

async def async_task():
    await asyncio.sleep(1)
    return "异步结果"

def sync_function():
    # 在同步函数中调用异步函数
    result = asyncio.run(async_task())
    print(result)

sync_function()
```

#### 场景2：已有事件循环时调用异步（避免嵌套）

如果在已有事件循环的上下文中（如 Jupyter Notebook、某些 Web 框架）调用 `asyncio.run()`，会抛出 `RuntimeError: asyncio.run() cannot be called from a running event loop`。

解决方案：

```python
import asyncio

async def async_task():
    await asyncio.sleep(1)
    return "结果"

def call_from_running_loop():
    loop = asyncio.get_running_loop()
    # 创建新任务并等待完成
    future = asyncio.ensure_future(async_task())
    return loop.run_until_complete(future)

# 或者使用 nest_asyncio（Jupyter 环境常用）
import nest_asyncio
nest_asyncio.apply()

def call_with_nest():
    return asyncio.run(async_task())
```

#### 场景3：跨线程向事件循环提交协程

当需要在另一个线程中向已运行的事件循环提交协程时，使用 `asyncio.run_coroutine_threadsafe()`。

```python
import asyncio
import threading

async def async_work():
    await asyncio.sleep(1)
    return "跨线程结果"

def start_loop(loop):
    asyncio.set_event_loop(loop)
    loop.run_forever()

loop = asyncio.new_event_loop()
t = threading.Thread(target=start_loop, args=(loop,))
t.start()

# 从主线程向事件循环提交协程
future = asyncio.run_coroutine_threadsafe(async_work(), loop)
try:
    result = future.result(timeout=3)  # 阻塞等待结果
    print(result)
except TimeoutError:
    print("超时")

loop.call_soon_threadsafe(loop.stop)
t.join()
```

---

### 11.5 异步与多线程的配合

在异步代码中，CPU 密集型任务即使使用 `to_thread()` 也无法绕过 GIL，因为线程池中的线程仍然受 GIL 限制。此时需要结合多进程。

```python
import asyncio
import concurrent.futures
import math

def cpu_intensive(n):
    """CPU 密集型计算，GIL 限制下单线程性能"""
    return math.factorial(n)

async def main():
    loop = asyncio.get_running_loop()

    # 使用进程池执行 CPU 密集型任务，真正利用多核
    with concurrent.futures.ProcessPoolExecutor(max_workers=4) as pool:
        tasks = [
            loop.run_in_executor(pool, cpu_intensive, i)
            for i in [10000, 20000, 30000, 40000]
        ]
        results = await asyncio.gather(*tasks)
        print(f"完成 {len(results)} 个计算任务")

asyncio.run(main())
```

**混合使用策略**：

| 任务类型 | 推荐方案 | 原因 |
|----------|----------|------|
| I/O 密集型同步代码 | `asyncio.to_thread()` | 线程等待 I/O 时释放 GIL |
| CPU 密集型计算 | `ProcessPoolExecutor` | 多进程绕过 GIL，真正并行 |
| 原生异步 I/O | `await` 原生异步库 | 性能最优，无线程切换开销 |

---

### 11.6 实战：将同步爬虫改造为异步

假设有一个基于 `requests` 的同步爬虫，需要改造为异步版本：

```python
import asyncio
import requests
from bs4 import BeautifulSoup

# ========== 同步代码（原封不动）==========
def fetch_page_sync(url):
    response = requests.get(url, timeout=10)
    soup = BeautifulSoup(response.text, 'html.parser')
    return {
        'url': url,
        'title': soup.title.string if soup.title else 'No title',
        'links': len(soup.find_all('a'))
    }

# ========== 异步包装层 ==========
async def fetch_page_async(url):
    return await asyncio.to_thread(fetch_page_sync, url)

async def crawl(urls, max_concurrent=5):
    semaphore = asyncio.Semaphore(max_concurrent)

    async def fetch_limited(url):
        async with semaphore:
            return await fetch_page_async(url)

    tasks = [fetch_limited(url) for url in urls]
    return await asyncio.gather(*tasks)

async def main():
    urls = [
        'https://example.com',
        'https://python.org',
        'https://github.com',
    ]
    results = await crawl(urls)
    for r in results:
        print(f"{r['url']}: {r['title']} ({r['links']} links)")

asyncio.run(main())
```

**改造要点**：
1. 同步代码原封不动，无需修改
2. 使用 `asyncio.to_thread()` 包装同步函数
3. 使用 `Semaphore` 控制并发数，避免对目标服务器造成过大压力
4. 使用 `asyncio.gather()` 并发执行

---

### 11.7 常见陷阱与最佳实践

#### 陷阱1：在 to_thread 中调用异步函数

```python
async def async_inner():
    await asyncio.sleep(1)

async def main():
    # 错误！to_thread 只能包装同步函数
    await asyncio.to_thread(async_inner)  # TypeError
```

#### 陷阱2：过度使用 to_thread

轻量级操作不需要放入线程池，直接调用即可：

```python
# 不要这样做
result = await asyncio.to_thread(len, [1, 2, 3])

# 直接调用
result = len([1, 2, 3])
```

#### 陷阱3：忘记处理异常

```python
async def safe_to_thread(func, *args):
    try:
        return await asyncio.to_thread(func, *args)
    except Exception as e:
        # 在线程池中抛出的异常会被重新抛出
        print(f"任务失败: {e}")
        return None
```

#### 最佳实践清单

1. **优先使用原生异步库**：如 `aiohttp` 替代 `requests`，`asyncpg` 替代 `psycopg2`
2. **I/O 阻塞用 to_thread**：无法避免同步 I/O 时，使用 `to_thread` 放入线程池
3. **CPU 密集用进程池**：计算密集型任务使用 `ProcessPoolExecutor`
4. **控制并发数**：使用 `Semaphore` 限制线程池任务的并发数量
5. **始终处理异常**：线程中的异常会传播到 await 点，需做好异常处理

---

### 11.8 本节小结

| 方法/API | 作用 | 适用场景 |
|----------|------|----------|
| `asyncio.to_thread()` | 将同步函数放入线程池执行 | I/O 密集型同步代码，Python 3.9+ |
| `loop.run_in_executor()` | 底层机制，可自定义线程/进程池 | 需要自定义池，或兼容旧版本 |
| `asyncio.run()` | 在同步代码中启动事件循环 | 同步函数入口调用异步函数 |
| `run_coroutine_threadsafe()` | 跨线程向运行中的事件循环提交协程 | 多线程与 asyncio 协作 |
| `ProcessPoolExecutor` | 多进程执行 CPU 密集型任务 | 需要绕过 GIL 的计算任务 |

桥接技术的核心思想是：**让阻塞操作离开事件循环的主线程，在后台线程/进程中执行，事件循环继续调度其他协程**。掌握这些桥接手段，就能在异步和同步世界之间自由穿梭。

---

**下一节预告**：第12节（最后一节）将讲解最佳实践与性能优化，包括多线程/多进程/异步的场景选择、性能对比、调试与排错，以及一个完整的综合实战项目。

