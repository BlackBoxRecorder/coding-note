---
title: asyncio 高级特性
---

## 第9节：asyncio 高级特性

### 9.1 Future 对象：异步结果的容器

`asyncio.Future` 是 asyncio 的底层基石，代表一个尚未完成的异步操作结果。它本身不执行任务，只负责"持有结果"和"通知回调"。

#### Future 的状态

| 状态 | 说明 |
|------|------|
| `PENDING` | 初始状态，任务未完成 |
| `DONE` | 任务完成，结果已存储（成功或异常） |
| `CANCELLED` | 任务被取消 |

#### 手动创建 Future

```python
import asyncio

async def main():
    loop = asyncio.get_running_loop()

    # 通过事件循环创建 Future（推荐）
    future = loop.create_future()

    # 模拟异步操作：2秒后设置结果
    def set_result():
        future.set_result("异步操作完成！")

    loop.call_later(2, set_result)

    # 等待 Future 完成
    result = await future
    print(result)  # 异步操作完成！

asyncio.run(main())
```

#### Future 的核心方法

| 方法 | 说明 |
|------|------|
| `set_result(result)` | 设置结果，状态变为 DONE |
| `set_exception(exc)` | 设置异常，状态变为 DONE |
| `result()` | 获取结果，未完成时抛出 InvalidStateError |
| `exception()` | 获取异常，无异常返回 None |
| `done()` | 是否已完成 |
| `cancelled()` | 是否已取消 |
| `cancel()` | 请求取消 |
| `add_done_callback(fn)` | 添加完成回调 |

**重要**：`asyncio.Future` 与 `concurrent.futures.Future` 是完全不同的两个类，不能混用。

---

### 9.2 回调机制：add_done_callback

回调机制允许在 Future 完成时自动执行指定函数，无需主动轮询。回调按注册顺序依次调用。

```python
import asyncio
import functools

def callback(future, n):
    print(f'{n}: future done: {future.result()!r}')

async def register_callbacks(all_done):
    print('registering callbacks on future')
    all_done.add_done_callback(functools.partial(callback, n=1))
    all_done.add_done_callback(functools.partial(callback, n=2))

async def main(all_done):
    await register_callbacks(all_done)
    print('setting result of future')
    all_done.set_result('the result')

event_loop = asyncio.get_event_loop()
try:
    all_done = asyncio.Future()
    event_loop.run_until_complete(main(all_done))
finally:
    event_loop.close()
```

**输出**：
```
registering callbacks on future
setting result of future
1: future done: 'the result'
2: future done: 'the result'
```

**回调的特点**：
- 回调函数接收 Future 对象作为唯一参数
- 多个回调按注册顺序执行
- 使用 `functools.partial` 传递额外参数
- 回调通过 `loop.call_soon()` 调度，不会立即执行

---

### 9.3 超时控制：wait_for 与 timeout

#### asyncio.wait_for()

`wait_for()` 为单个可等待对象添加超时限制，超时后自动取消任务并抛出 `TimeoutError`。

```python
import asyncio

async def eternity():
    await asyncio.sleep(3600)
    return 'yay!'

async def main():
    try:
        await asyncio.wait_for(eternity(), timeout=1.0)
    except asyncio.TimeoutError:
        print('timeout!')

asyncio.run(main())
# 输出: timeout!
```

**注意**：超时后 `wait_for` 会等待任务确实被取消，所以总等待时间可能超过 `timeout`。如果任务拒绝取消，可能会挂住更久。

#### asyncio.timeout()（Python 3.11+）

Python 3.11 引入了更优雅的结构化超时控制：

```python
import asyncio

async def main():
    try:
        async with asyncio.timeout(5.0):
            await some_long_operation()
    except asyncio.TimeoutError:
        print("操作超时")
```

#### 超时与取消的关系

当 `wait_for()` 超时时，它会：
1. 向被等待的任务发送取消请求
2. 等待任务真正取消（处理 `CancelledError`）
3. 抛出 `TimeoutError`

如果希望超时后任务继续执行（不被取消），需要使用 `shield()`。

---

### 9.4 shield：保护关键操作

`asyncio.shield()` 创建一个"防护罩"，阻止取消信号传递到内部协程。即使外层任务被取消，被保护的协程仍继续执行。

```python
import asyncio

async def do_async_job():
    await asyncio.sleep(2)
    print('protect me from cancelling!')

async def main():
    task = asyncio.create_task(do_async_job())
    shield = asyncio.shield(task)

    try:
        await asyncio.wait_for(shield, timeout=1)
    except asyncio.TimeoutError:
        print("timeout!")
        # shield 被取消，但 task 不受影响
        print(f"shield cancelled: {shield.cancelled()}")  # True
        print(f"task cancelled: {task.cancelled()}")      # False
        # 继续等待 task 完成
        await task

asyncio.run(main())
```

**shield 的实现原理**：

`shield` 创建一个外层 Future 容器，将内部任务和外层取消请求隔离：
- 内部任务完成时，结果通过回调传播到外层 Future
- 外层 Future 被取消时，不会传播到内部任务
- 但内部任务完成时，结果仍会传播到外层 Future

**适用场景**：
- 数据库事务提交
- 文件写入操作
- 任何需要确保完成的操作

---

### 9.5 跨线程调度：run_coroutine_threadsafe

在另一个线程中向事件循环提交协程，需要使用线程安全的方法。

```python
import asyncio
import concurrent.futures

def start_loop_in_thread():
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    loop.run_forever()

# 在另一个线程中运行事件循环
executor = concurrent.futures.ThreadPoolExecutor(1)
executor.submit(start_loop_in_thread)

# 获取事件循环引用
loop = ...  # 需要通过某种方式获取

# 从主线程安全地提交协程
future = asyncio.run_coroutine_threadsafe(
    asyncio.sleep(1, result=3),
    loop
)

# 等待结果（阻塞）
try:
    result = future.result(timeout=2)
    print(result)  # 3
except TimeoutError:
    future.cancel()
```

**run_coroutine_threadsafe 的特点**：
- 返回 `concurrent.futures.Future`（不是 asyncio.Future）
- 可以从任何线程安全调用
- 适合在同步代码中调用异步操作

---

### 9.6 上下文管理：async with

asyncio 支持异步上下文管理器，通过 `async with` 管理需要异步初始化和清理的资源。

```python
import asyncio

class AsyncResource:
    async def __aenter__(self):
        print("异步初始化资源...")
        await asyncio.sleep(0.5)
        return self

    async def __aexit__(self, exc_type, exc, tb):
        print("异步清理资源...")
        await asyncio.sleep(0.5)
        return False  # 不抑制异常

    async def do_work(self):
        print("使用资源工作")

async def main():
    async with AsyncResource() as res:
        await res.do_work()

asyncio.run(main())
```

**asyncio 内置的异步上下文管理器**：

| 类/函数 | 用途 |
|---------|------|
| `asyncio.Lock` | `async with lock:` |
| `asyncio.Semaphore` | `async with semaphore:` |
| `asyncio.Condition` | `async with condition:` |
| `asyncio.timeout()` (3.11+) | `async with asyncio.timeout(5):` |

---

### 9.7 调试模式

asyncio 提供了调试模式，帮助排查异步代码中的常见问题。

#### 启用方式

```python
import asyncio

# 方式一：通过 asyncio.run
asyncio.run(main(), debug=True)

# 方式二：通过事件循环
loop = asyncio.get_event_loop()
loop.set_debug(True)

# 方式三：环境变量
# PYTHONASYNCIODEBUG=1 python script.py
```

#### 调试模式提供的能力

| 检测项 | 说明 |
|--------|------|
| 未 await 的协程警告 | 发现协程被创建但未 await |
| 慢回调检测 | 回调执行超过 100ms 会发出警告 |
| 任务未正确回收 | 发现未等待的任务被垃圾回收 |
| Future 状态异常 | 检测 Future 的异常状态 |
| 详细的异常堆栈 | 更完整的错误信息 |

#### 常见问题排查

| 现象 | 可能原因 | 解决方案 |
|------|----------|----------|
| 程序卡死 | 事件循环被同步 I/O 阻塞 | 检查是否有 `time.sleep()` 等阻塞调用 |
| 任务不执行 | 忘记 await 或未添加到事件循环 | 确保顶层有 `asyncio.run()` |
| 内存泄漏 | 任务未正确取消 | 使用 `shield` 保护关键任务，跟踪所有任务 |
| 性能低下 | 事件循环策略不当 | 考虑使用 `uvloop` 替代默认循环 |

---

### 9.8 自定义可等待对象

要实现自定义的可等待对象，只需实现 `__await__` 方法，返回一个迭代器。

```python
import asyncio

class CustomFuture:
    def __init__(self):
        self._result = None
        self._is_finished = False
        self._done_callbacks = []

    def set_result(self, result):
        self._result = result
        self._is_finished = True
        for cb in self._done_callbacks:
            cb(self)

    def add_done_callback(self, fn):
        self._done_callbacks.append(fn)

    def __await__(self):
        if not self._is_finished:
            yield self  # 挂起，等待完成
        return self._result

async def main():
    fut = CustomFuture()

    async def complete():
        await asyncio.sleep(1)
        fut.set_result("自定义 Future 完成")

    asyncio.create_task(complete())
    result = await fut
    print(result)

asyncio.run(main())
```

---

### 9.9 本节小结

| 特性/API | 作用 | 关键注意点 |
|----------|------|------------|
| `asyncio.Future` | 异步结果容器 | 与 `concurrent.futures.Future` 不同 |
| `add_done_callback()` | 任务完成自动触发回调 | 按注册顺序执行，通过 `call_soon` 调度 |
| `wait_for()` | 单任务超时控制 | 超时后自动取消任务 |
| `asyncio.timeout()` (3.11+) | 代码块超时 | 结构化并发，更优雅 |
| `shield()` | 保护关键操作不被取消 | 创建隔离层，内部任务不受影响 |
| `run_coroutine_threadsafe()` | 跨线程提交协程 | 返回 `concurrent.futures.Future` |
| `async with` | 异步上下文管理 | 实现 `__aenter__` / `__aexit__` |
| 调试模式 | 排查异步问题 | 检测未 await、慢回调、任务泄漏 |

掌握这些高级特性，可以写出更健壮、更可控的异步程序。核心原则：**始终跟踪 Future 和 Task 的生命周期，正确处理超时和取消，善用调试模式排查问题**。

---

**下一节预告**：第10节将讲解异步 IO 实战，包括 `aiohttp` 异步 HTTP 请求、异步文件读写、异步数据库操作等真实场景。

