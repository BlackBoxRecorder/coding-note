---
title: "任务并行库(TPL)基础"
slug: "dotnet/多线程/task-parallel-library-basics"
description: "C# 任务并行库（TPL）基础，包括 Task、Task<TResult>、任务组合、延续和异常处理。"
draft: false
---

# 任务并行库(TPL)基础

任务并行库（Task Parallel Library, TPL）是 .NET Framework 4.0 引入的并行编程模型，它提供了一套高级API，让开发者可以更简单、高效地编写并行和异步代码。TPL是.NET异步编程的核心基础，async/await语法底层就是基于TPL实现的。

## TPL 概述

TPL的核心优势：

1. **更高的抽象级别**：开发者不需要直接管理线程，只需要关注任务本身
2. **更高的性能**：TPL底层基于线程池实现，自动优化线程调度，支持工作窃取，减少上下文切换开销
3. **更丰富的功能**：支持任务组合、取消、异常处理、延续、父子任务等高级功能
4. **更好的可组合性**：任务可以轻松组合、链式调用，实现复杂的异步流程
5. **统一的编程模型**：无论是CPU密集型还是IO密集型任务，都可以使用相同的编程模型

## Task 与 Thread 的区别

| 特性 | Task | Thread |
|------|------|--------|
| 抽象级别 | 高级抽象，代表一个异步操作 | 低级抽象，代表操作系统线程 |
| 资源开销 | 轻量级，复用线程池线程 | 重量级，每个线程需要独立栈空间等资源 |
| 调度 | 由任务调度器调度，可以自定义调度策略 | 由操作系统调度，优先级调整有限 |
| 组合性 | 支持组合、延续、父子任务等 | 不支持，需要手动实现线程协作 |
| 异常处理 | 支持异常捕获和传播，聚合异常处理 | 未处理异常会导致进程崩溃 |
| 取消支持 | 内置支持取消令牌 | 没有内置取消机制，需要手动实现 |
| 返回值 | 支持返回值 | 不支持返回值，需要通过共享变量传递 |

## Task 基础用法

### Task 类的核心属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `Id` | `int` | 任务的唯一ID |
| `Status` | `TaskStatus` | 任务当前状态 |
| `IsCompleted` | `bool` | 任务是否已完成（成功/失败/取消） |
| `IsSuccessfullyCompleted` | `bool` | 任务是否成功完成 |
| `IsFaulted` | `bool` | 任务是否因异常失败 |
| `IsCanceled` | `bool` | 任务是否被取消 |
| `Exception` | `AggregateException` | 任务执行过程中抛出的异常 |
| `AsyncState` | `object?` | 任务关联的状态对象 |

### TaskStatus 枚举

| 状态 | 说明 |
|------|------|
| `Created` | 任务已创建，还未调度 |
| `WaitingToRun` | 任务已调度，等待执行 |
| `Running` | 任务正在执行 |
| `WaitingForChildrenToComplete` | 任务已完成，等待子任务完成 |
| `RanToCompletion` | 任务成功完成 |
| `Faulted` | 任务执行过程中抛出未处理异常 |
| `Canceled` | 任务被取消 |

## Task 创建方式

### 1. Task.Run（推荐）

`Task.Run` 是最常用的创建任务的方式，会将任务提交到线程池队列执行：

```csharp
public class TaskRunExample {
    public static async Task RunAsync() {
        // 创建无返回值的Task
        Task task1 = Task.Run(() => {
            Console.WriteLine($"任务1在线程{Thread.CurrentThread.ManagedThreadId}执行");
            Thread.Sleep(1000);
            Console.WriteLine("任务1执行完成");
        });

        // 创建有返回值的Task<TResult>
        Task<int> task2 = Task.Run(() => {
            Console.WriteLine($"任务2在线程{Thread.CurrentThread.ManagedThreadId}执行");
            Thread.Sleep(1000);
            return 42;
        });

        // 等待任务完成并获取返回值
        int result = await task2;
        Console.WriteLine($"任务2返回结果: {result}");

        await task1;
    }
}
```

### 2. new Task + Start

手动创建任务，然后显式启动：

```csharp
public class NewTaskExample {
    public static void Run() {
        var task = new Task(() => {
            Console.WriteLine("任务执行");
        });

        Console.WriteLine($"任务创建后状态: {task.Status}"); // Created

        task.Start(); // 启动任务，提交到线程池

        Console.WriteLine($"任务启动后状态: {task.Status}"); // WaitingToRun

        task.Wait(); // 等待任务完成
    }
}
```

> **注意**：使用 `new Task` 创建的任务处于 `Created` 状态，必须调用 `Start()` 方法才会被调度执行。

### 3. Task.Factory.StartNew

提供更多的配置选项：

```csharp
public class FactoryStartNewExample {
    public static void Run() {
        // 长时间运行的任务，会创建新的线程而不是使用线程池线程
        var longRunningTask = Task.Factory.StartNew(() => {
            Console.WriteLine("长时间运行任务开始执行");
            Thread.Sleep(TimeSpan.FromSeconds(10));
            Console.WriteLine("长时间运行任务执行完成");
        }, TaskCreationOptions.LongRunning);

        longRunningTask.Wait();
    }
}
```

### 4. Task.FromResult

返回已经完成的任务，用于同步方法返回Task类型：

```csharp
public class FromResultExample {
    public static Task<int> GetResultAsync() {
        // 同步计算结果，返回已完成的Task
        int result = 42;
        return Task.FromResult(result);
    }

    public static async Task RunAsync() {
        int result = await GetResultAsync();
        Console.WriteLine($"结果: {result}");
    }
}
```

### 5. Task.CompletedTask

返回已经完成的无返回值任务：

```csharp
public class CompletedTaskExample {
    public static Task DoSomethingAsync() {
        // 没有异步操作，直接返回已完成的Task
        Console.WriteLine("同步执行操作");
        return Task.CompletedTask;
    }
}
```

## 父子任务

Task支持父子任务结构，子任务依赖于父任务。

### 附加子任务

附加子任务必须等待所有子任务完成后，父任务才会完成：

```csharp
public class AttachedChildTaskExample {
    public static async Task RunAsync() {
        var parentTask = Task.Factory.StartNew(() => {
            Console.WriteLine("父任务开始执行");

            // 创建附加子任务，必须使用TaskCreationOptions.AttachedToParent
            var childTask1 = Task.Factory.StartNew(() => {
                Console.WriteLine("子任务1开始执行");
                Thread.Sleep(1000);
                Console.WriteLine("子任务1执行完成");
            }, TaskCreationOptions.AttachedToParent);

            var childTask2 = Task.Factory.StartNew(() => {
                Console.WriteLine("子任务2开始执行");
                Thread.Sleep(2000);
                Console.WriteLine("子任务2执行完成");
            }, TaskCreationOptions.AttachedToParent);

            Console.WriteLine("父任务执行完成，等待子任务");
        });

        // 父任务会等待所有附加子任务完成后才会进入Completed状态
        await parentTask;
        Console.WriteLine("父任务和所有子任务都已完成");
    }
}
```

### 分离子任务

分离子任务和父任务是独立的，父任务不会等待子任务完成：

```csharp
public class DetachedChildTaskExample {
    public static async Task RunAsync() {
        var parentTask = Task.Run(() => {
            Console.WriteLine("父任务开始执行");

            // 默认创建的子任务是分离的，父任务不会等待
            var childTask = Task.Run(() => {
                Console.WriteLine("子任务开始执行");
                Thread.Sleep(2000);
                Console.WriteLine("子任务执行完成");
            });

            Console.WriteLine("父任务执行完成");
        });

        await parentTask;
        Console.WriteLine("父任务已完成，子任务可能还在执行");

        // 等待子任务完成
        await Task.Delay(2500);
    }
}
```

## 任务延续（ContinueWith）

`ContinueWith` 方法可以指定一个任务完成后要执行的后续操作，实现任务链式调用。

### 基本用法

```csharp
public class ContinueWithExample {
    public static async Task RunAsync() {
        var firstTask = Task.Run(() => {
            Console.WriteLine("第一步操作");
            return 42;
        });

        // 第一步完成后执行第二步
        var secondTask = firstTask.ContinueWith(prevTask => {
            Console.WriteLine($"第一步执行完成，结果: {prevTask.Result}");
            return prevTask.Result * 2;
        });

        // 第二步完成后执行第三步
        var thirdTask = secondTask.ContinueWith(prevTask => {
            Console.WriteLine($"第二步执行完成，结果: {prevTask.Result}");
            Console.WriteLine("所有操作完成");
        });

        await thirdTask;
    }
}
```

### 仅在特定状态下执行延续

可以通过 `TaskContinuationOptions` 指定延续任务在什么情况下执行：

```csharp
public class ContinueWithOptionsExample {
    public static async Task RunAsync() {
        var task = Task.Run(() => {
            Console.WriteLine("执行任务");
            throw new InvalidOperationException("任务执行失败");
        });

        // 任务成功完成时执行
        var successContinuation = task.ContinueWith(prevTask => {
            Console.WriteLine("任务执行成功");
        }, TaskContinuationOptions.OnlyOnRanToCompletion);

        // 任务失败时执行
        var faultedContinuation = task.ContinueWith(prevTask => {
            Console.WriteLine($"任务执行失败: {prevTask.Exception?.InnerException?.Message}");
        }, TaskContinuationOptions.OnlyOnFaulted);

        // 任务被取消时执行
        var canceledContinuation = task.ContinueWith(prevTask => {
            Console.WriteLine("任务被取消");
        }, TaskContinuationOptions.OnlyOnCanceled);

        await Task.WhenAll(successContinuation, faultedContinuation, canceledContinuation);
    }
}
```

### 常用的 TaskContinuationOptions

| 选项 | 说明 |
|------|------|
| `None` | 默认，延续任务总是执行 |
| `OnlyOnRanToCompletion` | 仅在前一个任务成功完成时执行 |
| `OnlyOnFaulted` | 仅在前一个任务失败时执行 |
| `OnlyOnCanceled` | 仅在前一个任务被取消时执行 |
| `NotOnRanToCompletion` | 前一个任务不成功完成时执行 |
| `NotOnFaulted` | 前一个任务不失败时执行 |
| `NotOnCanceled` | 前一个任务不被取消时执行 |
| `ExecuteSynchronously` | 同步执行延续任务，在前一个任务的同一个线程上执行 |
| `AttachedToParent` | 将延续任务作为当前任务的附加子任务 |
| `LongRunning` | 提示调度器这是一个长时间运行的任务 |

## TaskCompletionSource

`TaskCompletionSource<TResult>` 允许手动控制任务的完成状态，常用于将回调式API封装为返回Task的API。

### 基本用法

```csharp
public class TaskCompletionSourceExample {
    // 模拟传统回调式API
    public static void DownloadAsync(string url, Action<string> onSuccess, Action<Exception> onError) {
        // 模拟异步下载
        Task.Run(() => {
            try {
                Thread.Sleep(1000); // 模拟下载耗时
                onSuccess($"Downloaded content from {url}");
            }
            catch (Exception ex) {
                onError(ex);
            }
        });
    }

    // 封装为返回Task的API
    public static Task<string> DownloadTaskAsync(string url) {
        var tcs = new TaskCompletionSource<string>();

        DownloadAsync(url, 
            result => tcs.SetResult(result), // 成功时设置结果
            error => tcs.SetException(error) // 失败时设置异常
        );

        return tcs.Task; // 返回关联的Task
    }

    public static async Task RunAsync() {
        try {
            string result = await DownloadTaskAsync("https://example.com");
            Console.WriteLine(result);
        }
        catch (Exception ex) {
            Console.WriteLine($"下载失败: {ex.Message}");
        }
    }
}
```

### 其他常用方法

| 方法 | 说明 |
|------|------|
| `SetResult(TResult result)` | 设置任务成功完成 |
| `SetException(Exception exception)` | 设置任务失败 |
| `SetCanceled()` | 设置任务被取消 |
| `TrySetResult` | 尝试设置结果，不会抛出异常如果任务已完成 |
| `TrySetException` | 尝试设置异常 |
| `TrySetCanceled` | 尝试取消任务 |

## 任务调度器（TaskScheduler）

任务调度器负责安排Task的执行，.NET提供了两种默认的调度器：

1. **线程池调度器（ThreadPoolTaskScheduler）**：默认调度器，将任务提交到线程池执行
2. **同步上下文调度器（SynchronizationContextTaskScheduler）**：将任务调度到特定的同步上下文执行，如UI线程

### 获取当前调度器

```csharp
var currentScheduler = TaskScheduler.Current;
var defaultScheduler = TaskScheduler.Default;
```

### 自定义任务调度器

可以继承 `TaskScheduler` 类实现自定义调度逻辑，比如限制并发数、按优先级调度等。

### 在指定调度器上执行任务

```csharp
public class CustomSchedulerExample {
    public static void Run() {
        // 获取UI线程的同步上下文调度器（WPF/WinForm/Blazor等场景）
        var uiScheduler = TaskScheduler.FromCurrentSynchronizationContext();

        // 在后台线程执行
        Task.Run(() => {
            Console.WriteLine("后台线程执行耗时操作");
            Thread.Sleep(1000);
            var result = 42;

            // 回到UI线程更新界面
            Task.Factory.StartNew(() => {
                Console.WriteLine($"更新UI: {result}");
            }, CancellationToken.None, TaskCreationOptions.None, uiScheduler);
        });
    }
}
```

## 任务等待

### 同步等待

```csharp
// 等待单个任务完成
task.Wait();

// 等待所有任务完成
Task.WaitAll(task1, task2, task3);

// 等待任意一个任务完成
Task.WaitAny(task1, task2, task3);
```

### 异步等待（推荐）

```csharp
// 等待单个任务完成
await task;

// 等待所有任务完成
await Task.WhenAll(task1, task2, task3);

// 等待任意一个任务完成
await Task.WhenAny(task1, task2, task3);
```

> **警告**：避免在UI线程或ASP.NET请求线程中使用同步等待（Wait()、Result），可能会导致死锁。优先使用await异步等待。

## TaskCreationOptions 枚举

| 选项 | 说明 |
|------|------|
| `None` | 默认行为 |
| `AttachedToParent` | 任务作为父任务的附加子任务 |
| `DetachedFromParent` | 任务作为父任务的分离子任务（默认） |
| `LongRunning` | 提示调度器这是一个长时间运行的任务，会创建单独的线程执行而不是使用线程池 |
| `PreferFairness` | 提示调度器按任务提交顺序执行，先进先出 |
| `RunContinuationsAsynchronously` | 强制延续任务异步执行 |

## 本章总结

1. TPL提供了比Thread/ThreadPool更高级的抽象，功能更丰富，使用更简单
2. Task支持状态管理、取消、异常处理、延续、父子任务等高级功能
3. 推荐使用Task.Run创建任务，只有需要特殊配置时才使用Task.Factory.StartNew或new Task
4. TaskCompletionSource可以将回调式API封装为返回Task的异步API
5. 任务调度器负责任务的调度，可以自定义调度器实现特殊的调度需求
6. 优先使用await异步等待任务完成，避免同步等待导致的死锁问题

下一章我们将学习async/await异步编程的原理和用法。
