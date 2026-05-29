---
title: "gRPC 服务版本化与兼容性策略"
description: "gRPC 服务版本控制策略，包括向后兼容、Proto 文件管理和客户端迁移。"
slug: "dotnet/grpc/versioning"
draft: false
---

# gRPC 服务版本化与兼容性策略

## 概述

在生产环境中，gRPC 服务会不断迭代更新，需要合理的版本化策略来保证服务的向后兼容性，避免服务升级导致客户端不可用。Protobuf 和 gRPC 本身设计上就考虑了兼容性问题，但仍然需要遵循最佳实践来确保服务升级的平滑过渡。

## 兼容性基础

### Protobuf 兼容性规则

Protobuf 本身设计为向后兼容和向前兼容的，只要遵循以下规则：

1. **不要修改已有字段的标签号**：标签号是 Protobuf 序列化的核心，一旦定义就不能修改
2. **不要删除已有的字段**：如果要废弃字段，使用 `reserved` 关键字标记，不要重用标签号
3. **新增字段必须使用未被使用过的标签号**：新添加的字段标签号不能和已有或已删除的字段重复
4. **不要修改字段的类型**：字段类型修改会导致序列化/反序列化失败
5. **新增字段必须设置合理的默认值**：确保旧版本客户端发送的请求在新版本服务端能正常处理
6. **使用 `reserved` 关键字保护已删除的字段**：防止后续定义重用标签号或字段名

### 兼容性分类

| 兼容性类型 | 说明 | 是否允许 |
|------------|------|----------|
| 完全向后兼容 | 旧版本客户端可以无修改调用新版本服务端 | ✅ 允许，推荐 |
| 部分向后兼容 | 旧版本客户端可以调用，但部分功能可能不可用 | ⚠️ 谨慎使用，需要通知客户端升级 |
| 不兼容 | 旧版本客户端无法调用新版本服务端 | ❌ 避免，除非 major 版本升级 |

## 版本化策略

### 1. 语义化版本号（SemVer）

使用语义化版本号 `MAJOR.MINOR.PATCH`：

- **MAJOR 版本**：不兼容的 API 变更
- **MINOR 版本**：向后兼容的功能新增
- **PATCH 版本**：向后兼容的问题修复

示例：

- `v1.2.3`：主版本 1，次版本 2，补丁版本 3
- `v2.0.0`：不兼容的大版本升级

### 2. 包版本化

在 Protobuf 包名中包含主版本号：

```proto
// 版本 1 的服务定义
syntax = "proto3";

package greet.v1; // 包名包含主版本号 v1

option csharp_namespace = "Greet.V1";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

版本升级时创建新的包：

```proto
// 版本 2 的服务定义
syntax = "proto3";

package greet.v2; // 主版本号升级为 v2

option csharp_namespace = "Greet.V2";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  // 新增方法
  rpc SayHelloStream (stream HelloRequest) returns (stream HelloReply);
}

message HelloRequest {
  string name = 1;
  // 新增字段
  int32 age = 2;
}

message HelloReply {
  string message = 1;
}
```

### 3. 服务端点版本化

在服务地址中包含版本号，不同版本的服务部署在不同的端点：

- 版本 1：`https://api.example.com/greet/v1/`
- 版本 2：`https://api.example.com/greet/v2/`

### 4. 方法级版本化

对于小的变更，可以在方法名称中包含版本号：

```proto
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply); // 原始方法
  rpc SayHelloV2 (HelloRequestV2) returns (HelloReplyV2); // 新版本方法
}
```

## 服务端版本支持策略

### 1. 多版本并行部署

同时部署多个版本的服务，不同版本使用不同的路径或端口：

```csharp
// 映射版本 1 的服务
app.MapGrpcService<V1.GreeterService>().RequireHost("api.example.com/greet/v1/");
// 映射版本 2 的服务
app.MapGrpcService<V2.GreeterService>().RequireHost("api.example.com/greet/v2/");
```

### 2. 单服务多版本兼容

同一个服务实现同时支持多个版本的协议：

```csharp
public class GreeterService : V1.Greeter.GreeterBase, V2.Greeter.GreeterBase
{
    // 实现版本 1 的方法
    public override Task<V1.HelloReply> SayHello(V1.HelloRequest request, ServerCallContext context)
    {
        return Task.FromResult(new V1.HelloReply { Message = $"Hello {request.Name}" });
    }

    // 实现版本 2 的方法
    public override Task<V2.HelloReply> SayHello(V2.HelloRequest request, ServerCallContext context)
    {
        return Task.FromResult(new V2.HelloReply { Message = $"Hello {request.Name}, age {request.Age}" });
    }
}
```

### 3. 版本路由中间件

使用中间件根据请求中的版本信息路由到不同的服务实现：

```csharp
app.UseWhen(context => context.Request.Path.StartsWithSegments("/greet/v1"), appBuilder =>
{
    appBuilder.UseRouting();
    appBuilder.UseEndpoints(endpoints =>
    {
        endpoints.MapGrpcService<V1.GreeterService>();
    });
});

app.UseWhen(context => context.Request.Path.StartsWithSegments("/greet/v2"), appBuilder =>
{
    appBuilder.UseRouting();
    appBuilder.UseEndpoints(endpoints =>
    {
        endpoints.MapGrpcService<V2.GreeterService>();
    });
});
```

## 客户端版本适配

### 1. 多版本客户端生成

根据不同版本的 Protobuf 文件生成对应版本的客户端：

```bash
# 生成版本 1 的客户端
protoc --csharp_out=Client/V1 --grpc_out=Client/V1 --plugin=protoc-gen-grpc=grpc_csharp_plugin.exe protos/greet/v1/greet.proto

# 生成版本 2 的客户端
protoc --csharp_out=Client/V2 --grpc_out=Client/V2 --plugin=protoc-gen-grpc=grpc_csharp_plugin.exe protos/greet/v2/greet.proto
```

### 2. 客户端版本协商

客户端在请求头中携带支持的版本号，服务端根据客户端版本返回兼容的响应：

```csharp
// 客户端添加版本头
var metadata = new Metadata
{
    { "client-version", "1.2.3" },
    { "supported-api-versions", "v1,v2" }
};

var response = await client.SayHelloAsync(new HelloRequest { Name = "Alice" }, metadata);

// 服务端获取客户端版本
public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
{
    var clientVersion = context.RequestHeaders.GetValue("client-version");
    var supportedVersions = context.RequestHeaders.GetValue("supported-api-versions")?.Split(',');
    
    // 根据客户端版本返回兼容的响应
    if (supportedVersions?.Contains("v2") == true)
    {
        // 返回 v2 版本的响应
    }
    else
    {
        // 返回 v1 版本的响应
    }
}
```

### 3. 优雅降级

客户端检测到服务端版本不兼容时，自动降级到兼容的版本：

```csharp
try
{
    // 尝试调用 v2 版本的方法
    var response = await _v2Client.SayHelloAsync(new V2.HelloRequest { Name = "Alice", Age = 25 });
    return response;
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.Unimplemented)
{
    // 服务端不支持 v2，降级到 v1 版本
    var response = await _v1Client.SayHelloAsync(new V1.HelloRequest { Name = "Alice" });
    return new V2.HelloReply { Message = response.Message };
}
```

## 废弃策略

### 1. 字段废弃

使用 `deprecated = true` 选项标记废弃的字段：

```proto
message HelloRequest {
  string name = 1;
  string old_field = 2 [deprecated = true]; // 标记为废弃
}
```

### 2. 方法废弃

使用方法选项标记废弃的方法：

```proto
import "google/protobuf/descriptor.proto";

extend google.protobuf.MethodOptions {
  bool deprecated_method = 50001;
  string deprecation_message = 50002;
}

service Greeter {
  rpc OldMethod (OldRequest) returns (OldReply) {
    option deprecated_method = true;
    option deprecation_message = "OldMethod is deprecated, use NewMethod instead";
  };
}
```

### 3. 版本废弃流程

1. **公告阶段**：提前公告某个版本即将废弃，给出升级时间表
2. **警告阶段**：调用废弃版本时返回警告信息，日志记录调用方
3. **拒绝阶段**：停止提供废弃版本的服务，调用时返回明确的错误信息
4. **下线阶段**：完全移除废弃版本的代码

## 兼容性最佳实践

### 1. 始终保持向后兼容

- 非必要不做不兼容的变更
- 所有新增字段必须有默认值
- 不要删除已有的字段和方法，先标记为废弃，足够长时间后再删除
- 不要修改已有字段的类型和标签号

### 2. 合理使用 reserved 关键字

对于已删除的字段，使用 reserved 保护：

```proto
message HelloRequest {
  reserved 2, 15 to 20; // 保护标签号 2、15-20 不被重用
  reserved "old_field", "another_old_field"; // 保护字段名不被重用
  
  string name = 1;
  string new_field = 3;
}
```

### 3. 枚举类型兼容性

- 不要修改已有的枚举值
- 不要删除已有的枚举值
- 新增枚举值要考虑旧版本客户端的处理
- 建议始终包含一个默认的枚举值 0

```proto
enum Status {
  STATUS_UNKNOWN = 0; // 默认值，确保旧版本能处理新的枚举值
  STATUS_ACTIVE = 1;
  STATUS_INACTIVE = 2;
  STATUS_PENDING = 3; // 新增枚举值，旧版本会收到 STATUS_UNKNOWN
}
```

### 4. Oneof 类型兼容性

- 不要修改 oneof 中的字段标签号
- 可以添加新的字段到 oneof 中，但要确保旧版本能处理
- 不要从 oneof 中删除字段，先标记为废弃

### 5. 版本兼容性测试

- 编写兼容性测试，确保新版本服务端能处理旧版本客户端的请求
- 编写集成测试，同时测试不同版本的客户端和服务端组合
- 使用工具（如 buf）检查 Protobuf 文件的兼容性变更

## 不兼容升级处理

当不得不进行不兼容的升级时，遵循以下流程：

### 1. 升级策略选择

| 升级方式 | 适用场景 | 优点 | 缺点 |
|----------|----------|------|------|
| 并行部署 | 大版本不兼容升级 | 完全隔离，不影响现有用户 | 需要维护多版本服务，资源开销大 |
| 灰度升级 | 部分不兼容，影响范围小 | 风险可控，逐步切换 | 需要额外的流量控制机制 |
| 强制升级 | 客户端可控，如内部服务 | 简单直接，无需维护多版本 | 可能导致客户端短暂不可用 |

### 2. 灰度升级步骤

1. 部署新版本服务，和旧版本并行运行
2. 配置负载均衡，将少量流量切到新版本
3. 监控新版本服务的错误率和性能指标
4. 逐步增加新版本的流量比例
5. 全量切换到新版本后，保留旧版本一段时间
6. 确认没有问题后，下线旧版本服务

### 3. 客户端升级引导

- 在错误信息中包含升级指引
- 返回客户端升级需要的信息，如新的接口文档、升级时间要求等
- 提供详细的升级指南，说明变更内容和适配方法

## 工具支持

### 1. Buf 兼容性检查

使用 Buf 工具检查 Protobuf 文件的兼容性变更：

```bash
# 安装 buf
brew install bufbuild/buf/buf

# 检查兼容性
buf breaking --against "https://github.com/your/repo.git#tag=v1.0.0"
```

Buf 会自动检测以下不兼容变更：

- 删除字段
- 修改字段标签号
- 修改字段类型
- 修改字段名称
- 删除服务或方法
- 修改方法签名

### 2. 兼容性自动化测试

编写自动化测试，验证不同版本的兼容性：

```csharp
[Test]
public async Task TestV1ClientToV2ServerCompatibility()
{
    // 创建 v1 版本客户端
    var v1Client = new V1.Greeter.GreeterClient(_v2ServerChannel);
    
    // 调用 v1 方法
    var response = await v1Client.SayHelloAsync(new V1.HelloRequest { Name = "Test" });
    
    // 验证响应正确
    Assert.That(response.Message, Is.EqualTo("Hello Test"));
}

[Test]
public async Task TestV2ClientToV1ServerCompatibility()
{
    // 创建 v2 版本客户端
    var v2Client = new V2.Greeter.GreeterClient(_v1ServerChannel);
    
    // 调用 v2 方法，传递包含新字段的请求
    var response = await v2Client.SayHelloAsync(new V2.HelloRequest { Name = "Test", Age = 25 });
    
    // 验证响应正确，旧版本服务端忽略未知字段
    Assert.That(response.Message, Is.EqualTo("Hello Test"));
}
```

## 常见问题

### Q: 为什么不能修改字段的标签号？

A: Protobuf 序列化时使用标签号标识字段，而不是字段名。修改标签号会导致旧版本序列化的数据在新版本中解析错误，或者字段值映射到错误的字段。

### Q: 新增字段没有默认值会有什么问题？

A: 旧版本客户端发送的请求中不包含新增字段，服务端会使用该字段类型的默认值（数值类型为 0，字符串为空，布尔为 false 等）。如果业务逻辑要求该字段必须有值，就会导致错误。所以新增字段要么设置合理的默认值，要么确保客户端都升级到支持该字段的版本。

### Q: 如何处理客户端发送的未知字段？

A: 默认情况下，gRPC 服务端会忽略未知字段，不会报错。如果需要严格校验，可以配置拒绝包含未知字段的请求：

```csharp
builder.Services.AddGrpc(options =>
{
    options.IgnoreUnknownFields = false; // 不忽略未知字段，收到未知字段会报错
});
```

### Q: 一个服务最多可以同时支持多少个版本？

A: 取决于维护成本，通常建议同时支持不超过 2-3 个主版本，过多的版本会增加维护复杂度和测试成本。应该有明确的版本生命周期和废弃策略，及时下线旧版本。

### Q: 版本号应该放在哪里？

A: 建议在三个地方包含版本号：

1. Protobuf 包名中（如 `greet.v1`）
2. 生成代码的命名空间中（如 `Greet.V1`）
3. 服务的 URL 路径中（如 `/greet/v1/`）

这样可以在各个层面明确区分版本，避免混淆。
