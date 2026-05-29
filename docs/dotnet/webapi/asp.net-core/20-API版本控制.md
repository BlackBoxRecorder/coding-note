---
title: "API版本控制"
description: "ASP.NET Core API 版本控制，包括 URL/Query/Header/媒体类型版本控制策略。"
slug: "dotnet/webapi/asp.net-core/api-versioning"
draft: false
---

# API版本控制

API一旦对外发布，就需要保持兼容性，否则会影响已经接入的客户端。版本控制是解决API迭代过程中兼容性问题的最佳实践，可以在不影响老用户的前提下发布新功能。本文将介绍ASP.NET Core中API版本控制的实现方式和最佳实践。

## 1. API版本控制基础

### 1.1 为什么需要版本控制

- **向后兼容**：修改API时不会影响已经在使用的老版本客户端
- **平滑升级**：客户端可以按需逐步升级到新版本，不需要强制同步升级
- **清晰的迭代路线**：每个版本的功能明确，方便管理和维护
- **灰度发布**：新版本可以先灰度给部分用户使用，验证稳定后再全量发布
- **历史版本可追溯**：可以查看各个历史版本的接口定义，方便排查问题

### 1.2 常见版本号命名规范

- **语义化版本**：`主版本号.次版本号.修订号`，比如`v1.2.3`，主版本号不兼容升级，次版本号新增功能，修订号bug修复
- **日期版本**：用发布日期作为版本号，比如`2024-01-01`，适合快速迭代的API
- **简单数字版本**：只用主版本号，比如`v1`、`v2`，简单清晰，适合大多数场景

> 推荐API只用主版本号，简单清晰，次版本号的兼容升级不需要改变版本号，保持向下兼容即可。

### 1.3 常见版本传递方式对比

| 方式 | 示例 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| **URL路径** | `/api/v1/products` | 简单直观，容易调试，缓存友好 | URL不整洁，版本号分散在各个URL | 大多数场景，对外公开API推荐 |
| **查询参数** | `/api/products?api-version=1` | URL干净，不需要修改路由 | 不美观，容易被遗漏，缓存相对麻烦 | 内部系统、简单场景 |
| **请求头** | `X-Api-Version: 1` | URL干净，不影响路由 | 调试麻烦，需要配置工具才能携带头，CDN缓存困难 | 内部API、移动端API |
| **Accept头** | `Accept: application/json;version=1` | 符合HTTP规范，利用内容协商 | 非常不直观，调试复杂，难以理解 | RESTful API purist场景 |

> 对外公开API优先选择URL路径方式，简单直观，开发者容易理解和使用。内部系统可以根据团队习惯选择请求头或者查询参数方式。

## 2. ASP.NET Core API版本控制配置

### 2.1 安装NuGet包

```bash
# 核心包
dotnet add package Microsoft.AspNetCore.Mvc.Versioning
# Swagger支持
dotnet add package Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer
```

### 2.2 基础配置

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加API版本控制服务
builder.Services.AddApiVersioning(options =>
{
    // 默认版本号
    options.DefaultApiVersion = new ApiVersion(1, 0);
    // 当客户端没有指定版本时，使用默认版本
    options.AssumeDefaultVersionWhenUnspecified = true;
    // 在响应头中返回支持的版本信息
    options.ReportApiVersions = true;
    // 版本号读取方式，支持多种方式同时使用
    options.ApiVersionReader = ApiVersionReader.Combine(
        // 从URL路径读取版本号
        new UrlSegmentApiVersionReader(),
        // 从查询参数读取，默认参数名api-version
        new QueryStringApiVersionReader("api-version"),
        // 从请求头读取
        new HeaderApiVersionReader("X-Api-Version"),
        // 从Accept头读取
        new MediaTypeApiVersionReader("version")
    );
    // 版本不匹配时的自定义响应
    options.ErrorResponses = new ProblemDetailsErrorResponseProvider
    {
        IncludeErrorDetails = builder.Environment.IsDevelopment()
    };
})
// 添加API Explorer支持，用于Swagger生成多版本文档
.AddApiExplorer(options =>
{
    // 版本号格式：v1，v2
    options.GroupNameFormat = "'v'VVV";
    // URL路径中的版本号替换
    options.SubstituteApiVersionInUrl = true;
});

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

### 2.3 配置URL路径版本控制（推荐）

```csharp
// 路由配置，[controller]前面加上v{version:apiVersion}
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")] // 标记该Controller的版本
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new { Version = "v1", Data = "产品列表v1" });
    }
}

// v2版本的Controller
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class ProductsV2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new { Version = "v2", Data = "产品列表v2", NewFeature = "新增字段" });
    }
}
```

访问示例：

- v1版本：`GET /api/v1/products`
- v2版本：`GET /api/v2/products`

### 2.4 配置请求头版本控制

```csharp
// 配置从请求头读取版本号
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = new HeaderApiVersionReader("X-Api-Version");
    // 其他配置同上
});

// Controller不需要在路由中包含版本号
[ApiController]
[Route("api/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")] // v1版本的实现
    public IActionResult GetV1()
    {
        return Ok(new { Version = "v1" });
    }

    [HttpGet]
    [MapToApiVersion("2.0")] // v2版本的实现
    public IActionResult GetV2()
    {
        return Ok(new { Version = "v2" });
    }
}
```

访问示例：

```http
GET /api/products
X-Api-Version: 1.0
```

## 3. 版本控制高级功能

### 3.1 同一个Controller多个版本

同一个Controller可以支持多个版本，不同版本的Action分开实现：

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")] // 支持多个版本
public class ProductsController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")]
    public IActionResult GetV1()
    {
        return Ok(new { Id = 1, Name = "产品名称" });
    }

    [HttpGet]
    [MapToApiVersion("2.0")]
    public IActionResult GetV2()
    {
        return Ok(new { Id = 1, Name = "产品名称", Price = 99.9, Stock = 100 });
    }

    // 两个版本都支持的接口
    [HttpPost]
    public IActionResult Create([FromBody] ProductDto dto)
    {
        return Ok();
    }
}
```

### 3.2 版本弃用与 sunset 通知

当旧版本不再维护时，可以标记为Deprecated，通知用户升级：

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0", Deprecated = true)] // 标记v1版本已废弃
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    // ...
}
```

当用户访问v1版本时，响应头会返回：

```
api-supported-versions: 2.0
api-deprecated-versions: 1.0
```

还可以添加更详细的弃用通知，告诉用户什么时候停止服务，新版本地址：

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.Policies.Sunset(1.0)
        .Effective(DateTimeOffset.Now.AddMonths(6)) // 6个月后停止支持
        .Link("https://docs.example.com/v2-migration", "text/html")
        .Title("版本升级指南");
});
```

响应头会返回：

```
sunset: Wed, 01 Jan 2025 00:00:00 GMT
link: <https://docs.example.com/v2-migration>; rel="alternate"; type="text/html"; title="版本升级指南"
```

### 3.3 版本范围匹配

支持版本范围匹配，比如客户端指定版本1.*，可以匹配所有1.x版本：

```csharp
[ApiVersionNeutral] // 不区分版本的Controller，所有版本都可以访问
[Route("api/[controller]")]
public class CommonController : ControllerBase
{
    // 健康检查、公共接口等不需要版本控制的接口放这里
    [HttpGet("health")]
    public IActionResult Health()
    {
        return Ok();
    }
}
```

### 3.4 按版本选择不同实现

可以根据版本号注入不同的服务实现：

```csharp
// 注册不同版本的服务
builder.Services.AddScoped<IProductService, ProductServiceV1>(sp =>
{
    var httpContext = sp.GetRequiredService<IHttpContextAccessor>().HttpContext;
    var version = httpContext?.GetRequestedApiVersion();
    return version?.MajorVersion == 1 ? new ProductServiceV1() : null;
});
builder.Services.AddScoped<IProductService, ProductServiceV2>();
```

## 4. Swagger 多版本集成

配置Swagger显示多版本的API文档：

### 4.1 配置Swagger生成多版本文档

```csharp
builder.Services.AddSwaggerGen(options =>
{
    // 获取所有API版本信息
    var provider = builder.Services.BuildServiceProvider().GetRequiredService<IApiVersionDescriptionProvider>();
    
    foreach (var description in provider.ApiVersionDescriptions)
    {
        options.SwaggerDoc(description.GroupName, new OpenApiInfo
        {
            Title = $"WebAPI {description.ApiVersion}",
            Version = description.ApiVersion.ToString(),
            Description = description.IsDeprecated ? "该版本已废弃，请升级到新版本" : "最新版本"
        });
    }
    
    // 添加Bearer认证等其他配置...
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        var provider = app.Services.GetRequiredService<IApiVersionDescriptionProvider>();
        
        foreach (var description in provider.ApiVersionDescriptions)
        {
            options.SwaggerEndpoint(
                $"/swagger/{description.GroupName}/swagger.json",
                description.GroupName.ToUpperInvariant());
        }
    });
}
```

配置完成后，打开Swagger UI，右上角可以选择不同版本的API文档，查看对应版本的接口定义。

## 5. 最佳实践

### 5.1 版本设计最佳实践

- **从第一个版本就开始控制**：不要等API要升级了才考虑版本控制，一开始就要规划好
- **尽量保持向后兼容**：非必要不升级主版本号，小版本升级要保持向下兼容
- **版本号简单清晰**：优先使用v1、v2这种简单数字版本，不要搞复杂的版本号规则
- **不要频繁升级版本**：版本升级会增加客户端的负担，尽量把多个不兼容的修改合并到一个大版本
- **废弃版本提前通知**：旧版本停止服务前至少提前3个月通知，给出充足的升级时间

### 5.2 API升级兼容策略

- **兼容新增**：新版本只新增字段，不删除和修改原有字段，老客户端可以正常解析
- **字段扩展**：使用扩展性强的序列化格式，比如JSON，新增字段不影响老客户端
- **并行运行**：多个版本并行运行一段时间，等老客户端都升级了再下线旧版本
- **灰度发布**：新版本先给少量用户使用，验证没有问题再逐步扩大范围

### 5.3 版本管理流程

1. **新版本规划**：确定新版本的功能范围，是否需要不兼容升级
2. **开发实现**：开发新版本API，尽量复用原有逻辑，避免重复代码
3. **文档更新**：更新API文档，说明版本差异和升级指南
4. **灰度发布**：先灰度给内部用户和测试用户使用，收集反馈
5. **全量发布**：验证稳定后全量发布新版本，通知老用户升级
6. **旧版本废弃**：旧版本逐步减少流量，通知用户升级，到期下线
7. **下线确认**：确认没有流量访问旧版本后，彻底下线旧版本代码

### 5.4 避免常见的版本控制坑

- **不要在版本号中包含环境信息**：比如v1-dev、v1-test，版本号应该是环境无关的
- **不要混用多种版本传递方式**：选定一种方式后统一使用，避免同时支持多种方式导致混乱
- **不要在接口逻辑中写大量版本判断**：版本差异尽量通过不同的Controller或者服务实现来隔离，不要在同一个方法里写很多if(version ==1)的判断
- **不要无限期保留旧版本**：旧版本长期维护会增加技术债务，合理设置生命周期，及时下线
- **不要在版本升级时修改接口语义**：相同的HTTP方法和路径在不同版本中的语义应该保持一致，比如GET /products在v1是获取产品列表，v2就不要改成创建产品

## 6. 多版本部署方案

### 6.1 同实例多版本

所有版本部署在同一个服务实例中，通过路由或者版本头区分，适合版本差异不大，升级频率不高的场景。

- 优点：部署简单，运维成本低
- 缺点：版本之间会互相影响，一个版本出问题可能影响所有版本

### 6.2 多实例多版本

每个版本独立部署，通过网关路由到不同版本的实例，适合版本差异大，迭代快的场景。

- 优点：版本之间完全隔离，互不影响，可以单独扩缩容
- 缺点：运维成本高，需要管理多个版本的部署
- 技术方案：使用网关（Kong、APISIX、Ocelot）根据版本号路由到对应的服务实例

### 6.3 灰度发布方案

新版本只给部分用户使用，逐步扩大范围：

- **基于用户ID灰度**：按用户ID的哈希值切分，一定比例的用户使用新版本
- **基于地域灰度**：特定地区的用户先使用新版本
- **基于白名单灰度**：只允许白名单内的用户访问新版本
- **基于流量比例灰度**：一定比例的流量切到新版本

## 总结

API版本控制是对外服务的必备功能，可以大幅降低迭代过程中的兼容性风险：

1. 对外公开API优先选择URL路径版本方式，简单直观，开发者友好
2. ASP.NET Core的版本控制组件功能强大，配置灵活，支持多种版本传递方式
3. 多版本API的Swagger集成可以方便地查看各个版本的接口文档
4. 版本废弃要提前通知用户，给出足够的升级缓冲时间
5. 合理的版本管理流程可以平衡迭代速度和兼容性，提升开发者体验

下一篇我们将学习RESTful API设计最佳实践，设计规范、易用、易维护的API。
