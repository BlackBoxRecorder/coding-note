---
title: 线程同步 SemaphoreSlim
description: "C# SemaphoreSlim 线程同步详解，包括轻量级信号量、异步等待和并发控制。"
draft: false
---

SemaphoreSlim 是 .NET 中用于限制同时访问某个资源或资源池的并发线程数的同步原语。它属于轻量级信号量，与经典的 Semaphore 相比：

- 不依赖 Windows 内核对象，完全在托管代码中实现，性能更高。
- 仅限进程内使用（不能跨进程同步）。
- 支持异步等待（WaitAsync 方法），避免阻塞线程。
- 占用资源更少，适合高并发场景。

## 核心功能

- 控制最大并发数：通过初始计数和最大计数定义允许同时进入的线程数。
- 两种等待模式：
- 同步阻塞：Wait() / Wait(CancellationToken)
- 异步等待：WaitAsync()（不阻塞调用线程）
- 释放许可：Release() 或 Release(int releaseCount)
- 可取消等待：支持 CancellationToken
- 资源释放：实现 IDisposable，应调用 Dispose() 释放内部资源。

## 常用成员

| 成员                     | 说明                                                                 |
| ------------------------ | -------------------------------------------------------------------- |
| `SemaphoreSlim(int initialCount)` | 初始计数，最大计数默认为 `int.MaxValue`                              |
| `SemaphoreSlim(int initialCount, int maxCount)` | 指定初始计数和最大计数                       |
| `Wait()`                 | 阻塞当前线程，直到可进入信号量。                                     |
| `Wait(CancellationToken)`| 阻塞但支持取消。                                                     |
| `WaitAsync()`            | 异步等待，返回 `Task`，可用 `await` 等待。                           |
| `WaitAsync(CancellationToken)` | 异步等待并支持取消。                                           |
| `Release()`              | 释放一次，计数加 1。返回释放前的计数。                               |
| `Release(int releaseCount)` | 释放指定次数，计数加 `releaseCount`。                               |
| `CurrentCount`           | 获取当前剩余可进入的计数（线程安全）。                               |
| `AvailableWaitHandle`    | 返回一个等待句柄（`WaitHandle`），但注意使用它可能会降低性能。       |

## 使用示例

**创建 `SemaphoreSlim` 实例**

```csharp
// 创建一个初始计数为2的 SemaphoreSlim 实例，最大计数为4
SemaphoreSlim semaphore = new SemaphoreSlim(initialCount: 2, maxCount: 4);
```

**等待信号**

```csharp
// 同步等待信号
semaphore.Wait();
// 异步等待信号
await semaphore.WaitAsync();
```

**释放信号**

```csharp
// 释放一个信号
semaphore.Release();
// 释放两个信号
semaphore.Release(2);
```

### 示例：控制并发任务数

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    private static SemaphoreSlim semaphore = new SemaphoreSlim(1, 1); 

    static async Task Main(string[] args)
    {
        var tasks = new Task[5];
        for (int i = 0; i < tasks.Length; i++)
        {
            var t = AccessResourceAsync(i);  
            tasks[i] = t;
        }
        await Task.WhenAll(tasks);
    }

    private static async Task AccessResourceAsync(int id)
    {
        await semaphore.WaitAsync();
        try
        {
            Console.WriteLine($"Task {id} is accessing the resource.");
            await Task.Delay(1000); // 模拟对资源的访问
            Console.WriteLine($"Task {id} has finished accessing the resource.");
        }
        finally
        {
            semaphore.Release();
        }
    }
}
```

Task.WhenAll(tasks) 中的 task 是同时执行，执行顺序不一定。输出结果：

```csharp
Task 0 is accessing the resource.  
Task 0 has finished accessing the resource.  
Task 1 is accessing the resource.  
Task 1 has finished accessing the resource.  
Task 2 is accessing the resource.  
Task 2 has finished accessing the resource.  
Task 4 is accessing the resource.  
Task 4 has finished accessing the resource.  
Task 3 is accessing the resource.  
Task 3 has finished accessing the resource.
```

改成最多允许两个线程同时访问：

```csharp
private static SemaphoreSlim semaphore = new SemaphoreSlim(2, 2); 
```

输出：

```csharp
Task 0 is accessing the resource.  
Task 2 is accessing the resource.  
Task 0 has finished accessing the resource.  
Task 2 has finished accessing the resource.  
Task 1 is accessing the resource.  
Task 3 is accessing the resource.  
Task 3 has finished accessing the resource.  
Task 1 has finished accessing the resource.  
Task 4 is accessing the resource.  
Task 4 has finished accessing the resource.
```

### 正确处理异常与释放

```csharp
public class ResourcePool
{
    private readonly SemaphoreSlim _semaphore;
    private readonly int _maxConcurrency;

    public ResourcePool(int maxConcurrency)
    {
        _maxConcurrency = maxConcurrency;
        _semaphore = new SemaphoreSlim(maxConcurrency, maxConcurrency);
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> action)
    {
        if (action == null) throw new ArgumentNullException(nameof(action));

        await _semaphore.WaitAsync();
        try
        {
            return await action();
        }
        finally
        {
            _semaphore.Release();
        }
    }

    public void Dispose()
    {
        _semaphore?.Dispose();
    }
}

// 使用示例
class Program
{
    static async Task Main()
    {
        var pool = new ResourcePool(3);
        var tasks = new Task[10];
        for (int i = 0; i < 10; i++)
        {
            tasks[i] = pool.ExecuteAsync(async () => {
                Console.WriteLine($"{DateTime.Now:T} 正在执行...");
                await Task.Delay(500);
                return 42;
            });
        }
        await Task.WhenAll(tasks);
        pool.Dispose();
    }
}
```

## 重要注意事项

**必须成对调用 Wait / Release**

如果 Release 次数多于 Wait，CurrentCount 可能会超过最大计数，导致 SemaphoreFullException。反之如果少调用，会导致信号量计数最终为 0，线程永久阻塞。

**不要忘记释放**

使用 try-finally 或 using 模式确保 Release 被调用。对于异步等待，finally 块中调用 Release 同样有效。

**CurrentCount 仅用于诊断**

它的值可能在你获取后立即改变，不要依赖它做业务逻辑判断（如 if (sem.CurrentCount > 0) sem.Wait()），因为多线程环境下存在竞态条件。

**异步等待中的取消**

如果使用 WaitAsync(CancellationToken) 且在获得许可前取消，任务会进入 Canceled 状态，不会获得许可，也无需调用 Release。
