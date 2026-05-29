---
title: "Flurl - 流畅风格HTTP客户端"
description: "Flurl HTTP 客户端库使用指南，包括流式 API、JSON 处理、错误处理和测试。"
slug: "dotnet/http-client/flurl"
draft: false
---

Flurl是.NET生态中非常流行的HTTP客户端库，它通过链式流畅API极大地简化了HTTP请求的编写，同时提供了强大的功能和良好的可测试性。

## 什么是Flurl

Flurl是"Fluent URL"的缩写，它提供了一套类型安全的API来构建URL和发送HTTP请求。它基于HttpClient封装，但提供了更友好的使用体验和更多功能特性。

### 核心优势

1. **流畅链式API**：代码简洁易读，符合直觉
2. **内置JSON序列化/反序列化**：无需手动处理序列化
3. **优秀的可测试性**：提供专门的测试库，方便模拟HTTP响应
4. **全面的异步支持**：所有操作都有异步版本
5. **丰富的扩展功能**：重试、超时、Cookie管理、文件上传等
6. **HttpClientFactory集成**：完美支持ASP.NET Core依赖注入

### Flurl vs 原生HttpClient

| 特性 | Flurl | 原生HttpClient |
| ---- | ----- | -------------- |
| API风格 | 流畅链式 | 命令式 |
| URL构建 | 类型安全，链式构建 | 手动拼接字符串 |
| JSON处理 | 内置支持，直接反序列化 | 需要手动处理 |
| 错误处理 | 强类型异常，简化处理 | 需要手动检查状态码 |
| 可测试性 | 内置测试支持，方便模拟 | 需要额外封装 |
| 高级特性 | 内置重试、Polly集成、Cookie管理等 | 需要手动实现 |

## 快速开始

### 安装NuGet包

在项目中安装Flurl.Http包：

```bash
# .NET CLI
dotnet add package Flurl.Http

# Package Manager
Install-Package Flurl.Http
```

### 最简单的GET请求

```csharp
using Flurl.Http;

public async Task<string> GetExampleAsync()
{
    // 发送GET请求并返回字符串响应
    string result = await "https://api.example.com/users"
        .GetStringAsync();
    
    return result;
}
```

### GET请求并反序列化为对象

```csharp
public record User(int Id, string Name, string Email);

public async Task<User> GetUserAsync(int userId)
{
    // 自动反序列化JSON响应
    User user = await "https://api.example.com"
        .AppendPathSegment("users")
        .AppendPathSegment(userId)
        .GetJsonAsync<User>();
    
    return user;
}
```

### 基础POST请求

```csharp
public async Task<User> CreateUserAsync(User newUser)
{
    // 发送POST请求，自动序列化请求体
    User createdUser = await "https://api.example.com/users"
        .PostJsonAsync(newUser)
        .ReceiveJson<User>();
    
    return createdUser;
}
```

## 核心特性详解

### URL构建

Flurl提供了非常方便的URL构建API，避免手动拼接字符串的错误：

```csharp
// 基础URL构建
var url = "https://api.example.com"
    .AppendPathSegment("users")          // 添加路径段
    .AppendPathSegment(123)              // 支持数值类型
    .AppendPathSegments("orders", "active") // 多个路径段
    .SetQueryParam("page", 1)            // 添加查询参数
    .SetQueryParam("pageSize", 20)
    .SetQueryParams(new { sort = "name", order = "asc" }) // 批量添加
    .ToString();

// 结果：https://api.example.com/users/123/orders/active?page=1&pageSize=20&sort=name&order=asc
```

### HTTP方法支持

Flurl支持所有常见的HTTP方法：

```csharp
// GET
var result = await url.GetJsonAsync<T>();

// POST
var result = await url.PostJsonAsync(data).ReceiveJson<T>();

// PUT
var result = await url.PutJsonAsync(data).ReceiveJson<T>();

// PATCH
var result = await url.PatchJsonAsync(data).ReceiveJson<T>();

// DELETE
await url.DeleteAsync();

// HEAD
var response = await url.HeadAsync();

// OPTIONS
var response = await url.OptionsAsync();
```

### 请求头设置

```csharp
var user = await "https://api.example.com/users"
    .WithHeader("Authorization", "Bearer your-token") // 添加单个请求头
    .WithHeaders(new {                                    // 批量添加
        Accept = "application/json",
        UserAgent = "MyApp/1.0"
    })
    .WithOAuthBearerToken("your-token") // 快捷添加Bearer令牌
    .WithBasicAuth("username", "password") // 基础认证
    .GetJsonAsync<User>();
```

### 查询参数

```csharp
var users = await "https://api.example.com/users"
    .SetQueryParam("page", 1)
    .SetQueryParam("pageSize", 20)
    .SetQueryParam("isActive", true)
    .SetQueryParams(new[] { 1, 2, 3 }, "roleIds") // 数组参数
    .GetJsonAsync<List<User>>();
```

### 请求体格式

Flurl支持多种请求体格式：

#### JSON请求体

```csharp
var user = new { Name = "张三", Email = "zhangsan@example.com" };
var result = await url.PostJsonAsync(user);
```

#### 表单数据

```csharp
var result = await url.PostUrlEncodedAsync(new
{
    Username = "zhangsan",
    Password = "password123",
    RememberMe = true
});
```

#### 字符串内容

```csharp
var result = await url.PostStringAsync("<xml>content</xml>");
```

#### 自定义HttpContent

```csharp
var content = new StringContent("custom content", Encoding.UTF8, "text/plain");
var result = await url.PostAsync(content);
```

## 响应处理

### 接收JSON响应

```csharp
// 直接反序列化为指定类型
var user = await url.GetJsonAsync<User>();

// 接收动态类型
dynamic result = await url.GetJsonAsync();
Console.WriteLine(result.name);
```

### 获取原始响应内容

```csharp
// 字符串响应
string html = await url.GetStringAsync();

// 字节数组
byte[] fileContent = await url.GetBytesAsync();

// 流
Stream stream = await url.GetStreamAsync();
```

### 获取HttpResponseMessage

如果你需要访问完整的响应信息：

```csharp
using var response = await url.GetAsync();

// 获取状态码
int statusCode = (int)response.StatusCode;
bool isSuccess = response.ResponseMessage.IsSuccessStatusCode;

// 获取响应头
if (response.Headers.TryGetValues("X-Total-Count", out var values))
{
    int totalCount = int.Parse(values.First());
}

// 手动读取内容
string content = await response.GetStringAsync();
```

### 状态码处理

```csharp
try
{
    var user = await url.GetJsonAsync<User>();
}
catch (FlurlHttpException ex)
{
    if (ex.StatusCode == 404)
    {
        // 处理资源不存在
        Console.WriteLine("用户不存在");
    }
    else if (ex.StatusCode == 401)
    {
        // 处理未授权
        Console.WriteLine("需要登录");
    }
    else if (ex.StatusCode >= 500)
    {
        // 处理服务器错误
        Console.WriteLine("服务器错误");
    }
    
    // 获取错误响应内容
    string errorContent = await ex.GetResponseStringAsync();
    var error = await ex.GetResponseJsonAsync<Error>();
}
```

## 错误处理

### FlurlHttpException

所有HTTP错误都会抛出`FlurlHttpException`或其子类：

```csharp
try
{
    var result = await url.GetAsync();
}
catch (FlurlHttpTimeoutException ex)
{
    // 请求超时
    Console.WriteLine("请求超时，请稍后重试");
}
catch (FlurlHttpException ex)
{
    // 其他HTTP错误
    Console.WriteLine($"HTTP错误: {ex.StatusCode}");
    Console.WriteLine($"错误信息: {ex.Message}");
    
    // 获取错误响应
    var error = await ex.GetResponseJsonAsync<ApiError>();
    Console.WriteLine($"错误详情: {error?.Message}");
}
catch (HttpRequestException ex)
{
    // 网络层错误
    Console.WriteLine($"网络错误: {ex.Message}");
}
```

### 超时设置

```csharp
// 全局设置默认超时（10秒）
FlurlHttp.Configure(settings =>
{
    settings.Timeout = TimeSpan.FromSeconds(10);
});

// 单次请求超时设置
var result = await url
    .WithTimeout(TimeSpan.FromSeconds(30)) // 本次请求超时30秒
    .GetAsync();
```

### 重试策略

Flurl内置了简单的重试功能，也可以集成Polly：

```csharp
// 简单重试：失败后最多重试3次，每次间隔1秒
var result = await url
    .AllowHttpStatus("4xx,5xx") // 允许4xx和5xx状态码不抛出异常
    .SetQueryParam("retry", true)
    .GetAsync()
    .RetryAsync(3, (ex, i) => Task.Delay(1000));

// 使用Polly进行更复杂的重试策略
var policy = Policy
    .Handle<FlurlHttpException>(ex => ex.StatusCode >= 500)
    .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt)));

var result = await policy.ExecuteAsync(async () =>
{
    return await url.GetJsonAsync<Result>();
});
```

## 高级特性

### Cookie管理

```csharp
// 持久化Cookie容器
var cookies = new CookieJar();

// 登录请求会自动保存返回的Cookie
await "https://api.example.com/login"
    .PostUrlEncodedAsync(new { Username = "admin", Password = "123456" })
    .ReceiveCookies(cookies);

// 后续请求自动携带Cookie
var userInfo = await "https://api.example.com/user/info"
    .WithCookies(cookies)
    .GetJsonAsync<UserInfo>();
```

### 文件上传

```csharp
// 上传单个文件
var result = await "https://api.example.com/upload"
    .PostMultipartAsync(mp => mp
        .AddString("name", "头像")
        .AddFile("avatar", "/path/to/avatar.jpg", "image/jpeg")
    );

// 上传多个文件
var result = await "https://api.example.com/batch-upload"
    .PostMultipartAsync(mp =>
    {
        mp.AddFile("file1", "/path/to/file1.pdf");
        mp.AddFile("file2", "/path/to/file2.pdf");
        mp.AddFormValue("description", "批量上传的文件");
    });
```

### 文件下载

```csharp
// 下载文件到本地路径
await "https://example.com/files/report.pdf"
    .DownloadFileAsync("/local/path/save/to", "report.pdf");

// 下载并获取字节数组
byte[] fileBytes = await "https://example.com/files/report.pdf"
    .GetBytesAsync();
```

### HTTP客户端工厂集成

在ASP.NET Core中，推荐使用HttpClientFactory来管理HttpClient的生命周期：

```csharp
// Program.cs中配置
builder.Services.AddFlurlClient();

// 在服务中使用
public class UserService
{
    private readonly IFlurlClient _flurlClient;
    
    public UserService(IFlurlClientFactory flurlClientFactory)
    {
        _flurlClient = flurlClientFactory.Get("https://api.example.com");
    }
    
    public async Task<User> GetUserAsync(int userId)
    {
        return await _flurlClient.Request("users", userId)
            .GetJsonAsync<User>();
    }
}
```

### 依赖注入

ASP.NET Core原生依赖注入支持：

```csharp
// 配置
builder.Services.AddFlurlClient(options =>
{
    options.BaseUrl = "https://api.example.com";
    options.Timeout = TimeSpan.FromSeconds(30);
    options.WithHeader("Accept", "application/json");
});

// 使用
public class OrderService
{
    private readonly IFlurlClient _apiClient;
    
    public OrderService(IFlurlClient apiClient)
    {
        _apiClient = apiClient;
    }
    
    public async Task<List<Order>> GetOrdersAsync()
    {
        return await _apiClient.Request("orders")
            .SetQueryParam("status", "completed")
            .GetJsonAsync<List<Order>>();
    }
}
```

## 测试与模拟

Flurl提供了专门的测试库，可以非常方便地模拟HTTP响应，无需依赖真实的外部服务。

### 安装测试包

```bash
dotnet add package Flurl.Http.Testing
```

### 单元测试示例

```csharp
using Flurl.Http.Testing;
using Xunit;

public class UserServiceTests
{
    [Fact]
    public async Task GetUserAsync_ReturnsUser_WhenIdExists()
    {
        // 模拟HTTP请求
        using var httpTest = new HttpTest();
        
        // 设置期望的响应
        var expectedUser = new User 
        { 
            Id = 1, 
            Name = "张三", 
            Email = "zhangsan@example.com" 
        };
        httpTest
            .ForCallsTo("https://api.example.com/users/1")
            .RespondWithJson(expectedUser, 200);
        
        // 执行测试
        var service = new UserService();
        var result = await service.GetUserAsync(1);
        
        // 断言
        Assert.Equal(expectedUser.Id, result.Id);
        Assert.Equal(expectedUser.Name, result.Name);
        
        // 验证请求确实被发送
        httpTest.ShouldHaveCalled("https://api.example.com/users/1")
                .WithVerb(HttpMethod.Get)
                .Times(1);
    }
    
    [Fact]
    public async Task GetUserAsync_ThrowsException_WhenUserNotFound()
    {
        using var httpTest = new HttpTest();
        
        // 模拟404响应
        httpTest.ForCallsTo("https://api.example.com/users/999")
                .RespondWith("Not Found", 404);
        
        // 执行测试并断言异常
        var service = new UserService();
        var exception = await Assert.ThrowsAsync<FlurlHttpException>(
            () => service.GetUserAsync(999));
            
        Assert.Equal(404, exception.StatusCode);
    }
    
    [Fact]
    public async Task CreateUserAsync_SendsCorrectPostRequest()
    {
        using var httpTest = new HttpTest();
        
        var newUser = new User { Name = "李四", Email = "lisi@example.com" };
        var expectedCreatedUser = new User 
        { 
            Id = 2, 
            Name = "李四", 
            Email = "lisi@example.com" 
        };
        
        httpTest.ForCallsTo("https://api.example.com/users")
                .WithVerb(HttpMethod.Post)
                .WithRequestBody(newUser) // 验证请求体
                .RespondWithJson(expectedCreatedUser, 201);
        
        // 执行测试
        var service = new UserService();
        var result = await service.CreateUserAsync(newUser);
        
        // 断言
        Assert.Equal(2, result.Id);
        httpTest.ShouldHaveCalled("https://api.example.com/users")
                .WithVerb(HttpMethod.Post)
                .WithRequestJson(newUser)
                .Times(1);
    }
}
```

## 最佳实践

### 1. 资源管理

Flurl会自动管理HttpClient的生命周期，不需要手动释放：

```csharp
// ✅ 正确：每次请求直接使用，无需using
var result = await url.GetJsonAsync<T>();

// ❌ 错误：不要这样使用，会导致资源耗尽
using (var client = new HttpClient())
{
    // ...
}
```

### 2. 配置复用

对于相同服务的多个请求，建议复用FlurlClient实例：

```csharp
// ✅ 推荐：配置一次，多次使用
var client = new FlurlClient("https://api.example.com")
    .WithHeader("Authorization", "Bearer token")
    .WithTimeout(TimeSpan.FromSeconds(30));

// 多次使用同一个client
var user = await client.Request("users", 1).GetJsonAsync<User>();
var orders = await client.Request("orders").GetJsonAsync<List<Order>>();
```

### 3. 全局配置

在应用启动时统一配置全局设置：

```csharp
// Program.cs
FlurlHttp.Configure(settings =>
{
    // 全局超时
    settings.Timeout = TimeSpan.FromSeconds(15);
    
    // 全局请求头
    settings.DefaultHeaders.Add("User-Agent", "MyApp/1.0");
    
    // 错误处理：所有401响应自动跳转到登录页
    settings.OnErrorAsync = async call =>
    {
        if (call.Response.StatusCode == 401)
        {
            // 处理未授权
            await RedirectToLoginAsync();
        }
    };
});
```

### 4. 避免硬编码URL

建议将API地址配置在配置文件中：

```csharp
// appsettings.json
{
  "ApiSettings": {
    "BaseUrl": "https://api.example.com"
  }
}

// 使用
var baseUrl = configuration["ApiSettings:BaseUrl"];
var user = await $"{baseUrl}/users/{userId}".GetJsonAsync<User>();
```

### 5. 性能优化

- 对于高并发场景，使用HttpClientFactory管理客户端实例
- 避免为每个请求创建新的FlurlClient实例
- 合理使用缓存，减少重复请求
- 对于大型响应，考虑使用流式处理

## 完整示例

### 控制台应用示例

```csharp
using Flurl;
using Flurl.Http;

var apiBaseUrl = "https://jsonplaceholder.typicode.com";

try
{
    Console.WriteLine("=== Flurl示例应用 ===");
    
    // 1. 获取用户列表
    Console.WriteLine("\n1. 获取用户列表...");
    var users = await apiBaseUrl
        .AppendPathSegment("users")
        .SetQueryParam("_limit", 5)
        .GetJsonAsync<List<User>>();
    
    foreach (var user in users)
    {
        Console.WriteLine($"用户ID: {user.Id}, 姓名: {user.Name}, 邮箱: {user.Email}");
    }
    
    // 2. 创建新帖子
    Console.WriteLine("\n2. 创建新帖子...");
    var newPost = new Post
    {
        UserId = 1,
        Title = "Flurl入门教程",
        Body = "Flurl是一个非常好用的HTTP客户端库..."
    };
    
    var createdPost = await apiBaseUrl
        .AppendPathSegment("posts")
        .PostJsonAsync(newPost)
        .ReceiveJson<Post>();
    
    Console.WriteLine($"创建成功，帖子ID: {createdPost.Id}, 标题: {createdPost.Title}");
    
    // 3. 获取单个帖子
    Console.WriteLine("\n3. 获取帖子详情...");
    var post = await apiBaseUrl
        .AppendPathSegment("posts")
        .AppendPathSegment(createdPost.Id)
        .GetJsonAsync<Post>();
    
    Console.WriteLine($"帖子详情: {post.Title}\n{post.Body}");
}
catch (FlurlHttpException ex)
{
    Console.WriteLine($"HTTP请求失败: {ex.StatusCode} - {ex.Message}");
    var errorContent = await ex.GetResponseStringAsync();
    Console.WriteLine($"错误详情: {errorContent}");
}
catch (Exception ex)
{
    Console.WriteLine($"程序异常: {ex.Message}");
}

public record User(int Id, string Name, string Email);
public record Post(int Id, int UserId, string Title, string Body);
```

### ASP.NET Core集成示例

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// 添加Flurl客户端配置
builder.Services.AddFlurlClient(options =>
{
    options.BaseUrl = builder.Configuration["ApiSettings:BaseUrl"];
    options.Timeout = TimeSpan.FromSeconds(20);
    options.WithHeader("Accept", "application/json");
});

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();
app.Run();

// UserController.cs
[ApiController]
[Route("api/[controller]")]
public class UserController : ControllerBase
{
    private readonly IFlurlClient _apiClient;
    
    public UserController(IFlurlClient apiClient)
    {
        _apiClient = apiClient;
    }
    
    [HttpGet("{id}")]
    public async Task<IActionResult> GetUser(int id)
    {
        try
        {
            var user = await _apiClient
                .Request("users", id)
                .GetJsonAsync<User>();
            
            return Ok(user);
        }
        catch (FlurlHttpException ex) when (ex.StatusCode == 404)
        {
            return NotFound();
        }
        catch (Exception ex)
        {
            return StatusCode(500, "服务器内部错误");
        }
    }
    
    [HttpPost]
    public async Task<IActionResult> CreateUser([FromBody] User user)
    {
        try
        {
            var createdUser = await _apiClient
                .Request("users")
                .PostJsonAsync(user)
                .ReceiveJson<User>();
            
            return CreatedAtAction(
                nameof(GetUser), 
                new { id = createdUser.Id }, 
                createdUser);
        }
        catch (FlurlHttpException ex)
        {
            var error = await ex.GetResponseJsonAsync<ApiError>();
            return BadRequest(error?.Message ?? "请求失败");
        }
    }
}
```

## 总结

Flurl通过流畅的API设计极大地提升了.NET开发者调用HTTP服务的体验，同时保持了高性能和可扩展性。它的内置功能覆盖了绝大多数HTTP请求场景，而优秀的测试支持使得编写单元测试变得更加容易。

无论是在控制台应用、桌面应用还是ASP.NET Core项目中，Flurl都是替代原生HttpClient的优秀选择。
