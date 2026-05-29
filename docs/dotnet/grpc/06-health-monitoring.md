---
title: "gRPC 服务健康检查与监控"
description: "gRPC 服务健康检查与监控，包括 ASP.NET Core 健康检查集成和分布式追踪。"
slug: "dotnet/grpc/health-monitoring"
draft: false
---

# gRPC 服务健康检查与监控

## 概述

在生产环境中运行 gRPC 服务，需要完善的健康检查和监控机制，确保服务的可用性和可靠性。.NET 10 提供了内置的健康检查支持，同时可以与 Prometheus、Grafana、OpenTelemetry 等监控系统集成，实现对 gRPC 服务的全方位监控。

## gRPC 健康检查协议

gRPC 有标准的健康检查协议，定义在 `grpc.health.v1.Health` 服务中，客户端可以通过调用该服务检查服务端的健康状态。

### 健康检查服务定义

```proto
syntax = "proto3";

package grpc.health.v1;

message HealthCheckRequest {
  string service = 1; // 服务名称，可选
}

message HealthCheckResponse {
  enum ServingStatus {
    UNKNOWN = 0;
    SERVING = 1;       // 服务正常运行
    NOT_SERVING = 2;   // 服务不可用
    SERVICE_UNKNOWN = 3; // 服务不存在
  }
  ServingStatus status = 1;
}

service Health {
  rpc Check(HealthCheckRequest) returns (HealthCheckResponse);
  rpc Watch(HealthCheckRequest) returns (stream HealthCheckResponse);
}
```

## 在 .NET 中配置健康检查

### 1. 启用内置 gRPC 健康检查服务

.NET 内置了 gRPC 健康检查服务，无需手动实现：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加 gRPC 服务
builder.Services.AddGrpc();

// 添加健康检查
builder.Services.AddHealthChecks()
                // 添加数据库连接检查
                .AddNpgSql("Host=localhost;Database=mydb;Username=user;Password=pass")
                // 添加 Redis 连接检查
                .AddRedis("localhost:6379")
                // 添加自定义健康检查
                .AddCheck<CustomHealthCheck>("custom_check");

var app = builder.Build();

// 映射 gRPC 健康检查服务
app.MapGrpcHealthChecksService();

// 可选：同时暴露 HTTP 健康检查端点（用于负载均衡器、K8s 等）
app.MapHealthChecks("/health");

app.Run();
```

### 2. 自定义健康检查

实现 `IHealthCheck` 接口创建自定义健康检查：

```csharp
public class CustomHealthCheck : IHealthCheck
{
    private readonly IMyDependency _dependency;

    public CustomHealthCheck(IMyDependency dependency)
    {
        _dependency = dependency;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = default)
    {
        try
        {
            // 检查依赖服务是否正常
            var isHealthy = await _dependency.CheckHealthAsync(cancellationToken);
            
            if (isHealthy)
            {
                return HealthCheckResult.Healthy("依赖服务正常");
            }
            else
            {
                return HealthCheckResult.Unhealthy("依赖服务不可用");
            }
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("健康检查失败", ex);
        }
    }
}
```

### 3. 配置健康检查选项

```csharp
builder.Services.AddHealthChecks()
    .AddCheck<CustomHealthCheck>("custom_check", tags: new[] { "service" })
    .AddNpgSql(connectionString, tags: new[] { "database" })
    .AddRedis(redisConnectionString, tags: new[] { "cache" });

// 配置 HTTP 健康检查端点
app.MapHealthChecks("/health", new HealthCheckOptions
{
    // 只运行指定标签的检查
    Predicate = check => check.Tags.Contains("service"),
    // 自定义响应格式
    ResponseWriter = WriteHealthCheckResponse,
    // 自定义 HTTP 状态码映射
    ResultStatusCodes =
    {
        [HealthStatus.Healthy] = StatusCodes.Status200OK,
        [HealthStatus.Degraded] = StatusCodes.Status503ServiceUnavailable,
        [HealthStatus.Unhealthy] = StatusCodes.Status503ServiceUnavailable
    }
});

// 自定义健康检查响应
private static Task WriteHealthCheckResponse(HttpContext context, HealthReport report)
{
    var response = new
    {
        status = report.Status.ToString(),
        checks = report.Entries.Select(e => new
        {
            name = e.Key,
            status = e.Value.Status.ToString(),
            description = e.Value.Description,
            duration = e.Value.Duration.TotalMilliseconds,
            error = e.Value.Exception?.Message
        }),
        totalDuration = report.TotalDuration.TotalMilliseconds
    };

    context.Response.ContentType = MediaTypeNames.Application.Json;
    return context.Response.WriteAsync(JsonSerializer.Serialize(response));
}
```

## 健康检查客户端使用

### 1. 使用 grpcurl 测试健康检查

```bash
# 检查整体服务健康状态
grpcurl -plaintext localhost:5001 grpc.health.v1.Health/Check

# 检查特定服务的健康状态
grpcurl -plaintext -d '{"service": "greet.Greeter"}' localhost:5001 grpc.health.v1.Health/Check
```

响应示例：

```json
{
  "status": "SERVING"
}
```

### 2. 在 .NET 客户端中使用健康检查

```csharp
var channel = GrpcChannel.ForAddress("https://localhost:5001");
var healthClient = new Health.HealthClient(channel);

var response = await healthClient.CheckAsync(new HealthCheckRequest());
if (response.Status == HealthCheckResponse.Types.ServingStatus.Serving)
{
    Console.WriteLine("服务正常运行");
}
else
{
    Console.WriteLine("服务不可用");
}
```

## 监控指标集成

### 1. 集成 Prometheus 指标

使用 `prometheus-net` 库导出 gRPC 服务的 metrics：

1. 安装 NuGet 包：

```bash
dotnet add package prometheus-net.AspNetCore
dotnet add package prometheus-net.AspNetCore.Grpc
```

1. 配置 Program.cs：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加 gRPC 服务
builder.Services.AddGrpc();

// 添加 Prometheus 指标支持
builder.Services.AddGrpcMetrics();

var app = builder.Build();

// 启用 Prometheus 指标中间件
app.UseGrpcMetrics();
app.UseHttpMetrics();

// 暴露 metrics 端点
app.MapMetrics();

app.Run();
```

1. 默认导出的 gRPC 指标：

- `grpc_server_handled_total`：已处理的 gRPC 请求总数
- `grpc_server_handled_duration_seconds`：gRPC 请求处理时间分布
- `grpc_server_msg_received_total`：收到的 gRPC 消息总数
- `grpc_server_msg_sent_total`：发送的 gRPC 消息总数
- `grpc_server_started_total`：已开始的 gRPC 请求总数

### 2. 自定义业务指标

```csharp
// 定义计数器
private static readonly Counter RequestCounter = Metrics.CreateCounter(
    "myapp_requests_total", 
    "应用请求总数",
    new CounterConfiguration
    {
        LabelNames = new[] { "service", "method", "status" }
    });

// 在服务方法中记录指标
public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
{
    RequestCounter.WithLabels("Greeter", "SayHello", "success").Inc();
    return Task.FromResult(new HelloReply { Message = $"Hello {request.Name}" });
}
```

## Grafana 可视化

导入 gRPC 服务的 Grafana  dashboard 模板，实现可视化监控：

- 监控面板示例：<https://grafana.com/grafana/dashboards/14430-grpc-server/>
- 关键监控指标：
  - QPS（每秒请求数）
  - 请求延迟分布（P50/P95/P99）
  - 错误率
  - 活跃连接数
  - 流请求数量
  - 健康检查状态

## 日志集成

### 1. 结构化日志配置

使用 Serilog 记录结构化日志：

```csharp
builder.Host.UseSerilog((context, loggerConfig) =>
{
    loggerConfig
        .Enrich.FromLogContext()
        .Enrich.WithProperty("ServiceName", "MyGrpcService")
        .WriteTo.Console()
        .WriteTo.File("logs/log-.txt", rollingInterval: RollingInterval.Day);
});
```

### 2. gRPC 日志记录

配置 gRPC 日志级别：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Grpc": "Information", // gRPC 基础日志
      "Grpc.AspNetCore": "Information" // ASP.NET Core gRPC 日志
    }
  }
}
```

### 3. 自定义日志中间件

添加全局日志中间件，记录所有 gRPC 请求：

```csharp
public class GrpcLoggingMiddleware : IGrpcServerInterceptor
{
    private readonly ILogger<GrpcLoggingMiddleware> _logger;

    public GrpcLoggingMiddleware(ILogger<GrpcLoggingMiddleware> logger)
    {
        _logger = logger;
    }

    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(TRequest request, ServerCallContext context, UnaryServerMethod<TRequest, TResponse> continuation)
    {
        var stopwatch = Stopwatch.StartNew();
        try
        {
            var response = await continuation(request, context);
            _logger.LogInformation(
                "gRPC 请求成功: 方法={Method}, 耗时={Duration}ms, 状态={StatusCode}",
                context.Method, stopwatch.ElapsedMilliseconds, context.Status.StatusCode);
            return response;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "gRPC 请求失败: 方法={Method}, 耗时={Duration}ms, 错误={Error}",
                context.Method, stopwatch.ElapsedMilliseconds, ex.Message);
            throw;
        }
    }
}

// 注册拦截器
builder.Services.AddGrpc(options =>
{
    options.Interceptors.Add<GrpcLoggingMiddleware>();
});
```

## 分布式追踪（OpenTelemetry）

集成 OpenTelemetry 实现分布式追踪：

1. 安装 NuGet 包：

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.GrpcNetClient
dotnet add package OpenTelemetry.Exporter.Jaeger
```

1. 配置 OpenTelemetry：

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracerProviderBuilder =>
    {
        tracerProviderBuilder
            .AddAspNetCore()
            .AddGrpcClient()
            .AddHttpClientInstrumentation()
            .AddJaegerExporter(options =>
            {
                options.AgentHost = "localhost";
                options.AgentPort = 6831;
                options.ServiceName = "MyGrpcService";
            });
    });
```

## Kubernetes 健康检查配置

在 Kubernetes 中配置 gRPC 服务的存活探针和就绪探针：

```yaml
livenessProbe:
  grpc:
    port: 5001
    service: "greet.Greeter" # 可选，检查特定服务
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3

readinessProbe:
  grpc:
    port: 5001
  initialDelaySeconds: 3
  periodSeconds: 5
```

## 告警规则配置

配置 Prometheus 告警规则，及时发现服务异常：

```yaml
groups:
- name: grpc_alerts
  rules:
  # 高错误率告警
  - alert: GrpcHighErrorRate
    expr: sum(rate(grpc_server_handled_total{grpc_code!="OK"}[5m])) / sum(rate(grpc_server_handled_total[5m])) > 0.05
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: gRPC 服务错误率过高
      description: "错误率达到 {{ $value | humanizePercentage }}，超过 5%"

  # 高延迟告警
  - alert: GrpcHighLatency
    expr: histogram_quantile(0.95, sum(rate(grpc_server_handled_duration_seconds_bucket[5m])) by (le, grpc_method)) > 1
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: gRPC 服务 P95 延迟过高
      description: "方法 {{ $labels.grpc_method }} P95 延迟达到 {{ $value }} 秒，超过 1 秒"

  # 服务不可用告警
  - alert: GrpcServiceDown
    expr: grpc_health_check_status{status="NOT_SERVING"} == 1
    for: 30s
    labels:
      severity: critical
    annotations:
      summary: gRPC 服务不可用
      description: "服务 {{ $labels.service }} 状态为 NOT_SERVING"
```

## 最佳实践

1. **分层健康检查**：分为 liveness（存活检查）和 readiness（就绪检查），liveness 检查服务是否运行，readiness 检查服务是否能处理请求
2. **合理设置检查间隔和超时**：避免过于频繁的健康检查影响服务性能，同时确保能及时发现服务异常
3. **包含所有依赖检查**：健康检查应该包含所有关键依赖（数据库、缓存、外部服务等）
4. **避免在健康检查中执行耗时操作**：健康检查应该快速返回，避免长时间阻塞
5. **监控黄金指标**：重点监控四个黄金指标：延迟、流量、错误率、饱和度
6. **采样日志和追踪**：生产环境建议对日志和追踪进行采样，减少性能开销
7. **告警分级**：将告警分为不同级别（Critical、Warning、Info），对不同级别采取不同的处理策略
8. **定期演练故障场景**：定期模拟服务故障，验证监控和告警机制的有效性

## 常见问题

### Q: 健康检查会影响服务性能吗？

A: 健康检查本身开销很小，只要避免在健康检查中执行耗时的操作，对服务性能影响可以忽略不计。建议健康检查的响应时间控制在 100ms 以内。

### Q: 如何实现健康检查的权限控制？

A: 可以在健康检查端点添加授权配置，只允许内部监控系统访问：

```csharp
app.MapHealthChecks("/health").RequireHost("internal-network");
// 或者使用 API Key 认证
app.MapHealthChecks("/health").RequireAuthorization("HealthCheckPolicy");
```

### Q: 健康检查失败时如何返回详细信息？

A: 自定义响应写入器可以返回详细的健康检查结果，包括每个检查项的状态、耗时、错误信息等，方便排查问题。

### Q: 如何监控 gRPC 流式请求？

A: Prometheus 指标会自动统计流式请求的消息数量、持续时间等指标，也可以通过自定义拦截器记录流式请求的详细信息。
