---
title: "System.IO.Pipelines 高性能 I/O 管道"
description: "C# System.IO.Pipelines 高性能 I/O 管道详解，包括 Pipe、PipeReader、PipeWriter 和缓冲区管理。"
draft: false
---

`System.IO.Pipelines` 是 .NET 中一个专为**高性能 I/O** 设计的库，旨在将复杂的流数据处理（尤其是网络编程）化繁为简。

### 它解决了什么问题？

传统的 `Stream` API 在处理复杂协议时，存在缓冲区管理困难、频繁内存拷贝、背压（Backpressure）控制复杂等问题。Pipelines 通过引入一个 **“生产者-消费者”管道模型**，将这些复杂性内置化，让开发者能专注于业务逻辑。

**📊 Stream vs. Pipelines**

| 特性 | 传统 `Stream` | `System.IO.Pipelines` |
| :--- | :--- | :--- |
| **核心抽象** | 数据流（可以是文件、网络、内存等） | 高性能 I/O 管道，用于解耦读写操作 |
| **缓冲区管理** | 通常需手动分配和管理 `byte[]`，易出错 | 自动管理池化缓冲区，减少内存分配和 GC 压力 |
| **数据拷贝** | 处理数据时往往需要多次拷贝 | 设计上支持**零拷贝**（Zero-copy）操作 |
| **异步处理** | `ReadAsync` / `WriteAsync` 是基础，处理复杂场景代码易膨胀 | 提供统一的异步编程模型，内置背压支持 |
| **数据处理** | 处理单个连续的 `byte[]` 缓冲区 | 通过 `ReadOnlySequence<byte>` 统一处理跨多块内存的数据 |
| **适用场景** | **通用 I/O 操作**，尤其适合文件读写 | **高性能网络编程**、**协议解析**，如 TCP 服务器、HTTP 解析器等 |

### ⚙️ 核心组件

`System.IO.Pipelines` 的核心组件简洁明了：

*   **`Pipe`**: 管道本体，负责协调读写操作并管理内部缓冲区。
*   **`PipeWriter`**: 写端，生产者用于将数据写入管道。
*   **`PipeReader`**: 读端，消费者用于从管道读取数据。

### ✍️ 基本使用方法

**1. 创建与初始化**

```csharp
using System.IO.Pipelines;

// 1. 创建管道
var pipe = new Pipe();

// 2. 获取读写端
PipeWriter writer = pipe.Writer;
PipeReader reader = pipe.Reader;
```

**2. 写入数据 (PipeWriter)**

写入数据是异步操作，主要包含以下步骤：

```csharp
async Task WriteToPipeAsync(PipeWriter writer, string message)
{
    // 1. 向 PipeWriter 申请至少指定大小的内存块
    Memory<byte> memory = writer.GetMemory(Encoding.UTF8.GetByteCount(message));

    // 2. 将数据直接写入申请到的内存块中
    int bytesWritten = Encoding.UTF8.GetBytes(message, memory.Span);
    
    // 3. 告知 PipeWriter 实际写入了多少数据
    writer.Advance(bytesWritten);

    // 4. 刷新管道，使数据对读者可见
    FlushResult result = await writer.FlushAsync();
    if (result.IsCompleted || result.IsCanceled)
    {
        // 处理管道关闭或取消的情况
    }
}
```

**3. 读取数据 (PipeReader)**

读取数据同样是异步操作，并返回一个 `ReadOnlySequence<byte>`，它可能横跨多块内存：

```csharp
async Task ReadFromPipeAsync(PipeReader reader)
{
    while (true)
    {
        // 1. 异步读取数据
        ReadResult result = await reader.ReadAsync();
        ReadOnlySequence<byte> buffer = result.Buffer;

        // 2. 检查管道状态
        if (result.IsCanceled) break;
        if (result.IsCompleted) break;

        // 3. 处理缓冲区中的数据
        // 例如，尝试解析一个完整的数据包（帧）
        if (TryParseMessage(ref buffer, out ReadOnlySequence<byte> message))
        {
            ProcessMessage(message);
        }

        // 4. 通知 PipeReader 已经消费和检查过的数据位置
        reader.AdvanceTo(buffer.Start, buffer.End);
    }
    // 5. 标记读取完成
    await reader.CompleteAsync();
}
```

### 💡 代码示例：一个简单的 TCP 回显服务器

这个例子演示了如何使用 `System.IO.Pipelines` 创建一个 TCP 服务器，接收客户端发送的消息并原样返回。

```csharp
using System.Net;
using System.Net.Sockets;
using System.IO.Pipelines;
using System.Text;
using System.Buffers;

public class TcpEchoServer
{
    private readonly TcpListener _listener;
    private readonly CancellationTokenSource _cts = new();

    public TcpEchoServer(int port) => _listener = new TcpListener(IPAddress.Any, port);

    public async Task StartAsync()
    {
        _listener.Start();
        Console.WriteLine("服务器已启动...");
        try
        {
            while (true)
            {
                var socket = await _listener.AcceptSocketAsync(_cts.Token);
                _ = HandleClientAsync(socket); // 异步处理客户端连接
            }
        }
        catch (OperationCanceledException) { /* 正常的关闭操作 */ }
        finally { _listener.Stop(); }
    }

    public void Stop() => _cts.Cancel();

    private async Task HandleClientAsync(Socket socket)
    {
        Console.WriteLine($"客户端 {socket.RemoteEndPoint} 已连接");
        var pipe = new Pipe();
        Task writing = FillPipeAsync(socket, pipe.Writer);
        Task reading = ReadPipeAsync(socket, pipe.Reader);
        await Task.WhenAll(reading, writing);
        Console.WriteLine($"客户端 {socket.RemoteEndPoint} 已断开");
    }

    private async Task FillPipeAsync(Socket socket, PipeWriter writer)
    {
        const int minimumBufferSize = 512;
        while (true)
        {
            // 1. 从 PipeWriter 获取内存
            Memory<byte> memory = writer.GetMemory(minimumBufferSize);
            try
            {
                // 2. 直接从 Socket 读取数据到 PipeWriter 的内存中
                int bytesRead = await socket.ReceiveAsync(memory, SocketFlags.None);
                if (bytesRead == 0) break; // 客户端关闭连接
                // 3. 告知 PipeWriter 写入了多少数据
                writer.Advance(bytesRead);
            }
            catch (Exception) { break; }
            // 4. 刷新数据，使其对 PipeReader 可见
            FlushResult result = await writer.FlushAsync();
            if (result.IsCompleted) break;
        }
        // 5. 标记写入完成
        await writer.CompleteAsync();
    }

    private async Task ReadPipeAsync(Socket socket, PipeReader reader)
    {
        while (true)
        {
            ReadResult result = await reader.ReadAsync();
            ReadOnlySequence<byte> buffer = result.Buffer;

            try
            {
                if (result.IsCanceled || result.IsCompleted) break;
                if (!buffer.IsEmpty)
                {
                    // 将收到的数据原样发送回客户端
                    await socket.SendAsync(buffer, SocketFlags.None);
                    Console.WriteLine($"回显了 {buffer.Length} 字节");
                }
                // 告知 PipeReader 我们已经消费了整个 buffer
                reader.AdvanceTo(buffer.End);
            }
            catch (Exception) { break; }

            if (result.IsCompleted) break;
        }
        await reader.CompleteAsync();
    }
}
```

### 📈 最佳实践与关键点

*   **线程安全**：`PipeReader` 和 `PipeWriter` **不是线程安全**的。不要在同一端（读或写）上并发调用 API，但读和写可以在不同线程上同时进行。
*   **完成管道**：操作结束后，务必调用 `Complete` (写端) 和 `CompleteAsync` (读端) 来释放资源。
*   **理解 `AdvanceTo` 语义**：务必区分 `consumed` 和 `examined` 参数。`consumed` 表示已完全处理并可以丢弃的数据位置；`examined` 表示已扫描但可能尚未处理完毕的位置。正确使用这两个参数对性能至关重要。
*   **协议解析**：在处理数据包时，若一次 `ReadAsync` 获得的数据不足以构成一个完整数据包，应保留 `Buffer`，在下次循环中继续处理。
*   **处理 `ReadOnlySequence`**：使用 `SequenceReader` 辅助类来高效解析 `ReadOnlySequence<byte>` 中的数据，它简化了读取整数、查找分隔符等操作。

### 🚀 高级模式：`IDuplexPipe`

对于双向通信的场景，可以使用 `IDuplexPipe` 接口。它由 `PipeReader Input` 和 `PipeWriter Output` 两个属性组成，为全双工通信提供了一个完整的抽象。例如，Kestrel 就使用此模式处理 HTTP 请求/响应。

### ⚠️ 注意事项

*   **不适用于文件 I/O**：`System.IO.Pipelines` 专为网络流设计，不适合直接操作文件。对于文件 I/O，应优先考虑 `FileStream`、`MemoryMappedFile` 等原生方案。
*   **调试技巧**：在开发阶段，可使用 `buffer.ToArray()` 快速查看 `ReadOnlySequence<byte>` 的内容，但请避免在生产环境中使用此方法，因为它会产生一次内存拷贝，违背了零拷贝的初衷。

### 💎 总结

`System.IO.Pipelines` 是 .NET 高性能 I/O 的利器，它用“管道”模型将复杂的内存和缓冲区管理内置化。当你面临网络编程、协议解析或任何需要高吞吐量处理数据流的场景时，它会是更强大和高效的选择。

`System.IO.Pipelines` 是 .NET 中一个高性能 I/O 库，旨在彻底解决传统流处理中的缓冲区管理、内存分配和数据解析等复杂问题。它被广泛应用于 Kestrel Web 服务器及各类自定义网络协议解析中。

### ❓ 它解决了什么问题？

传统的 `Stream` 处理方式（例如从 `NetworkStream` 读取数据）存在诸多痛点：

*   **不完整性**：一次 `ReadAsync` 可能只接收到半条消息。
*   **粘包/半包**：一次 `ReadAsync` 可能接收到多条消息，或者一条消息跨越多次读取。
*   **缓冲区管理**：需要手动管理动态扩容、数据拷贝、压缩缓冲区以腾出空间。
*   **内存分配**：高频读取带来的 `byte[]` 分配会加剧 GC 压力。

这些样板代码极其复杂、容易出错且难以维护。`System.IO.Pipelines` 将这些复杂度完全抽象，让开发者能专注于业务协议的解析逻辑。

### 🚰 核心模型：Pipe、PipeReader、PipeWriter

`System.IO.Pipelines` 建立了一个标准的**生产者-消费者**管道模型：

*   **`Pipe`**：管道的核心容器，负责管理内部的缓冲区。它协调了读写两端，内置了背压（Backpressure）机制——当消费者读取速度跟不上时，生产者写入操作会被自然阻塞，无需额外同步。
*   **`PipeWriter`**：管道的写端。数据生产者（如网络接收循环）通过它向管道写入数据。
*   **`PipeReader`**：管道的读端。数据消费者（如协议解析器）通过它从管道读取数据。

> **注意**：`PipeReader` 和 `PipeWriter` 不保证线程安全，避免在多线程中并发访问同一端。

### ✍️ PipeWriter：写入数据

`PipeWriter` 提供了高效的缓冲区写入机制，一般遵循“申请-写入-提交-刷新”的四步法。

```csharp
async Task WriteDataAsync(PipeWriter writer, byte[] data)
{
    // 1. 从池中申请一块可写内存（避免 new byte[] 带来的分配开销）
    Memory<byte> memory = writer.GetMemory(data.Length);

    // 2. 填充数据
    data.CopyTo(memory);

    // 3. 告知 PipeWriter 实际写入了多少字节
    writer.Advance(data.Length);

    // 4. 刷新管道，使数据对 Reader 可见，并等待下游消费
    FlushResult result = await writer.FlushAsync();

    if (result.IsCompleted)
    {
        // 管道已终止，通常意味着 Reader 已调用 Complete()
    }
}
```

### 📖 PipeReader：读取与解析数据

读取端的 `ReadOnlySequence<byte>` 类型是其设计精髓，它可以将物理上不连续的内存块（如池化缓冲区片段）在逻辑上串联成一个连续的字节序列，实现“零拷贝”切片解析。读取的通用流程如下：

```csharp
async Task ReadAndProcessDataAsync(PipeReader reader)
{
    while (true)
    {
        ReadResult result = await reader.ReadAsync();
        ReadOnlySequence<byte> buffer = result.Buffer;

        // 尝试从 buffer 中解析完整的逻辑消息
        SequencePosition consumed = buffer.Start;
        SequencePosition examined = buffer.End;
        
        try
        {
            // 这里放置实际的协议解析逻辑，它会更新 consumed 和 examined 位置
            // 为简化示例，这里假设 ProcessMessages 方法返回 (consumed, examined)
            (consumed, examined) = ProcessMessages(buffer);
        }
        finally
        {
            // 关键步骤：告知 Reader 已处理到 consumed 位置，检查到了 examined 位置
            // Reader 会根据此信息回收已消费的内存，并在下次 ReadAsync 时继续从未检查处读取。
            reader.AdvanceTo(consumed, examined);
        }

        // 检查管道状态
        if (result.IsCompleted)
        {
            // 生产者告知已无数据可写，可退出循环
            break;
        }
    }
    await reader.CompleteAsync(); // 标记读取端完成
}
```

#### 💡 实战示例：TCP 服务器与协议解析

以下演示如何利用 `System.IO.Pipelines` 构建一个能够接收并处理以换行符 `\n` 分隔消息的 TCP 服务器。

**服务端：接收并解析数据**

```csharp
using System.IO.Pipelines;
using System.Net;
using System.Net.Sockets;
using System.Text;

var listenSocket = new Socket(SocketType.Stream, ProtocolType.Tcp);
listenSocket.Bind(new IPEndPoint(IPAddress.Loopback, 5000));
listenSocket.Listen(120);

Console.WriteLine("Server listening on port 5000...");

while (true)
{
    var clientSocket = await listenSocket.AcceptAsync();
    _ = Task.Run(() => HandleClientAsync(clientSocket));
}

static async Task HandleClientAsync(Socket socket)
{
    // 1. 创建管道，获取 Reader 和 Writer
    var pipe = new Pipe();
    
    // 2. 启动数据填充任务 (生产者)
    Task fillTask = FillPipeFromSocketAsync(socket, pipe.Writer);
    
    // 3. 启动数据处理任务 (消费者)
    Task processTask = ProcessMessagesAsync(pipe.Reader);
    
    // 等待两个任务完成 (通常 processTask 会在客户端断开或出错时结束)
    await Task.WhenAll(fillTask, processTask);
    Console.WriteLine("Client disconnected.");
}

// 生产者：从 Socket 接收数据并写入管道
static async Task FillPipeFromSocketAsync(Socket socket, PipeWriter writer)
{
    const int minimumBufferSize = 512;
    
    while (true)
    {
        try
        {
            // 1. 申请内存
            Memory<byte> memory = writer.GetMemory(minimumBufferSize);
            
            // 2. 直接从 Socket 将数据接收到管道内存中
            int bytesRead = await socket.ReceiveAsync(memory, SocketFlags.None);
            if (bytesRead == 0)
            {
                break; // 连接关闭
            }
            
            // 3. 告知写入器实际写入了多少数据
            writer.Advance(bytesRead);
        }
        catch (Exception)
        {
            break;
        }

        // 4. 刷新，让数据可被读取
        FlushResult result = await writer.FlushAsync();
        if (result.IsCompleted)
        {
            break;
        }
    }
    
    // 5. 标记写入完成
    await writer.CompleteAsync();
}

// 消费者：从管道读取并解析以 '\n' 分隔的行消息
static async Task ProcessMessagesAsync(PipeReader reader)
{
    while (true)
    {
        ReadResult result = await reader.ReadAsync();
        ReadOnlySequence<byte> buffer = result.Buffer;
        
        while (TryReadLine(ref buffer, out ReadOnlySequence<byte> line))
        {
            // 处理单条消息 (这里简单打印)
            string message = Encoding.UTF8.GetString(line);
            Console.WriteLine($"Received: {message.Trim()}");
        }
        
        // 告知 PipeReader 已处理的数据位置和已检查的位置
        reader.AdvanceTo(buffer.Start, buffer.End);
        
        // 如果生产者已完成并且缓冲区为空，则退出
        if (result.IsCompleted)
        {
            break;
        }
    }
    
    await reader.CompleteAsync();
}

// 辅助方法：在 ReadOnlySequence 中查找行，并更新缓冲区位置
static bool TryReadLine(ref ReadOnlySequence<byte> buffer, out ReadOnlySequence<byte> line)
{
    // 查找换行符位置
    SequencePosition? position = buffer.PositionOf((byte)'\n');

    if (position == null)
    {
        line = default;
        return false; // 未找到完整行
    }
    
    // 切割出完整的一行
    line = buffer.Slice(0, position.Value);
    // 更新剩余缓冲区，跳过已处理的行 (包括 '\n')
    buffer = buffer.Slice(buffer.GetPosition(1, position.Value));
    return true;
}
```

**客户端：发送测试数据**

```csharp
using System.Net;
using System.Net.Sockets;
using System.Text;

var client = new TcpClient();
await client.ConnectAsync(IPAddress.Loopback, 5000);
var stream = client.GetStream();

// 模拟发送多条消息，甚至故意拆分消息
string[] messages = { "Hello\n", "This is a test\n" };
foreach (var msg in messages)
{
    await stream.WriteAsync(Encoding.UTF8.GetBytes(msg));
    await Task.Delay(100);
}

// 模拟发送一个粘包消息 ("Msg1\nMsg2\n") 和一个半包消息 ("Part1...")
await stream.WriteAsync(Encoding.UTF8.GetBytes("Msg1\nMsg2\n"));
await Task.Delay(50);
await stream.WriteAsync(Encoding.UTF8.GetBytes("Part1"));
await Task.Delay(50);
await stream.WriteAsync(Encoding.UTF8.GetBytes("Rest of Part1\n"));
await Task.Delay(1000);

Console.WriteLine("Client finished sending.");
```

#### 💡 实战示例：编写自定义二进制协议解析器

对于二进制协议（如固定头+负载），解析逻辑同样简洁。

```csharp
// 假设协议格式：[int32 消息长度][byte[] 负载数据]
static bool TryParseBinaryMessage(ref ReadOnlySequence<byte> buffer, out ReadOnlySequence<byte> payload)
{
    payload = default;
    
    // 1. 至少需要4字节来确定消息长度
    if (buffer.Length < 4)
        return false;

    // 2. 读取前4个字节 (大端序) 来获取负载长度
    Span<byte> lengthBytes = stackalloc byte[4];
    buffer.Slice(0, 4).CopyTo(lengthBytes);
    // 注意：如果网络字节序是大端，需要反转；为简化示例，假设主机序是小端
    int payloadLength = BitConverter.ToInt32(lengthBytes);
    
    int totalMessageLength = 4 + payloadLength;
    
    // 3. 检查缓冲区是否包含完整的消息 (头 + 负载)
    if (buffer.Length < totalMessageLength)
        return false;
    
    // 4. 切割出负载部分
    payload = buffer.Slice(4, payloadLength);
    
    // 5. 更新剩余缓冲区 (跳过已处理的消息)
    buffer = buffer.Slice(totalMessageLength);
    return true;
}
```

### 🎯 核心优化机制

*   **零拷贝**：`ReadOnlySequence<T>` 允许在多个内存段上直接切片，避免将数据复制到一个连续的 `byte[]` 中，极大地减少了内存分配与复制开销。
*   **对象池复用**：`Pipe` 内部默认使用 `ArrayPool<byte>.Shared` 来租用缓冲区，有效降低 GC 压力。对于小消息场景，可通过 `PipeOptions.MinimumSegmentSize` 调小段大小来减少内存浪费。
*   **背压控制 (Backpressure)**：`Pipe` 内部有大小限制。当管道满时，`FlushAsync` 将返回一个未完成的 `ValueTask`，从而自然暂停生产者，防止消费者过载或内存溢出。
*   **精准的状态管理**：`AdvanceTo(consumed, examined)` 的语义非常明确。`consumed` 表示已成功处理的数据量，这部分内存可以被回收；`examined` 表示已扫描过的数据量，即使未构成完整消息，也能指导下次读取的起始位置。

### ⚠️ 常见注意事项

*   **切勿在循环内高频 `GetMemory`**：每次 `GetMemory` 都可能导致一次新的缓冲区租用和链式拼接。尽量在循环外获取一次较大的内存块，或在循环内通过 `writer.WriteAsync(ReadOnlySequence<byte>)` 批量写入多个小数据块。
*   **务必调用 `Advance` 和 `AdvanceTo`**：`Advance` 和 `AdvanceTo` 是数据可见性及内存回收的关键。忘记调用会导致数据丢失或内存泄漏。
*   **务必配对调用 `Complete/CompleteAsync`**：在读写完成后，调用 `Complete`/`CompleteAsync` 是向管道对端发出终止信号的标准方式，否则可能导致资源无法释放。
*   **仅调试时使用 `ToArray()`**：`result.Buffer.ToArray()` 会复制整个 `ReadOnlySequence<byte>`，将造成大量 GC 分配，生产环境绝对禁用。
*   **避免错误使用场景**：`System.IO.Pipelines` 为网络流和协议解析而设计，直接将其用于常规磁盘文件 I/O 不仅没有性能优势，反而会引入不必要的开销。

