---
title: ".NET 10 gRPC 项目模板与环境配置"
description: ".NET 10 gRPC 项目模板与环境配置，包括项目创建、依赖配置和基础服务端/客户端搭建。"
slug: "dotnet/grpc/project-setup"
draft: false
---

# .NET 10 gRPC 项目模板与环境配置

## 概述

.NET 10 提供了官方的 gRPC 项目模板和工具链，可以快速搭建 gRPC 服务端和客户端项目。本文将详细介绍开发环境配置、不同项目模板的使用，以及工具链安装。

## 环境要求

### 必备组件

1. **.NET 10 SDK**：版本 10.0.0 或更高
2. **开发工具**：Visual Studio 2022 17.8+ / Rider 2023.3+ / VS Code
3. **Protobuf 编译器**：通常包含在 .NET gRPC 工具包中，无需单独安装

### 环境验证

运行以下命令验证 .NET SDK 安装：

```bash
dotnet --version
# 输出应该显示 10.0.x 或更高版本
```

## 安装 gRPC 模板（可选）

.NET 10 SDK 已经内置了 gRPC 项目模板，如果需要更新到最新版本，可以运行：

```bash
dotnet new install Grpc.Templates
```

## 可用的 gRPC 项目模板

### 1. gRPC 服务模板 (`grpc`)

创建 ASP.NET Core gRPC 服务端项目，是最常用的模板：

```bash
dotnet new grpc -n MyGrpcService
```

#### 项目结构

```
MyGrpcService/
├── Protos/               # Protobuf 文件目录
│   └── greet.proto       # 默认示例服务定义
├── Services/             # 服务实现目录
│   └── GreeterService.cs # 示例服务实现
├── Program.cs            # 应用入口
├── appsettings.json      # 配置文件
└── MyGrpcService.csproj  # 项目文件
```

#### 默认配置

- 内置 gRPC 服务端中间件
- 自动生成 Protobuf 代码
- 配置了 HTTP/2 支持
- 集成了 ASP.NET Core 日志、依赖注入等功能

### 2. gRPC 客户端模板 (`grpcclient`)

创建 gRPC 客户端控制台项目：

```bash
dotnet new grpcclient -n MyGrpcClient
```

#### 项目特点

- 预配置了 gRPC 客户端依赖
- 包含示例客户端代码
- 自动生成客户端代理类
- 支持控制台应用、WPF、WinForms 等客户端类型

### 3. gRPC Web 模板 (`grpcweb`)

创建支持 gRPC-Web 的 ASP.NET Core 项目，可直接被浏览器调用：

```bash
dotnet new grpcweb -n MyGrpcWebService
```

#### 项目特点

- 预配置了 gRPC-Web 中间件
- 自动处理 CORS 配置
- 支持浏览器客户端调用
- 同时支持标准 gRPC 和 gRPC-Web 请求

### 4. gRPC JSON 转码模板 (`grpctranscoding`)

创建支持 REST API 转码的 gRPC 服务：

```bash
dotnet new grpctranscoding -n MyTranscodingService
```

#### 项目特点

- 预配置了 gRPC JSON 转码中间件
- 自动将 gRPC 服务暴露为 REST API
- 内置 Swagger/OpenAPI 支持
- 同时支持 gRPC 和 REST API 调用

## 项目配置详解

### csproj 配置说明

gRPC 项目的 csproj 文件中包含 Protobuf 文件的配置：

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <!-- 服务端 Protobuf 配置：生成服务端代码 -->
    <Protobuf Include="Protos\greet.proto" GrpcServices="Server" />
    <!-- 客户端 Protobuf 配置：生成客户端代码 -->
    <!-- <Protobuf Include="Protos\greet.proto" GrpcServices="Client" /> -->
    <!-- 同时生成服务端和客户端代码 -->
    <!-- <Protobuf Include="Protos\greet.proto" GrpcServices="Both" /> -->
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Grpc.AspNetCore" Version="2.62.0" />
  </ItemGroup>

</Project>
```

#### GrpcServices 属性说明

| 值 | 说明 |
|----|------|
| `Server` | 仅生成服务端代码，包括服务基类 |
| `Client` | 仅生成客户端代码，包括客户端代理类 |
| `Both` | 同时生成服务端和客户端代码 |
| `None` | 不生成代码，仅作为文件引用 |

### Program.cs 配置

gRPC 服务的 Program.cs 配置示例：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加 gRPC 服务
builder.Services.AddGrpc();

var app = builder.Build();

// 配置 HTTP/2 支持
app.MapGrpcService<GreeterService>();

app.MapGet("/", () => "Communication with gRPC endpoints must be made through a gRPC client. To learn how to create a client, visit: https://go.microsoft.com/fwlink/?linkid=2086909");

app.Run();
```

## 开发工具配置

### Visual Studio 2022 配置

1. 安装 ".NET 桌面开发" 和 "ASP.NET 和 Web 开发" 工作负载
2. 确保已安装最新版本的 Visual Studio 2022 (17.8+)
3. 创建新项目时可以在模板列表中直接搜索 "gRPC"

### VS Code 配置

1. 安装 C# Dev Kit 扩展
2. 安装 vscode-proto3 扩展（支持 Protobuf 语法高亮）
3. 安装 gRPC UI 扩展（可选，用于测试 gRPC 服务）

### Rider 配置

Rider 原生支持 gRPC 开发，无需额外配置，内置 Protobuf 语法高亮、代码生成、测试工具等功能。

## 工具链安装

### 1. gRPC 命令行工具

安装 gRPC 全局工具：

```bash
dotnet tool install -g Grpc.Tools
```

### 2. grpcurl 工具（推荐）

grpcurl 是一个命令行工具，用于测试 gRPC 服务，类似 curl 对于 HTTP：

```bash
# macOS 安装
brew install grpcurl

# Windows 安装
choco install grpcurl

# 或者使用 dotnet 工具安装
dotnet tool install -g grpcurl
```

#### 基本使用

```bash
# 列出服务所有方法
grpcurl -plaintext localhost:5001 list

# 调用服务方法
grpcurl -plaintext -d '{"name": "World"}' localhost:5001 greet.Greeter/SayHello
```

### 3. BloomRPC（GUI 工具）

BloomRPC 是一个图形界面的 gRPC 测试工具，适合可视化测试：

- 下载地址：<https://github.com/bloomrpc/bloomrpc/releases>
- 支持导入 .proto 文件
- 可视化发送请求和查看响应
- 支持流测试

## 运行第一个 gRPC 服务

1. 创建 gRPC 服务项目：

```bash
dotnet new grpc -n HelloGrpcService
cd HelloGrpcService
```

1. 运行服务：

```bash
dotnet run
```

1. 服务默认监听地址：

- HTTPS: `https://localhost:5001`（HTTP/2）
- HTTP: `http://localhost:5000`（默认禁用，需要额外配置）

1. 使用 grpcurl 测试：

```bash
grpcurl -d '{"name": ".NET Developer"}' localhost:5001 greet.Greeter/SayHello
```

输出：

```json
{
  "message": "Hello .NET Developer"
}
```

## 最佳实践

1. **统一 Protobuf 文件管理**：将所有 .proto 文件放在单独的共享项目或仓库中，方便多项目引用
2. **版本控制 Protobuf 文件**：将 .proto 文件纳入版本控制，记录变更历史
3. **使用 Grpc.AspNetCore 元包**：避免单独引用多个 gRPC 包
4. **在开发环境启用反射服务**：方便测试工具调用，生产环境建议关闭
5. **配置合适的 Kestrel 端点**：确保启用 HTTP/2 支持

## 常见问题

### Q: 运行 gRPC 服务时提示 "HTTP/2 over TLS is not supported on macOS due to missing ALPN support."

A: macOS 上的 .NET 默认不支持 HTTP/2 over TLS，开发环境可以使用 HTTP 端点，或者配置 Kestrel 使用 HTTP/2 明文：

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenLocalhost(5001, o => o.Protocols = HttpProtocols.Http2);
});
```

### Q: 如何启用 gRPC 反射服务？

A: 在 Program.cs 中添加：

```csharp
builder.Services.AddGrpcReflection();

// 在中间件配置中添加
app.MapGrpcReflectionService();
```

### Q: 如何同时支持 HTTP/1.1 和 HTTP/2？

A: 配置 Kestrel 协议为 `Http1AndHttp2`：

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenLocalhost(5000, o => o.Protocols = HttpProtocols.Http1AndHttp2);
});
```
