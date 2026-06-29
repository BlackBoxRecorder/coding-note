---
title: 多进程编程
---

## 第5节：多进程编程

### 5.1 为什么需要多进程

Python 的 GIL 限制了多线程在 CPU 密集型任务上的并行能力。多进程通过创建独立的 Python 解释器进程，每个进程拥有独立的 GIL，从而实现真正的**多核并行**。

| 特性 | 多线程 | 多进程 |
|------|--------|--------|
| 内存空间 | 共享 | 隔离 |
| GIL | 共享一个 | 每个进程独立 |
| 数据传递 | 直接访问 | 需要序列化（pickle） |
| 创建开销 | 小 | 大 |
| 适用场景 | I/O 密集型 | CPU 密集型 |

### 5.2 multiprocessing.Process 基础

`multiprocessing` 模块的 API 设计与 `threading` 非常相似，降低了学习成本。

```python
import multiprocessing
import os

def cpu_task(n):
    """CPU 密集型任务：计算大量数字的平方和"""
    result = 0
    for i in range(n):
        result += i * i
    print(f"进程 {os.getpid()} 完成计算，结果: {result}")
    return result

if __name__ == '__main__':
    # 创建进程
    p1 = multiprocessing.Process(target=cpu_task, args=(1_000_000,))
    p2 = multiprocessing.Process(target=cpu_task, args=(2_000_000,))

    p1.start()
    p2.start()

    p1.join()
    p2.join()

    print("所有进程执行完毕")
```

**重要**：多进程代码必须在 `if __name__ == '__main__':` 块内执行，否则子进程导入模块时会递归创建新进程，导致 `RuntimeError`。

**Process 常用方法**：

| 方法 | 说明 |
|------|------|
| `start()` | 启动进程 |
| `join(timeout=None)` | 等待进程结束 |
| `is_alive()` | 检查进程是否存活 |
| `terminate()` | 强制终止进程 |
| `kill()` | 强制杀死进程（SIGKILL） |
| `pid` | 进程 ID |
| `exitcode` | 进程退出码 |

### 5.3 ProcessPoolExecutor

`concurrent.futures.ProcessPoolExecutor` 提供了与 `ThreadPoolExecutor` 几乎一致的接口，是管理多进程任务的推荐方式。

```python
from concurrent.futures import ProcessPoolExecutor
import time

def heavy_computation(n):
    """模拟 CPU 密集型计算"""
    total = 0
    for i in range(n):
        total += i ** 2
    return total

if __name__ == '__main__':
    numbers = [1_000_000, 2_000_000, 3_000_000, 4_000_000]

    # 单进程执行
    start = time.time()
    single_results = [heavy_computation(n) for n in numbers]
    print(f"单进程耗时: {time.time() - start:.2f}s")

    # 多进程并行
    start = time.time()
    with ProcessPoolExecutor(max_workers=4) as executor:
        # 使用 map 按顺序返回结果
        parallel_results = list(executor.map(heavy_computation, numbers))
    print(f"多进程耗时: {time.time() - start:.2f}s")
```

**ProcessPoolExecutor 构造函数参数**：

```python
ProcessPoolExecutor(
    max_workers=None,           # 默认 os.cpu_count()
    mp_context=None,            # 进程启动方式 (spawn/fork/forkserver)
    initializer=None,           # 每个工作进程启动时的初始化函数
    initargs=(),                # 初始化函数参数
    max_tasks_per_child=None    # 每个工作进程最多执行的任务数，完成后自动重启
)
```

**max_tasks_per_child** 是一个实用参数，当工作进程存在内存泄漏风险时，可以限制每个进程执行的任务数量，完成后自动重启新进程。

### 5.4 进程间通信：Queue

由于进程间内存隔离，需要通过 IPC（Inter-Process Communication）机制交换数据。`Queue` 是最常用的方式，支持多对多通信。

```python
import multiprocessing
import time

def producer(queue, items):
    for item in items:
        queue.put(item)
        print(f"生产者放入: {item}")
        time.sleep(0.1)
    queue.put(None)  # 发送结束信号

def consumer(queue):
    while True:
        item = queue.get()
        if item is None:
            break
        print(f"消费者取出: {item}")

if __name__ == '__main__':
    queue = multiprocessing.Queue(maxsize=10)  # 可设置队列容量上限

    p1 = multiprocessing.Process(target=producer, args=(queue, [1, 2, 3, 4, 5]))
    p2 = multiprocessing.Process(target=consumer, args=(queue,))

    p1.start()
    p2.start()
    p1.join()
    p2.join()
```

**Queue 核心方法**：

| 方法 | 说明 |
|------|------|
| `put(obj, block=True, timeout=None)` | 放入对象，满时阻塞或超时 |
| `get(block=True, timeout=None)` | 取出对象，空时阻塞或超时 |
| `qsize()` | 返回队列大致大小（不可靠） |
| `empty()` | 判断是否为空（不可靠） |
| `full()` | 判断是否已满（不可靠） |
| `close()` | 关闭队列，不再接收数据 |
| `join_thread()` | 等待队列后台线程结束 |

**注意**：`empty()` 和 `qsize()` 在多进程环境下不可靠，因为数据可能在调用方法和返回结果之间发生变化。

### 5.5 进程间通信：Pipe

`Pipe` 提供两个连接对象，实现双向或单向通信，适合两个进程之间的点对点通信。

```python
import multiprocessing

def worker(conn):
    conn.send("Hello from worker")
    response = conn.recv()
    print(f"Worker 收到: {response}")
    conn.close()

if __name__ == '__main__':
    # duplex=True 表示双向通信，False 表示单向
    parent_conn, child_conn = multiprocessing.Pipe(duplex=True)

    p = multiprocessing.Process(target=worker, args=(child_conn,))
    p.start()

    msg = parent_conn.recv()
    print(f"Parent 收到: {msg}")
    parent_conn.send("Hello from parent")

    p.join()
```

**Queue vs Pipe 对比**：

| 特性 | Queue | Pipe |
|------|-------|------|
| 通信方向 | 多对多 | 点对点（双向/单向） |
| 线程安全 | 内置锁 | 无内置锁，需自行同步 |
| 适用场景 | 任务分发、结果收集 | 父子进程简单通信 |
| 性能 | 稍慢（序列化+锁） | 较快 |

### 5.6 共享内存：Value 和 Array

对于需要频繁读写的大量数据，Queue 和 Pipe 的序列化开销较大。共享内存允许多个进程直接访问同一块物理内存，避免了数据复制。

```python
import multiprocessing

def increment(counter, lock):
    for _ in range(10000):
        with lock:
            counter.value += 1

if __name__ == '__main__':
    # Value 用于共享单个值
    counter = multiprocessing.Value('i', 0)  # 'i' 表示有符号整数

    # Array 用于共享数组
    shared_array = multiprocessing.Array('d', [1.0, 2.0, 3.0, 4.0])

    # 共享内存需要显式加锁
    lock = multiprocessing.Lock()

    processes = [
        multiprocessing.Process(target=increment, args=(counter, lock))
        for _ in range(4)
    ]

    for p in processes:
        p.start()
    for p in processes:
        p.join()

    print(f"Counter 最终值: {counter.value}")  # 应为 40000
```

**类型码对照表**：

| 类型码 | C 类型 | Python 类型 |
|--------|--------|-------------|
| `'b'` | signed char | int |
| `'B'` | unsigned char | int |
| `'i'` | signed int | int |
| `'I'` | unsigned int | int |
| `'f'` | float | float |
| `'d'` | double | float |

### 5.7 共享内存：SharedMemory（Python 3.8+）

`multiprocessing.shared_memory` 提供了更灵活的共享内存机制，支持任意二进制数据，特别适合与 NumPy 结合使用大数据处理。

```python
import multiprocessing
from multiprocessing.shared_memory import SharedMemory
import numpy as np

def worker(shm_name, shape, dtype):
    # 连接到已存在的共享内存
    existing_shm = SharedMemory(name=shm_name)

    # 创建 NumPy 数组视图（不复制数据）
    arr = np.ndarray(shape, dtype=dtype, buffer=existing_shm.buf)

    # 直接修改共享内存
    arr[0] = 999
    arr[1] = 888

    print(f"Worker 修改后: {arr[:5]}")

    # 关闭连接（不释放内存）
    existing_shm.close()

if __name__ == '__main__':
    # 创建 NumPy 数组
    data = np.array([1, 2, 3, 4, 5], dtype=np.int32)

    # 创建共享内存
    shm = SharedMemory(create=True, size=data.nbytes)

    # 将数据写入共享内存
    shared_arr = np.ndarray(data.shape, dtype=data.dtype, buffer=shm.buf)
    np.copyto(shared_arr, data)

    print(f"初始值: {shared_arr[:]}")

    # 启动子进程，传递共享内存名称
    p = multiprocessing.Process(target=worker, args=(shm.name, data.shape, data.dtype))
    p.start()
    p.join()

    print(f"主进程读取: {shared_arr[:]}")

    # 清理：先关闭再释放
    shm.close()
    shm.unlink()  # 彻底删除共享内存段
```

**SharedMemory 生命周期管理**：

| 方法 | 说明 |
|------|------|
| `SharedMemory(create=True, ...)` | 创建新的共享内存段 |
| `SharedMemory(name=...)` | 连接到已存在的共享内存 |
| `close()` | 关闭当前进程的连接 |
| `unlink()` | 删除共享内存段（通常由创建者调用） |

### 5.8 Manager：代理对象共享

`multiprocessing.Manager` 创建一个服务器进程，提供代理对象（如 list、dict、Queue、Lock 等），可以在不同进程间共享。

```python
import multiprocessing

def worker(d, l, lock):
    with lock:
        d['count'] = d.get('count', 0) + 1
        l.append(multiprocessing.current_process().name)

if __name__ == '__main__':
    with multiprocessing.Manager() as manager:
        shared_dict = manager.dict()
        shared_list = manager.list()
        shared_lock = manager.Lock()

        processes = [
            multiprocessing.Process(target=worker, args=(shared_dict, shared_list, shared_lock))
            for _ in range(4)
        ]

        for p in processes:
            p.start()
        for p in processes:
            p.join()

        print(f"Dict: {dict(shared_dict)}")
        print(f"List: {list(shared_list)}")
```

**Manager 的优缺点**：
- 优点：支持任意 Python 对象（包括嵌套结构），使用简单
- 缺点：所有操作通过网络通信（套接字）完成，性能远低于共享内存

### 5.9 进程间同步原语

`multiprocessing` 模块提供了与 `threading` 类似的同步原语，用于协调多个进程：

```python
import multiprocessing

# 互斥锁
lock = multiprocessing.Lock()

# 可重入锁
rlock = multiprocessing.RLock()

# 信号量
semaphore = multiprocessing.Semaphore(3)

# 事件
event = multiprocessing.Event()

# 条件变量
condition = multiprocessing.Condition()

# 栅栏
barrier = multiprocessing.Barrier(4)
```

用法与线程版本完全一致，但底层通过操作系统级别的 IPC 实现。

### 5.10 进程启动方式

Python 支持三种进程启动方式，不同平台默认不同：

| 方式 | Windows | Linux/macOS | 特点 |
|------|---------|-------------|------|
| `spawn` | 默认 | 可选 | 从头启动新解释器，最慢但最安全 |
| `fork` | 不支持 | 默认 | 复制父进程，最快但可能与线程混用导致问题 |
| `forkserver` | 不支持 | 可选 | 预先启动一个服务器进程，中等速度 |

```python
import multiprocessing

# 设置启动方式（必须在创建任何进程之前调用）
multiprocessing.set_start_method('spawn')

# 或在创建 ProcessPoolExecutor 时指定
from concurrent.futures import ProcessPoolExecutor
executor = ProcessPoolExecutor(mp_context=multiprocessing.get_context('spawn'))
```

**建议**：跨平台代码优先使用 `spawn`，避免 `fork` 与多线程混用导致的死锁问题。

### 5.11 本节小结

| 工具/机制 | 适用场景 | 核心特点 |
|-----------|----------|----------|
| `Process` | 需要精细控制进程生命周期 | 底层 API，灵活但繁琐 |
| `ProcessPoolExecutor` | 批量 CPU 密集型任务 | 高级接口，自动管理进程池 |
| `Queue` | 多进程间任务分发/结果收集 | 线程安全，自动序列化 |
| `Pipe` | 两个进程间简单通信 | 轻量，点对点 |
| `Value/Array` | 少量共享数据的快速读写 | 需要手动同步，类型受限 |
| `SharedMemory` | 大数据（如 NumPy 数组）共享 | 零拷贝，性能最高 |
| `Manager` | 复杂数据结构共享 | 支持任意对象，性能较低 |

多进程是 Python 处理 CPU 密集型任务的唯一有效并行方案。选择通信机制时，数据量小、结构简单用 Queue/Pipe，数据量大用共享内存，数据结构复杂用 Manager。

---

**下一节预告**：第6节将正式进入异步编程，讲解 `asyncio` 基础入门，包括协程概念、事件循环、`async/await` 语法以及 `asyncio.run` 的使用。

