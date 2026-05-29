---
title: C#中Task的全面使用指南
description: "C# Task 详解，包括任务创建、状态管理、组合任务、异常处理和取消机制。"
draft: false
---

# C#中Task的全面使用指南

## 一、Task的基本概念

Task是C#中用于表示异步操作的核心工具，从.NET Framework 4开始引入。它基于线程池自动调度，比直接使用Thread更轻量、更好控制。Task的关键特点：

- **异步执行**：在后台线程执行，不阻塞主线程
- **状态可控**：能随时知道任务是"正在跑"、"已完成"还是"被取消"
- **支持返回值**：能返回操作结果，方便后续使用
- **简化代码**：避免了繁琐的线程管理

## 二、Task的创建方式

### 1. 无返回值的Task（Task类型）

#### (1) Task.Run方法（推荐）

```csharp
// 简单创建并启动任务
Task task = Task.Run(() => {
    // 执行异步操作的代码
    Console.WriteLine("Task is running on thread: " + Thread.CurrentThread.ManagedThreadId);
});

// 适合大多数简单异步场景，推荐优先使用
```

#### (2) Task.Factory.StartNew方法

```csharp
// 使用工厂方法创建任务
Task task = Task.Factory.StartNew(() => {
    // 执行异步操作的代码
});

// 提供更多配置选项，如任务优先级
Task taskWithPriority = Task.Factory.StartNew(() => {
    // 任务代码
}, TaskCreationOptions.LongRunning); // 长时间运行任务
```

#### (3) 使用Task构造函数

```csharp
// 创建任务但不立即启动
Task task = new Task(() => {
    // 任务代码
});

// 手动启动任务
task.Start();
```

### 2. 有返回值的Task

#### (1) Task.Run返回结果

```csharp
// 有返回值的Task
Task<int> taskWithResult = Task.Run(() => {
    // 执行异步操作并返回结果
    return 42;
});

// 获取结果（会阻塞当前线程）
int result = taskWithResult.Result;
```

#### (2) Task.FromResult方法（已有结果的情况）

```csharp
int resultValue = 10;
Task<int> preCompletedTask = Task.FromResult(resultValue);
// 直接获取结果，无需等待
int result = preCompletedTask.Result;
```

#### (3) Task.Run带CancellationToken

```csharp
var cts = new CancellationTokenSource();
Task<int> task = Task.Run(() => {
    // 任务代码
    return 42;
}, cts.Token);
```

## 三、Task的启动与执行

### 1. 启动方式

- **Task.Run**：自动创建并启动任务
- **Task.Factory.StartNew**：自动创建并启动任务
- **Task构造函数 + Start()**：先创建再启动

### 2. 任务类型区分原则

| 任务类型         | 处理策略                                     | 示例                         |
|------------------|---------------------------------------------|-----------------------------|
| I/O密集型        | 优先使用原生异步API（如HttpClient）          | 网络请求、文件读写           |
| 计算密集型       | 使用Task.Run + 并发控制                      | 图像处理、数据分析           |
| 长时间运行       | 指定TaskCreationOptions.LongRunning         | 耗时的数据库查询             |

## 四、等待Task完成与结果获取

### 1. 同步等待（阻塞当前线程）

```csharp
// 等待单个任务完成
task.Wait();

// 等待多个任务完成
Task.WaitAll(task1, task2, task3);

// 等待任意一个任务完成
Task.WaitAny(task1, task2, task3);
```

### 2. 异步等待（推荐）

```csharp
// 在async方法中使用await
public async Task DoSomethingAsync()
{
    Task<int> task = Task.Run(() => CalculateResult());
    int result = await task; // 等待任务完成，不阻塞线程
    Console.WriteLine($"Result: {result}");
}
```

### 3. Task.WhenAll与Task.WhenAny

```csharp
// 等待所有任务完成
Task<int>[] tasks = {
    Task.Run(() => Calculate(1)),
    Task.Run(() => Calculate(2)),
    Task.Run(() => Calculate(3))
};
int[] results = await Task.WhenAll(tasks);

// 等待任意一个任务完成
Task<int> firstCompleted = await Task.WhenAny(tasks);
```

## 五、Task的异常处理

### 1. 通用异常处理

```csharp
try
{
    await task;
}
catch (Exception ex)
{
    // 处理异常
    Console.WriteLine($"Task failed: {ex.Message}");
}
```

### 2. 任务内部异常处理

```csharp
Task task = Task.Run(() => {
    try
    {
        // 任务代码
    }
    catch (Exception ex)
    {
        // 记录异常
        Console.WriteLine($"Task error: {ex.Message}");
    }
});
```

### 3. 任务异常的传播

- 异常在等待任务时被抛出
- 多个任务中，第一个完成的异常会被捕获

## 六、Task的取消支持

### 1. 使用CancellationToken

```csharp
// 创建取消令牌
var cts = new CancellationTokenSource();
cts.CancelAfter(500); // 500ms后取消

// 启动可取消的任务
Task<int> task = Task.Run(() => {
    // 检查取消请求
    if (cts.Token.IsCancellationRequested)
        throw new OperationCanceledException();
    
    // 任务代码
    return 42;
}, cts.Token);

// 等待任务完成
try
{
    int result = await task;
}
catch (OperationCanceledException)
{
    Console.WriteLine("Task was cancelled");
}
```

### 2. 取消令牌的链式使用

```csharp
var cts = new CancellationTokenSource();
var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(cts.Token, cancellationToken);
Task task = Task.Run(() => {
    // 任务代码
}, linkedCts.Token);
```

## 七、Task的并发控制与最佳实践

### 1. 线程池参数调优

```csharp
// 设置最小线程数减少排队延迟
ThreadPool.SetMinThreads(50, 50);

// 限制最大线程数防止资源耗尽
ThreadPool.SetMaxThreads(200, 200);
```

**建议值**：

- 最小线程数 = CPU核心数×2
- 最大线程数 = CPU核心数×25

### 2. 并发限制控制

#### (1) 使用SemaphoreSlim

```csharp
SemaphoreSlim semaphore = new SemaphoreSlim(3); // 同时执行的Task数量限制为3

for (int i = 0; i < 10; i++)
{
    await semaphore.WaitAsync();
    Task.Run(async () => {
        try
        {
            // 执行异步操作
        }
        finally
        {
            semaphore.Release();
        }
    });
}
```

#### (2) 自定义TaskScheduler

```csharp
// 实现并发限制的TaskScheduler
public class LimitedConcurrencyTaskScheduler : TaskScheduler
{
    private readonly int _maxConcurrency;
    private int _currentConcurrency;
    
    public LimitedConcurrencyTaskScheduler(int maxConcurrency)
    {
        _maxConcurrency = maxConcurrency;
    }
    
    protected override void QueueTask(Task task)
    {
        // 等待直到有空闲线程
        while (_currentConcurrency >= _maxConcurrency)
        {
            Thread.Sleep(10);
        }
        
        _currentConcurrency++;
        base.QueueTask(task);
    }
    
    protected override bool TryExecuteTaskInline(Task task, bool taskWasPreviouslyQueued)
    {
        return false; // 不允许内联执行
    }
    
    protected override void ExecuteTask(Task task)
    {
        try
        {
            base.ExecuteTask(task);
        }
        finally
        {
            _currentConcurrency--;
        }
    }
}

// 使用自定义调度器
var scheduler = new LimitedConcurrencyTaskScheduler(5);
var task = Task.Factory.StartNew(() => { /* 任务代码 */ }, 
                                 CancellationToken.None, 
                                 TaskCreationOptions.None, 
                                 scheduler);
```

### 3. 任务类型区分与优化

- **避免阻塞线程池线程**：异步方法中禁用同步阻塞操作（如`Thread.Sleep`改用`Task.Delay`）
- **计算密集型任务**：使用`Task.Run` + 并发控制
- **I/O密集型任务**：优先使用原生异步API（如`HttpClient`的`GetAsync`方法）
- **长期运行任务**：使用`TaskCreationOptions.LongRunning`，避免使用线程池

## 八、Task的高级用法

### 1. 任务状态管理

```csharp
Console.WriteLine($"Task state: {task.Status}");
Console.WriteLine($"Task is completed: {task.IsCompleted}");
Console.WriteLine($"Task is faulted: {task.IsFaulted}");
Console.WriteLine($"Task is cancelled: {task.IsCanceled}");
```

### 2. 任务并行处理

```csharp
// 并行计算
List<Task<int>> tasks = new List<Task<int>>();
for (int i = 0; i < 10; i++)
{
    int num = i;
    tasks.Add(Task.Run(() => Calculate(num)));
}

int[] results = await Task.WhenAll(tasks);
```

### 3. 批量处理模式

```csharp
// 将大数据集分批次处理（每批100条）
int batchSize = 100;
for (int i = 0; i < totalItems; i += batchSize)
{
    var batch = items.Skip(i).Take(batchSize).ToList();
    await Task.WhenAll(batch.Select(item => ProcessItem(item)));
}
```

### 4. Task.FromResult与已知结果

```csharp
// 已知结果，直接包装为Task
Task<int> task = Task.FromResult(42);
int result = await task; // 不需要等待
```

## 九、性能监控与调试

### 1. 线程池状态监控

```csharp
ThreadPool.GetAvailableThreads(out int workerThreads, out int ioThreads);
Console.WriteLine($"可用工作线程: {workerThreads}, I/O线程: {ioThreads}");
```

### 2. 预警阈值

- 当可用线程数 < 总线程数×20%时，需优化代码
- 避免线程池耗尽导致任务排队

## 十、常见错误与注意事项

1. **避免在等待任务时使用同步阻塞**：

   ```csharp
   // 错误：同步等待阻塞线程池
   var result = task.Result; // 阻塞当前线程
   
   // 正确：使用await（在async方法中）
   var result = await task;
   ```

2. **不要在Task.Run内部使用Thread.Sleep**：

   ```csharp
   // 错误：阻塞线程池线程
   Task.Run(() => Thread.Sleep(1000));
   
   // 正确：使用Task.Delay
   Task.Run(async () => await Task.Delay(1000));
   ```

3. **避免任务创建后忘记启动**：

   ```csharp
   // 错误：创建了任务但没有启动
   var task = new Task(() => { /* 任务代码 */ });
   
   // 正确：使用Start()或Task.Run
   task.Start();
   ```

4. **不要在UI线程中等待任务**：

   ```csharp
   // 错误：在UI线程中等待可能导致界面卡顿
   task.Wait();
   
   // 正确：使用await或在后台线程等待
   await task;
   ```

## 总结

Task是C#中实现异步编程的核心工具，掌握其用法对开发高性能、响应式的应用程序至关重要。关键点总结：

1. **优先使用Task.Run**：简单、高效，适用于大多数场景
2. **区分任务类型**：I/O密集型用原生异步API，计算密集型用Task.Run+并发控制
3. **使用await而非Wait**：避免阻塞线程，保持UI响应性
4. **合理使用并发控制**：通过SemaphoreSlim或自定义TaskScheduler限制并发
5. **正确处理异常和取消**：确保程序健壮性
6. **避免线程池阻塞**：使用Task.Delay代替Thread.Sleep

通过合理使用Task，可以显著提高应用程序的性能和响应能力，使异步编程变得更加简单和高效。

<https://juejin.cn/post/7377626328894013440>

# TaskCompletionSource 全面详解

## 一、基本概念

**TaskCompletionSource** 是 .NET 中用于手动控制 `Task` 完成状态的类。它允许开发者创建一个可以被外部代码控制状态的 `Task`，使得同步操作或外部事件可以被包装成异步操作。

### 核心特性

- **状态控制**：允许手动将 `Task` 状态转换为 `RanToCompletion`、`Faulted` 或 `Canceled`
- **分离关注点**：创建者和使用者可以分离，确保使用者无法直接修改状态
- **线程安全**：所有成员都是线程安全的，可以同时从多个线程使用
- **状态机**：一旦任务进入最终状态（完成、失败、取消），状态无法再改变

## 二、基本用法

### 1. 创建 TaskCompletionSource

```csharp
// 创建一个无泛型的TaskCompletionSource
var tcs = new TaskCompletionSource();

// 创建一个带泛型的TaskCompletionSource
var tcsInt = new TaskCompletionSource<int>();
var tcsBool = new TaskCompletionSource<bool>();
```

### 2. 获取任务对象

```csharp
// 获取由TaskCompletionSource创建的Task
Task task = tcs.Task;
Task<int> taskInt = tcsInt.Task;
Task<bool> taskBool = tcsBool.Task;
```

### 3. 完成任务

```csharp
// 正常完成任务（设置结果）
tcsInt.SetResult(42);
tcsBool.SetResult(true);

// 任务失败（设置异常）
tcs.SetException(new Exception("Something went wrong"));

// 任务取消（设置取消状态）
tcs.SetCanceled();
```

## 三、状态管理与方法详解

### 1. 完成状态转换方法

| 方法 | 作用 | 返回值 | 适用场景 |
|------|------|--------|----------|
| `SetResult(TResult result)` | 将Task设置为成功完成状态 | void | 正常完成任务 |
| `SetException(Exception exception)` | 将Task设置为失败状态 | void | 任务中发生异常 |
| `SetCanceled()` | 将Task设置为取消状态 | void | 任务被取消 |
| `TrySetResult(TResult result)` | 尝试将Task设置为成功完成状态 | bool | 安全设置状态 |
| `TrySetException(Exception exception)` | 尝试将Task设置为失败状态 | bool | 安全设置状态 |
| `TrySetCanceled()` | 尝试将Task设置为取消状态 | bool | 安全设置状态 |
| `TrySetFromTask(Task completedTask)` | 将基础Task转换为与指定completedTask相同的完成状态 | bool | 复制另一个Task的状态 |

### 2. 状态转换原理

TaskCompletionSource 本质上是一个状态机，其状态转换流程如下：

```
Created → WaitingForActivation → RanToCompletion/Faulted/Canceled
```

**关键原则**：一旦任务进入最终状态（RanToCompletion、Faulted、Canceled），就**不能再改变状态**。

## 四、常见错误与解决方案

### 1. 状态异常（InvalidOperationException）

**问题现象**：

```
System.InvalidOperationException: 在已经完成任务后，尝试将任务转换为最终状态。
```

**原因**：多次调用 `SetResult`、`SetException` 或 `SetCanceled` 方法

**代码示例**：

```csharp
public class NavigationService
{
    private TaskCompletionSource<bool> _navigationTaskSource;
    
    public async Task<bool> NavigateAsync()
    {
        _navigationTaskSource = new TaskCompletionSource<bool>();
        // 启动导航操作...
        return await _navigationTaskSource.Task;
    }
    
    // 导航完成回调
    private void OnNavigationCompleted(bool isSuccess)
    {
        if (_navigationTaskSource != null)
        {
            _navigationTaskSource.SetResult(isSuccess); // 第二次调用会抛出异常
        }
    }
}
```

### 2. 解决方案

#### (1) 使用 TrySet 系列方法（推荐）

```csharp
private void OnNavigationCompleted(bool isSuccess)
{
    _navigationTaskSource?.TrySetResult(isSuccess);
}
```

#### (2) 确保只设置一次状态

```csharp
private void OnNavigationCompleted(bool isSuccess)
{
    var tcs = Interlocked.Exchange(ref _navigationTaskSource, null);
    tcs?.TrySetResult(isSuccess);
}
```

#### (3) 使用锁机制（不推荐，可能引起死锁）

```csharp
private readonly object _lock = new object();
private void OnNavigationCompleted(bool isSuccess)
{
    lock (_lock)
    {
        if (_navigationTaskSource != null)
        {
            _navigationTaskSource.SetResult(isSuccess);
            _navigationTaskSource = null;
        }
    }
}
```

## 五、高级用法与最佳实践

### 1. 处理取消操作

```csharp
var cts = new CancellationTokenSource();
var tcs = new TaskCompletionSource<bool>(cts.Token);

// 在某个地方取消任务
cts.Cancel();

// 在需要时设置取消状态
tcs.TrySetCanceled(cts.Token);
```

### 2. 将其他Task的状态传递给TaskCompletionSource

```csharp
var tcs = new TaskCompletionSource<bool>();
var otherTask = SomeLongRunningOperationAsync();

// 当otherTask完成时，将状态传递给tcs
tcs.TrySetFromTask(otherTask);
```

### 3. 实现自定义的异步模式

```csharp
public class AsyncHelper
{
    public static async Task<T> WaitForEvent<T>(Func<T> eventHandler)
    {
        var tcs = new TaskCompletionSource<T>();
        
        // 注册事件处理
        EventHandler<T> handler = (sender, args) => 
        {
            tcs.TrySetResult(args);
        };
        
        // 假设注册事件的方法
        RegisterEvent(handler);
        
        // 等待事件
        return await tcs.Task;
    }
}
```

### 4. 使用TaskCompletionSource扩展异步能力

```csharp
public class AnyCompletionSource<T> : TaskCompletionSource<T>
{
    public void Success(object data)
    {
        TrySetResult((T)data);
    }
    
    public void Error(Exception error)
    {
        TrySetException(error);
    }
    
    public async void WaitResponse(Task<object> task)
    {
        try
        {
            var response = await task;
            if (response != null)
            {
                Success(response);
            }
            else
            {
                Success(default(T));
            }
        }
        catch (Exception e_)
        {
            TrySetException(e_);
        }
    }
    
    public async void SetTimeOut(int timeout, string message)
    {
        try
        {
            await Task.Delay(timeout);
            if (!this.Task.IsCompleted)
                TrySetException(new TimeoutException(message));
        }
        catch
        {
            // 忽略异常
        }
    }
}
```

## 六、与TaskCompletionSource相关的常见错误

### 1. 错误使用TaskContinuationOptions

```csharp
// 错误示例：使用了TaskContinuationOptions
var tcs = new TaskCompletionSource<int>(TaskContinuationOptions.RunContinuationsAsynchronously);

// 正确示例：使用TaskCreationOptions
var tcs = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously);
```

**原因**：TaskContinuationOptions 可以隐式转换为 Object，导致编译器选择错误的构造函数。

### 2. 未处理TaskCompletionSource的释放

```csharp
// 可能导致资源泄漏
public class MyService
{
    private TaskCompletionSource<bool> _tcs;
    
    public void DoSomething()
    {
        _tcs = new TaskCompletionSource<bool>();
        // ...其他操作
    }
    
    public async Task<bool> GetResult()
    {
        return await _tcs.Task;
    }
}
```

**解决方案**：确保在不再需要TaskCompletionSource时，将其置为null或释放相关资源。

## 七、使用场景示例

### 1. 包装同步方法为异步方法

```csharp
public static async Task<int> DoSynchronousOperationAsync()
{
    var tcs = new TaskCompletionSource<int>();
    
    // 启动同步操作
    Task.Run(() =>
    {
        try
        {
            int result = DoSynchronousOperation();
            tcs.SetResult(result);
        }
        catch (Exception ex)
        {
            tcs.SetException(ex);
        }
    });
    
    return await tcs.Task;
}
```

### 2. 实现等待UI事件的异步方法

```csharp
public static async Task<MouseEventArgs> WaitForMouseClickAsync(Control control)
{
    var tcs = new TaskCompletionSource<MouseEventArgs>();
    
    // 注册鼠标点击事件
    control.MouseClick += (sender, e) => 
    {
        tcs.TrySetResult(e);
    };
    
    // 等待事件
    return await tcs.Task;
}
```

### 3. 实现数据补全流程（结合SignalR）

```csharp
public class DataCompleter
{
    private readonly ConcurrentDictionary<string, TaskCompletionSource<bool>> _pendingRequests = new();
    
    public async Task<bool> ProcessDataAsync(string userId, object data)
    {
        // 检查数据是否完整
        if (!IsDataComplete(data))
        {
            // 创建TaskCompletionSource等待用户补充
            var tcs = new TaskCompletionSource<bool>();
            _pendingRequests[userId] = tcs;
            
            // 通知用户补充数据
            await _hubContext.Clients.User(userId).SendAsync("PromptForData");
            
            // 等待用户补充数据
            return await Task.WhenAny(tcs.Task, Task.Delay(300000)); // 5分钟超时
        }
        
        return true;
    }
    
    public void CompleteData(string userId)
    {
        if (_pendingRequests.TryRemove(userId, out var tcs))
        {
            tcs.SetResult(true);
        }
    }
}
```

## 八、最佳实践总结

1. **优先使用TrySet系列方法**：避免因重复设置状态导致的异常

2. **确保状态只设置一次**：使用 `Interlocked.Exchange` 或 `TrySet` 方法确保状态只设置一次

3. **正确使用构造函数**：使用 `TaskCreationOptions` 而不是 `TaskContinuationOptions`

4. **注意线程安全**：TaskCompletionSource 的所有成员都是线程安全的，但需要确保在多线程环境中正确使用

5. **及时清理资源**：在不再需要TaskCompletionSource时，将其置为null

6. **避免在UI线程中等待**：使用 `await` 而不是 `Task.Wait()`，避免UI线程阻塞

7. **考虑超时机制**：使用 `Task.Delay` 实现超时控制

## 九、与TaskCompletionSource相关的注意事项

1. **状态不可逆**：一旦任务进入最终状态，状态无法再改变

2. **任务状态检查**：在设置状态前，可以使用 `Task.Status` 检查任务状态

3. **避免在构造函数中使用**：不要在构造函数中立即调用 `SetResult`，因为可能在任务被使用前就已完成

4. **正确处理取消**：使用 `TrySetCanceled` 而不是 `SetCanceled`，避免状态异常

5. **泛型使用**：在需要泛型时，使用 `TaskCompletionSource<T>` 而不是 `TaskCompletionSource`，以获得类型安全

## 总结

`TaskCompletionSource` 是 .NET 中处理异步编程的有力工具，它允许开发者手动控制 `Task` 的完成状态，从而将同步操作、外部事件和自定义异步模式无缝集成到异步编程模型中。正确使用 `TaskCompletionSource` 可以显著提高代码的灵活性和可维护性，但需要特别注意状态管理，避免因重复设置状态而导致的异常。

通过合理使用 `TrySet` 系列方法、正确处理取消操作、确保状态只设置一次，以及遵循最佳实践，可以充分发挥 `TaskCompletionSource` 的优势，构建出高效、可靠的异步应用程序。
