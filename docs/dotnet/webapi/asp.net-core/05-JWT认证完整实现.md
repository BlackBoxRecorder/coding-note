---
title: "JWT 认证完整实现"
description: "ASP.NET Core JWT 认证完整实现，包括 Token 生成、验证、刷新和安全配置。"
slug: "dotnet/webapi/asp.net-core/jwt-authentication"
draft: false
---

# JWT 认证完整实现

JWT（JSON Web Token）是目前最流行的跨域认证解决方案，广泛应用于前后端分离、移动应用、微服务等场景。与传统的 Session 认证相比，JWT 具有无状态、易于扩展、支持跨域等优势。

## 什么是 JWT？

JWT 是一个开放标准（RFC 7519），定义了一种紧凑且自包含的方式，用于在各方之间作为 JSON 对象安全地传输信息。由于信息是经过数字签名的，因此可以被验证和信任。

### JWT 的结构

JWT 由三部分组成，使用点（.）分隔，格式为：`Header.Payload.Signature`

#### 1. Header（头部）

Header 通常由两部分组成：令牌类型（即 JWT）和所使用的签名算法（如 HMAC SHA256 或 RSA）。

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

然后将这个 JSON 进行 Base64Url 编码，就形成了 JWT 的第一部分。

#### 2. Payload（载荷）

Payload 包含声明（claims），声明是关于实体（通常是用户）和其他数据的语句。有三种类型的声明：

- **注册声明：预定义的声明，如 `iss`（签发者）、`exp`（过期时间）、`sub`（主题）、`aud`（受众）等
- **公共声明：可以自定义，但为了避免冲突，应该在 IANA JSON Web Token 注册表中定义
- **私有声明：自定义的声明，用于在各方之间共享信息

示例：

```json
{
  "sub": "1234567890",
  "name": "张三",
  "role": "admin",
  "exp": 1719744000
}
```

Payload 同样会经过 Base64Url 编码，形成 JWT 的第二部分。

> 注意：Base64Url 编码是可逆的，因此不要在 Payload 中存放敏感信息（如密码、银行卡号等）。

#### 3. Signature（签名）

签名部分用于验证消息在传输过程中没有被篡改，对于使用私钥签名的令牌，还可以验证发送方的身份。

签名的生成方式：

```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secretKey
)
```

签名确保了 JWT 没有被篡改，如果 JWT 在传输过程中被修改，那么验证签名时就会失败。

### 完整的 JWT 示例

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IuW8oOS4iSIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTcxOTc0NDAwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

## JWT 的工作流程

1. **用户登录：用户提交用户名和密码到服务器进行验证
2. **签发令牌：验证成功后，服务器根据用户信息生成 JWT 令牌并返回给客户端
3. **存储令牌：客户端将 JWT 存储在本地（通常是 localStorage 或 cookie）
4. **发送请求：后续的每个请求都将 JWT 放在请求头中发送给服务器

   ```http
   Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
   ```

5. **验证令牌：服务器收到请求后验证 JWT 的有效性，验证通过后处理请求
6. **返回响应：服务器处理完请求后返回对应的响应数据

### JWT 的优势

- **无状态：服务器不需要存储会话信息，易于扩展和分布式部署
- **支持跨域：天然支持跨域请求，适合前后端分离架构
- **多平台支持：可以在浏览器、移动应用、桌面应用等多种平台使用
- **信息自包含：Token 本身包含了用户的所有必要信息，减少数据库查询
- **过期时间可控：可以灵活设置令牌的有效期，提高安全性

## 在 ASP.NET Core 中实现 JWT 认证

### 步骤 1：安装必要的 NuGet 包

```shell
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

### 步骤 2：配置 JWT 设置

在 `appsettings.json` 中添加 JWT 相关配置：

```json
"JwtSettings": {
  "Issuer": "https://api.yourdomain.com",    // 令牌签发者
  "Audience": "https://yourdomain.com",      // 令牌受众
  "SecretKey": "your-very-strong-secret-key-with-at-least-32-characters",  // 签名密钥，长度至少32位
  "AccessTokenExpirationMinutes": 30,       // 访问令牌有效期，建议15-30分钟
  "RefreshTokenExpirationDays": 7           // 刷新令牌有效期，建议7-30天
}
```

创建对应的配置类：

```csharp
public class JwtSettings
{
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public string SecretKey { get; set; } = string.Empty;
    public int AccessTokenExpirationMinutes { get; set; }
    public int RefreshTokenExpirationDays { get; set; }
}
```

### 步骤 3：注册 JWT 认证服务

在 `Program.cs` 中配置 JWT 认证服务：

```csharp
// 绑定 JWT 配置
builder.Services.Configure<JwtSettings>(builder.Configuration.GetSection("JwtSettings"));
var jwtSettings = builder.Configuration.GetSection("JwtSettings").Get<JwtSettings>();

// 注册认证服务
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,                // 验证签发者
            ValidateAudience = true,              // 验证受众
            ValidateLifetime = true,              // 验证过期时间
            ValidateIssuerSigningKey = true,      // 验证签名密钥
            ValidIssuer = jwtSettings.Issuer,     // 指定签发者
            ValidAudience = jwtSettings.Audience, // 指定受众
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(jwtSettings.SecretKey)) // 签名密钥
        };
        
        // 自定义认证失败响应
        options.Events = new JwtBearerEvents
        {
            OnChallenge = context =>
            {
                context.HandleResponse();
                context.Response.StatusCode = StatusCodes.Status401Unauthorized;
                context.Response.ContentType = "application/json";
                var result = JsonSerializer.Serialize(new
                {
                    Code = 401,
                    Message = "未授权或令牌已过期，请重新登录"
                });
                return context.Response.WriteAsync(result);
            },
            OnForbidden = context =>
            {
                context.Response.StatusCode = StatusCodes.Status403Forbidden;
                context.Response.ContentType = "application/json";
                var result = JsonSerializer.Serialize(new
                {
                    Code = 403,
                    Message = "权限不足，无法访问该资源"
                });
                return context.Response.WriteAsync(result);
            }
        };
    });

// 添加授权服务
builder.Services.AddAuthorization();

// 中间件配置顺序很重要，必须先 UseAuthentication，再 UseAuthorization
app.UseAuthentication();
app.UseAuthorization();
```

### 步骤 4：创建登录接口，生成 JWT 令牌

创建认证控制器，实现登录和令牌生成功能：

```csharp
[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly JwtSettings _jwtSettings;
    private readonly IUserService _userService;

    public AuthController(IOptions<JwtSettings> jwtSettings, IUserService userService)
    {
        _jwtSettings = jwtSettings.Value;
        _userService = userService;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginDto loginDto)
    {
        // 1. 验证用户名和密码
        var user = await _userService.ValidateCredentialsAsync(loginDto.Username, loginDto.Password);
        if (user == null)
        {
            return BadRequest(new { Code = 400, Message = "用户名或密码错误" });
        }

        // 2. 生成 JWT 令牌
        var accessToken = GenerateAccessToken(user);
        var refreshToken = GenerateRefreshToken();

        // 3. 保存刷新令牌到数据库
        await _userService.SaveRefreshTokenAsync(user.Id, refreshToken, 
            DateTime.UtcNow.AddDays(_jwtSettings.RefreshTokenExpirationDays));

        // 4. 返回令牌
        return Ok(new
        {
            AccessToken = accessToken,
            RefreshToken = refreshToken,
            ExpiresIn = _jwtSettings.AccessTokenExpirationMinutes * 60,
            TokenType = "Bearer"
        });
    }

    /// <summary>
    /// 生成访问令牌
    /// </summary>
    private string GenerateAccessToken(User user)
    {
        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Name, user.Username),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Role, user.Role)
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSettings.SecretKey));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _jwtSettings.Issuer,
            audience: _jwtSettings.Audience,
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(_jwtSettings.AccessTokenExpirationMinutes),
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    /// <summary>
    /// 生成刷新令牌
    /// </summary>
    private string GenerateRefreshToken()
    {
        var randomNumber = new byte[32];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomNumber);
        return Convert.ToBase64String(randomNumber);
    }
}

// DTO 定义
public class LoginDto
{
    [Required(ErrorMessage = "用户名不能为空")]
    public string Username { get; set; } = string.Empty;

    [Required(ErrorMessage = "密码不能为空")]
    public string Password { get; set; } = string.Empty;
}
```

### 步骤 5：保护需要认证的 API

在需要认证的控制器或操作方法上添加 `[Authorize]` 特性：

```csharp
[ApiController]
[Route("api/users")]
[Authorize] // 整个控制器都需要认证才能访问
public class UsersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetCurrentUser()
    {
        // 从 JWT 中获取用户信息
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        var username = User.FindFirstValue(ClaimTypes.Name);
        var role = User.FindFirstValue(ClaimTypes.Role);

        return Ok(new
        {
            UserId = userId,
            Username = username,
            Role = role
        });
    }

    [HttpGet("{id}")]
    [AllowAnonymous] // 允许匿名访问，不需要认证
    public IActionResult GetUserById(int id)
    {
        return Ok(new { Id = id, Name = "张三" });
    }
}
```

### 步骤 6：实现刷新令牌功能

当访问令牌过期时，客户端可以使用刷新令牌获取新的访问令牌，避免用户频繁登录：

```csharp
[HttpPost("refresh-token")]
public async Task<IActionResult> RefreshToken(RefreshTokenDto refreshTokenDto)
{
    // 1. 从旧的访问令牌中提取用户信息
    var principal = GetPrincipalFromExpiredToken(refreshTokenDto.AccessToken);
    if (principal == null)
    {
        return BadRequest(new { Code = 400, Message = "无效的访问令牌" });
    }

    var userId = int.Parse(principal.FindFirstValue(ClaimTypes.NameIdentifier)!);
    
    // 2. 验证刷新令牌是否有效
    var savedRefreshToken = await _userService.GetRefreshTokenAsync(userId);
    if (savedRefreshToken != refreshTokenDto.RefreshToken || savedRefreshToken.ExpiryTime <= DateTime.UtcNow)
    {
        return BadRequest(new { Code = 400, Message = "刷新令牌无效或已过期，请重新登录" });
    }

    // 3. 生成新的令牌
    var user = await _userService.GetByIdAsync(userId);
    var newAccessToken = GenerateAccessToken(user!);
    var newRefreshToken = GenerateRefreshToken();

    // 4. 更新数据库中的刷新令牌
    await _userService.SaveRefreshTokenAsync(userId, newRefreshToken, 
        DateTime.UtcNow.AddDays(_jwtSettings.RefreshTokenExpirationDays));

    // 5. 返回新的令牌
    return Ok(new
    {
        AccessToken = newAccessToken,
        RefreshToken = newRefreshToken,
        ExpiresIn = _jwtSettings.AccessTokenExpirationMinutes * 60,
        TokenType = "Bearer"
    });
}

/// <summary>
/// 从过期的令牌中提取用户信息
/// </summary>
private ClaimsPrincipal? GetPrincipalFromExpiredToken(string token)
{
    var tokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = _jwtSettings.Issuer,
        ValidAudience = _jwtSettings.Audience,
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSettings.SecretKey)),
        ValidateLifetime = false // 不验证过期时间，因为令牌已经过期了
    };

    var tokenHandler = new JwtSecurityTokenHandler();
    try
    {
        var principal = tokenHandler.ValidateToken(token, tokenValidationParameters, out var securityToken);
        if (securityToken is not JwtSecurityToken jwtSecurityToken || 
            !jwtSecurityToken.Header.Alg.Equals(SecurityAlgorithms.HmacSha256, StringComparison.InvariantCultureIgnoreCase))
        {
            return null;
        }
        return principal;
    }
    catch
    {
        return null;
    }
}

// DTO 定义
public class RefreshTokenDto
{
    [Required(ErrorMessage = "访问令牌不能为空")]
    public string AccessToken { get; set; } = string.Empty;

    [Required(ErrorMessage = "刷新令牌不能为空")]
    public string RefreshToken { get; set; } = string.Empty;
}
```

### 步骤 7：实现注销功能

用户注销时，将刷新令牌从数据库中删除：

```csharp
[HttpPost("logout")]
[Authorize]
public async Task<IActionResult> Logout()
{
    var userId = int.Parse(User.FindFirstValue(ClaimTypes.NameIdentifier)!);
    await _userService.DeleteRefreshTokenAsync(userId);
    return NoContent();
}
```

## JWT 最佳实践

### 1. 安全相关最佳实践

- **使用 HTTPS：在生产环境中必须使用 HTTPS 传输 JWT，防止令牌被窃取
- **密钥足够复杂：签名密钥必须足够长且随机，建议至少32个字符，使用密码管理器生成
- **合理设置有效期：访问令牌有效期建议15-30分钟，刷新令牌建议7-30天
- **不要在 Payload 中存放敏感信息：JWT 的 Payload 是 Base64 编码的，可以被解码，不要存放密码、银行卡号等敏感信息
- **刷新令牌要安全存储：刷新令牌权限较高，应该存放在安全的地方，如 HttpOnly Cookie，防止 XSS 攻击
- **验证令牌的所有部分：不要只验证签名，也要验证签发者、受众、过期时间等
- **使用 RS256 非对称签名：对于安全性要求较高的场景，建议使用 RSA 非对称加密算法进行签名，私钥由服务器保管，公钥可以公开

### 2. 存储相关最佳实践

- **客户端存储：
  - Web 应用：优先使用 HttpOnly、Secure 的 Cookie 存储，防止 XSS 和 CSRF 攻击
  - 移动应用：存储在安全的存储区域，如 iOS 的 Keychain、Android 的 Keystore
  - 不要存储在 localStorage/sessionStorage 中，容易受到 XSS 攻击

- **服务端存储：
  - 不需要存储访问令牌，JWT 是无状态的，直接验证即可
  - 刷新令牌需要存储在数据库中，并且和用户关联，可以设置过期时间，支持注销

### 3. 其他最佳实践

- **添加令牌黑名单：如果需要提前作废某个令牌，可以将令牌加入黑名单，验证时检查是否在黑名单中
- **支持令牌撤销：提供令牌撤销功能，用户修改密码或异常登录时可以撤销所有有效的令牌
- **限流登录尝试：防止暴力破解密码
- **记录登录日志：记录登录IP、设备信息等，异常登录时及时通知用户
- **不要在 URL 中传输 JWT：URL 可能会被记录在日志中，增加泄露风险

## 常见问题及解决方案

### Q1：JWT 被盗用了怎么办？

A：

1. 缩短访问令牌的有效期，减少被盗用后的影响时间
2. 使用刷新令牌机制，令牌过期后需要重新获取
3. 实现令牌黑名单功能，用户可以主动注销令牌
4. 检测异常登录行为，如异地登录、异常IP访问，强制用户重新登录

### Q2：JWT 太大会不会影响性能？

A：

1. 只在 Payload 中存放必要的信息，不要存放不需要的字段
2. 如果需要存放大量信息，可以考虑将信息存在服务端，只在 JWT 中存放 ID
3. 使用压缩算法压缩 JWT（注意压缩可能导致安全问题，需要评估）

### Q3：如何实现单点登录（SSO）？

A：

1. 多个系统共享同一个 JWT 密钥和用户中心
2. 统一在用户中心登录，登录成功后跳转回业务系统并携带 JWT
3. 业务系统验证 JWT 有效性后创建会话

### Q4：如何实现多设备登录管理？

A：

1. 每个设备登录时生成独立的刷新令牌
2. 数据库中记录每个刷新令牌对应的设备信息
3. 用户可以在个人中心查看所有登录设备，远程注销指定设备

## 使用非对称加密算法 RS256 签名 JWT

对于安全性要求更高的场景，建议使用 RS256 非对称加密算法：

### 1. 生成 RSA 密钥对

```csharp
// 生成密钥对（只需要生成一次，保存到安全的地方）
using var rsa = RSA.Create(2048);
var privateKey = rsa.ExportRSAPrivateKeyPem();
var publicKey = rsa.ExportSubjectPublicKeyInfoPem();

// 保存到文件或配置中心
File.WriteAllText("private_key.pem", privateKey);
File.WriteAllText("public_key.pem", publicKey);
```

### 2. 配置 JWT 使用 RS256 算法

```csharp
.AddJwtBearer(options =>
{
    var publicKey = File.ReadAllText("public_key.pem");
    var rsa = RSA.Create();
    rsa.ImportFromPem(publicKey);
    
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = jwtSettings.Issuer,
        ValidAudience = jwtSettings.Audience,
        IssuerSigningKey = new RsaSecurityKey(rsa),
        AlgorithmValidator = (alg, securityToken, validationParameters) => 
            alg == SecurityAlgorithms.RsaSha256
    };
});
```

### 3. 生成令牌时使用私钥签名

```csharp
private string GenerateAccessToken(User user)
{
    // ...声明部分和之前相同
    
    var privateKey = File.ReadAllText("private_key.pem");
    var rsa = RSA.Create();
    rsa.ImportFromPem(privateKey);
    var credentials = new SigningCredentials(new RsaSecurityKey(rsa), 
        SecurityAlgorithms.RsaSha256);
    
    // ...生成令牌的其他部分和之前相同
}
```

## 总结

在本文中，我们学习了：

1. JWT 的基本概念、结构和工作原理
2. JWT 相对于传统 Session 认证的优势
3. 在 ASP.NET Core 中完整实现 JWT 认证的详细步骤
4. 生成和验证 JWT 令牌的具体代码实现
5. 刷新令牌的实现方式和作用
6. JWT 的安全最佳实践和常见问题解决方案
7. 如何使用 RS256 非对称加密算法提高 JWT 的安全性

下一篇我们将学习 OAuth2 和 OpenID Connect 的集成，实现第三方登录功能。
