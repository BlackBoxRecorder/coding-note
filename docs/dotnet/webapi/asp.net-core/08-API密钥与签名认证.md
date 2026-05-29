---
title: "API 密钥与签名认证"
description: "ASP.NET Core API 密钥与签名认证，包括 Header/Query API Key 和 HMAC 签名验证。"
slug: "dotnet/webapi/asp.net-core/api-key-signature-auth"
draft: false
---

# API 密钥与签名认证

API 密钥认证是一种简单且常用的认证方式，主要用于服务与服务之间的 API 调用、开放平台提供给第三方开发者的 API 访问等场景。和面向用户的 JWT、OAuth2 认证不同，API 密钥认证是面向应用/服务的身份认证方式，不需要用户交互，通常是长期有效。

## 适用场景与对比

### 适用场景

- 内部微服务之间的调用
- 开放平台提供给第三方开发者的 API
- 定时任务、后台服务调用 API
- 移动端/前端调用不需要用户登录的公开 API
- IoT 设备上报数据

### 和其他认证方式的对比

| 认证方式 | 面向对象 | 有效期 | 安全性 | 适用场景 |
|----------|----------|--------|--------|----------|
| API 密钥 | 应用/服务 | 长期有效 | 中-高 | 服务间调用、开放平台 |
| JWT | 用户 | 短期（15-30分钟） | 中-高 | 前端/APP用户认证 |
| OAuth2 | 用户 | 短期/长期 | 高 | 第三方应用授权登录 |
| Cookie/Session | 浏览器用户 | 会话级 | 中 | Web网站用户认证 |

## 1. 基础版：API 密钥认证

基础版的 API 密钥认证是最简单的实现方式，客户端直接在请求中携带密钥，服务端验证密钥是否有效。适合内部网络环境、对安全性要求不高的场景。

### 1.1 密钥生成与存储

#### 密钥生成

使用密码学安全的随机数生成器生成密钥，长度建议 32 位以上：

```csharp
public static string GenerateApiKey()
{
    var randomBytes = new byte[32];
    using var rng = RandomNumberGenerator.Create();
    rng.GetBytes(randomBytes);
    return Convert.ToBase64String(randomBytes);
}
```

> 生成示例：`vjX2f/L+uK8z4xQ8eKx9Y7+zX8aV9Nl8M7eR7aX5wV8=`

#### 密钥存储

- 生产环境不要硬编码在代码或配置文件中，建议使用密钥管理服务（KMS）、加密的数据库存储
- 不要将密钥提交到代码仓库，配置文件中的密钥要使用占位符，部署时动态替换
- 每个应用分配独立的密钥，不要共用密钥
- 密钥要关联应用信息、权限范围、有效期、创建人等属性

### 1.2 客户端传递方式

推荐将 API 密钥放在请求头中传递：

```http
GET /api/open/data HTTP/1.1
Host: api.example.com
X-Api-Key: vjX2f/L+uK8z4xQ8eKx9Y7+zX8aV9Nl8M7eR7aX5wV8=
```

> 不推荐放在 URL 查询参数中，因为 URL 会被日志系统记录，容易泄露密钥。

### 1.3 服务端验证实现

我们使用过滤器来实现 API 密钥的全局验证：

```csharp
public class ApiKeyAuthFilter : IAsyncAuthorizationFilter
{
    private const string ApiKeyHeaderName = "X-Api-Key";
    private readonly IApiKeyService _apiKeyService;

    public ApiKeyAuthFilter(IApiKeyService apiKeyService)
    {
        _apiKeyService = apiKeyService;
    }

    public async Task OnAuthorizationAsync(AuthorizationFilterContext context)
    {
        // 跳过带有 [AllowAnonymous] 特性的接口
        var allowAnonymous = context.ActionDescriptor.EndpointMetadata
            .OfType<AllowAnonymousAttribute>()
            .Any();
        if (allowAnonymous)
            return;

        // 检查请求头中是否有 API Key
        if (!context.HttpContext.Request.Headers.TryGetValue(ApiKeyHeaderName, out var apiKeyValues) ||
            string.IsNullOrWhiteSpace(apiKeyValues.FirstOrDefault()))
        {
            context.Result = new UnauthorizedObjectResult(new { Code = 401, Message = "缺少 API 密钥" });
            return;
        }

        var apiKey = apiKeyValues.First()!.Trim();

        // 验证 API Key 是否有效
        var isValid = await _apiKeyService.ValidateApiKeyAsync(apiKey);
        if (!isValid)
        {
            context.Result = new UnauthorizedObjectResult(new { Code = 401, Message = "API 密钥无效或已过期" });
            return;
        }

        // 验证通过，将密钥关联的应用信息存入上下文供后续使用
        var appInfo = await _apiKeyService.GetAppInfoByApiKeyAsync(apiKey);
        context.HttpContext.Items["AppInfo"] = appInfo;
    }
}
```

注册过滤器：

```csharp
// Program.cs 中注册
builder.Services.AddControllers(options =>
{
    options.Filters.Add<ApiKeyAuthFilter>(); // 全局注册，所有接口默认需要 API 密钥验证
});
```

如果不需要全局验证，可以使用特性的方式按需使用：

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public class ApiKeyAuthAttribute : TypeFilterAttribute
{
    public ApiKeyAuthAttribute() : base(typeof(ApiKeyAuthFilter))
    {
    }
}
```

在控制器上使用：

```csharp
[ApiKeyAuth]
[ApiController]
[Route("api/open")]
public class OpenApiController : ControllerBase
{
    [HttpGet("data")]
    public IActionResult GetOpenData()
    {
        var appInfo = HttpContext.Items["AppInfo"] as AppInfo;
        return Ok($"应用 {appInfo.AppName} 访问公开数据");
    }
}
```

### 1.4 IApiKeyService 实现示例

```csharp
public interface IApiKeyService
{
    Task<bool> ValidateApiKeyAsync(string apiKey);
    Task<AppInfo> GetAppInfoByApiKeyAsync(string apiKey);
}

public class ApiKeyService : IApiKeyService
{
    private readonly IConfiguration _configuration;
    private readonly IDistributedCache _cache;
    private const string CachePrefix = "ApiKey:";

    public ApiKeyService(IConfiguration configuration, IDistributedCache cache)
    {
        _configuration = configuration;
        _cache = cache;
    }

    public async Task<bool> ValidateApiKeyAsync(string apiKey)
    {
        var appInfo = await GetAppInfoByApiKeyAsync(apiKey);
        return appInfo != null && appInfo.IsActive && appInfo.ExpiredAt > DateTime.Now;
    }

    public async Task<AppInfo> GetAppInfoByApiKeyAsync(string apiKey)
    {
        var cacheKey = CachePrefix + apiKey;
        var cached = await _cache.GetStringAsync(cacheKey);
        if (cached != null)
        {
            return JsonSerializer.Deserialize<AppInfo>(cached)!;
        }

        // 从数据库查询
        // 这里仅做示例，实际项目中查询数据库
        var appInfo = new AppInfo
        {
            AppId = "test-app",
            AppName = "测试应用",
            IsActive = true,
            ExpiredAt = DateTime.Now.AddYears(1),
            Permissions = new List<string> { "api:read", "api:write" }
        };

        // 缓存1小时
        await _cache.SetStringAsync(cacheKey, JsonSerializer.Serialize(appInfo),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1) });

        return appInfo;
    }
}

public class AppInfo
{
    public string AppId { get; set; } = string.Empty;
    public string AppName { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public DateTime ExpiredAt { get; set; }
    public List<string> Permissions { get; set; } = new();
}
```

### 1.5 优缺点分析

**优点**：

- 实现简单，开发成本低
- 性能高，不需要复杂的计算
- 支持灵活的权限控制

**缺点**：

- 密钥直接在网络中传输，有被截获的风险
- 无法防止请求被篡改
- 无法防止重放攻击
- 密钥泄露后危害大

**适用场景**：内部网络环境、对安全性要求不高的场景、配合IP白名单等其他安全措施使用。

## 2. 进阶版：HMAC 签名认证

HMAC（Hash-based Message Authentication Code）签名认证是更安全的实现方式，密钥不需要在网络中传输，通过签名来验证请求的合法性和完整性，安全性远高于基础版API密钥认证。

### 2.1 签名认证原理

签名认证基于哈希算法和共享密钥，通过对请求内容进行签名来确保：

1. **身份合法**：只有持有密钥的合法客户端才能生成正确的签名
2. **内容完整**：请求内容在传输过程中没有被篡改
3. **防止重放**：配合时间戳和随机数可以防止请求被重复使用

**完整流程**：

1. 服务端为每个客户端分配唯一的 `AppId` 和 `AppSecret`（密钥，双方本地存储，不对外传输）
2. 客户端发送请求时，将请求的关键信息（方法、路径、时间戳、随机数、请求体等）拼接成待签名字符串
3. 客户端使用 `AppSecret` 作为密钥，对待签名字符串进行 HMAC 哈希计算，生成签名
4. 客户端将 `AppId`、时间戳、随机数、签名放在请求头中发送给服务端
5. 服务端收到请求后，根据 `AppId` 获取对应的 `AppSecret`
6. 服务端使用相同的算法和参数重新计算签名，和客户端传递的签名对比
7. 签名一致则验证通过，否则拒绝请求

### 2.2 客户端签名实现

```csharp
public static class HmacSignatureGenerator
{
    /// <summary>
    /// 生成 HMAC-SHA256 签名
    /// </summary>
    public static string GenerateSignature(string method, string pathAndQuery, long timestamp, string nonce, string requestBody, string appSecret)
    {
        // 构造待签名字符串，顺序不能改变
        var signContent = $"{method.ToUpper()}\n{pathAndQuery}\n{timestamp}\n{nonce}\n{requestBody}";
        
        var secretBytes = Encoding.UTF8.GetBytes(appSecret);
        var contentBytes = Encoding.UTF8.GetBytes(signContent);
        
        using var hmac = new HMACSHA256(secretBytes);
        var hashBytes = hmac.ComputeHash(contentBytes);
        return Convert.ToBase64String(hashBytes);
    }
}

// 客户端调用示例
public async Task CallApiWithSignatureAsync()
{
    var appId = "your-app-id";
    var appSecret = "your-app-secret";
    var url = "https://api.example.com/api/data?id=123";
    var requestBody = ""; // POST请求填写JSON格式的请求体
    
    var client = new HttpClient();
    var timestamp = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
    var nonce = Guid.NewGuid().ToString("N"); // 随机数，每次请求唯一
    
    // 生成签名
    var uri = new Uri(url);
    var pathAndQuery = uri.PathAndQuery;
    var signature = HmacSignatureGenerator.GenerateSignature(
        HttpMethod.Get.Method, 
        pathAndQuery, 
        timestamp, 
        nonce, 
        requestBody, 
        appSecret);

    // 将认证信息放入请求头
    client.DefaultRequestHeaders.Add("X-App-Id", appId);
    client.DefaultRequestHeaders.Add("X-Timestamp", timestamp.ToString());
    client.DefaultRequestHeaders.Add("X-Nonce", nonce);
    client.DefaultRequestHeaders.Add("X-Signature", signature);

    // 发送请求
    var response = await client.GetAsync(url);
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsStringAsync();
    Console.WriteLine(result);
}
```

### 2.3 服务端验证实现

使用中间件实现全局的HMAC签名验证：

```csharp
public class HmacAuthMiddleware
{
    private const string AppIdHeaderName = "X-App-Id";
    private const string TimestampHeaderName = "X-Timestamp";
    private const string NonceHeaderName = "X-Nonce";
    private const string SignatureHeaderName = "X-Signature";
    private const int ExpirationSeconds = 300; // 请求有效期5分钟，防止重放攻击
    private readonly RequestDelegate _next;
    private readonly IApiKeyService _apiKeyService;
    private readonly IReplayAttackDefenseService _replayAttackDefenseService;

    public HmacAuthMiddleware(RequestDelegate next, IApiKeyService apiKeyService, IReplayAttackDefenseService replayAttackDefenseService)
    {
        _next = next;
        _apiKeyService = apiKeyService;
        _replayAttackDefenseService = replayAttackDefenseService;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // 跳过匿名接口
        var endpoint = context.GetEndpoint();
        if (endpoint?.Metadata.GetMetadata<AllowAnonymousAttribute>() != null)
        {
            await _next(context);
            return;
        }

        // 1. 检查必填请求头
        if (!context.Request.Headers.TryGetValue(AppIdHeaderName, out var appIdValues) ||
            !context.Request.Headers.TryGetValue(TimestampHeaderName, out var timestampValues) ||
            !context.Request.Headers.TryGetValue(NonceHeaderName, out var nonceValues) ||
            !context.Request.Headers.TryGetValue(SignatureHeaderName, out var signatureValues))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "缺少认证参数" });
            return;
        }

        var appId = appIdValues.FirstOrDefault()?.Trim();
        var timestampStr = timestampValues.FirstOrDefault()?.Trim();
        var nonce = nonceValues.FirstOrDefault()?.Trim();
        var clientSignature = signatureValues.FirstOrDefault()?.Trim();

        if (string.IsNullOrWhiteSpace(appId) || string.IsNullOrWhiteSpace(timestampStr) ||
            string.IsNullOrWhiteSpace(nonce) || string.IsNullOrWhiteSpace(clientSignature))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "认证参数不能为空" });
            return;
        }

        // 2. 验证时间戳，防止重放攻击
        if (!long.TryParse(timestampStr, out var timestamp) ||
            DateTimeOffset.FromUnixTimeSeconds(timestamp) < DateTimeOffset.UtcNow.AddSeconds(-ExpirationSeconds) ||
            DateTimeOffset.FromUnixTimeSeconds(timestamp) > DateTimeOffset.UtcNow.AddSeconds(ExpirationSeconds))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "请求已过期" });
            return;
        }

        // 3. 验证随机数是否已使用过，防止重放攻击
        if (await _replayAttackDefenseService.IsNonceUsedAsync(nonce, timestamp))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "请求已被处理，请勿重复提交" });
            return;
        }

        // 4. 根据AppId获取AppSecret
        var appInfo = await _apiKeyService.GetAppInfoByAppIdAsync(appId);
        if (appInfo == null || !appInfo.IsActive || appInfo.ExpiredAt <= DateTime.Now)
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "AppId 无效或已过期" });
            return;
        }
        var appSecret = appInfo.AppSecret; // 实际项目中AppSecret应该加密存储

        // 5. 读取请求体
        context.Request.EnableBuffering(); // 启用请求体重用，后续中间件还能读取
        using var reader = new StreamReader(context.Request.Body, leaveOpen: true);
        var requestBody = await reader.ReadToEndAsync();
        context.Request.Body.Position = 0; // 重置请求体位置

        // 6. 服务端重新计算签名
        var method = context.Request.Method.ToUpper();
        var pathAndQuery = context.Request.Path + context.Request.QueryString;
        var serverSignature = HmacSignatureGenerator.GenerateSignature(
            method, 
            pathAndQuery, 
            timestamp, 
            nonce, 
            requestBody, 
            appSecret);

        // 7. 对比签名（使用恒定时间比较，防止时序攻击）
        if (!CryptographicOperations.FixedTimeEquals(
            Encoding.UTF8.GetBytes(clientSignature), 
            Encoding.UTF8.GetBytes(serverSignature)))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { Code = 401, Message = "签名验证失败" });
            return;
        }

        // 8. 记录随机数，防止后续重复使用
        await _replayAttackDefenseService.RecordNonceAsync(nonce, timestamp);

        // 9. 验证通过，保存应用信息到上下文
        context.Items["AppInfo"] = appInfo;

        // 10. 调用后续中间件
        await _next(context);
    }
}
```

注册中间件：

```csharp
// Program.cs 中注册，放在路由之后，授权之前
app.UseHttpsRedirection();
app.UseRouting();
app.UseMiddleware<HmacAuthMiddleware>(); // 注册 HMAC 认证中间件
app.UseAuthorization();
```

### 2.4 重放攻击防护实现

使用分布式缓存存储用过的随机数，防止重复请求：

```csharp
public interface IReplayAttackDefenseService
{
    Task<bool> IsNonceUsedAsync(string nonce, long timestamp);
    Task RecordNonceAsync(string nonce, long timestamp);
}

public class ReplayAttackDefenseService : IReplayAttackDefenseService
{
    private readonly IDistributedCache _cache;
    private const int ExpirationSeconds = 300; // 和请求有效期一致

    public ReplayAttackDefenseService(IDistributedCache cache)
    {
        _cache = cache;
    }

    public async Task<bool> IsNonceUsedAsync(string nonce, long timestamp)
    {
        var cacheKey = $"Nonce:{timestamp}:{nonce}";
        var value = await _cache.GetStringAsync(cacheKey);
        return value != null;
    }

    public async Task RecordNonceAsync(string nonce, long timestamp)
    {
        var cacheKey = $"Nonce:{timestamp}:{nonce}";
        // 缓存过期时间和请求有效期一致，过期后自动删除
        var expirationTime = DateTimeOffset.FromUnixTimeSeconds(timestamp).AddSeconds(ExpirationSeconds);
        await _cache.SetStringAsync(cacheKey, "1", new DistributedCacheEntryOptions { AbsoluteExpiration = expirationTime });
    }
}
```

注册服务：

```csharp
// Program.cs 中注册分布式缓存和重放防护服务
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration["Redis:ConnectionString"];
});
builder.Services.AddSingleton<IReplayAttackDefenseService, ReplayAttackDefenseService>();
builder.Services.AddScoped<IApiKeyService, ApiKeyService>();
```

## 3. 最佳实践

### 3.1 密钥管理

- **生成**：使用密码学安全的随机数生成器，长度至少32位，避免使用简单字符串
- **存储**：加密存储在密钥管理服务（KMS）、加密数据库中，不要硬编码在代码或配置文件中
- **轮换**：定期轮换密钥（建议每3个月一次），支持新旧密钥共存一段时间平滑过渡
- **销毁**：废弃的密钥要及时删除，防止被误用
- **权限**：遵循最小权限原则，只有必要的人员和服务才能访问密钥

### 3.2 安全防护

- **强制HTTPS**：所有API调用必须使用HTTPS，防止请求内容被窃听和篡改
- **IP白名单**：对于重要的API，可以限制只有指定IP段才能访问
- **限流**：对每个API密钥设置调用频率限制，防止恶意调用
- **恒定时间比较**：签名对比使用 `CryptographicOperations.FixedTimeEquals`，防止时序攻击
- **审计日志**：记录所有API调用的AppId、时间、IP、接口、参数、返回状态，便于安全审计
- **异常告警**：检测到异常调用（如多次验证失败、异常IP访问）及时通知管理员

### 3.3 权限控制

- **最小权限原则**：每个API密钥只授予必要的最小权限，不要给过宽的权限
- **权限细分**：权限要细化到接口级别，不同应用分配不同的权限
- **密钥隔离**：不同应用分配独立的密钥，不要共用密钥，一个密钥泄露不影响其他应用

### 3.4 签名实现建议

- **算法选择**：推荐使用HMAC-SHA256，不要使用MD5、SHA1等不安全的算法
- **待签名字符串**：要包含所有关键信息：请求方法、URL路径、查询参数、请求体、时间戳、随机数等
- **时间戳**：统一使用UTC时间的Unix时间戳，避免时区问题
- **随机数**：使用Guid或密码学随机数生成，每次请求唯一，不要重复使用
- **编码统一**：客户端和服务端统一使用UTF-8编码，Base64编码规则要一致

## 常见问题解答

### Q1：签名验证总是失败怎么办？

A：检查以下几点：

- 客户端和服务端的待签名字符串是否完全一致，包括大小写、顺序、换行符、空格等
- 客户端和服务端使用的AppSecret是否一致
- 时间戳是否为UTC时间，客户端和服务端的时间差是否在允许范围内
- 请求体读取是否正确，有没有被其他中间件修改
- 编码是否统一为UTF-8
- Base64编码的规则是否一致（如是否有换行、填充符处理）

### Q2：密钥泄露了怎么办？

A：

1. 立即禁用泄露的密钥，生成新的密钥
2. 排查泄露原因，修复安全漏洞
3. 检查日志，评估泄露的影响范围，查看是否有恶意调用
4. 通知使用密钥的相关方替换为新密钥
5. 如果涉及敏感数据，按规定进行上报和处理

### Q3：HMAC签名适合面向C端用户的场景吗？

A：不太适合。HMAC适合服务之间的调用，面向C端用户的场景更适合JWT、OAuth2等认证方式。因为客户端（APP、小程序）保管密钥比较困难，容易被反编译泄露。

### Q4：文件上传请求怎么签名？

A：文件上传的请求体是二进制的，不适合直接参与签名，可以：

1. 只对请求方法、URL、参数、请求头等文本信息进行签名
2. 计算请求体的哈希值（如SHA256），将哈希值放入待签名字符串中
3. 对大文件可以单独做断点续传的认证机制

## 总结

在本文中，我们学习了：

1. API密钥与签名认证的基本概念、适用场景和其他认证方式的区别
2. 基础版API密钥认证的完整实现，包括密钥生成、传递、验证
3. 进阶版HMAC签名认证的原理、客户端签名生成和服务端验证实现
4. 重放攻击的防护方案，使用时间戳+随机数的实现方式
5. API密钥与签名认证的最佳实践，包括密钥管理、安全防护、权限控制等
6. 常见问题的解决方案和处理思路

至此，认证授权核心篇的内容就完成了，下一篇我们将学习CORS跨域资源共享的配置和最佳实践。
