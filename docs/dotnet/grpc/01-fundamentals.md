---
title: "gRPC 基础概念与优势"
description: "gRPC 基础概念与优势，包括 Protocol Buffers、四种服务方法类型、gRPC 与 REST 对比。"
slug: "dotnet/grpc/01-fundamentals"
draft: false
---

# gRPC 基础概念与优势

## 概述

gRPC 是 Google 开源的高性能、跨语言的远程过程调用（RPC）框架，基于 HTTP/2 协议传输，使用 Protocol Buffers 作为接口定义语言（IDL），支持多种编程语言的客户端与服务端实现。.NET 10 提供了原生的 gRPC 支持，与 ASP.NET Core 深度集成，是构建分布式系统、微服务架构的理想选择。

## gRPC 核心概念

### 1. Protocol Buffers (Protobuf)

Protobuf 是 Google 开发的一种语言中立、平台中立、可扩展的序列化数据结构的协议，比 JSON 和 XML 更小、更快、更简单：

- 使用 `.proto` 文件定义服务接口和数据结构
- 自动生成不同编程语言的代码
- 二进制序列化格式，传输效率高
- 强类型定义，编译时检查

### 2. 服务定义

在 `.proto` 文件中使用 service 关键字定义 gRPC 服务：

```proto
syntax = "proto3";

option csharp_namespace = "GrpcServiceDemo";

package greet;

// 问候服务定义
service Greeter {
  // 一元 RPC 调用
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// 请求消息
message HelloRequest {
  string name = 1;
}

// 响应消息
message HelloReply {
  string message = 1;
}
```

### 3. 四种通信模式

gRPC 支持四种不同的通信模式，适应不同的业务场景：

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| **一元 RPC (Unary RPC)** | 客户端发送单个请求，服务端返回单个响应 | 普通请求/响应场景 |
| **服务端流 RPC (Server Streaming RPC)** | 客户端发送单个请求，服务端返回多个响应流 | 服务端主动推送数据场景（实时通知、日志流） |
| **客户端流 RPC (Client Streaming RPC)** | 客户端发送多个请求流，服务端返回单个响应 | 大文件上传、批量数据提交 |
| **双向流 RPC (Bidirectional Streaming RPC)** | 客户端和服务端都可以独立发送多个流消息 | 实时聊天、游戏、协同编辑等双向交互场景 |

### 4. HTTP/2 传输层

gRPC 基于 HTTP/2 协议实现，提供了以下优势：

- 二进制分帧传输，性能更高
- 多路复用，单个连接可以并行处理多个请求
- 头部压缩，减少传输开销
- 双向流传输
- 内置 TLS 加密支持

## gRPC 与 REST 对比

| 特性 | gRPC | REST |
|------|------|------|
| **协议** | HTTP/2 | HTTP/1.1 或 HTTP/2 |
| **序列化** | Protocol Buffers（二进制） | JSON/XML（文本） |
| **接口定义** | Protobuf IDL（强类型） | OpenAPI/Swagger（可选） |
| **性能** | 高性能，低延迟 | 性能较低，开销大 |
| **通信模式** | 支持四种模式，包括流 | 仅支持请求/响应模式 |
| **代码生成** | 原生支持多语言代码生成 | 需要第三方工具 |
| **浏览器兼容性** | 需要 gRPC-Web 代理 | 原生支持 |
| **可读性** | 二进制格式，不可读 | 文本格式，可读性好 |

## gRPC 适用场景

### 推荐使用场景

1. **微服务架构**：服务间高性能通信
2. **多语言系统**：不同编程语言实现的服务需要互相调用
3. **实时通信场景**：需要流传输、低延迟的实时应用
4. **IoT/移动设备通信**：带宽受限的设备通信
5. **高性能 API**：对性能、延迟要求高的 API 接口

### 不推荐使用场景

1. **浏览器端直接调用**：需要额外的 gRPC-Web 代理层
2. **简单 CRUD API**：REST 更简单易用，生态更成熟
3. **需要第三方公开访问的 API**：REST 的兼容性更好

## .NET 10 中的 gRPC 支持

.NET 10 对 gRPC 提供了原生的深度支持：

- 与 ASP.NET Core 框架深度集成
- 提供项目模板，一键创建 gRPC 服务
- 内置工具链，自动生成 C# 代码
- 支持 gRPC-Web、转码、负载均衡等高级特性
- 与 .NET 生态系统完美集成（依赖注入、日志、配置、身份认证等）

## 最佳实践

1. 优先使用 proto3 语法，避免 proto2 的复杂性
2. 合理设计消息结构，避免嵌套过深
3. 为字段分配合理的标签号，避免后续修改
4. 遵循 Protobuf 命名规范，使用 snake_case 命名字段
5. 服务接口设计保持简洁，避免单个服务包含过多方法

## 常见问题

### Q: gRPC 是否只能用于 Google 技术栈？

A: 不是，gRPC 是完全开源的跨语言框架，支持几乎所有主流编程语言，包括 C#、Java、Go、Python、C++、JavaScript 等。

### Q: gRPC 性能比 REST 高多少？

A: 通常情况下，gRPC 的性能是 REST JSON 的 5-10 倍，具体取决于数据大小和场景，主要得益于二进制序列化和 HTTP/2 的多路复用特性。

### Q: 现有 REST API 是否需要全部迁移到 gRPC？

A: 不需要，应该根据业务场景选择合适的技术。gRPC 适合内部服务间通信，REST 更适合对外提供的公开 API 和浏览器端调用。
