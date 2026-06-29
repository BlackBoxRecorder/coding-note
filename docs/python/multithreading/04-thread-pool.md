---
title: 线程池与并发执行
---

## 第4节：线程池与并发执行

### 4.1 为什么需要线程池

手动创建和管理线程存在几个问题：

- 频繁创建和销毁线程开销很大
- 线程数量无限制可能导致系统资源耗尽
- 难以统一管理任务提交和结果收集

**线程池**的核心思想是：预先创建一组线程，任务提交到队列中，线程从队列取任务执行。任务完成后线程不销毁，而是继续执行下一个任务。

Python 3.2 起，标准库 `concurrent.futures` 提供了 `ThreadPoolExecutor`，是目前最推荐的线程池实现方式。

---

### 4.2 ThreadPoolExecutor 基础用法

```python
from concurrent.futures import ThreadPoolExecutor
import time

def download(url):
    time.sleep(1)  # 模拟下载耗时
    return f"Downloaded: {url}"

# 使用 with 语句自动管理线程池生命周期
with ThreadPoolExecutor(max_workers=3) as executor:
    # 提交单个任务
    future = executor.submit(download, "https://example.com")
    result = future.result()  # 阻塞等待结果
    print(result)
```

**构造函数参数**：

```python
ThreadPoolExecutor(
    max_workers=None,       # 最大线程数，默认 min(32, os.cpu_count() + 4)
    thread_name_prefix="",  # 线程名称前缀
    initializer=None,       # 每个线程启动时执行的初始化函数
    initargs=()             # 初始化函数的参数
)
```

**max_workers 设置建议**：

- I/O 密集型任务：可以设置较大值（如 50-100），因为线程大部分时间处于等待状态
- CPU 密集型任务：设置为 `os.cpu_count()` 或稍大，避免线程切换开销

---

### 4.3 Future 对象详解

`submit()` 返回的 `Future` 对象代表一个尚未完成的异步计算，它是连接任务提交和结果获取的桥梁。

```python
from concurrent.futures import ThreadPoolExecutor
import time

def task(n):
    time.sleep(n)
    return n * n

with ThreadPoolExecutor(max_workers=2) as executor:
    future = executor.submit(task, 3)

    print(f"是否完成: {future.done()}")      # False
    print(f"是否取消: {future.cancelled()}")  # False

    # 阻塞等待结果，可设置超时（秒）
    result = future.result(timeout=5)
    print(f"结果: {result}")  # 9

    print(f"是否完成: {future.done()}")  # True
```

**Future 核心方法**：

| 方法 | 说明 |
|------|------|
| `result(timeout=None)` | 阻塞获取结果，任务异常时会重新抛出异常 |
| `done()` | 返回任务是否已完成（正常结束或异常） |
| `cancelled()` | 返回任务是否被取消 |
| `cancel()` | 尝试取消未开始的任务 |
| `exception(timeout=None)` | 获取任务抛出的异常，无异常返回 None |
| `add_done_callback(fn)` | 注册任务完成后的回调函数 |

---

### 4.4 提交多个任务：submit + as_completed

当需要提交多个任务时，通常将 Future 与任务标识建立映射，然后使用 `as_completed` 按**完成顺序**获取结果。

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time
import random

def fetch_data(url):
    delay = random.uniform(0.5, 2.0)
    time.sleep(delay)
    if "error" in url:
        raise ConnectionError(f"Failed: {url}")
    return f"Data from {url} (took {delay:.2f}s)"

urls = [
    "https://api.example.com/a",
    "https://api.example.com/b",
    "https://api.error.com/c",  # 会报错
    "https://api.example.com/d",
]

with ThreadPoolExecutor(max_workers=3) as executor:
    # 建立 future -> url 的映射，方便追踪
    future_to_url = {
        executor.submit(fetch_data, url): url
        for url in urls
    }

    # as_completed 按完成顺序 yield future，不阻塞已完成任务的后续处理
    for future in as_completed(future_to_url):
        url = future_to_url[future]
        try:
            data = future.result()
            print(f"[OK] {url}: {data}")
        except Exception as e:
            print(f"[ERR] {url}: {e}")
```

**关键点**：
- `as_completed` 是一个生成器，没有任务完成时会阻塞
- 先完成的任务先返回，无需等待其他任务
- 配合异常处理，单个任务失败不会影响其他任务

---

### 4.5 按提交顺序获取结果：map()

`map()` 的行为与 Python 内置 `map()` 类似，将可迭代对象的每个元素作为参数传入函数，但**返回结果按提交顺序排列**，即使后面的任务先完成也会等待前面的任务。

```python
from concurrent.futures import ThreadPoolExecutor
import time

def process(item):
    time.sleep(item)
    return item * 10

items = [2, 1, 3]  # 任务耗时分别为 2s, 1s, 3s

with ThreadPoolExecutor(max_workers=3) as executor:
    # 结果按 items 顺序返回，不是按完成顺序
    for result in executor.map(process, items):
        print(result)

# 输出顺序: 20, 10, 30
# 即使 1s 的任务先完成，也会等 2s 的任务完成后一起按序输出
```

**map() 与 submit + as_completed 的对比**：

| 特性 | map() | submit + as_completed |
|------|-------|----------------------|
| 结果顺序 | 按提交顺序 | 按完成顺序 |
| 异常处理 | 第一个异常即停止 | 可逐个捕获异常 |
| 任务追踪 | 无法区分任务来源 | 可通过字典映射追踪 |
| 适用场景 | 简单批量处理 | 需要实时响应、异常隔离 |

---

### 4.6 等待任务完成：wait()

`wait()` 用于批量等待一组 Future 完成，支持多种等待策略。

```python
from concurrent.futures import ThreadPoolExecutor, wait, FIRST_COMPLETED, ALL_COMPLETED
import time

def task(n):
    time.sleep(n)
    return n

with ThreadPoolExecutor(max_workers=3) as executor:
    futures = [executor.submit(task, i) for i in [1, 2, 3, 4]]

    # 等待所有任务完成（默认）
    done, not_done = wait(futures, return_when=ALL_COMPLETED)
    print(f"完成: {len(done)}, 未完成: {len(not_done)}")

    # 等待任意一个任务完成
    futures = [executor.submit(task, i) for i in [1, 2, 3]]
    done, not_done = wait(futures, return_when=FIRST_COMPLETED)
    print(f"第一个完成，还有 {len(not_done)} 个在运行")
```

**return_when 参数**：

| 值 | 说明 |
|----|------|
| `ALL_COMPLETED` | 所有任务完成（默认） |
| `FIRST_COMPLETED` | 任意一个任务完成 |
| `FIRST_EXCEPTION` | 任意一个任务异常或全部完成 |

---

### 4.7 回调机制：add_done_callback()

回调机制允许在任务完成后自动执行指定函数，无需主动轮询。回调函数接收 Future 对象作为唯一参数。

```python
from concurrent.futures import ThreadPoolExecutor
import time

def compute(x):
    time.sleep(1)
    return x * x

def on_complete(future):
    # 回调函数在任务完成后由线程池内部线程调用
    try:
        result = future.result()
        print(f"回调收到结果: {result}")
    except Exception as e:
        print(f"回调捕获异常: {e}")

with ThreadPoolExecutor(max_workers=2) as executor:
    future = executor.submit(compute, 5)
    future.add_done_callback(on_complete)

    print("主线程继续执行其他操作...")
    time.sleep(2)  # 等待回调执行
```

**回调的特点**：
- 多个回调按注册顺序执行
- 回调执行顺序不保证与任务完成顺序一致
- 在回调中调用 `future.result()` 不会阻塞（因为任务已完成）
- 适合用于结果后处理、日志记录、通知触发等场景

**带参数的回调技巧**：

```python
def make_callback(task_id):
    def callback(future):
        try:
            result = future.result()
            print(f"任务 {task_id} 完成: {result}")
        except Exception as e:
            print(f"任务 {task_id} 失败: {e}")
    return callback

with ThreadPoolExecutor() as executor:
    for i in range(5):
        future = executor.submit(compute, i)
        future.add_done_callback(make_callback(i))
```

---

### 4.8 实战：并发爬虫示例

综合使用线程池、异常处理和 `as_completed` 的完整示例：

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time
import random

def mock_crawl(url):
    """模拟网页爬取"""
    delay = random.uniform(0.5, 2.0)
    time.sleep(delay)
    if "error" in url:
        raise ConnectionError(f"无法连接: {url}")
    return f"Title of {url}"

def main():
    urls = [
        "http://example.com/page1",
        "http://example.com/page2",
        "http://error.com/page3",  # 会失败
        "http://example.com/page4",
        "http://example.com/page5",
    ]

    # 限制并发数，避免对目标服务器造成过大压力
    with ThreadPoolExecutor(max_workers=3) as executor:
        future_to_url = {
            executor.submit(mock_crawl, url): url
            for url in urls
        }

        for future in as_completed(future_to_url):
            url = future_to_url[future]
            try:
                title = future.result()
                print(f"[成功] {url}: {title}")
            except ConnectionError as e:
                print(f"[连接失败] {url}: {e}")
            except Exception as e:
                print(f"[未知错误] {url}: {e}")

if __name__ == "__main__":
    main()
```

---

### 4.9 本节小结

| 方法/工具 | 核心作用 |
|-----------|----------|
| `ThreadPoolExecutor` | 管理线程池，复用线程降低开销 |
| `submit()` | 提交单个任务，返回 Future |
| `Future.result()` | 阻塞获取任务结果 |
| `as_completed()` | 按完成顺序迭代获取结果 |
| `map()` | 按提交顺序批量获取结果 |
| `wait()` | 批量等待，支持多种策略 |
| `add_done_callback()` | 任务完成后自动触发回调 |

线程池是处理 I/O 密集型并发任务的首选工具，它封装了线程管理的复杂性，提供了清晰的任务提交和结果收集接口。在 FastAPI 等异步框架中，将同步阻塞代码放入线程池执行（`run_in_threadpool`）也是常见做法。

---

**下一节预告**：第5节将讲解多进程编程，包括 `multiprocessing` 模块、`ProcessPoolExecutor`、进程间通信（Queue/Pipe）以及共享内存，解决 CPU 密集型任务绕过 GIL 的问题。

