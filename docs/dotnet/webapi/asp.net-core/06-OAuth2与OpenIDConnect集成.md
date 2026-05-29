---
title: "OAuth2 与 OpenID Connect 集成"
description: "ASP.NET Core OAuth2 与 OpenID Connect 集成，包括第三方登录和授权服务器配置。"
slug: "dotnet/webapi/asp.net-core/oauth2-oidc-integration"
draft: false
---

# OAuth2 与 OpenID Connect 集成

OAuth2 是一个行业标准的授权框架，允许第三方应用在不获取用户账号密码的情况下，获取用户在某个服务上的有限访问权限。OpenID Connect（简称 OIDC）是基于 OAuth2 的身份认证协议，在 OAuth2 之上提供了统一的身份认证层，让客户端可以安全地获取用户的身份信息。

## 为什么需要 OAuth2？

在没有 OAuth2 的时代，如果第三方应用需要访问你在某个平台上的数据，你必须把自己的账号密码告诉第三方应用，这会带来很多安全问题：

1. 第三方应用会明文保存你的密码，泄露风险极高
2. 第三方应用会获得你账号的全部权限，无法限制访问范围和有效期
3. 用户无法单独撤销某个第三方应用的授权，只能修改密码
4. 如果第三方应用被攻破，你的账号密码就会泄露

OAuth2 就是为了解决这些问题而设计的，它引入了授权层，将第三方应用和用户资源隔离开来，第三方应用需要经过用户授权才能访问资源，并且权限是有限的、可撤销的。

## 什么是 OpenID Connect（OIDC）？

OAuth2 只解决了授权问题，没有规定身份认证相关的标准实现。不同的服务商（如微信、GitHub、Google）的 OAuth2 实现各不相同，第三方应用需要为每个服务商编写不同的对接代码，非常麻烦。

OIDC 在 OAuth2 之上定义了一套标准的身份认证协议，它：

1. 定义了标准的 ID Token 格式（JWT 格式），包含用户的身份信息
2. 定义了 UserInfo 端点，用于获取更多用户信息
3. 定义了一套标准的错误码和交互流程
4. 支持动态发现、会话管理等高级功能

简单来说：

- **OAuth2 = 授权协议，解决"有没有权限访问"的问题**
- **OIDC = 身份认证协议，基于 OAuth2，解决"你是谁"的问题**

## OAuth2 核心概念

### 四个核心角色

1. **资源拥有者（Resource Owner）**：通常是用户，拥有数据的所有权
2. **客户端（Client）**：第三方应用，想要访问用户的数据
3. **授权服务器（Authorization Server）**：负责验证用户身份，发放授权令牌
4. **资源服务器（Resource Server）**：存放用户数据的服务器，验证令牌后提供数据访问

### 四个常用术语

- **Access Token：访问令牌，客户端用来访问资源服务器的凭证，短期有效
- **Refresh Token：刷新令牌，客户端用来获取新的 Access Token，长期有效
- **Scope：授权范围，定义了客户端可以访问的资源权限，如获取用户信息、发布内容等
- **Authorization Code：授权码，授权码模式下的中间凭证，用来交换 Access Token

## OAuth2 的四种授权模式

### 1. 授权码模式（Authorization Code Flow）

✅ **推荐使用，安全性最高**，适用于有后端服务的 Web 应用、移动应用。
流程：

1. 用户访问客户端，客户端将用户重定向到授权服务器
2. 用户在授权服务器上登录，同意授权给客户端
3. 授权服务器重定向回客户端，附带授权码（Code）
4. 客户端将授权码发送给自己的后端服务器
5. 后端服务器使用授权码向授权服务器交换 Access Token 和 ID Token
6. 后端服务器可以使用 Access Token 向资源服务器请求用户数据

> 优点：授权码只在前端短暂出现，真正的令牌保存在后端，安全性高；可以使用 Refresh Token 续期。

### 2. 授权码模式 + PKCE 扩展

✅ **推荐用于单页应用（SPA）和移动应用**，是授权码模式的增强版，解决了没有后端服务的应用无法安全保存客户端密钥的问题。
PKCE（Proof Key for Code Exchange）要求客户端在请求授权码时生成一个随机的 Code Verifier 和 Code Challenge，交换令牌时需要提供 Code Verifier 进行验证，防止授权码被拦截盗用。

### 3. 客户端凭证模式（Client Credentials Flow）

适用于没有用户参与的场景，如服务器之间的 API 调用。客户端直接使用自己的密钥向授权服务器申请令牌，不需要用户参与。

### 4. 设备码模式（Device Code Flow）

适用于输入受限的设备，如智能电视、IoT 设备，用户需要在其他设备上辅助完成授权。

### ❌ 不推荐使用的模式

- **隐式模式（Implicit Flow）**：直接在前端返回 Access Token，安全性低，已被 OIDC 官方弃用，建议使用授权码模式 + PKCE 替代。
- **密码模式（Resource Owner Password Credentials Flow）**：用户需要将账号密码直接告诉客户端，安全性极低，仅适用于高度信任的第一方应用。

## 集成第三方登录示例（以 GitHub 为例）

下面我们演示如何在 ASP.NET Core WebAPI 中集成 GitHub 第三方登录。

### 步骤 1：注册 GitHub OAuth 应用

1. 登录 GitHub，进入 Settings → Developer settings → OAuth Apps → New OAuth App
2. 填写应用信息：
   - Application name：你的应用名称
   - Homepage URL：你的应用主页，如 `https://localhost:5001`
   - Authorization callback URL：回调地址，如 `https://localhost:5001/api/auth/github-callback`
3. 创建完成后，获取 Client ID 和 Client Secret

### 步骤 2：安装 NuGet 包

```shell
dotnet add package Microsoft.AspNetCore.Authentication.OAuth
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

### 步骤 3：配置 OAuth 服务

在 `Program.cs` 中添加 GitHub 认证配置：

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    // 这里配置 JWT 验证，和上一篇内容相同
})
.AddGitHub(options =>
{
    options.ClientId = builder.Configuration["GitHub:ClientId"]!;
    options.ClientSecret = builder.Configuration["GitHub:ClientSecret"]!;
    options.CallbackPath = "/api/auth/github-callback"; // 回调地址要和 GitHub 上配置的一致
    options.Scope.Add("user:email"); // 请求获取用户邮箱权限
    options.SaveTokens = true; // 保存获取到的令牌
    
    // 自定义映射声明
    options.ClaimActions.MapJsonKey(ClaimTypes.NameIdentifier, "id");
    options.ClaimActions.MapJsonKey(ClaimTypes.Name, "login");
    options.ClaimActions.MapJsonKey(ClaimTypes.Email, "email");
    options.ClaimActions.MapJsonKey("avatar_url", "avatar_url");
});
```

在 `appsettings.json` 中添加配置：

```json
"GitHub": {
  "ClientId": "your-github-client-id",
  "ClientSecret": "your-github-client-secret"
}
```

### 步骤 4：实现登录和回调接口

创建 OAuth 认证控制器：

```csharp
[ApiController]
[Route("api/auth")]
public class OAuthController : ControllerBase
{
    private readonly IUserService _userService;
    private readonly IJwtTokenService _jwtTokenService;

    public OAuthController(IUserService userService, IJwtTokenService jwtTokenService)
    {
        _userService = userService;
        _jwtTokenService = jwtTokenService;
    }

    /// <summary>
    /// 跳转 GitHub 登录页面
    /// </summary>
    [HttpGet("github-login")]
    public IActionResult GitHubLogin(string? returnUrl = null)
    {
        var redirectUrl = Url.Action(nameof(GitHubCallback), values: new { returnUrl });
        var properties = new AuthenticationProperties { RedirectUri = redirectUrl };
        return Challenge(properties, GitHubDefaults.AuthenticationScheme);
    }

    /// <summary>
    /// GitHub 登录回调
    /// </summary>
    [HttpGet("github-callback")]
    public async Task<IActionResult> GitHubCallback(string? returnUrl = null)
    {
        // 1. 读取 GitHub 返回的认证结果
        var authenticateResult = await HttpContext.AuthenticateAsync(GitHubDefaults.AuthenticationScheme);
        if (!authenticateResult.Succeeded)
        {
            return BadRequest(new { Code = 400, Message = "GitHub 登录失败" });
        }

        // 2. 获取用户信息
        var claimsPrincipal = authenticateResult.Principal!;
        var githubId = claimsPrincipal.FindFirstValue(ClaimTypes.NameIdentifier)!;
        var username = claimsPrincipal.FindFirstValue(ClaimTypes.Name)!;
        var email = claimsPrincipal.FindFirstValue(ClaimTypes.Email);
        var avatarUrl = claimsPrincipal.FindFirstValue("avatar_url");
        var accessToken = authenticateResult.Properties?.GetTokenValue("access_token");

        // 3. 查找或创建本地用户
        var user = await _userService.FindByGithubIdAsync(githubId);
        if (user == null)
        {
            // 新用户，创建本地账号
            user = new User
            {
                GithubId = githubId,
                Username = username,
                Email = email ?? string.Empty,
                AvatarUrl = avatarUrl,
                CreatedAt = DateTime.UtcNow
            };
            await _userService.CreateAsync(user);
        }
        else
        {
            // 更新用户信息
            user.Username = username;
            user.Email = email ?? user.Email;
            user.AvatarUrl = avatarUrl;
            await _userService.UpdateAsync(user);
        }

        // 4. 生成我们自己系统的 JWT 令牌
        var token = _jwtTokenService.GenerateAccessToken(user);
        var refreshToken = _jwtTokenService.GenerateRefreshToken();
        await _userService.SaveRefreshTokenAsync(user.Id, refreshToken, DateTime.UtcNow.AddDays(7));

        // 5. 跳转到前端页面并携带令牌，或者直接返回令牌
        if (!string.IsNullOrEmpty(returnUrl) && Url.IsLocalUrl(returnUrl))
        {
            // 前端页面跳转，通过查询参数传递令牌
            var redirectUrl = $"{returnUrl}?token={token}&refreshToken={refreshToken}";
            return Redirect(redirectUrl);
        }

        // API 调用直接返回令牌
        return Ok(new
        {
            AccessToken = token,
            RefreshToken = refreshToken,
            ExpiresIn = 1800, // 30分钟
            TokenType = "Bearer",
            User = new
            {
                user.Id,
                user.Username,
                user.Email,
                user.AvatarUrl
            }
        });
    }
}
```

### 步骤 5：前端调用流程

1. 用户点击"使用 GitHub 登录"按钮，跳转到 `/api/auth/github-login`
2. 页面会自动重定向到 GitHub 的登录授权页面
3. 用户登录并同意授权后，GitHub 会重定向回我们的回调接口 `/api/auth/github-callback`
4. 后端处理完成后，重定向回前端页面并携带令牌，或者直接返回令牌
5. 前端保存令牌，后续请求携带令牌即可

## 其他常用第三方平台集成方法

### 微信登录

微信官方提供了专门的 OAuth2 流程，需要先在微信开放平台注册应用：

```csharp
builder.Services.AddAuthentication()
    .AddWeixin(options =>
    {
        options.ClientId = builder.Configuration["Weixin:AppId"]!;
        options.ClientSecret = builder.Configuration["Weixin:AppSecret"]!;
        options.CallbackPath = "/api/auth/weixin-callback";
        options.Scope.Add("snsapi_userinfo");
    });
```

### QQ 登录

```csharp
builder.Services.AddAuthentication()
    .AddQQ(options =>
    {
        options.ClientId = builder.Configuration["QQ:AppId"]!;
        options.ClientSecret = builder.Configuration["QQ:AppKey"]!;
        options.CallbackPath = "/api/auth/qq-callback";
    });
```

### Google 登录

```csharp
builder.Services.AddAuthentication()
    .AddGoogle(options =>
    {
        options.ClientId = builder.Configuration["Google:ClientId"]!;
        options.ClientSecret = builder.Configuration["Google:ClientSecret"]!;
        options.CallbackPath = "/api/auth/google-callback";
        options.Scope.Add("email");
        options.Scope.Add("profile");
    });
```

> 所有微软官方支持的 OAuth2 提供程序可以参考：[ASP.NET Core 中的社交提供程序身份验证](https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/social/)

## 搭建自己的 OIDC 授权服务器

如果你需要为自己的多个应用提供统一的身份认证服务，可以搭建自己的 OIDC 授权服务器。这里推荐使用开源的 [OpenIddict](https://github.com/openiddict/openiddict-core) 框架，它完全兼容 OIDC 和 OAuth2 标准，并且和 ASP.NET Core 深度集成。

> 注意：之前流行的 IdentityServer4 已经停止开源维护，新版本变成了商业产品 Duende IdentityServer，对于中小团队来说，OpenIddict 是更好的开源选择。

### OpenIddict 基本配置

```csharp
// 安装 NuGet 包
// dotnet add package OpenIddict.AspNetCore
// dotnet add package OpenIddict.EntityFrameworkCore

builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
    options.UseOpenIddict();
});

builder.Services.AddOpenIddict()
    .AddCore(options =>
    {
        options.UseEntityFrameworkCore()
               .UseDbContext<ApplicationDbContext>();
    })
    .AddServer(options =>
    {
        // 启用授权码流程和刷新令牌
        options.AllowAuthorizationCodeFlow()
               .AllowRefreshTokenFlow();
        
        // 配置端点
        options.SetAuthorizationEndpointUris("/connect/authorize")
               .SetTokenEndpointUris("/connect/token")
               .SetUserinfoEndpointUris("/connect/userinfo");
        
        // 注册客户端
        options.RegisterScopes("openid", "profile", "email", "api");
        
        // 配置签名凭证，生产环境建议使用证书
        options.AddEphemeralEncryptionKey()
               .AddEphemeralSigningKey();
        
        // 兼容 ASP.NET Core Identity
        options.UseAspNetCore()
               .EnableAuthorizationEndpointPassthrough()
               .EnableTokenEndpointPassthrough()
               .EnableUserinfoEndpointPassthrough();
    })
    .AddValidation(options =>
    {
        // 配置资源服务器验证令牌
        options.UseLocalServer();
        options.UseAspNetCore();
    });
```

更多 OpenIddict 的详细使用方法可以参考官方文档：[OpenIddict 文档](https://documentation.openiddict.com/)

## 保护 API 资源

如果你有独立的资源服务器，需要验证客户端传递的 Access Token，配置如下：

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // 授权服务器的地址，OIDC 会自动发现配置
        options.Authority = "https://your-auth-server.com";
        options.Audience = "api-resource-name";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true
        };
    });
```

### 基于 Scope 的授权

可以根据令牌中的 Scope 限制 API 的访问权限：

```csharp
[HttpGet("data")]
[Authorize(Policy = "RequireApiScope")]
public IActionResult GetData()
{
    return Ok("受保护的数据");
}

// 配置授权策略
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("RequireApiScope", policy =>
        policy.RequireClaim("scope", "api"));
});
```

## 最佳实践和安全注意事项

### 1. 强制使用 HTTPS

所有 OAuth2 的请求和回调都必须使用 HTTPS，防止令牌在传输过程中被窃取。生产环境要配置 HSTS，强制浏览器使用 HTTPS。

### 2. 始终使用授权码模式

- 禁止使用隐式模式和密码模式
- 单页应用和移动应用必须使用授权码模式 + PKCE 扩展
- 不要在客户端代码中泄露 Client Secret

### 3. 使用 State 参数防止 CSRF 攻击

在发起授权请求时生成随机的 State 参数，保存在本地，回调时验证 State 参数是否一致，防止 CSRF 攻击。ASP.NET Core 的 OAuth 中间件已经自动实现了这个功能，不需要手动处理。

### 4. 合理设置 Scope 权限

遵循最小权限原则，只请求必要的 Scope，不要过度请求用户不需要的权限。比如只是需要用户头像和昵称，就不要请求访问用户私有仓库的权限。

### 5. 验证所有返回参数

回调时要验证所有参数的合法性，防止参数被篡改。不要相信客户端传递的任何用户信息，必须通过 Access Token 从授权服务器获取真实的用户数据。

### 6. 合理设置令牌有效期

- Access Token 有效期建议设置为 15-30 分钟
- Refresh Token 有效期根据场景设置，一般为 7-30 天
- Refresh Token 要支持撤销和过期自动清理

### 7. 记录审计日志

记录所有授权和令牌发放行为，包括用户ID、客户端ID、IP地址、时间、授权范围等信息，便于安全审计和问题排查。

## 常见问题解答

### Q1：OAuth2 授权支持跨域吗？

A：支持，OAuth2 的流程是通过浏览器重定向实现的，天然支持跨域。跨域的 API 请求只要在响应头中配置 CORS 即可。

### Q2：AccessToken 被窃取了怎么办？

A：

1. 缩短 AccessToken 的有效期，减少泄露后的影响时间
2. 使用 HTTPS 传输，防止令牌被中间人窃取
3. 实现令牌黑名单功能，用户可以主动作废令牌
4. 检测异常行为，如异地IP使用令牌，强制重新认证

### Q3：如何实现多个第三方账号关联到同一个本地账号？

A：在用户登录后，提供账号绑定功能，用户可以绑定其他第三方账号，将多个第三方OpenID关联到同一个本地用户ID上。

### Q4：移动端如何集成 OAuth2 登录？

A：移动端使用授权码模式 + PKCE 扩展，不要在APP中硬编码Client Secret。授权流程在系统浏览器中完成，授权成功后重定向回APP，传递授权码给APP后端，由后端交换令牌。

## 总结

在本文中，我们学习了：

1. OAuth2 和 OpenID Connect 的基本概念和解决的问题
2. OAuth2 的核心角色、常用术语和四种授权模式
3. 如何在 ASP.NET Core 中集成 GitHub 等第三方登录
4. 如何使用 OpenIddict 搭建自己的 OIDC 授权服务器
5. 如何保护 API 资源，实现基于 Scope 的授权
6. OAuth2 的安全最佳实践和常见问题解决方案

下一篇我们将学习如何实现基于角色和策略的授权系统，对不同的用户开放不同的API访问权限。
