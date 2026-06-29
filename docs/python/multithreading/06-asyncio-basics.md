---
title: asyncio 基础入门
---

## 第6节：asyncio 基础入门

### 6.1 什么是 asyncio

`asyncio` 是 Python 3.4 引入的标准库，用于编写**单线程并发**代码。它基于**事件循环**（Event Loop）机制，配合 `async/await` 语法，可以高效处理大量 I/O 密集型任务。

与多线程不同，asyncio 的所有协程都在**同一个线程**内运行，通过事件循环进行**协作式调度**——当一个协程遇到 I/O 等待时，主动让出控制权，事件循环去执行其他就绪的协程。

**asyncio 的核心适用场景**：

- 网络请求（HTTP API、WebSocket）
- 高并发 Web 服务（FastAPI、aiohttp）
- 异步爬虫
- 数据库异步查询
- 消息队列消费
- 大量文件 I/O 操作

**不适合的场景**：CPU 密集型计算（此时应使用多进程）。

---

### 6.2 核心概念四重奏

| 概念 | 说明 |
|------|------|
| **协程（Coroutine）** | 使用 `async def` 定义的异步函数，调用时返回协程对象，不会立即执行 |
| **事件循环（Event Loop）** | 调度协程的核心引擎，负责管理任务队列、I/O 事件和定时器 |
| **Future** | 代表一个异步操作的最终结果，是底层抽象 |
| **Task** | Future 的子类，将协程包装为可在事件循环中调度的任务单元 |

---

### 6.3 async/await 语法

`async def` 用于定义协程函数，`await` 用于挂起当前协程，等待另一个可等待对象完成。

```python
import asyncio

async def fetch_data(url):
    print(f"开始请求: {url}")
    await asyncio.sleep(1)  # 模拟网络请求（非阻塞等待）
    print(f"请求完成: {url}")
    return f"Data from {url}"

async def main():
    result = await fetch_data("https://example.com")
    print(result)

# 运行入口
asyncio.run(main())
```

**关键理解**：

1. `async def` 定义的函数返回的是**协程对象**，不是直接执行结果
2. `await` 只能在 `async def` 函数内部使用
3. `await` 后面的对象必须是**可等待对象**（Awaitable）：协程、Task 或 Future
4. 遇到 `await` 时，当前协程挂起，事件循环去执行其他任务，I/O 完成后恢复执行

---

### 6.4 运行协程的三种方式

#### 方式一：asyncio.run()（推荐，Python 3.7+）

`asyncio.run()` 是运行主协程的入口，它会自动创建事件循环、运行协程、关闭循环。

```python
import asyncio

async def main():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

asyncio.run(main())
```

**注意**：`asyncio.run()` 内部会调用 `loop.run_until_complete()` 并自动关闭循环，因此**不能嵌套调用**（不能在已经运行的事件循环中再次调用 `asyncio.run()`）。

#### 方式二：手动管理事件循环（旧版本兼容）

```python
import asyncio

async def main():
    return "result"

# 获取或创建事件循环
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)

try:
    result = loop.run_until_complete(main())
    print(result)
finally:
    loop.close()
```

#### 方式三：在协程中 await 其他协程

```python
async def parent():
    # 在协程内部直接 await 子协程
    result = await child()
    print(result)

async def child():
    await asyncio.sleep(1)
    return "child result"

asyncio.run(parent())
```

---

### 6.5 事件循环（Event Loop）详解

事件循环是 asyncio 的核心调度器，它的工作模式可以概括为：

```
┌─────────────────────────────────────────────┐
│  1. 从就绪队列中选取一个任务执行              │
│  2. 任务运行直到遇到 await（挂起）或完成       │
│  3. 如果挂起，将任务移到等待队列              │
│  4. 检查 I/O 事件和定时器，将完成的任务        │
│     从等待队列移回就绪队列                    │
│  5. 重复步骤 1                                │
└─────────────────────────────────────────────┘
```

**事件循环的关键 API**：

```python
import asyncio

# 获取当前运行的事件循环（必须在异步上下文内）
loop = asyncio.get_running_loop()

# 获取当前线程的事件循环（如果没有则创建）
loop = asyncio.get_event_loop()

# 创建新的事件循环
loop = asyncio.new_event_loop()

# 设置当前线程的事件循环
asyncio.set_event_loop(loop)

# 关闭事件循环
loop.close()
```

**重要注意事项**：

- 子线程中默认没有事件循环，直接调用 `get_event_loop()` 会报错
- 事件循环**不能中断正在执行的协程**，只能在其主动挂起（await）时切换
- 每个线程可以设置不同的事件循环，但每个进程只有一个事件循环策略

---

### 6.6 从顺序到并发：create_task

`await` 一个协程是**顺序执行**的。要实现并发，需要将协程包装为 Task，提交到事件循环中。

```python
import asyncio

async def task(name, delay):
    print(f"{name} 开始")
    await asyncio.sleep(delay)
    print(f"{name} 完成")
    return f"{name} result"

async def sequential():
    """顺序执行：总耗时 3 秒"""
    r1 = await task("A", 1)
    r2 = await task("B", 2)
    return r1, r2

async def concurrent():
    """并发执行：总耗时约 2 秒"""
    t1 = asyncio.create_task(task("A", 1))
    t2 = asyncio.create_task(task("B", 2))

    # 两个任务已经同时在运行了
    r1 = await t1
    r2 = await t2
    return r1, r2

# 对比
print("=== 顺序执行 ===")
asyncio.run(sequential())

print("=== 并发执行 ===")
asyncio.run(concurrent())
```

**`asyncio.create_task()` 的关键点**：

- 立即将协程提交到事件循环，不阻塞当前代码
- 返回一个 Task 对象，可以通过 `await` 获取结果
- 即使不立即 `await`，任务也会在后台运行
- 通常需要在协程结束前 `await` 所有 Task，确保任务完成

---

### 6.7 并发执行：gather() 与 wait()

#### asyncio.gather()

`gather()` 用于并发运行多个可等待对象，按**传入顺序**返回结果列表。

```python
import asyncio

async def fetch(url, delay):
    await asyncio.sleep(delay)
    return f"Data from {url}"

async def main():
    results = await asyncio.gather(
        fetch("api1", 1),
        fetch("api2", 2),
        fetch("api3", 1),
    )
    print(results)  # ['Data from api1', 'Data from api2', 'Data from api3']

asyncio.run(main())
```

**gather 的特点**：
- 返回结果按传入顺序排列，不是完成顺序
- 默认 `return_exceptions=False`，任一任务异常会立即传播，其他任务继续运行但结果丢失
- 设置 `return_exceptions=True` 可将异常作为结果返回

```python
results = await asyncio.gather(
    task1(),
    task2(),  # 可能报错
    task3(),
    return_exceptions=True
)
# 如果 task2 报错，results[1] 是异常对象，其他任务结果正常
```

#### asyncio.wait()

`wait()` 更灵活，返回 `done` 和 `pending` 两个集合，支持多种完成策略。

```python
import asyncio

async def main():
    tasks = [
        asyncio.create_task(asyncio.sleep(i))
        for i in [1, 2, 3]
    ]

    # 等待所有任务完成（默认）
    done, pending = await asyncio.wait(tasks)

    # 等待任意一个任务完成
    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.FIRST_COMPLETED
    )

    # 等待任意一个完成或异常
    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.FIRST_EXCEPTION
    )

asyncio.run(main())
```

---

### 6.8 Task 对象详解

Task 是 Future 的子类，包装了协程的执行状态。

```python
import asyncio

async def slow_task():
    await asyncio.sleep(2)
    return "done"

async def main():
    task = asyncio.create_task(slow_task())

    print(f"是否完成: {task.done()}")      # False
    print(f"是否取消: {task.cancelled()}")  # False

    # 等待任务完成
    result = await task
    print(f"结果: {result}")
    print(f"是否完成: {task.done()}")       # True

asyncio.run(main())
```

**Task 核心方法**：

| 方法 | 说明 |
|------|------|
| `done()` | 任务是否已完成（正常或异常） |
| `result()` | 获取任务结果，未完成时阻塞 |
| `exception()` | 获取任务异常，无异常返回 None |
| `cancel()` | 请求取消任务 |
| `cancelled()` | 是否已被取消 |
| `add_done_callback(fn)` | 添加完成回调 |

---

### 6.9 常见错误与注意事项

**错误1：直接调用协程而不 await**

```python
async def main():
    fetch_data("url")  # 错误！只创建了协程对象，没有执行
    await fetch_data("url")  # 正确
```

**错误2：在同步函数中调用异步函数**

```python
def sync_func():
    # 错误！不能在同步函数中直接 await
    result = await async_func()

    # 正确做法
    result = asyncio.run(async_func())
```

**错误3：在异步函数中使用阻塞调用**

```python
async def bad():
    time.sleep(1)  # 错误！阻塞了整个事件循环
    await asyncio.sleep(1)  # 正确！非阻塞等待
```

**错误4：嵌套使用 asyncio.run()**

```python
async def main():
    asyncio.run(other())  # RuntimeError: 不能在运行中的事件循环内调用 run()
```

---

### 6.10 本节小结

| 概念/API | 作用 |
|----------|------|
| `async def` | 定义协程函数 |
| `await` | 挂起当前协程，等待可等待对象完成 |
| `asyncio.run()` | 启动事件循环并运行主协程（入口） |
| `asyncio.create_task()` | 将协程包装为 Task 并提交到事件循环 |
| `asyncio.gather()` | 并发执行多个任务，按序返回结果 |
| `asyncio.wait()` | 灵活等待任务，支持多种完成策略 |
| 事件循环 | 调度协程的核心引擎，单线程内实现并发 |

asyncio 的本质是：**当程序在等待 I/O 时，不要让 CPU 空闲，而是去做其他事情**。掌握 `async def`、`await` 和事件循环这三个核心概念，就掌握了异步编程的精髓。

---

**下一节预告**：第7节将深入讲解 asyncio 任务管理，包括 `create_task` 的更多细节、`gather` 与 `wait` 的深度对比、任务取消机制以及超时控制。
