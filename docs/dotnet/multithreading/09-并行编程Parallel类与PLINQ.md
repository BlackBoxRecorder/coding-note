---
title: "并行编程Parallel类与PLINQ"
slug: "dotnet/多线程/parallel-programming-plinq"
description: "C# 并行编程，包括 Parallel.For、Parallel.ForEach、PLINQ 并行查询和性能优化。"
draft: false
---

# 并行编程Parallel类与PLINQ

并行编程是利用多核CPU的计算能力，将一个大任务分解为多个小任务，同时在多个CPU核心上执行，从而提高程序的执行效率，减少运行时间。.NET提供了Parallel类和PLINQ（Parallel LINQ）两种高级并行编程模型，让开发者可以非常方便地编写并行代码，不需要手动管理线程。

## 并行编程概述

### 并行编程 vs 多线程 vs 异步编程

| 类型 | 适用场景 | 核心目标 |
|------|----------|----------|
| 并行编程 | CPU密集型任务 | 充分利用多核CPU，提高计算速度 |
| 多线程 | 同时执行多个独立任务 | 提高吞吐量，避免阻塞 |
| 异步编程 | IO密集型任务 | 提高响应性，避免线程阻塞 |

并行编程主要适用于CPU密集型的计算任务，通过将任务分配到多个CPU核心同时执行，来减少总的运行时间。如果任务是IO密集型的，使用异步编程更合适。

### 并行编程的优势

1. **提高性能**：充分利用多核CPU资源，大幅减少CPU密集型任务的运行时间
2. **简化开发**：不需要手动创建和管理线程，框架自动处理线程调度、负载均衡等细节
3. **自动优化**：框架会根据当前系统的CPU负载、核心数等自动调整并行度，达到最优性能
4. **丰富的功能**：支持取消、异常处理、进度报告、并行度控制等高级功能

### 什么时候使用并行编程

- CPU密集型任务，如数学计算、数据处理、图像渲染、加密解密等
- 可以被分解为多个独立子任务的场景
- 任务之间没有依赖或者依赖很少的场景
- 需要处理大量数据，每个数据项的处理逻辑相同的场景

### 什么时候不适合使用并行编程

- IO密集型任务，如文件读写、网络请求、数据库操作等（应该用异步编程）
- 任务之间有强依赖，需要大量同步的场景（锁竞争会抵消并行带来的性能提升）
- 任务本身很小，并行的开销大于收益的场景
- 对执行顺序有严格要求的场景

## 一、Parallel类

Parallel类位于System.Threading.Tasks命名空间，提供了并行执行循环和多个委托的功能，是并行编程最常用的API。

### 1. Parallel.Invoke：并行执行多个委托

Parallel.Invoke可以并行执行多个独立的Action委托，等待所有委托执行完成后返回。

```csharp
public void ParallelInvokeExample() {
    var stopwatch = Stopwatch.StartNew();

    // 串行执行，总耗时约3秒
    // Task1();
    // Task2();
    // Task3();

    // 并行执行，总耗时约1秒
    Parallel.Invoke(
        Task1,
        Task2,
        Task3
    );

    stopwatch.Stop();
    Console.WriteLine($"总耗时: {stopwatch.ElapsedMilliseconds}ms");
}

public void Task1() {
    Thread.Sleep(1000);
    Console.WriteLine("任务1完成");
}

public void Task2() {
    Thread.Sleep(1000);
    Console.WriteLine("任务2完成");
}

public void Task3() {
    Thread.Sleep(1000);
    Console.WriteLine("任务3完成");
}
```

> **注意**：Parallel.Invoke会等待所有任务完成后才返回，如果其中任何一个任务抛出异常，会被包装为AggregateException抛出。

### 2. Parallel.For：并行执行for循环

Parallel.For是并行版本的for循环，会自动将迭代分配到多个线程并行执行。

```csharp
public void ParallelForExample() {
    var stopwatch = Stopwatch.StartNew();

    // 串行计算数组平方和，耗时约1秒
    // long sum = 0;
    // for (int i = 0; i < 100; i++) {
    //     sum += ComputeSquare(i); // ComputeSquare每次耗时10ms
    // }

    // 并行计算数组平方和，8核CPU下耗时约125ms
    long sum = 0;
    Parallel.For(0, 100, i => {
        var square = ComputeSquare(i);
        // 注意：这里sum是共享变量，需要线程安全的原子操作
        Interlocked.Add(ref sum, square);
    });

    stopwatch.Stop();
    Console.WriteLine($"平方和: {sum}");
    Console.WriteLine($"总耗时: {stopwatch.ElapsedMilliseconds}ms");
}

public int ComputeSquare(int x) {
    Thread.Sleep(10); // 模拟计算耗时
    return x * x;
}
```

### 3. Parallel.ForEach：并行执行foreach循环

Parallel.ForEach是并行版本的foreach循环，可以并行处理集合中的每个元素。

```csharp
public void ParallelForEachExample() {
    var images = Directory.GetFiles("images", "*.jpg");
    var stopwatch = Stopwatch.StartNew();

    // 串行处理图片，每张耗时100ms，100张需要10秒
    // foreach (var image in images) {
    //     ProcessImage(image);
    // }

    // 并行处理图片，8核CPU下约1.25秒
    Parallel.ForEach(images, image => {
        ProcessImage(image);
    });

    stopwatch.Stop();
    Console.WriteLine($"处理完成，总耗时: {stopwatch.ElapsedMilliseconds}ms");
}

public void ProcessImage(string imagePath) {
    Thread.Sleep(100); // 模拟图片处理耗时
    Console.WriteLine($"处理完成: {Path.GetFileName(imagePath)}");
}
```

### 4. ParallelOptions：并行选项配置

可以通过ParallelOptions配置并行执行的参数：

```csharp
public void ParallelOptionsExample(CancellationToken cancellationToken) {
    var options = new ParallelOptions {
        // 设置最大并行度，不超过CPU核心数，避免过度并行
        MaxDegreeOfParallelism = Environment.ProcessorCount,
        // 设置取消令牌，支持取消并行操作
        CancellationToken = cancellationToken,
        // 自定义任务调度器
        TaskScheduler = TaskScheduler.Default
    };

    try {
        Parallel.ForEach(GetLargeDataSet(), options, item => {
            ProcessItem(item);
            // 检查取消
            options.CancellationToken.ThrowIfCancellationRequested();
        });
    }
    catch (OperationCanceledException) {
        Console.WriteLine("并行操作已被取消");
    }
    catch (AggregateException ex) {
        Console.WriteLine($"并行操作出错: {ex.Message}");
    }
}
```

#### MaxDegreeOfParallelism最佳实践

- 默认值是-1，表示不限制并行度，框架会自动根据CPU核心数调整
- 对于CPU密集型任务，建议设置为Environment.ProcessorCount（CPU逻辑核心数）
- 对于混合CPU/IO的任务，可以适当调大，但不要超过CPU核心数的2倍
- 不要设置过大的并行度，会导致上下文切换开销增加，反而降低性能

### 5. 并行循环的状态控制

可以通过ParallelLoopState控制并行循环的执行：

```csharp
public void ParallelLoopControlExample() {
    var result = Parallel.For(0, 1000, (i, state) => {
        Console.WriteLine($"处理元素: {i}");

        if (i == 100) {
            // 停止所有循环，不再处理后续元素
            state.Stop();
            // Break()：停止处理当前索引之后的元素，但之前的元素会继续处理
        }

        // 检查是否已经请求停止
        if (state.IsStopped) {
            return;
        }

        ProcessItem(i);
    });

    if (result.IsCompleted) {
        Console.WriteLine("循环正常完成");
    }
    else if (result.LowestBreakIteration.HasValue) {
        Console.WriteLine($"循环在迭代 {result.LowestBreakIteration} 处Break");
    }
    else {
        Console.WriteLine("循环被Stop");
    }
}
```

#### Stop vs Break

- **Stop**：立即停止所有迭代，不管当前处理到什么位置，适用于遇到错误需要立即停止所有处理的场景
- **Break**：停止处理当前索引之后的所有元素，但是小于当前索引的元素会继续处理完毕，适用于需要按顺序处理，遇到某个条件后不需要处理后面元素的场景

### 6. 带本地状态的Parallel.ForEach

对于有线程本地状态的场景，可以使用带本地初始化和最终聚合的重载，避免共享变量的锁竞争：

```csharp
public void ParallelForEachLocalStateExample() {
    var numbers = Enumerable.Range(0, 1000).ToList();
    long totalSum = 0;

    // 带本地状态的并行求和
    Parallel.ForEach<long, long>(
        source: numbers,
        // 每个线程的本地状态初始化函数，每个线程执行一次
        localInit: () => 0,
        // 每个元素的处理函数，返回更新后的本地状态
        body: (item, state, localSum) => {
            localSum += item;
            return localSum;
        },
        // 每个线程处理完成后的聚合函数，将本地状态聚合到全局状态
        localFinally: localSum => {
            Interlocked.Add(ref totalSum, localSum);
        }
    );

    Console.WriteLine($"总和: {totalSum}");
    Console.WriteLine($"预期值: {numbers.Sum()}");
}
```

这种方式每个线程有自己独立的本地sum变量，不需要在每次迭代都加锁，只有在最终聚合的时候才需要一次原子操作，性能比直接在循环中使用Interlocked.Add高很多。

## 二、PLINQ（Parallel LINQ）

PLINQ是LINQ to Objects的并行实现，可以让LINQ查询自动并行执行，几乎不需要修改代码。

### 基本用法

只需要在LINQ查询前调用AsParallel()方法，就可以将普通LINQ查询转为PLINQ查询，自动并行执行：

```csharp
public void PLinqBasicExample() {
    var numbers = Enumerable.Range(1, 1000).ToList();
    var stopwatch = Stopwatch.StartNew();

    // 普通LINQ，串行执行，耗时约10秒
    // var result = numbers.Where(x => IsPrime(x)).ToList();

    // PLINQ，并行执行，8核CPU下约1.25秒
    var result = numbers.AsParallel().Where(x => IsPrime(x)).ToList();

    stopwatch.Stop();
    Console.WriteLine($"质数数量: {result.Count}");
    Console.WriteLine($"总耗时: {stopwatch.ElapsedMilliseconds}ms");
}

// 判断是否为质数，CPU密集型操作
public bool IsPrime(int n) {
    if (n <= 1) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;
    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    Thread.Sleep(10); // 模拟计算耗时
    return true;
}
```

### PLINQ配置选项

PLINQ提供了丰富的配置选项，可以调整查询的行为：

```csharp
public void PLinqOptionsExample(CancellationToken cancellationToken) {
    var numbers = Enumerable.Range(1, 1000).ToList();

    var result = numbers
        .AsParallel()
        // 设置并行度
        .WithDegreeOfParallelism(Environment.ProcessorCount)
        // 支持取消
        .WithCancellation(cancellationToken)
        // 设置合并选项：默认是AutoBuffered，还有NotBuffered和FullyBuffered
        .WithMergeOptions(ParallelMergeOptions.AutoBuffered)
        // 设置执行模式：默认是Default，自动判断是否并行，还有ForceParallelism和DoNotParallel
        .WithExecutionMode(ParallelExecutionMode.ForceParallelism)
        // 保留元素的原始顺序，会有一定性能开销
        .AsOrdered()
        // 查询逻辑
        .Where(x => IsPrime(x))
        .Select(x => x * 2)
        .ToList();
}
```

#### ParallelMergeOptions 合并选项

| 选项 | 说明 | 适用场景 |
|------|------|----------|
| `NotBuffered` | 结果生成后立即返回，不需要缓存 | 流式处理，需要尽快看到结果的场景 |
| `AutoBuffered` | 缓冲区满了之后才返回结果，默认选项 | 平衡性能和响应性的普通场景 |
| `FullyBuffered` | 所有结果都生成完之后才返回 | 需要得到完整结果后再处理的场景，性能最高 |

#### AsOrdered vs AsUnordered

- **AsOrdered()**：保留原始集合的顺序，查询结果和串行执行的顺序一致，但会有一定的性能开销
- **AsUnordered()**：不保留顺序，性能更高，是默认选项，适用于不关心顺序的场景

### ForAll：并行处理结果

如果需要并行处理PLINQ查询的结果，可以使用ForAll方法，比先ToList再Parallel.ForEach性能更高：

```csharp
public void PLinqForAllExample() {
    var numbers = Enumerable.Range(1, 1000).ToList();

    // 并行查询并处理结果
    numbers.AsParallel()
           .Where(x => IsPrime(x))
           .ForAll(prime => {
               Console.WriteLine($"找到质数: {prime}");
               ProcessPrime(prime);
           });
}
```

> **注意**：ForAll不会保留顺序，并且会并行处理每个结果，处理逻辑必须是线程安全的。

## 三、并行编程最佳实践

### 1. 先测量再并行

不要盲目并行，先通过性能测量确认任务确实是CPU密集型，并且并行能带来性能提升。并行有开销，对于执行时间很短的任务，并行的开销可能大于收益。

```csharp
// 不好：循环体太小，并行开销大于收益
Parallel.For(0, 1000, i => {
    sum += i; // 这个操作只有几个时钟周期，并行的开销远大于收益
});
```

### 2. 尽量避免共享状态

共享状态会导致锁竞争，严重影响并行性能，甚至抵消并行带来的提升。尽量让每个任务处理独立的数据，不要访问共享变量。

如果必须使用共享状态，优先使用线程安全集合或者原子操作，避免使用lock。

### 3. 合理设置并行度

不要设置过大的并行度，尤其是CPU密集型任务，并行度超过CPU核心数不会带来性能提升，反而会因为上下文切换降低性能。

建议并行度设置为：

- 纯CPU密集型任务：Environment.ProcessorCount
- 混合CPU/IO任务：Environment.ProcessorCount * 2
- IO密集型任务：不建议用Parallel，用异步编程更合适

### 4. 注意异常处理

并行操作中任何一个任务抛出异常，都会导致整个操作停止，所有异常会被包装为AggregateException抛出，需要正确处理。

```csharp
try {
    Parallel.ForEach(items, item => {
        ProcessItem(item);
    });
}
catch (AggregateException ex) {
    // 处理所有异常
    ex.Handle(innerEx => {
        if (innerEx is InvalidOperationException) {
            Console.WriteLine($"处理失败: {innerEx.Message}");
            return true;
        }
        return false;
    });
}
```

### 5. 支持取消

长时间运行的并行操作应该支持取消，通过ParallelOptions传入CancellationToken。

### 6. 考虑颗粒度

任务的颗粒度要适中：

- 颗粒度太小：并行的调度开销大于任务本身的执行开销，性能反而下降
- 颗粒度太大：负载不均衡，有的线程很快执行完，有的线程还有很多任务，无法充分利用CPU

可以通过分区（Partitioning）来调整颗粒度，PLINQ和Parallel类会自动分区，也可以自定义分区策略。

### 7. 不要在并行循环中使用线程本地存储

Parallel类的线程是从线程池获取的，线程本地存储（ThreadStatic）的状态可能是之前其他任务遗留的，会导致不可预期的问题。如果需要线程本地状态，使用带localInit参数的重载。

### 8. 避免嵌套并行

不要在并行循环内部再调用Parallel方法或者PLINQ，会导致并行度爆炸，大量线程被创建，上下文切换开销剧增，严重影响性能。

```csharp
// 不好：嵌套并行，并行度会相乘，导致大量线程
Parallel.For(0, 10, i => {
    Parallel.For(0, 10, j => {
        // 处理逻辑
    });
});
```

## 常见陷阱

### 1. 误认为并行总是更快

并行有开销，包括线程调度、上下文切换、数据分区、结果合并等，对于小任务或者IO密集型任务，并行可能比串行更慢。

### 2. 线程安全问题

并行循环中的共享变量需要正确同步，否则会出现数据损坏、结果不正确等问题。

### 3. 顺序依赖

如果任务之间有顺序依赖，并行执行会导致结果不正确。PLINQ默认是不保留顺序的，如果需要顺序要显式调用AsOrdered()。

### 4. 死锁

并行操作中使用同步等待（如Task.Wait()、.Result）或者锁不当，可能导致死锁。

### 5. 资源耗尽

并行度设置过高，可能导致系统资源耗尽，比如同时打开太多文件、数据库连接等。

## 本章总结

1. 并行编程适用于CPU密集型任务，可以充分利用多核CPU提高性能，减少运行时间
2. Parallel类提供了Parallel.Invoke、Parallel.For、Parallel.ForEach等方法，方便编写并行循环
3. PLINQ是LINQ的并行实现，只需要调用AsParallel()就可以将普通LINQ查询转为并行查询
4. 并行编程需要注意：合理设置并行度、避免共享状态、正确处理异常、支持取消、选择合适的颗粒度
5. 并行不是银弹，需要先测量确认性能提升再使用，避免盲目并行
6. 避免常见陷阱：嵌套并行、顺序依赖、线程安全问题、死锁等

下一章我们将学习并发模式和最佳实践。
