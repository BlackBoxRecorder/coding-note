---
title: "Minimal API 开发指南"
description: "ASP.NET Core Minimal API 开发指南，包括路由处理、参数绑定、依赖注入和分组。"
slug: "dotnet/webapi/asp.net-core/minimal-api"
draft: false
---

# Minimal API 开发指南

Minimal API 是 .NET 6 引入的一种轻量级、高生产力的 API 开发模式，它简化了传统基于控制器的 WebAPI 开发流程，减少了样板代码，让开发者能够用最少的代码快速构建 HTTP 服务。

## 什么是 Minimal API？

Minimal API 提供了一种更简洁的方式来构建 WebAPI，它的核心特点是：

- 无需创建控制器类，直接在 Program.cs 中定义 API 端点
- 减少了大量样板代码（比如控制器类、Startup.cs 等）
- 性能更优，启动速度更快
- 学习曲线更平缓，入门更容易
- 完全兼容 ASP.NET Core 的所有功能（依赖注入、中间件、认证授权等）

### Minimal API vs 传统控制器模式对比

| 特性 | Minimal API | 控制器模式 |
|------|-------------|------------|
| 代码量 | 极少，无需控制器类 | 较多，需要创建控制器类 |
| 启动速度 | 更快 | 相对较慢 |
| 路由定义 | 在 Program.cs 中集中定义 | 分散在各个控制器中 |
| 适合场景 | 小型服务、微服务、简单API、原型开发 | 大型项目、复杂API、需要良好组织结构的项目 |
| 功能支持 | 完全支持所有ASP.NET Core功能 | 完全支持所有ASP.NET Core功能 |
| 可维护性 | 适合小型项目，大型项目可能会导致Program.cs过于臃肿 | 组织结构清晰，适合大型项目 |
| 学习成本 | 更低，上手更快 | 相对较高，需要理解控制器、路由等概念 |

## 第一个 Minimal API 项目

### 创建项目

使用 .NET CLI 创建 Minimal API 项目：

```shell
dotnet new web -n MyMinimalApi
```

注意：使用 `web` 模板而不是 `webapi` 模板，`web` 模板是专门为 Minimal API 设计的。

### 项目结构

创建完成后，项目结构非常简洁：

```
MyMinimalApi/
├── Properties/
│   └── launchSettings.json
├── appsettings.json
├── appsettings.Development.json
├── Program.cs
└── MyMinimalApi.csproj
```

### Program.cs 内容

默认生成的 Program.cs 代码非常简洁：

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```

这就是一个完整的 Minimal API 项目！短短 4 行代码就实现了一个返回 "Hello World!" 的 API 端点。

### 运行项目

```shell
dotnet run
```

访问 `http://localhost:5000` 就会看到 "Hello World!" 的响应。

## 基本 API 定义

Minimal API 使用 `Map{HttpMethod}` 系列方法来定义 API 端点：

| 方法 | HTTP 方法 | 说明 |
|------|-----------|------|
| `MapGet` | GET | 定义 GET 请求端点 |
| `MapPost` | POST | 定义 POST 请求端点 |
| `MapPut` | PUT | 定义 PUT 请求端点 |
| `MapDelete` | DELETE | 定义 DELETE 请求端点 |
| `MapPatch` | PATCH | 定义 PATCH 请求端点 |
| `MapMethods` | 任意 | 支持自定义 HTTP 方法组合 |

### 示例：完整的 CRUD API

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加服务到容器
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// 配置中间件
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

// 模拟数据存储
var todos = new List<Todo>
{
    new Todo { Id = 1, Title = "学习 Minimal API", IsCompleted = false },
    new Todo { Id = 2, Title = "编写示例代码", IsCompleted = false }
};

// GET: 获取所有待办事项
app.MapGet("/api/todos", () => Results.Ok(todos))
   .WithName("GetAllTodos")
   .WithOpenApi();

// GET: 根据ID获取单个待办事项
app.MapGet("/api/todos/{id:int}", (int id) =>
{
    var todo = todos.FirstOrDefault(t => t.Id == id);
    return todo != null ? Results.Ok(todo) : Results.NotFound();
})
.WithName("GetTodoById")
.WithOpenApi();

// POST: 创建新的待办事项
app.MapPost("/api/todos", (Todo todo) =>
{
    todo.Id = todos.Max(t => t.Id) + 1;
    todos.Add(todo);
    return Results.CreatedAtRoute("GetTodoById", new { id = todo.Id }, todo);
})
.WithName("CreateTodo")
.WithOpenApi();

// PUT: 更新待办事项
app.MapPut("/api/todos/{id:int}", (int id, Todo todo) =>
{
    if (id != todo.Id) return Results.BadRequest();
    
    var existingTodo = todos.FirstOrDefault(t => t.Id == id);
    if (existingTodo == null) return Results.NotFound();
    
    existingTodo.Title = todo.Title;
    existingTodo.IsCompleted = todo.IsCompleted;
    
    return Results.NoContent();
})
.WithName("UpdateTodo")
.WithOpenApi();

// DELETE: 删除待办事项
app.MapDelete("/api/todos/{id:int}", (int id) =>
{
    var todo = todos.FirstOrDefault(t => t.Id == id);
    if (todo == null) return Results.NotFound();
    
    todos.Remove(todo);
    return Results.NoContent();
})
.WithName("DeleteTodo")
.WithOpenApi();

app.Run();

// 模型类
class Todo
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public bool IsCompleted { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

### 方法链说明

- `WithName("GetAllTodos")`：为端点指定名称，用于生成 URL
- `WithOpenApi()`：为端点生成 OpenAPI 文档，显示在 Swagger 中
- 还可以链式添加其他配置，比如授权要求、响应类型说明等

## 参数绑定

Minimal API 的参数绑定非常灵活，支持多种来源的参数绑定：

### 1. 路由参数

从 URL 路由中获取参数：

```csharp
// 请求 URL：/api/todos/123
app.MapGet("/api/todos/{id}", (int id) =>
{
    // id = 123
    return Results.Ok(id);
});
```

### 2. 查询字符串参数

从 URL 查询字符串中获取参数：

```csharp
// 请求 URL：/api/todos?page=1&pageSize=10
app.MapGet("/api/todos", (int page = 1, int pageSize = 10) =>
{
    // page = 1, pageSize = 10
    return Results.Ok(new { page, pageSize });
});
```

### 3. 请求体参数

从 POST/PUT 请求的 JSON 体中获取参数：

```csharp
// 请求体：{ "title": "新任务", "isCompleted": false }
app.MapPost("/api/todos", (Todo todo) =>
{
    // todo 会自动绑定为请求体中的 JSON 对象
    return Results.Created($"/api/todos/{todo.Id}", todo);
});
```

### 4. 表单参数

从表单提交中获取参数：

```csharp
// Content-Type: application/x-www-form-urlencoded
app.MapPost("/api/upload", (IFormFile file) =>
{
    // 处理文件上传
    return Results.Ok(new { file.FileName, file.Length });
})
.DisableAntiforgery(); // 禁用防伪令牌验证（如果需要）
```

### 5. 请求头参数

从 HTTP 请求头中获取参数：

```csharp
app.MapGet("/api/user-agent", ([FromHeader(Name = "User-Agent")] string userAgent) =>
{
    return Results.Ok(new { UserAgent = userAgent });
});
```

### 6. 显式指定绑定来源

可以使用特性显式指定参数的绑定来源：

- `[FromRoute]`：从路由中绑定
- `[FromQuery]`：从查询字符串绑定
- `[FromBody]`：从请求体绑定
- `[FromForm]`：从表单绑定
- `[FromHeader]`：从请求头绑定
- `[FromServices]`：从依赖注入容器中获取服务

```csharp
app.MapGet("/api/{id}", ([FromRoute] int id, [FromQuery] string? filter, [FromServices] ILogger<Program> logger) =>
{
    logger.LogInformation("请求ID: {Id}", id);
    return Results.Ok(new { id, filter });
});
```

## 返回响应

Minimal API 使用 `Results` 静态类来生成各种类型的 HTTP 响应：

### 常用的响应方法

| 方法 | 状态码 | 说明 |
|------|--------|------|
| `Results.Ok()` | 200 | 请求成功，返回数据 |
| `Results.Created()` | 201 | 资源创建成功 |
| `Results.NoContent()` | 204 | 请求成功但没有返回内容 |
| `Results.Redirect()` | 301/302 | 重定向 |
| `Results.BadRequest()` | 400 | 请求参数错误 |
| `Results.Unauthorized()` | 401 | 未授权 |
| `Results.Forbid()` | 403 | 禁止访问 |
| `Results.NotFound()` | 404 | 资源不存在 |
| `Results.Conflict()` | 409 | 资源冲突 |
| `Results.ValidationProblem()` | 400 | 验证失败，返回验证错误 |
| `Results.Problem()` | 500 | 服务器内部错误 |
| `Results.Json()` | 200 | 返回 JSON 数据 |
| `Results.File()` | 200 | 返回文件 |
| `Results.Text()` | 200 | 返回纯文本 |
| `Results.Content()` | 200 | 返回自定义内容 |

### 示例

```csharp
// 返回200 OK和JSON数据
app.MapGet("/api/hello", () => Results.Ok(new { Message = "Hello World!" }));

// 返回404 NotFound
app.MapGet("/api/todos/{id}", (int id) => Results.NotFound("任务不存在"));

// 返回创建成功的响应
app.MapPost("/api/todos", (Todo todo) => Results.Created($"/api/todos/{todo.Id}", todo));

// 返回验证错误
app.MapPost("/api/todos", (Todo todo) =>
{
    if (string.IsNullOrEmpty(todo.Title))
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            { "Title", new[] { "标题不能为空" } }
        });
    }
    // ...
});
```

## 依赖注入

Minimal API 完全支持依赖注入，有两种注入方式：

### 1. 构造函数注入

在 Program.cs 中注册服务，然后在端点委托中直接注入：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 注册服务
builder.Services.AddScoped<ITodoService, TodoService>();
builder.Services.AddDbContext<AppDbContext>(options => 
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();

// 在端点中注入服务
app.MapGet("/api/todos", async (ITodoService todoService) =>
{
    var todos = await todoService.GetAllAsync();
    return Results.Ok(todos);
});
```

### 2. [FromServices] 特性注入

也可以使用 `[FromServices]` 特性显式注入：

```csharp
app.MapGet("/api/todos", async ([FromServices] ITodoService todoService, [FromServices] AppDbContext dbContext) =>
{
    // 使用服务
});
```

## 中间件配置

Minimal API 的中间件配置和传统 WebAPI 完全相同，在 Program.cs 中使用 `app.Use{Middleware}` 方法配置：

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

// 异常处理中间件
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();
// ... 其他中间件

app.Run();
```

## 端点过滤器（Endpoint Filters）

Minimal API 支持端点过滤器，类似传统控制器中的过滤器，可以在端点执行前后添加自定义逻辑，比如日志记录、参数验证、权限检查等。

### 1. 自定义过滤器

```csharp
public class LoggingFilter : IEndpointFilter
{
    private readonly ILogger<LoggingFilter> _logger;

    public LoggingFilter(ILogger<LoggingFilter> logger)
    {
        _logger = logger;
    }

    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var endpointName = context.HttpContext.GetEndpoint()?.DisplayName;
        _logger.LogInformation("开始执行端点: {EndpointName}", endpointName);
        
        try
        {
            var result = await next(context);
            _logger.LogInformation("端点执行成功: {EndpointName}", endpointName);
            return result;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "端点执行失败: {EndpointName}", endpointName);
            throw;
        }
    }
}
```

### 2. 注册过滤器

```csharp
// 全局注册，应用到所有端点
builder.Services.AddEndpointFilter<LoggingFilter>();

// 或者只应用到特定端点
app.MapGet("/api/todos", () => { /* ... */ })
   .AddEndpointFilter<LoggingFilter>();
```

### 3. 内联过滤器

也可以直接在端点上定义内联过滤器：

```csharp
app.MapGet("/api/todos", () => { /* ... */ })
   .AddEndpointFilter(async (context, next) =>
   {
       // 执行前逻辑
       var result = await next(context);
       // 执行后逻辑
       return result;
   });
```

## 路由组（Route Groups）

当 API 端点较多时，可以使用路由组来组织相关的端点，共享路由前缀、过滤器等配置：

```csharp
// 创建路由组，所有端点的前缀都是 /api/todos
var todoGroup = app.MapGroup("/api/todos");

// 为组添加统一的过滤器
todoGroup.AddEndpointFilter<LoggingFilter>();
todoGroup.RequireAuthorization(); // 组内所有端点都需要授权

// 定义组内的端点
todoGroup.MapGet("", () => { /* 路径：/api/todos */ });
todoGroup.MapGet("{id}", (int id) => { /* 路径：/api/todos/{id} */ });
todoGroup.MapPost("", (Todo todo) => { /* 路径：/api/todos */ });
todoGroup.MapPut("{id}", (int id, Todo todo) => { /* 路径：/api/todos/{id} */ });
todoGroup.MapDelete("{id}", (int id) => { /* 路径：/api/todos/{id} */ });
```

路由组还可以嵌套：

```csharp
var apiGroup = app.MapGroup("/api");
var v1Group = apiGroup.MapGroup("/v1");
var todosV1Group = v1Group.MapGroup("/todos"); // 路径前缀：/api/v1/todos
```

## 认证与授权

Minimal API 支持和传统控制器完全相同的认证授权机制：

### 1. 配置认证服务

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

builder.Services.AddAuthorization();
```

### 2. 添加认证授权中间件

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

### 3. 为端点添加授权要求

```csharp
// 单个端点需要授权
app.MapGet("/api/todos", () => { /* ... */ })
   .RequireAuthorization();

// 或者要求特定的角色或策略
app.MapGet("/api/admin", () => { /* ... */ })
   .RequireAuthorization("AdminPolicy");

// 路由组中的所有端点都需要授权
var adminGroup = app.MapGroup("/api/admin")
                    .RequireAuthorization("AdminPolicy");
```

## Swagger/OpenAPI 支持

Minimal API 原生支持 Swagger/OpenAPI，只需要添加以下配置：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 添加Swagger服务
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// 启用Swagger中间件
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// 为每个端点添加 WithOpenApi() 来生成文档
app.MapGet("/api/todos", () => { /* ... */ })
   .WithName("GetAllTodos")
   .WithDescription("获取所有待办事项")
   .WithOpenApi();
```

## Minimal API 项目结构最佳实践

当项目逐渐变大时，为了避免 Program.cs 过于臃肿，可以采用以下方式组织代码：

### 1. 分文件定义端点

将不同业务模块的端点定义在单独的文件中：

```
MyMinimalApi/
├── Endpoints/
│   ├── TodoEndpoints.cs
│   ├── UserEndpoints.cs
│   └── ProductEndpoints.cs
├── Program.cs
└── ...
```

### 2. 编写扩展方法注册端点

```csharp
// TodoEndpoints.cs
public static class TodoEndpoints
{
    public static void MapTodoEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/todos");
        
        group.MapGet("", GetAll);
        group.MapGet("{id}", GetById);
        group.MapPost("", Create);
        group.MapPut("{id}", Update);
        group.MapDelete("{id}", Delete);
    }

    private static IResult GetAll(ITodoService service) { /* ... */ }
    private static IResult GetById(int id, ITodoService service) { /* ... */ }
    private static IResult Create(Todo todo, ITodoService service) { /* ... */ }
    private static IResult Update(int id, Todo todo, ITodoService service) { /* ... */ }
    private static IResult Delete(int id, ITodoService service) { /* ... */ }
}
```

### 3. 在 Program.cs 中注册

```csharp
var app = builder.Build();

// 注册各个模块的端点
app.MapTodoEndpoints();
app.MapUserEndpoints();
app.MapProductEndpoints();

app.Run();
```

## 性能优化技巧

1. **使用编译后的路由**：.NET 7+ 默认启用了编译后的路由，性能比传统反射路由提升 30% 以上
2. **使用 Source Generators**：比如 JSON 序列化 Source Generator、Swagger 文档生成器等，减少运行时反射开销
3. **避免在端点委托中使用闭包捕获外部变量**：会导致额外的性能开销
4. **使用值类型参数**：减少堆分配
5. **启用 AOT 编译**：.NET 7+ 支持原生 AOT 编译，启动速度更快，内存占用更低

## 适用场景

### 适合使用 Minimal API 的场景

- 小型微服务
- 简单的 CRUD API
- 快速原型开发
- 函数计算/Serverless 服务
- 对启动速度和性能要求较高的场景
- 个人项目、学习项目

### 适合使用传统控制器模式的场景

- 大型企业级项目
- 复杂的业务逻辑
- 需要良好的代码组织结构
- 需要使用过滤器、模型绑定等高级功能的复杂场景
- 团队协作开发，需要清晰的代码分层

## 总结

在本文中，我们学习了：

1. Minimal API 的基本概念和优势
2. Minimal API 和传统控制器模式的对比
3. 如何创建第一个 Minimal API 项目
4. 如何定义各种 API 端点和路由
5. 参数绑定的多种方式和使用方法
6. 如何返回各种类型的 HTTP 响应
7. 依赖注入的使用方式
8. 中间件和端点过滤器的配置
9. 路由组的使用，如何组织大型项目的端点
10. 认证授权和 Swagger 支持
11. Minimal API 项目的最佳实践和适用场景

Minimal API 作为一种轻量级的 API 开发模式，特别适合快速构建简单、高性能的 HTTP 服务。在实际项目中，可以根据项目的复杂度和团队的技术栈选择合适的开发模式。
