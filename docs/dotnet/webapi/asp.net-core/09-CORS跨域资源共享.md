---
title: "CORS 跨域资源共享"
description: "ASP.NET Core CORS 跨域资源共享配置，包括策略定义、允许来源和预检请求处理。"
slug: "dotnet/webapi/asp.net-core/cors-configuration"
draft: false
---

# CORS 跨域资源共享

跨域问题是前后端分离开发中最常见的问题之一，CORS（Cross-Origin Resource Sharing）是W3C标准的跨域资源共享机制，通过服务器端配置HTTP响应头，允许浏览器向跨域服务器发送AJAX请求，解决了传统AJAX只能同源访问的限制。

## 1. 跨域问题与CORS简介

### 1.1 同源策略

同源策略是浏览器最核心的安全功能之一，它要求两个URL的**协议、域名、端口**三者完全相同，否则就是跨域。跨域请求默认会被浏览器拦截，防止恶意网站窃取其他网站的敏感数据。

#### 同源判断示例

| URL1 | URL2 | 是否同源 | 原因 |
|------|------|----------|------|
| `https://a.com/api` | `https://a.com/page` | 是 | 协议、域名、端口都相同 |
| `https://a.com/api` | `http://a.com/api` | 否 | 协议不同（HTTPS/HTTP） |
| `https://a.com/api` | `https://b.com/api` | 否 | 域名不同 |
| `https://a.com:5000/api` | `https://a.com:5001/api` | 否 | 端口不同 |
| `https://a.com/api` | `https://www.a.com/api` | 否 | 子域名不同 |
| `https://a.com/api` | `https://test.a.com/api` | 否 | 子域名不同 |

### 1.2 什么是CORS

CORS是一种基于HTTP头的机制，服务器通过返回特定的响应头，告诉浏览器哪些域名、哪些HTTP方法、哪些请求头有权限访问资源。浏览器根据这些响应头判断是否允许前端代码获取跨域请求的响应。

CORS的优势：

- 标准统一，所有现代浏览器都支持
- 灵活配置，可以精确控制允许的来源、方法、头信息
- 安全性高，所有跨域请求都经过浏览器校验
- 对前端代码侵入性小，几乎不需要修改前端代码

### 1.3 CORS工作原理

CORS请求分为**简单请求**和**复杂请求**两种类型，处理流程不同。

#### 简单请求

满足以下所有条件的请求属于简单请求：

1. 请求方法是 `GET`、`HEAD`、`POST` 三者之一
2. 请求头仅包含以下字段：`Accept`、`Accept-Language`、`Content-Language`、`Last-Event-ID`、`Content-Type`（仅限 `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain`）
3. 没有在请求中使用 `ReadableStream` 对象
4. `XMLHttpRequestUpload` 对象没有注册事件监听器

简单请求流程：

1. 浏览器直接发送请求，在请求头中添加 `Origin` 字段，标明请求来自哪个源（协议+域名+端口）
2. 服务器收到请求后，根据 `Origin` 判断是否允许该源访问
3. 服务器返回响应，包含 `Access-Control-Allow-Origin` 等CORS响应头
4. 浏览器检查响应头：如果允许当前源访问，就把响应返回给前端代码；否则抛出跨域错误，前端无法获取响应数据

#### 复杂请求（带预检请求）

不满足简单请求条件的都属于复杂请求，比如使用 `PUT`/`DELETE` 方法、`Content-Type: application/json`、自定义请求头等。
复杂请求会在正式请求之前发送一次 **HTTP OPTIONS 预检请求**，询问服务器是否允许当前请求：

1. 浏览器先发送OPTIONS预检请求，包含以下关键头：
   - `Origin`：请求来源
   - `Access-Control-Request-Method`：正式请求将使用的HTTP方法
   - `Access-Control-Request-Headers`：正式请求将携带的自定义头
2. 服务器收到OPTIONS请求后，验证是否允许该请求，返回对应的CORS响应头
3. 浏览器验证预检响应：如果允许访问，就发送正式的请求；否则抛出跨域错误，不会发送正式请求
4. 预检请求可以缓存，缓存时间由 `Access-Control-Max-Age` 头控制，缓存期内不需要重复发送OPTIONS请求

### 1.4 常见CORS响应头说明

| 响应头 | 说明 | 示例 |
|--------|------|------|
| `Access-Control-Allow-Origin` | 允许访问的源，可以是具体URL或者`*`（通配符，允许所有源） | `https://frontend.example.com` |
| `Access-Control-Allow-Methods` | 允许的HTTP方法，多个用逗号分隔 | `GET, POST, PUT, DELETE, OPTIONS` |
| `Access-Control-Allow-Headers` | 允许的自定义请求头，多个用逗号分隔 | `Content-Type, Authorization, X-App-Version` |
| `Access-Control-Expose-Headers` | 允许前端代码访问的响应头，默认只能访问6个标准头 | `X-Total-Count, X-Request-ID` |
| `Access-Control-Allow-Credentials` | 是否允许发送凭证（Cookie、HTTP认证信息），只能是`true`或者不返回 | `true` |
| `Access-Control-Max-Age` | 预检请求的缓存时间，单位秒，缓存期内不需要重复发送OPTIONS请求 | `86400`（缓存1天） |

## 2. ASP.NET Core 配置CORS

ASP.NET Core 内置了CORS中间件，不需要安装额外包，简单配置即可使用。

### 2.1 基础配置步骤

在 `Program.cs` 中配置CORS服务和中间件：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. 注册CORS服务，配置策略
builder.Services.AddCors(options =>
{
    // 生产环境策略：明确指定允许的来源
    options.AddPolicy("ProductionPolicy", policy =>
    {
        policy.WithOrigins("https://frontend.example.com", "https://admin.example.com") // 允许指定的来源
              .WithMethods("GET", "POST", "PUT", "DELETE") // 允许的HTTP方法
              .WithHeaders("Content-Type", "Authorization") // 允许的请求头
              .AllowCredentials() // 允许发送凭证（Cookie、认证头）
              .SetPreflightMaxAge(TimeSpan.FromDays(1)); // 预检请求缓存1天
    });

    // 开发环境策略：允许所有来源，方便调试
    options.AddPolicy("DevelopmentPolicy", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

// 注册其他服务
builder.Services.AddControllers();

var app = builder.Build();

// 2. 中间件顺序非常重要！CORS必须放在 UseRouting 之后，UseAuthorization 之前
app.UseHttpsRedirection();
app.UseRouting();

// 3. 启用CORS中间件，根据环境选择策略
if (app.Environment.IsDevelopment())
{
    app.UseCors("DevelopmentPolicy");
}
else
{
    app.UseCors("ProductionPolicy");
}

app.UseAuthentication(); // 认证中间件必须在CORS之后
app.UseAuthorization();

app.MapControllers();
app.Run();
```

> ⚠️ 中间件顺序注意事项：
>
> - CORS中间件必须放在 `UseRouting` 之后，这样才能正确获取路由信息
> - CORS中间件必须放在 `UseAuthentication`/`UseAuthorization` 之前，否则OPTIONS预检请求会被认证中间件拦截，返回401错误
> - CORS中间件必须放在端点映射（`MapControllers`）之前

### 2.2 控制器/方法级别的CORS配置

如果不需要全局启用CORS，可以在控制器或方法上使用 `[EnableCors]` 特性灵活配置：

```csharp
[ApiController]
[Route("api/products")]
[EnableCors("ProductionPolicy")] // 整个控制器应用ProductionPolicy策略
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok();
    }

    [HttpGet("{id}")]
    [EnableCors("DevelopmentPolicy")] // 单个方法应用不同的策略
    public IActionResult GetById(int id)
    {
        return Ok();
    }

    [HttpPost]
    [DisableCors] // 禁用CORS，该接口不允许跨域访问
    public IActionResult Create()
    {
        return Ok();
    }
}
```

### 2.3 动态配置允许的来源

如果允许的来源需要从配置文件或数据库动态读取，可以这样配置：

```csharp
// appsettings.json 中配置允许的来源
{
  "AllowedOrigins": [
    "https://frontend.example.com",
    "https://admin.example.com",
    "https://*.test.com" // 支持通配符子域名
  ]
}
```

```csharp
// Program.cs 中动态加载配置
builder.Services.AddCors(options =>
{
    options.AddPolicy("DynamicPolicy", policy =>
    {
        var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>() ?? Array.Empty<string>();
        policy.WithOrigins(allowedOrigins)
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials()
              .SetIsOriginAllowedToAllowWildcardSubdomains(); // 允许通配符子域名，比如 *.example.com
    });
});
```

### 2.4 自定义来源验证逻辑

如果需要更灵活的来源验证逻辑（比如从数据库查询允许的来源），可以使用 `SetIsOriginAllowed`：

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("CustomPolicy", policy =>
    {
        policy.SetIsOriginAllowed(async origin =>
        {
            // 自定义验证逻辑：从数据库或配置服务查询是否允许该来源
            var allowed = await _originService.IsAllowedAsync(origin);
            return allowed;
        })
        .AllowAnyMethod()
        .AllowAnyHeader()
        .AllowCredentials();
    });
});
```

## 3. 常用配置场景

### 3.1 允许暴露自定义响应头

默认情况下，前端JavaScript只能访问以下6个标准响应头：

- Cache-Control
- Content-Language
- Content-Type
- Expires
- Last-Modified
- Pragma

如果需要让前端访问自定义响应头（比如分页的总条数`X-Total-Count`），需要配置 `WithExposedHeaders`：

```csharp
policy.WithOrigins("https://frontend.example.com")
      .WithExposedHeaders("X-Total-Count", "X-Request-ID", "X-Rate-Limit-Remaining");
```

### 3.2 配置预检请求缓存时间

设置较长的预检缓存时间，减少OPTIONS请求的开销：

```csharp
policy.WithOrigins("https://frontend.example.com")
      .SetPreflightMaxAge(TimeSpan.FromDays(1)); // 预检请求缓存1天，有效期内不需要重复发送OPTIONS
```

### 3.3 SignalR的CORS配置

SignalR的跨域需要特殊配置，必须允许Credentials并且明确指定来源：

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("SignalRPolicy", policy =>
    {
        policy.WithOrigins("https://frontend.example.com")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials()
              .SetIsOriginAllowedToAllowWildcardSubdomains(); // 允许通配符子域名
    });
});

// 为SignalR Hub单独指定CORS策略
app.MapHub<ChatHub>("/chatHub")
   .RequireCors("SignalRPolicy");
```

### 3.4 多个环境的CORS配置

根据不同环境使用不同的CORS策略：

```csharp
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseCors("DevelopmentPolicy"); // 开发环境允许所有来源
}
else if (app.Environment.IsStaging())
{
    app.UseCors("StagingPolicy"); // 测试环境允许测试域名
}
else
{
    app.UseCors("ProductionPolicy"); // 生产环境只允许正式域名
}
```

## 4. 常见问题与解决方案

### 4.1 预检请求返回401/405错误

**原因**：

- 预检请求是OPTIONS方法，不会携带认证信息，被认证/授权中间件拦截了
- CORS策略中没有允许OPTIONS方法

**解决方案**：

1. 确保CORS中间件放在认证/授权中间件之前，OPTIONS请求会被CORS中间件优先处理
2. CORS策略中允许OPTIONS方法，或者使用 `AllowAnyMethod()`
3. 如果有自定义的认证过滤器，跳过OPTIONS请求的认证：

   ```csharp
   public class AuthFilter : IAsyncAuthorizationFilter
   {
       public async Task OnAuthorizationAsync(AuthorizationFilterContext context)
       {
           // 跳过OPTIONS请求的认证
           if (context.HttpContext.Request.Method == HttpMethods.Options)
           {
               return;
           }
           // 其他认证逻辑...
       }
   }
   ```

### 4.2 带凭证的请求不生效

**现象**：请求需要携带Cookie或者Authorization头，虽然配置了CORS，但仍然报跨域错误。

**原因**：当请求携带凭证时，`Access-Control-Allow-Origin` 不能使用通配符`*`，必须明确指定来源，并且 `Access-Control-Allow-Credentials` 必须为 `true`。

**错误配置**：

```csharp
// ❌ 带凭证的请求不允许使用 AllowAnyOrigin()
policy.AllowAnyOrigin()
      .AllowCredentials();
```

**正确配置**：

```csharp
// ✅ 明确指定允许的来源
policy.WithOrigins("https://frontend.example.com", "https://admin.example.com")
      .AllowCredentials();
```

### 4.3 自定义请求头被拦截

**现象**：请求携带自定义头（比如 `X-App-Version`）时，报跨域错误。

**原因**：CORS策略中没有允许该自定义头。

**解决方案**：

```csharp
policy.WithHeaders("Content-Type", "Authorization", "X-App-Version"); // 明确允许自定义头
// 或者允许所有头
policy.AllowAnyHeader();
```

### 4.4 Nginx反向代理下的CORS问题

如果API前面有Nginx反向代理，需要确保Nginx正确转发OPTIONS请求和CORS头：

```nginx
location /api {
    proxy_pass http://localhost:5000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # 可选：如果ASP.NET Core已经配置了CORS，不需要下面的配置
    # 处理OPTIONS预检请求
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "$http_origin";
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Content-Type, Authorization";
        add_header Access-Control-Allow-Credentials "true";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }
}
```

### 4.5 调试CORS问题的方法

1. **浏览器开发者工具**：打开Network标签，查看失败请求的Console错误信息，会明确说明是哪个CORS规则不满足
2. **检查请求头**：查看请求头中的 `Origin` 字段是否正确
3. **检查响应头**：查看服务器返回的CORS响应头是否符合预期，特别是 `Access-Control-Allow-Origin` 是否和请求的Origin匹配
4. **预检请求检查**：对于复杂请求，先检查OPTIONS预检请求的响应是否正确，状态码是否为200/204

## 5. 最佳实践

### 5.1 生产环境不要使用AllowAnyOrigin

生产环境必须明确指定允许的来源列表，不要使用通配符`*`，防止API被任意网站恶意调用。只有开发环境可以临时使用AllowAnyOrigin方便调试。

### 5.2 遵循最小权限原则

- 只允许业务需要的HTTP方法，不要随便使用`AllowAnyMethod`
- 只允许需要的请求头，不要随便使用`AllowAnyHeader`
- 不需要凭证的接口不要配置`AllowCredentials`

### 5.3 合理设置预检缓存时间

对于不经常变化的CORS策略，设置较长的预检缓存时间（比如1天），减少OPTIONS请求的数量，提升性能。

### 5.4 不要混用CORS配置

要么使用全局配置，要么使用控制器/方法级别的特性配置，不要混合使用导致逻辑混乱，难以排查问题。

### 5.5 记录CORS错误日志

可以自定义中间件记录跨域请求的错误，便于排查问题：

```csharp
// 自定义CORS错误日志中间件
app.Use(async (context, next) =>
{
    await next();
    // 检查是否是CORS错误
    if (context.Response.StatusCode == StatusCodes.Status403Forbidden &&
        context.Items["CorsFailure"] != null)
    {
        var origin = context.Request.Headers.Origin.FirstOrDefault();
        var path = context.Request.Path;
        _logger.LogWarning("CORS request blocked: Origin={Origin}, Path={Path}", origin, path);
    }
});
```

### 5.6 结合安全头使用

CORS配合其他安全头使用，提升安全性：

- `X-Frame-Options: DENY`：防止网站被嵌入iframe
- `X-Content-Type-Options: nosniff`：防止MIME类型嗅探
- `Content-Security-Policy`：内容安全策略，防止XSS攻击

## 总结

在本文中，我们学习了：

1. 跨域问题的来源，同源策略的基本规则和CORS的作用
2. CORS的工作原理，简单请求和复杂请求的处理流程，预检请求的作用
3. 常见CORS响应头的含义和配置方法
4. ASP.NET Core中CORS的完整配置流程，包括全局配置、控制器/方法级配置、动态配置
5. 实际开发中常见的CORS问题和对应的解决方案
6. CORS配置的安全最佳实践和性能优化建议

下一篇我们将学习ASP.NET Core中的过滤器（Filter）的使用和最佳实践，通过过滤器实现统一的日志、异常处理、权限验证等功能。
