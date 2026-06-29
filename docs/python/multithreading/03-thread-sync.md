---
title: 线程同步机制
---

## 第3节：线程同步机制

### 3.1 竞态条件（Race Condition）

当多个线程同时访问和修改共享资源时，由于线程切换的时机不可预测，最终结果可能与预期不符，这种现象称为**竞态条件**。

```python
import threading

num = 0

def add():
    global num
    for i in range(10_000_000):
        num += 1

def sub():
    global num
    for i in range(10_000_000):
        num -= 1

t1 = threading.Thread(target=add)
t2 = threading.Thread(target=sub)
t1.start()
t2.start()
t1.join()
t2.join()

print(f"num result: {num}")  # 结果不是 0，每次运行都不同
```

`num += 1` 在字节码层面实际上分为三步：读取、计算、写入。线程可能在任意一步被切换，导致数据丢失。

---

### 3.2 Lock（互斥锁）

Lock 是最基础的同步原语，保证同一时刻只有一个线程能执行被锁保护的代码段。

```python
import threading

lock = threading.Lock()
counter = 0

def safe_increment():
    global counter
    for _ in range(100000):
        with lock:  # 自动获取和释放锁
            counter += 1

# 等价于手动管理
def manual_increment():
    global counter
    lock.acquire()
    try:
        counter += 1
    finally:
        lock.release()
```

**Lock 的核心方法**：

| 方法 | 说明 |
|------|------|
| `acquire(blocking=True, timeout=-1)` | 获取锁，阻塞或非阻塞，可设超时 |
| `release()` | 释放锁，未获取时调用会报错 |
| `locked()` | 返回锁是否被持有 |

**重要原则**：始终使用 `with` 语句管理锁，确保异常时也能正确释放。

---

### 3.3 RLock（可重入锁）

普通 Lock 的问题：如果同一线程在持有锁的情况下再次尝试获取同一把锁，会导致**死锁**（自己阻塞自己）。

RLock 允许同一线程多次获取同一把锁，但释放次数必须与获取次数相等。

```python
import threading

rlock = threading.RLock()

def nested_task():
    with rlock:           # 第一次获取
        print("第一层锁定")
        with rlock:       # 同一线程再次获取，不会死锁
            print("第二层锁定")
        print("第二层释放")
    print("第一层释放")

threading.Thread(target=nested_task).start()
```

**RLock 与 Lock 的区别**：

| 特性 | Lock | RLock |
|------|------|-------|
| 同线程重入 | 不支持（死锁） | 支持 |
| 持有线程记录 | 无 | 有 |
| 递归计数 | 无 | 有 |
| 性能开销 | 较小 | 稍大 |
| 适用场景 | 简单互斥 | 递归函数、嵌套调用 |

---

### 3.4 Semaphore（信号量）

Semaphore 维护一个内部计数器，控制同时访问资源的线程数量，常用于连接池限流、资源池管理。

```python
import threading
import time

# 最多允许3个线程同时执行
semaphore = threading.Semaphore(3)

def task(name):
    with semaphore:
        print(f"线程 {name} 获取信号量，开始执行")
        time.sleep(2)
        print(f"线程 {name} 释放信号量")

for i in range(6):
    threading.Thread(target=task, args=(f"Worker-{i}",)).start()
```

输出：前3个线程同时开始，每完成一个就唤醒等待的线程。

**BoundedSemaphore**：限制计数器不能超过初始值，防止 `release()` 被错误调用导致计数器溢出。

---

### 3.5 Condition（条件变量）

Condition 让线程在满足特定条件时才继续执行，常用于**生产者-消费者模型**。它内部持有一把锁（默认 RLock），并维护一个等待队列。

```python
import threading
import time

queue = []
condition = threading.Condition()

def producer():
    for i in range(5):
        with condition:
            queue.append(f"数据-{i}")
            print(f"生产者生产: 数据-{i}")
            condition.notify()  # 通知一个等待的消费者
        time.sleep(0.5)

def consumer():
    while True:
        with condition:
            while not queue:  # 必须用 while 防止虚假唤醒
                condition.wait()
            item = queue.pop(0)
            print(f"消费者消费: {item}")
        time.sleep(1)

threading.Thread(target=producer).start()
threading.Thread(target=consumer, daemon=True).start()
```

**Condition 核心方法**：

| 方法 | 说明 |
|------|------|
| `wait(timeout=None)` | 释放锁并进入等待，被唤醒后重新获取锁 |
| `notify(n=1)` | 唤醒 n 个等待线程 |
| `notify_all()` | 唤醒所有等待线程 |

**注意**：`wait()` 必须在持有锁时调用，且被唤醒后需要重新检查条件（用 `while` 而非 `if`）。

---

### 3.6 Event（事件）

Event 是最简单的线程间通信机制：一个内部标志位，线程可以等待它被设置。

```python
import threading
import time

event = threading.Event()

def worker(name):
    print(f"线程 {name} 等待事件...")
    event.wait()  # 阻塞直到事件被 set
    print(f"线程 {name} 收到事件，开始执行")

def trigger():
    time.sleep(3)
    print("主线程触发事件")
    event.set()

for i in range(3):
    threading.Thread(target=worker, args=(i,)).start()

threading.Thread(target=trigger).start()
```

**Event 核心方法**：

| 方法 | 说明 |
|------|------|
| `set()` | 设置标志位为 True，唤醒所有等待线程 |
| `clear()` | 重置标志位为 False |
| `wait(timeout=None)` | 阻塞直到标志位为 True，可设超时 |
| `is_set()` | 检查标志位状态 |

**适用场景**：启动信号、停止信号、全局状态通知。

---

### 3.7 Barrier（栅栏）

Barrier 用于协调多个线程在某一时刻同步汇合，所有线程到达栅栏后同时放行。

```python
import threading
import time

barrier = threading.Barrier(3)  # 需要3个线程到达

def racer(name):
    print(f"选手 {name} 准备...")
    time.sleep(1)
    barrier.wait()  # 等待其他选手
    print(f"选手 {name} 起跑!")

for name in ["A", "B", "C"]:
    threading.Thread(target=racer, args=(name,)).start()
```

**Barrier 核心方法**：

| 方法 | 说明 |
|------|------|
| `wait(timeout=None)` | 等待，直到所有线程到达 |
| `reset()` | 重置栅栏状态 |
| `abort()` | 强制中断，所有等待线程抛出 BrokenBarrierError |

---

### 3.8 死锁与避免策略

**死锁**是指两个或多个线程相互等待对方释放锁，导致无限阻塞。

```python
# 死锁示例
lock_a = threading.Lock()
lock_b = threading.Lock()

def thread1():
    with lock_a:
        time.sleep(0.1)
        with lock_b:  # 等待 lock_b
            print("Thread 1")

def thread2():
    with lock_b:
        time.sleep(0.1)
        with lock_a:  # 等待 lock_a
            print("Thread 2")

threading.Thread(target=thread1).start()
threading.Thread(target=thread2).start()
```

**避免死锁的策略**：

1. **统一加锁顺序**：所有线程按相同顺序获取锁
2. **使用超时**：`lock.acquire(timeout=5)`，超时后释放已持有的锁
3. **使用 RLock**：避免同线程递归调用导致的死锁
4. **减少锁的粒度**：尽量缩小锁保护的范围
5. **使用 `with` 语句**：确保异常时自动释放锁

---

### 3.9 同步原语选型指南

| 同步原语 | 适用场景 | 核心特点 |
|----------|----------|----------|
| **Lock** | 简单互斥访问共享资源 | 轻量级，不支持重入 |
| **RLock** | 递归函数、嵌套调用 | 同一线程可多次获取 |
| **Semaphore** | 限制并发线程数（连接池） | 计数器控制 |
| **Condition** | 生产者-消费者、条件等待 | 等待/通知机制 |
| **Event** | 启动/停止信号、简单通信 | 布尔标志 |
| **Barrier** | 多线程同步汇合（分阶段计算） | 等待所有线程到达 |

---

### 3.10 本节小结

- 竞态条件是多线程访问共享资源时的核心问题，必须通过同步原语解决
- Lock 是最基础的互斥锁，推荐始终使用 `with` 语句管理
- RLock 解决同线程嵌套锁定的死锁问题
- Semaphore 控制并发数量，Condition 实现条件等待
- Event 适合简单信号通知，Barrier 用于多线程同步汇合
- 死锁的避免关键在于统一加锁顺序、使用超时和缩小锁粒度

---

**下一节预告**：第4节将讲解线程池与并发执行，包括 `concurrent.futures.ThreadPoolExecutor` 的使用、`as_completed`、`map` 方法以及回调机制。

