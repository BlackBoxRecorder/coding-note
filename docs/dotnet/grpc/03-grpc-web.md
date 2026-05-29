---
title: "gRPC-Web 在 .NET 10 中的实现与使用"
description: "gRPC-Web 在 .NET 10 中的实现与使用，包括浏览器端 gRPC 调用和 Envoy 代理配置。"
slug: "dotnet/grpc/grpc-web"
draft: false
---

# gRPC-Web 在 .NET 10 中的实现与使用

## 概述

标准 gRPC 基于 HTTP/2 协议，但是浏览器 API 无法直接提供 HTTP/2 所需的底层控制，因此无法直接调用 gRPC 服务。gRPC-Web 是 gRPC 的浏览器兼容版本，允许浏览器端 JavaScript/TypeScript 应用直接调用 gRPC 服务，无需使用代理服务器（.NET 10 原生支持）。

## gRPC-Web 工作原理

gRPC-Web 对 gRPC 协议进行了适配，使其可以在浏览器环境中运行：

1. 使用 HTTP/1.1 或 HTTP/2 传输
2. 请求/响应使用 application/grpc-web 格式
3. 支持一元调用和服务端流调用（客户端流和双向流需要额外的 HTTP/2 支持）
4. .NET 10 中间件可以自动处理 gRPC-Web 请求，无需额外的 Envoy 代理

## 服务端配置

### 1. 创建 gRPC-Web 项目

使用模板直接创建支持 gRPC-Web 的项目：

```bash
dotnet new grpcweb -n GrpcWebDemo
```

### 2. 手动添加 gRPC-Web 支持到现有项目

如果已有 gRPC 服务，可以手动添加 gRPC-Web 支持：

1. 安装 NuGet 包：

```bash
dotnet add package Grpc.AspNetCore.Web
```

1. 配置 Program.cs：

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddGrpc();

// 配置 CORS（允许浏览器跨域访问）
builder.Services.AddCors(o => o.AddPolicy("AllowAll", policy =>
{
    policy.AllowAnyOrigin()
          .AllowAnyMethod()
          .AllowAnyHeader()
          .WithExposedHeaders("Grpc-Status", "Grpc-Message", "Grpc-Encoding", "Grpc-Accept-Encoding");
}));

var app = builder.Build();

// 启用 CORS（必须在 gRPC-Web 中间件之前）
app.UseCors("AllowAll");

// 启用 gRPC-Web 中间件
app.UseGrpcWeb();

// 映射 gRPC 服务，启用 gRPC-Web 支持
app.MapGrpcService<GreeterService>().EnableGrpcWeb();

app.Run();
```

## 客户端实现

### 1. 使用 JavaScript 客户端

#### 安装依赖

```bash
npm install @grpc/grpc-js @grpc/proto-loader google-protobuf grpc-web
```

#### 生成客户端代码

使用 protoc 生成 JavaScript 客户端代码：

```bash
protoc -I=. ./protos/greet.proto \
  --js_out=import_style=commonjs:./client \
  --grpc-web_out=import_style=commonjs,mode=grpcwebtext:./client
```

#### 客户端调用示例

```javascript
const { GreeterClient } = require('./client/greet_grpc_web_pb.js');
const { HelloRequest } = require('./client/greet_pb.js');

// 创建客户端
const client = new GreeterClient('https://localhost:5001');

// 构建请求
const request = new HelloRequest();
request.setName('Browser User');

// 调用服务方法
client.sayHello(request, {}, (err, response) => {
  if (err) {
    console.error('调用失败:', err.message);
    return;
  }
  console.log('响应:', response.getMessage());
});
```

### 2. 使用 TypeScript 客户端

#### 生成 TypeScript 代码

```bash
protoc -I=. ./protos/greet.proto \
  --js_out=import_style=commonjs,binary:./client \
  --grpc-web_out=import_style=typescript,mode=grpcwebtext:./client
```

#### TypeScript 调用示例

```typescript
import { GreeterClient } from './client/GreetServiceClientPb';
import { HelloRequest } from './client/greet_pb';

const client = new GreeterClient('https://localhost:5001');

const request = new HelloRequest();
request.setName('TypeScript User');

client.sayHello(request, {}, (err, response) => {
  if (err) {
    console.error('调用失败:', err.message);
    return;
  }
  console.log('响应:', response.getMessage());
});
```

### 3. 使用 Blazor WebAssembly 客户端

Blazor WebAssembly 原生支持 gRPC-Web 调用：

1. 安装 NuGet 包：

```bash
dotnet add package Grpc.Net.Client.Web
```

1. 配置客户端：

```csharp
// Program.cs
using Grpc.Net.Client;
using Grpc.Net.Client.Web;

var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");

// 配置 gRPC-Web 客户端
builder.Services.AddScoped(services =>
{
    var httpClient = new HttpClient(new GrpcWebHandler(GrpcWebMode.GrpcWeb, new HttpClientHandler()));
    var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions { HttpClient = httpClient });
    return new Greeter.GreeterClient(channel);
});

await builder.Build().RunAsync();
```

1. 在组件中使用：

```csharp
@inject Greeter.GreeterClient GreeterClient

@code {
    private string? Message;

    protected override async Task OnInitializedAsync()
    {
        var response = await GreeterClient.SayHelloAsync(new HelloRequest { Name = "Blazor User" });
        Message = response.Message;
    }
}
```

## 流调用支持

### 服务端流调用示例

gRPC-Web 支持服务端流调用：

#### 服务端定义

```proto
service StreamService {
  rpc ServerStreaming (StreamRequest) returns (stream StreamResponse);
}
```

#### 客户端调用（JavaScript）

```javascript
const stream = client.serverStreaming(request, {});

stream.on('data', (response) => {
  console.log('收到响应:', response.getMessage());
});

stream.on('status', (status) => {
  console.log('调用状态:', status.code, status.details);
});

stream.on('end', () => {
  console.log('调用结束');
});
```

### 客户端流和双向流

客户端流和双向流调用需要浏览器和服务器都支持 HTTP/2，目前大部分现代浏览器都已经支持，但需要注意：

- 必须使用 HTTPS（localhost 除外）
- 服务端必须配置 HTTP/2 支持
- 使用 `mode=grpcweb` 而不是 `grpcwebtext`

## CORS 配置详解

浏览器调用 gRPC-Web 服务需要正确配置 CORS：

```csharp
builder.Services.AddCors(o => o.AddPolicy("GrpcWebCors", policy =>
{
    // 允许的前端地址，生产环境不要用 AllowAnyOrigin
    policy.WithOrigins("https://localhost:5173", "https://your-app.com")
          // 允许的 HTTP 方法
          .WithMethods("POST", "OPTIONS")
          // 允许的请求头
          .WithHeaders("Content-Type", "Grpc-Timeout", "Grpc-Metadata-*")
          // 暴露的响应头，必须包含这些 gRPC 相关头
          .WithExposedHeaders("Grpc-Status", "Grpc-Message", "Grpc-Encoding", 
                              "Grpc-Accept-Encoding", "Grpc-Status-Details-Bin")
          // 预检请求缓存时间
          .SetPreflightMaxAge(TimeSpan.FromHours(24));
}));
```

## gRPC-Web 模式

gRPC-Web 支持两种传输模式：

### 1. GrpcWebMode.GrpcWeb

- 使用二进制格式传输
- 性能更好，体积更小
- 推荐在生产环境使用

### 2. GrpcWebMode.GrpcWebText

- 使用 Base64 编码的文本格式传输
- 可读性好，方便调试
- 适合开发环境使用

## 性能优化建议

1. **启用压缩**：gRPC-Web 支持 gzip 压缩，服务端默认已经启用
2. **使用二进制模式**：生产环境使用 GrpcWeb 模式而不是 GrpcWebText
3. **合理配置 CORS 缓存**：减少预检请求次数
4. **合并小请求**：减少网络往返次数
5. **使用 HTTP/2**：在支持的环境中使用 HTTP/2 传输，性能更好

## 最佳实践

1. **生产环境不要使用 AllowAnyOrigin**：明确指定允许的前端域名
2. **启用 HTTPS**：生产环境必须使用 HTTPS，HTTP 仅用于本地开发
3. **限制请求大小**：配置合适的最大请求大小，防止拒绝服务攻击
4. **添加错误处理**：客户端要处理网络错误、超时、服务端错误等情况
5. **使用截止时间**：为每个调用设置合理的截止时间，避免请求无限等待

## 常见问题

### Q: gRPC-Web 和标准 gRPC 可以同时使用吗？

A: 是的，.NET 的 gRPC-Web 中间件可以同时处理标准 gRPC 请求和 gRPC-Web 请求，客户端可以根据环境自动选择合适的协议。

### Q: 浏览器调用时出现 CORS 错误怎么办？

A: 检查以下几点：

1. 服务端已正确配置 CORS 中间件，且顺序在 gRPC-Web 中间件之前
2. 已暴露 gRPC 相关的响应头（Grpc-Status, Grpc-Message 等）
3. 允许的 Origins 包含前端地址
4. 允许 POST 和 OPTIONS 方法

### Q: gRPC-Web 支持双向流吗？

A: 支持，但需要浏览器和服务器都支持 HTTP/2，并且使用 HTTPS 连接（localhost 除外）。

### Q: 如何调试 gRPC-Web 请求？

A: 可以在浏览器开发者工具的 Network 面板中查看请求和响应，gRPC-Web 请求的 Content-Type 是 `application/grpc-web` 或 `application/grpc-web+proto`。
