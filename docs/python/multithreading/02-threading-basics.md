---
title: threading 模块基础
---

## 第2节：threading 模块基础

### 2.1 threading 模块概述

`threading` 是 Python 标准库中实现多线程编程的高级接口，相比底层的 `_thread` 模块，它提供了更完善的线程生命周期管理、同步原语和线程安全的数据结构。

```python
import threading
import time
```

### 2.2 创建线程的两种方式

#### 方式一：函数式创建（推荐）

通过 `threading.Thread()` 构造函数创建线程，传入目标函数和参数：

```python
import threading
import time

def worker(num, delay):
    print(f"线程 {num} 开始执行")
    time.sleep(delay)  # 模拟耗时操作
    print(f"线程 {num} 执行结束")

# 创建并启动线程
threads = []
for i in range(3):
    t = threading.Thread(target=worker, args=(i, 2))
    threads.append(t)
    t.start()

# 等待所有线程完成
for t in threads:
    t.join()

print("所有线程执行完毕")
```

#### 方式二：继承 Thread 类

通过继承 `threading.Thread` 并重写 `run()` 方法，适合需要封装复杂状态和逻辑的场景：

```python
import threading

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        super().__init__(name=name)
        self.delay = delay

    def run(self):
        print(f"线程 {self.name} 开始执行")
        time.sleep(self.delay)
        print(f"线程 {self.name} 执行结束")

# 创建并启动
threads = [MyThread(f"Worker-{i}", 1) for i in range(3)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

### 2.3 Thread 构造函数参数详解

```python
threading.Thread(
    group=None,      # 保留参数，必须为 None
    target=None,     # 线程执行的目标函数
    name=None,       # 线程名称，默认 "Thread-N"
    args=(),         # 目标函数的位置参数（元组）
    kwargs={},       # 目标函数的关键字参数（字典）
    daemon=None      # 是否为守护线程
)
```

**重要**：`args` 必须是元组，即使只有一个参数也要加逗号：`args=(i,)`。

### 2.4 线程传参

线程传参支持位置参数和关键字参数同时传递：

```python
import threading

def task(name, count, *, prefix="INFO"):
    for i in range(count):
        print(f"[{prefix}] {name}: 执行第 {i+1} 次")

# args 传位置参数，kwargs 传关键字参数
t = threading.Thread(
    target=task,
    args=("Worker-1", 3),
    kwargs={"prefix": "DEBUG"}
)
t.start()
t.join()
```

### 2.5 线程生命周期方法

| 方法 | 作用 |
|------|------|
| `start()` | 启动线程，每个线程只能调用一次 |
| `run()` | 线程实际执行的方法（继承时重写） |
| `join(timeout=None)` | 阻塞当前线程，等待该线程结束，可指定超时 |
| `is_alive()` | 检查线程是否仍在运行 |

```python
import threading
import time

def slow_task():
    time.sleep(2)
    print("任务完成")

t = threading.Thread(target=slow_task)
print(f"启动前存活: {t.is_alive()}")  # False

t.start()
print(f"启动后存活: {t.is_alive()}")  # True

t.join(timeout=1)  # 等待1秒
print(f"join超时后存活: {t.is_alive()}")  # True（还没执行完）

t.join()  # 继续等待直到完成
print(f"最终存活: {t.is_alive()}")  # False
```

### 2.6 守护线程（Daemon Thread）

守护线程的特点是：**当所有非守护线程结束后，守护线程会被强制终止**，无论它是否执行完毕。

```python
import threading
import time

def background_task():
    while True:
        print("守护线程正在运行...")
        time.sleep(1)

# 创建守护线程
t = threading.Thread(target=background_task, daemon=True)
t.start()

time.sleep(3)
print("主线程结束，守护线程将被强制终止")
```

**守护线程的适用场景**：
- 后台日志监控
- 心跳检测
- 数据缓存刷新
- 任何不需要与主程序同步结束的后台服务

**注意事项**：
- 守护线程不能执行需要确保完成的操作（如文件写入、数据库事务）
- 守护线程创建的子线程自动继承守护属性
- 必须在 `start()` 之前设置 `daemon` 属性

```python
# 两种设置方式
t = threading.Thread(target=task, daemon=True)  # 构造函数设置

t = threading.Thread(target=task)
t.daemon = True  # 属性设置（必须在 start 之前）
t.start()
```

### 2.7 线程名称与标识

```python
import threading

def show_info():
    print(f"线程名: {threading.current_thread().name}")
    print(f"线程标识: {threading.get_ident()}")
    print(f"原生线程ID: {threading.current_thread().native_id}")

t = threading.Thread(target=show_info, name="MyWorker")
t.start()
t.join()

# 获取所有存活线程
print(f"活跃线程数: {threading.active_count()}")
print(f"活跃线程列表: {threading.enumerate()}")
```

| 属性/方法 | 说明 |
|-----------|------|
| `name` | 线程名称，可读写 |
| `ident` | Python 内部线程标识符 |
| `native_id` | 操作系统分配的线程 ID |
| `threading.current_thread()` | 获取当前线程对象 |
| `threading.active_count()` | 当前存活线程数量 |
| `threading.enumerate()` | 返回所有存活线程对象列表 |

### 2.8 常见错误与注意事项

**错误1：直接调用 run() 而不是 start()**

```python
t = threading.Thread(target=task)
t.run()  # 错误！这是在当前线程同步执行，不是创建新线程
t.start()  # 正确！这才是创建并启动新线程
```

**错误2：重复启动线程**

```python
t.start()
t.start()  # RuntimeError: threads can only be started once
```

**错误3：join 未启动的线程**

```python
t = threading.Thread(target=task)
t.join()  # RuntimeError: cannot join thread before it is started
```

### 2.9 本节小结

- `threading.Thread` 是创建线程的核心类，支持函数式和继承式两种创建方式
- `start()` 启动线程，`join()` 等待线程结束，`is_alive()` 检查存活状态
- `args` 传元组，`kwargs` 传字典，单元素元组必须加逗号
- 守护线程在主线程退出时自动终止，适合后台任务
- 线程名称和标识有助于调试和监控

---

**下一节预告**：第3节将深入讲解线程同步机制，包括 `Lock`、`RLock`、`Semaphore`、`Condition`、`Event` 和 `Barrier`，解决多线程访问共享资源时的竞态条件问题。

