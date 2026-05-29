---
title: "HTTPS 与 HSTS 配置"
description: "ASP.NET Core HTTPS 与 HSTS 配置，包括证书管理、强制 HTTPS 和安全头设置。"
slug: "dotnet/webapi/asp.net-core/https-hsts"
draft: false
---

# HTTPS 与 HSTS 配置

HTTPS是保障网络通信安全的基础，通过对传输数据进行加密，防止数据被窃听、篡改和冒充。生产环境的WebAPI必须启用HTTPS，本文将介绍ASP.NET Core中HTTPS和HSTS的配置方法和最佳实践。

## 1. HTTPS 基础

### 1.1 HTTPS 的作用

- **数据加密**：传输过程中的数据都是加密的，第三方无法窃听内容
- **数据完整性**：数据在传输过程中不会被篡改，一旦篡改接收方会发现
- **身份认证**：验证服务器的真实性，防止钓鱼网站冒充
- **SEO优化**：搜索引擎优先收录HTTPS网站，提升搜索排名
- **合规要求**：等保2.0、支付行业规范等都要求使用HTTPS

### 1.2 HTTPS 工作原理

HTTPS = HTTP + TLS/SSL，通过非对称加密和对称加密结合的方式实现安全传输：

1. 客户端向服务器发起请求，获取服务器的SSL证书
2. 客户端验证证书的合法性，合法则生成随机对称密钥
3. 客户端用证书中的公钥加密对称密钥，发送给服务器
4. 服务器用私钥解密得到对称密钥
5. 双方使用对称密钥加密传输数据

## 2. ASP.NET Core HTTPS 配置

### 2.1 开发环境配置

ASP.NET Core开发环境默认自带开发证书，首次运行时会提示安装证书：

```powershell
# 手动安装开发证书
dotnet dev-certs https --trust

# 清除已有证书
dotnet dev-certs https --clean

# 生成新证书
dotnet dev-certs https --trust
```

在Program.cs中配置HTTPS端口：

```csharp
// appsettings.json配置
{
  "Urls": "https://localhost:5001;http://localhost:5000",
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://localhost:5001"
      },
      "Http": {
        "Url": "http://localhost:5000"
      }
    }
  }
}
```

### 2.2 生产环境配置

生产环境需要使用由可信CA颁发的证书，有两种配置方式：

#### 方式1：通过配置文件配置证书

```json
// appsettings.json
{
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://*:443",
        "Certificate": {
          "Path": "your-certificate.pfx",
          "Password": "your-certificate-password"
        }
      }
    }
  }
}
```

#### 方式2：通过代码配置证书

```csharp
// Program.cs
builder.WebHost.ConfigureKestrel(serverOptions =>
{
    serverOptions.ListenAnyIP(443, listenOptions =>
    {
        listenOptions.UseHttps("your-certificate.pfx", "your-certificate-password");
    });
    
    // 可以监听多个HTTPS端口
    serverOptions.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.UseHttps("other-certificate.pfx", "password");
    });
});
```

#### 方式3：从证书存储加载证书（Windows）

```csharp
serverOptions.ListenAnyIP(443, listenOptions =>
{
    listenOptions.UseHttps(storeName: "My", 
        storeLocation: StoreLocation.LocalMachine,
        thumbprint: "证书指纹",
        allowInvalid: false);
});
```

## 3. 强制HTTPS跳转

### 3.1 使用HttpsRedirection中间件

配置所有HTTP请求自动跳转到HTTPS：

```csharp
var app = builder.Build();

// 必须放在中间件管道的最前面
app.UseHttpsRedirection();

// 其他中间件...
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
```

### 3.2 配置跳转选项

```csharp
builder.Services.AddHttpsRedirection(options =>
{
    // 重定向状态码，默认307临时重定向，生产环境用301永久重定向
    options.RedirectStatusCode = StatusCodes.Status301MovedPermanently;
    // HTTPS端口，默认443
    options.HttpsPort = 443;
});
```

> ⚠️ 注意：如果使用反向代理（Nginx、IIS），需要正确配置转发头，否则UseHttpsRedirection可能不工作：

```csharp
// 配置转发头
builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    // 信任反向代理服务器IP
    options.KnownProxies.Add(IPAddress.Parse("192.168.1.100"));
});

var app = builder.Build();

// 必须放在最前面
app.UseForwardedHeaders();
app.UseHttpsRedirection();
```

## 4. HSTS 配置

HSTS（HTTP Strict Transport Security）是一个安全头，告诉浏览器只能通过HTTPS访问网站，即使输入HTTP地址也会自动跳转到HTTPS，防止降级攻击。

### 4.1 启用HSTS

```csharp
var builder = WebApplication.CreateBuilder(args);

// 生产环境启用HSTS
if (builder.Environment.IsProduction())
{
    builder.Services.AddHsts(options =>
    {
        // 浏览器缓存HSTS规则的时间，默认30天，建议设置为1年
        options.MaxAge = TimeSpan.FromDays(365);
        // 是否应用到子域名
        options.IncludeSubDomains = true;
        // 是否允许加入预加载列表
        options.Preload = true;
    });
}

var app = builder.Build();

if (app.Environment.IsProduction())
{
    app.UseHsts();
}

app.UseHttpsRedirection();
```

### 4.2 HSTS 配置说明

- **MaxAge**：浏览器记住该网站只能用HTTPS访问的时间，最长建议1年
- **IncludeSubDomains**：是否包含子域名，如果所有子域名都支持HTTPS建议开启
- **Preload**：是否允许加入浏览器的HSTS预加载列表，加入后用户首次访问也会自动用HTTPS

### 4.3 HSTS 预加载

要将网站加入HSTS预加载列表，需要满足以下条件：

1. 证书合法有效
2. 启用HSTS，MaxAge至少1年
3. 包含所有子域名
4. 根域名返回HSTS头
5. 提交申请到：<https://hstspreload.org/>

> ⚠️ 注意：HSTS一旦启用，在MaxAge有效期内，即使证书过期用户也无法访问网站，配置前确保HTTPS部署稳定。

## 5. TLS 安全配置

### 5.1 禁用不安全的TLS版本

默认情况下ASP.NET Core只启用TLS 1.2和TLS 1.3，禁用不安全的SSL 3.0、TLS 1.0、TLS 1.1：

```csharp
builder.WebHost.ConfigureKestrel(serverOptions =>
{
    serverOptions.ConfigureHttpsDefaults(httpsOptions =>
    {
        // 只允许TLS 1.2和TLS 1.3
        httpsOptions.SslProtocols = SslProtocols.Tls12 | SslProtocols.Tls13;
        
        // 自定义密码套件，优先使用更安全的套件
        httpsOptions.CipherSuitesPolicy = new CipherSuitesPolicy(new[]
        {
            TlsCipherSuite.TLS_AES_256_GCM_SHA384,
            TlsCipherSuite.TLS_AES_128_GCM_SHA256,
            TlsCipherSuite.TLS_CHACHA20_POLY1305_SHA256,
            TlsCipherSuite.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
            TlsCipherSuite.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
        });
    });
});
```

### 5.2 安全头配置

除了HSTS，还需要配置其他安全头提升安全性：

```csharp
// 安装NuGet包: AspNetCore.SecurityHeaders

builder.Services.AddSecurityHeaders(options =>
{
    // 禁止网站被嵌入iframe，防止点击劫持
    options.AddFrameOptionsDeny();
    
    // 防止MIME类型嗅探
    options.AddXContentTypeOptionsNoSniff();
    
    // XSS防护
    options.AddXssProtectionEnabledBlock();
    
    // 内容安全策略，防止XSS和数据注入
    options.AddContentSecurityPolicy(builder =>
    {
        builder.DefaultSrc.Self();
        builder.ScriptSrc.Self().StrictDynamic();
        builder.StyleSrc.Self().UnsafeInline();
        builder.ImgSrc.Self().Data().Https();
    });
    
    // Referrer策略
    options.AddReferrerPolicyStrictOriginWhenCrossOrigin();
    
    // 权限策略，禁用不需要的功能
    options.AddPermissionsPolicy(builder =>
    {
        builder.AddGeolocation().None();
        builder.AddCamera().None();
        builder.AddMicrophone().None();
    });
});

var app = builder.Build();
app.UseSecurityHeaders();
```

## 6. 证书管理

### 6.1 证书类型

- **DV（域名验证）**：只验证域名所有权，颁发快，免费（Let's Encrypt），适合个人网站
- **OV（组织验证）**：验证组织身份，显示组织名称，适合企业网站
- **EV（扩展验证）**：最高级验证，浏览器地址栏显示企业名称，安全性最高，适合金融、支付网站
- **通配符证书**：可以保护同一域名下所有子域名，比如*.example.com
- **多域名证书**：可以同时保护多个不同域名

### 6.2 免费证书申请

推荐使用Let's Encrypt免费证书，有效期90天，支持自动续期：

#### 使用Certbot申请证书（Linux）

```bash
# 安装Certbot
sudo apt update && sudo apt install certbot

# 申请证书（ standalone模式，需要80端口未被占用）
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# 自动续期
sudo certbot renew --dry-run
```

#### 使用acme.sh申请证书

```bash
# 安装acme.sh
curl https://get.acme.sh | sh

# 申请证书（DNS验证模式，支持通配符证书）
acme.sh --issue --dns dns_ali -d example.com -d *.example.com

# 安装证书到指定位置
acme.sh --install-cert -d example.com \
--key-file /etc/ssl/example.com.key \
--fullchain-file /etc/ssl/example.com.crt \
--reloadcmd "systemctl reload nginx"
```

### 6.3 证书自动续期

可以使用定时任务自动续期证书，避免证书过期：

```cron
# 每周一凌晨2点检查续期证书
0 2 * * 1 /usr/bin/certbot renew --quiet --renew-hook "systemctl reload nginx"
```

## 7. 反向代理中的HTTPS配置

生产环境通常使用Nginx或IIS作为反向代理，证书配置在反向代理上，后端服务可以用HTTP。

### 7.1 Nginx 配置HTTPS

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    # HTTP跳转到HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    # 证书配置
    ssl_certificate /etc/ssl/yourdomain.com.crt;
    ssl_certificate_key /etc/ssl/yourdomain.com.key;
    
    # TLS配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    
    # 会话缓存
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;
    
    # HSTS头
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    
    # 其他安全头
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # 代理到后端服务
    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### 7.2 IIS 配置HTTPS

1. 打开IIS管理器，选择站点，点击"绑定"
2. 添加绑定，类型选择https，选择对应的证书，端口443
3. 配置URL重写规则，将HTTP跳转到HTTPS
4. 在SSL设置中选择"要求SSL"

## 8. 最佳实践

### 8.1 证书最佳实践

- 使用可信CA颁发的证书，不要使用自签名证书（开发环境除外）
- 证书到期前至少提前1个月续期，避免业务中断
- 私钥要妥善保管，不要泄露，权限设置为600
- 定期更新证书密钥算法，使用RSA 2048位以上或ECC证书
- 通配符证书要严格控制使用范围，避免一个证书泄露影响所有子域名

### 8.2 配置最佳实践

- 强制HTTPS，所有HTTP请求都跳转到HTTPS
- 启用HSTS，设置合理的MaxAge，支持预加载
- 禁用不安全的TLS版本（SSL 3.0、TLS 1.0、TLS 1.1）
- 优先使用更安全的密码套件，禁用弱加密套件
- 配置完善的安全响应头，防止常见的Web攻击
- 定期使用安全扫描工具检测HTTPS配置，比如：<https://www.ssllabs.com/ssltest/>

### 8.3 运维最佳实践

- 配置证书到期告警，提前收到过期提醒
- 证书更新要灰度发布，避免更新错误导致全站不可用
- 监控HTTPS错误率和握手时间，及时发现问题
- 生产环境不要开放5000等默认端口，只开放443端口
- 对敏感接口配置客户端证书认证，实现双向SSL

## 常见问题处理

### 1. 证书不被信任

- 检查证书是否由可信CA颁发
- 检查证书是否过期
- 检查证书链是否完整，是否包含中间证书
- 检查域名是否与证书匹配

### 2. HTTPS访问慢

- 启用TLS 1.3，握手更快
- 启用HTTP/2，多路复用提升性能
- 配置会话缓存和会话复用，减少握手次数
- 使用CDN加速静态资源

### 3. 混合内容错误

- 页面中不要混合HTTP和HTTPS资源，所有资源都要使用HTTPS
- 对第三方资源要确保支持HTTPS

## 总结

HTTPS是现代Web服务的标配，正确配置HTTPS和HSTS可以大幅提升网站的安全性。需要注意：

1. 生产环境必须使用可信CA颁发的证书，不要用自签名证书
2. 强制HTTPS跳转，防止用户访问HTTP版本
3. 启用HSTS，减少降级攻击风险
4. 禁用不安全的TLS版本和密码套件
5. 定期检查证书有效期，配置自动续期
6. 使用SSLLabs等工具检测配置安全性

下一篇我们将学习响应压缩与性能优化，进一步提升接口性能。
