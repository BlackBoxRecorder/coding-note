---
title: asyncio 同步原语
---

## 第8节：asyncio 同步原语

### 8.1 概述：与 threading 的核心区别

asyncio 提供了与 `threading` 模块对应的同步原语，但存在两个关键差异：

| 特性 | asyncio 同步原语 | threading 同步原语 |
|------|------------------|-------------------|
| 线程安全 | **非线程安全**，仅用于协程间同步 | 线程安全，用于 OS 线程同步 |
| 阻塞方式 | `await` 挂起协程，**不阻塞线程** | 阻塞 OS 线程，触发内核调度 |
| 超时参数 | **不接受 timeout**，需配合 `asyncio.wait_for()` | 支持 `timeout` 参数 |
| 语法 | `async with` + `await` | `with` |
| 调度层级 | 用户态事件循环调度 | 操作系统内核调度 |

**核心原则**：asyncio 同步原语只应在**同一个事件循环**内的协程之间使用，不能用于跨线程同步。

---

### 8.2 Lock（互斥锁）

`asyncio.Lock` 保证同一时刻只有一个协程能访问共享资源。与 `threading.Lock` 不同，它在获取锁时通过 `await` 挂起协程，而非阻塞整个线程。

```python
import asyncio

lock = asyncio.Lock()
shared_counter = 0

async def increment(name):
    global shared_counter
    print(f"{name} 等待锁...")

    async with lock:  # 推荐写法
        print(f"{name} 获得锁")
        current = shared_counter
        await asyncio.sleep(0.1)  # 模拟操作
        shared_counter = current + 1
        print(f"{name} 释放锁，counter={shared_counter}")

async def main():
    await asyncio.gather(
        increment("协程A"),
        increment("协程B"),
        increment("协程C"),
    )
    print(f"最终结果: {shared_counter}")

asyncio.run(main())
```

**Lock 核心方法**：

| 方法 | 说明 |
|------|------|
| `await acquire()` | 获取锁，未获取时挂起协程 |
| `release()` | 释放锁 |
| `locked()` | 返回锁是否被持有 |

**公平性**：asyncio.Lock 的获取是**公平的**——当多个协程等待时，最先开始等待的协程优先获得锁。

---

### 8.3 Semaphore / BoundedSemaphore（信号量）

`asyncio.Semaphore` 限制同时访问资源的协程数量，常用于控制并发连接数、API 限流等场景。

```python
import asyncio

# 最多允许 2 个协程同时执行
semaphore = asyncio.Semaphore(2)

async def fetch_data(url):
    async with semaphore:
        print(f"开始请求: {url}")
        await asyncio.sleep(2)  # 模拟网络请求
        print(f"请求完成: {url}")
        return f"Data from {url}"

async def main():
    urls = ["api1", "api2", "api3", "api4", "api5"]
    results = await asyncio.gather(*[fetch_data(u) for u in urls])
    print(f"共完成 {len(results)} 个请求")

asyncio.run(main())
```

**BoundedSemaphore 的区别**：

`BoundedSemaphore` 会限制 `release()` 的调用次数不能超过初始化值，防止因代码错误导致计数器无限增长。

```python
import asyncio

# 普通 Semaphore：多次 release 会导致计数器超过初始值
sem = asyncio.Semaphore(2)
await sem.acquire()
sem.release()
sem.release()  # 计数器变成 3，下次可以有 3 个协程同时进入

# BoundedSemaphore：超过初始值会抛出 ValueError
bounded = asyncio.BoundedSemaphore(2)
await bounded.acquire()
bounded.release()
bounded.release()  # ValueError: Semaphore released too many times
```

---

### 8.4 Event（事件）

`asyncio.Event` 维护一个内部布尔标志，用于协程间的简单信号通知。所有等待的协程在 `set()` 后同时被唤醒。

```python
import asyncio

event = asyncio.Event()

async def waiter(name):
    print(f"{name} 等待事件...")
    await event.wait()  # 挂起直到事件被 set
    print(f"{name} 收到事件，继续执行")

async def trigger():
    await asyncio.sleep(2)
    print("触发事件!")
    event.set()  # 唤醒所有等待的协程

async def main():
    await asyncio.gather(
        waiter("协程A"),
        waiter("协程B"),
        waiter("协程C"),
        trigger(),
    )

asyncio.run(main())
```

**Event 核心方法**：

| 方法 | 说明 |
|------|------|
| `await wait()` | 等待事件被设置 |
| `set()` | 设置标志位为 True，唤醒所有等待者 |
| `clear()` | 重置标志位为 False |
| `is_set()` | 检查标志位状态 |

**注意**：`wait()` 的协程被唤醒后不会自动 `clear()`，如果需要重复使用事件，需手动调用 `clear()`。

---

### 8.5 Condition（条件变量）

`asyncio.Condition` 是 `Lock` 和 `Event` 的组合，允许协程在满足特定条件时才继续执行。它支持精确控制唤醒的协程数量。

```python
import asyncio

condition = asyncio.Condition()
queue = []

async def producer():
    for i in range(3):
        await asyncio.sleep(1)
        async with condition:
            queue.append(f"item-{i}")
            print(f"生产者放入: item-{i}")
            condition.notify_all()  # 通知所有等待的消费者

async def consumer(name):
    while True:
        async with condition:
            while not queue:  # 必须用 while 防止虚假唤醒
                await condition.wait()
            item = queue.pop(0)
            print(f"消费者 {name} 取出: {item}")
        await asyncio.sleep(0.5)

async def main():
    await asyncio.gather(
        producer(),
        consumer("A"),
        consumer("B"),
    )

asyncio.run(main())
```

**Condition 的执行流程**：

```
协程A: async with condition -> 获取锁 -> await condition.wait() -> 释放锁 -> 挂起
协程B: async with condition -> 获取锁 -> condition.notify_all() -> 释放锁
协程A: 被唤醒 -> 重新获取锁 -> 继续执行
```

**Condition 核心方法**：

| 方法 | 说明 |
|------|------|
| `await acquire()` | 获取底层锁 |
| `await wait()` | 释放锁并等待通知，被唤醒后重新获取锁 |
| `await wait_for(predicate)` | 等待直到 predicate 返回 True |
| `notify(n=1)` | 唤醒 n 个等待的协程 |
| `notify_all()` | 唤醒所有等待的协程 |

**wait_for 的用法**：

```python
async def consumer(name):
    async with condition:
        # 等待队列非空，无需手动写 while 循环
        await condition.wait_for(lambda: len(queue) > 0)
        item = queue.pop(0)
        print(f"{name} 消费: {item}")
```

---

### 8.6 Barrier（栅栏）

`asyncio.Barrier`（Python 3.11+）用于协调多个协程在某一时刻同步汇合，所有协程到达后同时放行。

```python
import asyncio

barrier = asyncio.Barrier(3)  # 需要 3 个协程到达

async def racer(name):
    print(f"选手 {name} 准备...")
    await asyncio.sleep(1)
    await barrier.wait()  # 等待其他选手
    print(f"选手 {name} 起跑!")

async def main():
    await asyncio.gather(
        racer("A"),
        racer("B"),
        racer("C"),
    )

asyncio.run(main())
```

**Barrier 核心方法**：

| 方法 | 说明 |
|------|------|
| `await wait()` | 等待，直到所有协程到达 |
| `reset()` | 重置栅栏状态 |
| `abort()` | 强制中断，所有等待协程抛出 BrokenBarrierError |

---

### 8.7 Queue（异步队列）

`asyncio.Queue` 是协程间安全通信的核心工具，支持多个生产者和消费者。与 `multiprocessing.Queue` 不同，它完全在事件循环内工作，无需序列化。

```python
import asyncio

queue = asyncio.Queue(maxsize=5)  # 可设置容量上限

async def producer():
    for i in range(10):
        await queue.put(f"item-{i}")
        print(f"生产者放入: item-{i}")
        await asyncio.sleep(0.3)

async def consumer(name):
    while True:
        item = await queue.get()  # 空队列时自动挂起
        print(f"消费者 {name} 取出: {item}")
        queue.task_done()  # 标记任务完成
        await asyncio.sleep(0.5)

async def main():
    producers = [asyncio.create_task(producer())]
    consumers = [asyncio.create_task(consumer(f"C{i}")) for i in range(2)]

    await asyncio.gather(*producers)
    await queue.join()  # 等待所有 item 被处理
    for c in consumers:
        c.cancel()

asyncio.run(main())
```

**Queue 核心方法**：

| 方法 | 说明 |
|------|------|
| `await put(item)` | 放入元素，满时挂起 |
| `await get()` | 取出元素，空时挂起 |
| `task_done()` | 标记一个 item 处理完成 |
| `await join()` | 等待所有 item 被处理（task_done 计数归零） |
| `qsize()` | 返回队列大致大小 |
| `empty()` / `full()` | 判断是否空/满（不可靠） |

**Queue 的关闭**（Python 3.13+）：

```python
queue = asyncio.Queue()
queue.put_nowait("data")
queue.shutdown()  # 标记队列关闭，后续 put 会报错
```

---

### 8.8 超时处理

asyncio 同步原语的方法不接受 `timeout` 参数，需通过 `asyncio.wait_for()` 实现超时控制。

```python
import asyncio

lock = asyncio.Lock()

async def task():
    try:
        # 尝试在 2 秒内获取锁
        await asyncio.wait_for(lock.acquire(), timeout=2.0)
        try:
            print("获得锁，执行操作")
            await asyncio.sleep(1)
        finally:
            lock.release()
    except asyncio.TimeoutError:
        print("获取锁超时")

async def main():
    # 先占用锁，让 task 等待
    async with lock:
        await asyncio.sleep(3)
        await task()

asyncio.run(main())
```

---

### 8.9 选型指南

| 同步原语 | 适用场景 | 与 threading 对应物 |
|----------|----------|---------------------|
| **Lock** | 保护共享资源，防止竞态条件 | `threading.Lock` |
| **Semaphore** | 限制并发数量（连接池、API 限流） | `threading.Semaphore` |
| **BoundedSemaphore** | 限制并发，防止 release 过度 | `threading.BoundedSemaphore` |
| **Event** | 启动/停止信号、简单通知 | `threading.Event` |
| **Condition** | 生产者-消费者、条件等待 | `threading.Condition` |
| **Barrier** | 多协程同步汇合（分阶段计算） | `threading.Barrier` |
| **Queue** | 协程间任务分发、结果收集 | `queue.Queue` / `multiprocessing.Queue` |

---

### 8.10 本节小结

- asyncio 同步原语专为协程设计，非线程安全，不能用于跨线程同步
- 所有同步原语使用 `async with` 和 `await`，不会阻塞 OS 线程
- 方法不接受 `timeout` 参数，需配合 `asyncio.wait_for()` 使用
- Lock 保证互斥访问，Semaphore 控制并发数量，Event 实现简单通知
- Condition 是 Lock + Event 的组合，适合复杂的条件等待场景
- Queue 是协程间通信的首选，支持背压控制和优雅关闭

---

**下一节预告**：第9节将讲解 asyncio 高级特性，包括超时控制（timeout/shield）、回调机制、Future 对象、上下文管理以及 asyncio 的调试模式。

