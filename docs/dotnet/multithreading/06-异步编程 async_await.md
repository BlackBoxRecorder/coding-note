---
title: "异步编程 async/await"
slug: "dotnet/多线程/async-await"
description: "C# 异步编程 async/await 详解，包括异步方法、状态机、ConfigureAwait、异步最佳实践。"
draft: false
---

# 异步编程 async/await

async/await 是 C# 5.0 引入的语法糖，极大简化了异步代码的编写，让异步代码看起来和同步代码一样清晰易读，解决了传统异步编程中"回调地狱"的问题。它已经成为现代.NET应用程序中异步编程的标准方式。

## 异步编程的痛点

在async/await出现之前，编写异步代码非常痛苦：

1. **回调地狱**：多层嵌套的回调函数，代码可读性差，难以维护
2. **异常处理复杂**：回调中的异常难以捕获和处理
3. **流程控制困难**：实现顺序执行、并行执行等流程需要大量复杂的代码
4. **状态管理麻烦**：在多个回调之间传递状态非常繁琐

传统异步代码示例（回调地狱）：

```csharp
public void DownloadDataCallbackHell() {
    // 第一层回调：下载用户信息
    DownloadUserInfoAsync(user => {
        // 第二层回调：下载用户订单
        DownloadOrdersAsync(user.Id, orders => {
            // 第三层回调：下载订单详情
            foreach (var order in orders) {
                DownloadOrderDetailsAsync(order.Id, details => {
                    // 处理数据
                    Console.WriteLine("所有数据下载完成");
                }, error => {
                    Console.WriteLine($"下载订单详情失败: {error.Message}");
                });
            }
        }, error => {
            Console.WriteLine($"下载订单失败: {error.Message}");
        });
    }, error => {
        Console.WriteLine($"下载用户信息失败: {error.Message}");
    });
}
```

使用async/await重构后：

```csharp
public async Task DownloadDataAsync() {
    try {
        var user = await DownloadUserInfoAsync();
        var orders = await DownloadOrdersAsync(user.Id);
        foreach (var order in orders) {
            var details = await DownloadOrderDetailsAsync(order.Id);
            // 处理数据
        }
        Console.WriteLine("所有数据下载完成");
    }
    catch (Exception ex) {
        Console.WriteLine($"下载失败: {ex.Message}");
    }
}
```

代码结构清晰，可读性大幅提升，异常处理也和同步代码一样简单。

## async/await 本质

async/await 是编译器语法糖，编译器会将async方法转换为状态机类，自动处理异步流程。

### 编译器做了什么

1. 将async方法中的代码分割为多个状态片段
2. 每个await点就是一个状态转换点
3. 生成一个状态机类，管理方法的执行状态、局部变量、异常处理等
4. 当await的异步操作完成时，状态机会自动从上次中断的地方继续执行

### 底层原理

async/await 底层基于TPL的Task类实现，实际上是对Task的ContinueWith方法的封装，自动处理任务延续、上下文捕获、异常传播等逻辑。

## 基本用法

### async 修饰符

- 用于修饰方法、lambda表达式或匿名方法，表示这是一个异步方法
- 异步方法会被编译器转换为状态机
- async方法本身不会导致方法异步执行，只是标记这个方法可以使用await关键字

### await 关键字

- 等待一个异步操作完成
- 不会阻塞当前线程，而是将控制权返回给调用者，异步操作完成后自动恢复执行
- 只能在async方法中使用

### 异步方法返回值类型

| 返回值类型 | 适用场景 |
|------------|----------|
| `Task` | 无返回值的异步方法 |
| `Task<TResult>` | 有返回值的异步方法 |
| `void` | 事件处理程序，其他场景不推荐使用 |
| `ValueTask` | 性能敏感场景，异步操作经常同步完成的情况 |
| `ValueTask<TResult>` | 有返回值的高性能异步方法 |

### 示例代码

```csharp
// 无返回值的异步方法
public async Task DoSomethingAsync() {
    Console.WriteLine("开始执行异步操作");
    await Task.Delay(1000); // 模拟异步IO操作
    Console.WriteLine("异步操作执行完成");
}

// 有返回值的异步方法
public async Task<int> CalculateResultAsync() {
    await Task.Delay(1000);
    return 42;
}

// 调用异步方法
public async Task RunAsync() {
    await DoSomethingAsync();
    int result = await CalculateResultAsync();
    Console.WriteLine($"计算结果: {result}");
}
```

## 同步上下文（SynchronizationContext）

同步上下文是决定await之后代码在什么线程上执行的核心机制。

### 常见的同步上下文

1. **UI线程同步上下文**（WPF/WinForm/MAUI/Blazor）：await之后的代码会回到UI线程执行，这样可以直接更新UI界面
2. **ASP.NET Core同步上下文**：ASP.NET Core没有特殊的同步上下文，await之后的代码会在线程池的任意线程上执行
3. **默认同步上下文**（控制台应用、服务等）：和ASP.NET Core一样，没有特殊的同步上下文，await之后的代码在线程池线程上执行

### 同步上下文的行为

当await一个Task时，默认行为是：

1. 捕获当前的SynchronizationContext
2. 异步操作完成后，将await之后的代码Post到捕获的同步上下文执行

这在UI应用中非常有用，可以直接在await之后更新UI，但有时候也会导致性能问题甚至死锁。

## ConfigureAwait 详解

`ConfigureAwait(bool continueOnCapturedContext)` 方法可以配置await之后的代码是否需要回到捕获的同步上下文执行。

### 用法示例

```csharp
// 不需要回到原始上下文，性能更好
public async Task<int> GetDataAsync() {
    //  ConfigureAwait(false) 表示不需要回到捕获的上下文
    var result = await HttpClient.GetFromJsonAsync<int>("api/data").ConfigureAwait(false);
    // 下面的代码会在线程池线程执行，不会回到原始上下文
    return result * 2;
}

// 需要回到原始上下文，比如UI场景
public async void Button_Click(object sender, RoutedEventArgs e) {
    // 这里不能加ConfigureAwait(false)，因为下面要更新UI
    var data = await GetDataAsync();
    // 回到UI线程更新界面
    ResultTextBlock.Text = data.ToString();
}
```

### ConfigureAwait 最佳实践

1. **类库代码中始终使用ConfigureAwait(false)**：类库不需要考虑调用方的上下文，使用ConfigureAwait(false)可以避免不必要的上下文切换，提高性能，同时避免死锁
2. **应用程序代码中根据需要决定**：
   - 如果await之后需要访问UI元素、HttpContext等上下文相关的资源，不要加ConfigureAwait(false)
   - 如果await之后的代码不需要上下文，可以加ConfigureAwait(false)提高性能
3. **ASP.NET Core应用中可以不用**：因为ASP.NET Core没有同步上下文，加不加ConfigureAwait(false)效果一样

## 异步流 IAsyncEnumerable<T>

IAsyncEnumerable<T> 是 C# 8.0 引入的特性，支持异步遍历集合，非常适合处理数据流、分页查询、大文件读取等场景。

### 基本用法

```csharp
// 生成异步流
public async IAsyncEnumerable<int> GenerateNumbersAsync(int count) {
    for (int i = 0; i < count; i++) {
        await Task.Delay(100); // 模拟异步生成数据
        yield return i;
    }
}

// 遍历异步流
public async Task ConsumeAsyncStreamAsync() {
    await foreach (var number in GenerateNumbersAsync(10)) {
        Console.WriteLine($"收到数字: {number}");
    }
    Console.WriteLine("遍历完成");
}
```

### 应用场景：分页查询数据

```csharp
public async IAsyncEnumerable<Order> GetAllOrdersAsync() {
    int pageIndex = 0;
    while (true) {
        // 分页查询订单
        var page = await _repository.GetOrdersAsync(pageIndex, pageSize: 20);
        if (page.Count == 0) break;
        
        foreach (var order in page) {
            yield return order;
        }
        
        pageIndex++;
    }
}

// 使用
public async Task ProcessAllOrdersAsync() {
    await foreach (var order in GetAllOrdersAsync()) {
        // 处理每个订单
        await ProcessOrderAsync(order);
    }
}
```

### 应用场景：异步读取大文件

```csharp
public async IAsyncEnumerable<string> ReadLargeFileAsync(string filePath) {
    using var reader = new StreamReader(filePath);
    string? line;
    while ((line = await reader.ReadLineAsync()) != null) {
        yield return line;
    }
}

// 使用
public async Task ProcessLargeFileAsync(string filePath) {
    await foreach (var line in ReadLargeFileAsync(filePath)) {
        // 逐行处理文件内容
        ProcessLine(line);
    }
}
```

## 异步Dispose IAsyncDisposable

IAsyncDisposable 是 C# 8.0 引入的接口，支持异步释放资源，适用于需要执行异步IO操作的资源释放场景。

### 基本用法

```csharp
// 实现IAsyncDisposable接口
public class AsyncResource : IAsyncDisposable {
    private readonly Stream _stream;

    public AsyncResource(string filePath) {
        _stream = new FileStream(filePath, FileMode.Open);
    }

    // 异步释放方法
    public async ValueTask DisposeAsync() {
        // 异步刷新流
        await _stream.FlushAsync();
        // 同步释放资源
        _stream.Dispose();
        // 抑制终结器
        GC.SuppressFinalize(this);
    }
}

// 使用await using语法
public async Task UseResourceAsync() {
    await using var resource = new AsyncResource("data.txt");
    // 使用资源
    await DoSomethingAsync(resource);
    // 离开作用域时自动调用DisposeAsync
}
```

### 异步释放的适用场景

- 数据库连接：需要异步关闭连接
- 文件流：需要异步刷新和关闭
- 网络连接：需要异步断开连接
- 任何需要执行异步IO操作才能正确释放的资源

## 常见误区和最佳实践

### 1. 避免使用 async void

- async void 方法的异常无法被捕获，会导致进程崩溃
- 只有在事件处理程序中才允许使用async void
- 其他场景都应该返回Task或Task<T>

```csharp
// 不好
public async void BadMethod() {
    await Task.Delay(1000);
    throw new Exception("这个异常无法被捕获，会导致进程崩溃");
}

// 好
public async Task GoodMethod() {
    await Task.Delay(1000);
    throw new Exception("这个异常可以被await捕获");
}
```

### 2. 避免同步等待导致死锁

在有同步上下文的场景（UI线程、旧版ASP.NET）中，同步等待Task容易导致死锁。

**死锁示例：**

```csharp
// 这是UI线程的事件处理方法
public void Button_Click(object sender, RoutedEventArgs e) {
    // 同步等待，会导致死锁！
    var data = GetDataAsync().Result;
    ResultText.Text = data.ToString();
}

public async Task<int> GetDataAsync() {
    await Task.Delay(1000);
    return 42;
}
```

**死锁原因：**

1. UI线程调用GetDataAsync()，执行到await Task.Delay(1000)，捕获UI同步上下文，返回未完成的Task
2. UI线程调用.Result同步等待Task完成，阻塞UI线程
3. 1秒后Task.Delay完成，需要将延续代码Post到UI同步上下文执行，但UI线程被阻塞，无法执行延续代码
4. 形成死锁：Task等待UI线程执行延续，UI线程等待Task完成

**解决方法：**

1. 全程使用await异步等待，不要使用.Result或.Wait()
2. 类库中使用ConfigureAwait(false)，避免捕获同步上下文

```csharp
// 正确做法
public async void Button_Click(object sender, RoutedEventArgs e) {
    var data = await GetDataAsync();
    ResultText.Text = data.ToString();
}

// 类库中加ConfigureAwait(false)
public async Task<int> GetDataAsync() {
    await Task.Delay(1000).ConfigureAwait(false);
    return 42;
}
```

### 3. 使用 ValueTask 优化性能

对于经常同步完成的异步方法，使用ValueTask代替Task可以减少堆分配，提高性能。

适用场景：

- 异步方法经常可以同步返回结果（比如缓存命中）
- 高性能场景，减少GC压力

```csharp
// 不好，每次调用都会分配Task对象
public async Task<string> GetCacheValueAsync(string key) {
    if (_cache.TryGetValue(key, out var value)) {
        return value; // 同步完成，但还是会分配Task对象
    }
    return await LoadFromDatabaseAsync(key);
}

// 好，同步完成时不会分配堆对象
public async ValueTask<string> GetCacheValueAsync(string key) {
    if (_cache.TryGetValue(key, out var value)) {
        return value; // 同步完成，返回已完成的ValueTask，没有堆分配
    }
    return await LoadFromDatabaseAsync(key);
}
```

### 4. 始终使用取消令牌支持取消

长时间运行的异步方法应该支持取消，通过CancellationToken参数实现。

```csharp
public async Task LongRunningOperationAsync(CancellationToken cancellationToken = default) {
    for (int i = 0; i < 100; i++) {
        // 检查是否请求取消
        cancellationToken.ThrowIfCancellationRequested();
        // 执行操作
        await Task.Delay(100, cancellationToken);
    }
}

// 使用
public async Task RunOperationAsync() {
    using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5)); // 5秒后自动取消
    try {
        await LongRunningOperationAsync(cts.Token);
    }
    catch (OperationCanceledException) {
        Console.WriteLine("操作被取消");
    }
}
```

### 5. 正确处理异步异常

await会自动传播异常，并且会保留原始调用栈，和同步代码的异常处理方式一致。

```csharp
public async Task HandleExceptionAsync() {
    try {
        await RiskyOperationAsync();
    }
    catch (InvalidOperationException ex) {
        // 捕获特定类型的异常
        Console.WriteLine($"操作失败: {ex.Message}");
    }
    catch (Exception ex) {
        // 捕获其他异常
        Console.WriteLine($"未知错误: {ex.Message}");
    }
}
```

当等待多个任务时，可以捕获AggregateException：

```csharp
public async Task HandleMultipleExceptionsAsync() {
    var task1 = RiskyOperation1Async();
    var task2 = RiskyOperation2Async();
    var task3 = RiskyOperation3Async();

    try {
        await Task.WhenAll(task1, task2, task3);
    }
    catch (AggregateException ex) {
        // 处理所有异常
        foreach (var innerEx in ex.InnerExceptions) {
            Console.WriteLine($"错误: {innerEx.Message}");
        }
    }
}
```

### 6. 避免过度并行

异步编程很容易写出过度并行的代码，导致系统资源耗尽。

```csharp
// 不好：同时启动1000个HTTP请求，可能导致网络资源耗尽
public async Task BadParallelDownloadAsync(IEnumerable<string> urls) {
    var tasks = urls.Select(url => DownloadAsync(url));
    await Task.WhenAll(tasks);
}

// 好：限制并行度为10
public async Task GoodParallelDownloadAsync(IEnumerable<string> urls) {
    var semaphore = new SemaphoreSlim(10); // 最多10个并发
    var tasks = urls.Select(async url => {
        await semaphore.WaitAsync();
        try {
            return await DownloadAsync(url);
        }
        finally {
            semaphore.Release();
        }
    });
    await Task.WhenAll(tasks);
}
```

## 本章总结

1. async/await 是语法糖，极大简化了异步代码的编写，解决了回调地狱问题
2. 同步上下文决定await之后的代码在什么线程执行，不同应用类型的同步上下文行为不同
3. ConfigureAwait(false) 可以避免回到原始上下文，提高性能，避免死锁，类库中应该始终使用
4. IAsyncEnumerable<T> 支持异步遍历数据流，非常适合分页查询、大文件处理等场景
5. IAsyncDisposable 支持异步释放资源，适用于需要异步IO操作的资源释放
6. 遵循最佳实践：避免async void、避免同步等待、合理使用ValueTask、支持取消、正确处理异常、限制并行度

下一章我们将学习异常处理和取消机制的详细用法。
