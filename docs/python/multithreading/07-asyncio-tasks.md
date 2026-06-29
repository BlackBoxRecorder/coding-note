---
title: asyncio 任务管理
---

## 第7节：asyncio 任务管理

### 7.1 create_task 的深入细节

`asyncio.create_task()` 是启动后台任务的核心函数，但有几个容易被忽视的细节。

#### 任务命名

从 Python 3.8 开始，可以为任务命名，便于调试和日志追踪：

```python
import asyncio

async def worker():
    await asyncio.sleep(1)
    return "done"

async def main():
    task = asyncio.create_task(worker(), name="download_worker")
    print(f"任务名称: {task.get_name()}")  # download_worker
    task.set_name("renamed_worker")
    await task

asyncio.run(main())
```

#### 引用管理：防止任务被 GC 回收

如果创建了任务但不保存引用，任务可能在完成前被垃圾回收器回收，导致任务"神秘消失"。

```python
import asyncio

async def background_task():
    await asyncio.sleep(2)
    print("这个任务可能永远不会执行！")

async def main():
    # 危险：没有保存引用
    asyncio.create_task(background_task())
    await asyncio.sleep(3)  # 等待期间，任务可能已被 GC

asyncio.run(main())
```

**推荐做法**：将任务存入集合，并通过回调自动清理：

```python
import asyncio

background_tasks = set()

async def fire_and_forget():
    await asyncio.sleep(2)
    print("后台任务完成")

async def main():
    task = asyncio.create_task(fire_and_forget())
    background_tasks.add(task)

    # 任务完成后自动从集合中移除
    task.add_done_callback(background_tasks.discard)

    print(f"活跃后台任务: {len(background_tasks)}")
    await asyncio.sleep(3)
    print(f"活跃后台任务: {len(background_tasks)}")

asyncio.run(main())
```

#### 未 await 的任务不会阻塞事件循环终止

`asyncio.run()` 在退出时会尝试取消所有未完成的任务，但有一个默认的 1 秒超时。如果任务在取消后无法退出（例如陷入死循环或同步阻塞），可能导致程序挂住。

```python
import asyncio

async def stubborn_task():
    while True:
        try:
            await asyncio.sleep(1)
        except asyncio.CancelledError:
            print("收到取消信号，但忽略...")
            # 没有重新抛出异常，任务永远不会真正结束

async def main():
    asyncio.create_task(stubborn_task())
    await asyncio.sleep(0.5)

asyncio.run(main())  # 可能挂住，因为 stubborn_task 拒绝退出
```

---

### 7.2 gather 与 wait 的深度对比

`asyncio.gather()` 和 `asyncio.wait()` 都能并发执行多个任务，但设计目的和返回行为截然不同。

| 特性 | `asyncio.gather()` | `asyncio.wait()` |
|------|--------------------|------------------|
| API 级别 | 高层 API | 底层 API |
| 参数 | 多个独立的可等待对象 | 一个可迭代对象（列表/集合） |
| 返回值 | 按传入顺序的结果列表 | `(done, pending)` 两个集合 |
| 异常处理 | 默认立即传播首个异常 | 不传播异常，需手动检查 |
| 超时支持 | 无内置超时 | 有 `timeout` 参数 |
| 完成策略 | 全部完成 | 可通过 `return_when` 控制 |

#### gather 的异常处理策略

```python
import asyncio

async def fail_task():
    await asyncio.sleep(1)
    raise ValueError("出错了")

async def ok_task():
    await asyncio.sleep(2)
    return "成功"

async def main():
    # 默认：任一异常立即中断，其他任务结果丢失
    try:
        results = await asyncio.gather(
            fail_task(),
            ok_task(),
        )
    except ValueError as e:
        print(f"捕获异常: {e}")
        # ok_task 仍在后台运行，但结果无法获取

    # 设置 return_exceptions=True：异常作为结果返回
    results = await asyncio.gather(
        fail_task(),
        ok_task(),
        return_exceptions=True
    )
    for r in results:
        if isinstance(r, Exception):
            print(f"任务失败: {r}")
        else:
            print(f"任务成功: {r}")

asyncio.run(main())
```

#### wait 的精细化控制

```python
import asyncio

async def task_a():
    await asyncio.sleep(1)
    return "A"

async def task_b():
    await asyncio.sleep(2)
    raise ValueError("B 失败")

async def task_c():
    await asyncio.sleep(3)
    return "C"

async def main():
    tasks = [
        asyncio.create_task(task_a()),
        asyncio.create_task(task_b()),
        asyncio.create_task(task_c()),
    ]

    # 等待任意一个任务完成
    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.FIRST_COMPLETED
    )
    print(f"第一个完成: {done.pop().result()}")
    print(f"还有 {len(pending)} 个任务在运行")

    # 取消剩余任务
    for task in pending:
        task.cancel()

    # 等待取消完成
    if pending:
        await asyncio.gather(*pending, return_exceptions=True)

asyncio.run(main())
```

**return_when 选项**：

| 值 | 触发条件 |
|----|----------|
| `ALL_COMPLETED` | 所有任务完成（默认） |
| `FIRST_COMPLETED` | 任意一个任务完成或被取消 |
| `FIRST_EXCEPTION` | 任意一个任务抛出异常，或全部完成 |

**选型建议**：
- 需要按顺序收集结果，用 `gather`
- 需要"谁先完成先处理"或超时控制，用 `wait`
- 需要异常隔离（单个失败不影响整体），用 `gather(return_exceptions=True)`

---

### 7.3 任务取消机制

asyncio 的任务取消不是强制终止，而是通过抛出 `CancelledError` 异常来通知协程退出。

#### 取消的基本流程

```python
import asyncio

async def cancellable_task():
    print("任务开始")
    try:
        await asyncio.sleep(3600)  # 模拟长时间操作
    except asyncio.CancelledError:
        print("收到取消信号，执行清理...")
        raise  # 必须重新抛出，否则任务不会真正结束
    finally:
        print("资源清理完成")

async def main():
    task = asyncio.create_task(cancellable_task())
    await asyncio.sleep(1)

    # 发送取消请求
    was_cancelled = task.cancel(msg="用户主动取消")
    print(f"取消请求是否成功: {was_cancelled}")

    try:
        await task
    except asyncio.CancelledError:
        print("主协程确认任务已取消")

asyncio.run(main())
```

**输出**：
```
任务开始
收到取消信号，执行清理...
资源清理完成
取消请求是否成功: True
主协程确认任务已取消
```

#### 取消机制的关键点

1. **取消信号是异步的**：`task.cancel()` 不会立即生效，而是安排在下一轮事件循环中抛出异常
2. **只能在 await 点响应取消**：如果协程正在执行同步代码（没有 await），取消信号会被延迟
3. **必须重新抛出 CancelledError**：捕获后如果不 `raise`，任务会继续执行，导致"取消失败"
4. **已完成的任务无法取消**：`cancel()` 返回 `False`

#### 已调度但未运行的任务也能取消

```python
async def task():
    print("这行不会执行")

async def main():
    t = asyncio.create_task(task())
    # 立即取消，任务还没机会运行
    t.cancel()
    try:
        await t
    except asyncio.CancelledError:
        print("任务在启动前就被取消了")

asyncio.run(main())
```

#### 使用 shield 保护关键操作

如果某个操作不能被取消（例如数据库事务提交），可以用 `asyncio.shield()` 包裹：

```python
import asyncio

async def critical_operation():
    print("关键操作开始")
    await asyncio.sleep(2)
    print("关键操作完成，不可取消")

async def main():
    task = asyncio.create_task(asyncio.shield(critical_operation()))
    await asyncio.sleep(0.5)
    task.cancel()  # shield 会阻止取消信号传递到内部协程
    try:
        await task
    except asyncio.CancelledError:
        print("外层任务被取消，但内部操作仍继续...")
        # 注意：shield 返回的是 Future，取消后内部协程仍在运行
        # 需要额外等待

asyncio.run(main())
```

#### uncancel：撤销取消请求（Python 3.11+）

某些场景下，任务收到取消请求后可能需要继续执行。`uncancel()` 可以递减取消计数器。

```python
import asyncio

async def resilient_task():
    while True:
        try:
            await asyncio.sleep(5)
            print("正常完成")
            break
        except asyncio.CancelledError:
            print("收到取消，但选择继续...")
            asyncio.current_task().uncancel()  # 撤销取消请求

async def main():
    task = asyncio.create_task(resilient_task())
    await asyncio.sleep(1)
    task.cancel()
    await task  # 不会抛出 CancelledError，因为任务自己撤销了

asyncio.run(main())
```

**注意**：`uncancel()` 主要用于 asyncio 内部（如 TaskGroup 和 `asyncio.timeout()`），在普通代码中应谨慎使用。

---

### 7.4 超时控制

超时是异步编程中防止任务无限挂起的关键机制。

#### asyncio.wait_for()

`wait_for()` 为单个可等待对象添加超时限制，超时后抛出 `TimeoutError`：

```python
import asyncio

async def slow_operation():
    await asyncio.sleep(10)
    return "完成"

async def main():
    try:
        result = await asyncio.wait_for(slow_operation(), timeout=2.0)
    except asyncio.TimeoutError:
        print("操作超时！")
        # 注意：超时后，slow_operation 任务会被取消
        # 如果它拒绝取消，wait_for 可能会等待更久

asyncio.run(main())
```

#### wait 的超时处理

`asyncio.wait()` 的 `timeout` 参数与 `wait_for` 不同：超时后不会抛出异常，而是返回 `(done, pending)` 两个集合：

```python
import asyncio

async def task(n):
    await asyncio.sleep(n)
    return n

async def main():
    tasks = [asyncio.create_task(task(i)) for i in [1, 2, 5]]

    done, pending = await asyncio.wait(tasks, timeout=2.5)
    print(f"已完成: {len(done)}, 未完成: {len(pending)}")

    # 取消超时未完成的任务
    for t in pending:
        t.cancel()
    await asyncio.gather(*pending, return_exceptions=True)

asyncio.run(main())
```

#### 使用 async_timeout 进行代码块超时控制（第三方）

如果希望对一段代码（而非单个协程）设置超时，可以使用 `async_timeout` 库：

```python
# pip install async_timeout
import asyncio
import async_timeout

async def main():
    async with async_timeout.timeout(1.5):
        await asyncio.sleep(1.0)  # 正常完成
        print("在超时前完成")

    try:
        async with async_timeout.timeout(1.0):
            await asyncio.sleep(2.0)  # 超时
    except asyncio.TimeoutError:
        print("超时了")

asyncio.run(main())
```

#### 结构化并发：asyncio.timeout()（Python 3.11+）

Python 3.11 引入了 `asyncio.timeout()`，提供了更优雅的超时控制：

```python
import asyncio

async def main():
    try:
        async with asyncio.timeout(5.0):
            await some_long_operation()
    except asyncio.TimeoutError:
        print("操作超时")
```

---

### 7.5 跨线程创建和取消任务

在另一个线程中操作事件循环中的任务，需要使用线程安全的方法。

```python
import asyncio
import threading
import time

class AsyncWorker:
    def __init__(self):
        self.loop = None
        self._thread = None
        self._started = threading.Event()

    def start(self):
        self._thread = threading.Thread(target=self._run_loop)
        self._thread.start()
        self._started.wait()

    def _run_loop(self):
        self.loop = asyncio.new_event_loop()
        asyncio.set_event_loop(self.loop)
        self._started.set()
        self.loop.run_forever()

    def stop(self):
        self.loop.call_soon_threadsafe(self.loop.stop)
        self._thread.join()

    def create_task(self, coro):
        """从其他线程安全地创建任务"""
        return self.loop.call_soon_threadsafe(
            lambda: asyncio.create_task(coro)
        )

    def cancel_task(self, task):
        """从其他线程安全地取消任务"""
        self.loop.call_soon_threadsafe(task.cancel)

# 使用示例
async def background_job():
    while True:
        print("工作中...")
        await asyncio.sleep(1)

worker = AsyncWorker()
worker.start()

# 在主线程中操作事件循环中的任务
# ... 通过 worker.create_task() 和 worker.cancel_task() 管理
```

---

### 7.6 本节小结

| 机制/API | 作用 | 关键注意点 |
|----------|------|------------|
| `create_task(name=...)` | 创建命名任务 | 便于调试追踪 |
| 任务引用管理 | 防止 GC 回收 | 使用集合 + `add_done_callback` |
| `gather` | 按序收集结果 | `return_exceptions=True` 隔离异常 |
| `wait` | 精细化控制 | `return_when` 控制返回时机，超时返回集合 |
| `task.cancel()` | 请求取消任务 | 通过 `CancelledError` 实现，必须重新抛出 |
| `shield()` | 保护关键操作 | 阻止取消信号传递到内部协程 |
| `wait_for()` | 单任务超时 | 超时后自动取消任务 |
| `asyncio.timeout()` | 代码块超时（3.11+） | 结构化并发，更优雅 |

掌握任务管理是写出健壮异步程序的关键。核心原则：**始终跟踪你创建的任务，正确处理取消和超时，避免吞掉 CancelledError**。

---

**下一节预告**：第8节将讲解 asyncio 同步原语，包括 `Lock`、`Semaphore`、`Queue`、`Event` 和 `Condition`，以及它们与 threading 版本的异同。

