---
title: "gRPC 转码为 REST API 端点"
description: "gRPC 转码为 REST API 端点，包括 HTTP/JSON 与 gRPC 的桥接和 Swagger 集成。"
slug: "dotnet/grpc/transcoding"
draft: false
---

# gRPC 转码为 REST API 端点

## 概述

gRPC JSON 转码是 ASP.NET Core 的一个扩展功能，可以自动将 gRPC 服务转换为 RESTful JSON API，同时支持 gRPC 和 REST 两种调用方式。这样既可以利用 gRPC 的高性能优势用于内部服务通信，又可以提供 REST API 供前端和第三方调用，无需编写两套服务。

## 转码工作原理

1. 在 .proto 文件中使用 Google API 注解定义 REST API 路由
2. gRPC 转码中间件自动将 HTTP 请求转换为 gRPC 调用
3. 将 gRPC 响应转换为 JSON 格式返回给客户端
4. 支持请求参数绑定（路由参数、查询参数、请求体）
5. 自动生成 OpenAPI/Swagger 文档

## 配置步骤

### 1. 安装 NuGet 包

```bash
dotnet add package Microsoft.AspNetCore.Grpc.JsonTranscoding
dotnet add package Microsoft.AspNetCore.Grpc.Swagger # 可选，用于生成 Swagger 文档
```

### 2. 配置 Protobuf 文件

需要在 .proto 文件中添加 Google API 注解，定义 REST API 路由：

```proto
syntax = "proto3";

import "google/api/annotations.proto"; // 导入转码注解

option csharp_namespace = "GrpcTranscodingDemo";

package greet;

service Greeter {
  // 定义 GET 请求，name 参数从路由中获取
  rpc SayHello (HelloRequest) returns (HelloReply) {
    option (google.api.http) = {
      get: "/api/v1/greeter/{name}"
    };
  }

  // 定义 POST 请求，请求体为整个 HelloRequest 对象
  rpc CreateGreeting (HelloRequest) returns (HelloReply) {
    option (google.api.http) = {
      post: "/api/v1/greeter"
      body: "*"
    };
  }

  // 定义 PUT 请求，部分参数从路由获取，部分从请求体获取
  rpc UpdateGreeting (UpdateGreetingRequest) returns (HelloReply) {
    option (google.api.http) = {
      put: "/api/v1/greeter/{id}"
      body: "greeting"
    };
  }

  // 定义 DELETE 请求
  rpc DeleteGreeting (DeleteGreetingRequest) returns (DeleteGreetingReply) {
    option (google.api.http) = {
      delete: "/api/v1/greeter/{id}"
    };
  }
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}

message UpdateGreetingRequest {
  int32 id = 1;
  HelloRequest greeting = 2;
}

message DeleteGreetingRequest {
  int32 id = 1;
}

message DeleteGreetingReply {
  bool success = 1;
}
```

### 3. 配置服务端

在 Program.cs 中启用 JSON 转码：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加 gRPC 服务和 JSON 转码
builder.Services.AddGrpc()
                .AddJsonTranscoding(); // 启用 JSON 转码

// 可选：添加 Swagger 支持
builder.Services.AddGrpcSwagger();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "gRPC Transcoding API", Version = "v1" });
});

var app = builder.Build();

// 开发环境启用 Swagger
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("/swagger/v1/swagger.json", "gRPC Transcoding API V1");
    });
}

app.MapGrpcService<GreeterService>();

app.Run();
```

## HTTP 注解详细说明

### 基本路由配置

支持所有常见的 HTTP 方法：

```proto
option (google.api.http) = {
  get: "/api/resource"       // GET 请求
  post: "/api/resource"      // POST 请求
  put: "/api/resource/{id}"  // PUT 请求
  delete: "/api/resource/{id}" // DELETE 请求
  patch: "/api/resource/{id}" // PATCH 请求
};
```

### 参数绑定

#### 1. 路由参数

在路径中使用 `{field_name}` 占位符绑定消息字段：

```proto
rpc GetUser (GetUserRequest) returns (User) {
  option (google.api.http) = {
    get: "/api/users/{id}"
  };
}

message GetUserRequest {
  int32 id = 1; // 自动从路由的 id 参数获取值
}
```

#### 2. 查询参数

未在路由或 body 中指定的字段会自动绑定到查询参数：

```proto
rpc ListUsers (ListUsersRequest) returns (ListUsersReply) {
  option (google.api.http) = {
    get: "/api/users"
  };
}

message ListUsersRequest {
  int32 page_size = 1; // 从查询参数 ?page_size=10 获取
  int32 page = 2;      // 从查询参数 ?page=1 获取
  string search = 3;   // 从查询参数 ?search=keyword 获取
}
```

#### 3. 请求体参数

使用 `body` 字段指定哪些字段从请求体中获取：

```proto
// 整个请求对象作为请求体
rpc CreateUser (CreateUserRequest) returns (User) {
  option (google.api.http) = {
    post: "/api/users"
    body: "*"
  };
}

// 只将 user 字段作为请求体
rpc UpdateUser (UpdateUserRequest) returns (User) {
  option (google.api.http) = {
    put: "/api/users/{id}"
    body: "user"
  };
}

message UpdateUserRequest {
  int32 id = 1;          // 从路由获取
  User user = 2;         // 从请求体获取
}
```

### 自定义响应码

可以使用 `additional_bindings` 定义多个路由，或者自定义响应码：

```proto
rpc CreateUser (CreateUserRequest) returns (User) {
  option (google.api.http) = {
    post: "/api/users"
    body: "*"
    response_body: "user"
  };
}
```

## 调用示例

### 1. GET 请求

```bash
GET /api/v1/greeter/Alice
```

响应：

```json
{
  "message": "Hello Alice"
}
```

### 2. POST 请求

```bash
POST /api/v1/greeter
Content-Type: application/json

{
  "name": "Bob"
}
```

响应：

```json
{
  "message": "Hello Bob"
}
```

### 3. PUT 请求

```bash
PUT /api/v1/greeter/1
Content-Type: application/json

{
  "greeting": {
    "name": "Charlie"
  }
}
```

### 4. DELETE 请求

```bash
DELETE /api/v1/greeter/1
```

响应：

```json
{
  "success": true
}
```

## 转码高级功能

### 1. 字段名转换

默认情况下，Protobuf 的 snake_case 字段名会自动转换为 JSON 的 camelCase 格式：

- Protobuf 字段 `user_name` → JSON 字段 `userName`

可以配置禁用自动转换：

```csharp
builder.Services.AddGrpc().AddJsonTranscoding(options =>
{
    options.JsonSerializerOptions.PropertyNamingPolicy = null; // 保留原始字段名
});
```

### 2. 枚举值转换

枚举值默认转换为字符串名称，也可以配置为转换为数值：

```csharp
builder.Services.AddGrpc().AddJsonTranscoding(options =>
{
    options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()); // 字符串形式（默认）
    // 或者
    options.JsonSerializerOptions.Converters.Remove(typeof(JsonStringEnumConverter)); // 数值形式
});
```

### 3. 保留空字段

默认情况下，值为 null 的字段不会出现在 JSON 响应中，可以配置保留：

```csharp
builder.Services.AddGrpc().AddJsonTranscoding(options =>
{
    options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.Never;
});
```

### 4. 流式转码

支持服务端流的转码，响应会以 JSON 行的形式返回：

```proto
rpc StreamGreetings (StreamGreetingsRequest) returns (stream HelloReply) {
  option (google.api.http) = {
    get: "/api/v1/greeter/stream/{count}"
  };
}
```

调用响应（流式返回多个 JSON 对象）：

```
{"message": "Hello 1"}
{"message": "Hello 2"}
{"message": "Hello 3"}
```

## OpenAPI/Swagger 集成

通过 `Microsoft.AspNetCore.Grpc.Swagger` 包可以自动生成 OpenAPI 文档：

### 配置示例

```csharp
builder.Services.AddGrpcSwagger();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "gRPC API", Version = "v1" });
    
    // 包含 Protobuf 注释
    var filePath = Path.Combine(System.AppContext.BaseDirectory, "YourApp.xml");
    c.IncludeXmlComments(filePath);
    c.IncludeGrpcXmlComments(filePath, includeControllerXmlComments: true);
});
```

### 生成的 Swagger 特性

- 自动生成所有 API 端点的文档
- 包含请求/响应模型的描述
- 支持在 Swagger UI 中直接测试 API
- 自动包含 gRPC 错误码和状态描述

## 性能优化

### 1. 启用响应压缩

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.Providers.Add<GzipCompressionProvider>();
    options.Providers.Add<BrotliCompressionProvider>();
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(new[] { "application/json" });
});

app.UseResponseCompression();
```

### 2. 缓存常用响应

```csharp
[ResponseCache(Duration = 60)] // 缓存 60 秒
public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
{
    return Task.FromResult(new HelloReply { Message = $"Hello {request.Name}" });
}
```

## 最佳实践

1. **合理设计 API 路由**：遵循 RESTful 设计规范，使用名词表示资源，HTTP 方法表示操作
2. **统一版本管理**：在路由中包含版本号，如 `/api/v1/resource`
3. **提供完善的错误信息**：使用标准的 HTTP 状态码，错误响应包含详细的错误描述
4. **限流和熔断**：对于公开的 REST API，添加限流和熔断保护，防止滥用
5. **认证和授权**：REST API 和 gRPC 服务使用相同的认证机制，如 JWT Bearer 认证
6. **文档自动生成**：利用 Swagger 自动生成 API 文档，保持文档和代码同步
7. **监控和日志**：对 REST API 请求进行监控和日志记录，方便排查问题

## 常见问题

### Q: 转码是否支持所有 gRPC 特性？

A: 转码支持一元调用和服务端流调用，客户端流和双向流调用不支持转码为 REST API。

### Q: 转码会影响性能吗？

A: 转码会有少量的性能开销，主要是 JSON 序列化和反序列化的开销，对于大部分应用来说可以忽略不计。如果对性能要求极高，可以只对内使用 gRPC，对外使用转码的 REST API。

### Q: 如何处理 gRPC 错误？

A: gRPC 错误会自动转换为对应的 HTTP 状态码：

| gRPC 状态码 | HTTP 状态码 | 说明 |
|------------|------------|------|
| OK | 200 | 成功 |
| CANCELLED | 499 | 客户端取消请求 |
| UNKNOWN | 500 | 未知错误 |
| INVALID_ARGUMENT | 400 | 参数错误 |
| DEADLINE_EXCEEDED | 504 | 请求超时 |
| NOT_FOUND | 404 | 资源不存在 |
| ALREADY_EXISTS | 409 | 资源已存在 |
| PERMISSION_DENIED | 403 | 权限不足 |
| UNAUTHENTICATED | 401 | 未认证 |
| RESOURCE_EXHAUSTED | 429 | 资源耗尽，限流 |
| FAILED_PRECONDITION | 400 | 前提条件失败 |
| ABORTED | 409 | 请求被中止 |
| OUT_OF_RANGE | 400 | 参数超出范围 |
| UNIMPLEMENTED | 501 | 方法未实现 |
| INTERNAL | 500 | 服务内部错误 |
| UNAVAILABLE | 503 | 服务不可用 |
| DATA_LOSS | 500 | 数据丢失 |

### Q: 是否可以同时支持 gRPC 和 REST API 调用？

A: 是的，转码中间件不会影响标准 gRPC 调用，同一个服务端点可以同时处理 gRPC 请求和 REST API 请求。
