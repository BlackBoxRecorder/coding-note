---
title: "gRPC 服务 TLS/SSL 与双向认证配置"
description: "gRPC 服务 TLS/SSL 与双向认证配置，包括证书管理、mTLS 和安全最佳实践。"
slug: "dotnet/grpc/security-tls"
draft: false
---

# gRPC 服务 TLS/SSL 与双向认证配置

## 概述

gRPC 默认使用 TLS/SSL 进行加密传输，确保通信安全。.NET 10 提供了完善的 TLS 支持，包括服务端证书认证、客户端证书认证（双向认证）、证书管理等功能。本文将详细介绍如何在 .NET 10 中配置 gRPC 服务的 TLS 加密和双向认证。

## TLS 基础概念

### 什么是 TLS？

传输层安全性协议（Transport Layer Security，TLS）是一种加密协议，用于在计算机网络中提供通信安全，确保数据在传输过程中不被窃听、篡改或伪造。

### 认证方式

1. **单向认证**：仅客户端验证服务端证书的合法性，服务端不验证客户端证书
2. **双向认证（mTLS）**：客户端和服务端互相验证对方证书的合法性，安全性更高，适合内部服务间通信场景

## 服务端 TLS 配置

### 1. 开发环境默认配置

使用 .NET gRPC 模板创建的项目默认已经配置了 TLS 加密，使用 ASP.NET Core 开发证书：

- 运行服务时默认监听 `https://localhost:5001`
- 开发证书在首次运行 .NET 项目时自动生成
- 浏览器和本地客户端默认信任该证书

### 2. 自定义证书配置

在生产环境中，需要使用受信任的 CA 颁发的证书，或者自签名证书。

#### 配置方式一：通过 appsettings.json 配置

```json
{
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://0.0.0.0:5001",
        "Certificate": {
          "Path": "certificates/server.pfx",
          "Password": "your-cert-password"
        },
        "Protocols": "Http2"
      }
    }
  }
}
```

#### 配置方式二：通过代码配置

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http2;
        listenOptions.UseHttps("certificates/server.pfx", "your-cert-password");
    });
});
```

### 3. 生成自签名证书（用于开发测试）

使用 openssl 生成自签名证书：

```bash
# 生成私钥和证书请求
openssl req -newkey rsa:2048 -nodes -keyout server.key -out server.csr

# 生成自签名证书，有效期 365 天
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

# 导出为 pfx 格式（.NET 支持的格式）
openssl pkcs12 -export -out server.pfx -inkey server.key -in server.crt
```

## 双向认证（mTLS）配置

双向认证要求客户端也提供证书，服务端验证客户端证书的合法性，适合内部服务间通信、金融等高安全需求场景。

### 1. 服务端配置双向认证

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http2;
        listenOptions.UseHttps(httpsOptions =>
        {
            // 服务端证书
            httpsOptions.ServerCertificate = new X509Certificate2("certificates/server.pfx", "password");
            
            // 启用客户端证书验证
            httpsOptions.ClientCertificateMode = ClientCertificateMode.RequireCertificate;
            
            // 自定义证书验证逻辑
            httpsOptions.ClientCertificateValidation = (cert, chain, sslPolicyErrors) =>
            {
                if (sslPolicyErrors != SslPolicyErrors.None)
                {
                    return false;
                }
                
                // 验证证书是否由信任的 CA 颁发
                var caCert = new X509Certificate2("certificates/ca.crt");
                chain.ChainPolicy.ExtraStore.Add(caCert);
                chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
                chain.ChainPolicy.ValidationFlags = X509VerificationFlags.AllowUnknownCertificateAuthority;
                
                return chain.Build(cert);
            };
        });
    });
});
```

### 2. 客户端配置双向认证

客户端需要加载客户端证书发送给服务端验证：

```csharp
// 加载客户端证书
var clientCert = new X509Certificate2("certificates/client.pfx", "client-password");

// 创建 HttpClient 处理程序
var handler = new HttpClientHandler();
handler.ClientCertificates.Add(clientCert);

// 可选：自定义服务端证书验证（用于自签名证书场景）
handler.ServerCertificateCustomValidationCallback = (message, cert, chain, errors) =>
{
    if (errors == SslPolicyErrors.None) return true;
    
    // 验证自定义 CA 证书
    var caCert = new X509Certificate2("certificates/ca.crt");
    chain.ChainPolicy.ExtraStore.Add(caCert);
    chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
    chain.ChainPolicy.ValidationFlags = X509VerificationFlags.AllowUnknownCertificateAuthority;
    
    return chain.Build(cert);
};

// 创建 gRPC 通道
var httpClient = new HttpClient(handler);
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
    HttpClient = httpClient
});

var client = new Greeter.GreeterClient(channel);
```

## 证书管理最佳实践

### 1. 证书存储

- **开发环境**：可以将证书文件放在项目目录中，加入 .gitignore 避免提交
- **生产环境**：
  - 使用云平台的证书管理服务（Azure Key Vault、AWS Certificate Manager 等）
  - 使用 Kubernetes Secrets 存储证书
  - 不要将证书明文存储在配置文件或代码中

### 2. 证书轮换

- 定期轮换证书，建议证书有效期不超过 1 年
- 使用自动化工具实现证书的自动更新（如 Let's Encrypt + Certbot）
- 证书轮换时要保证新旧证书都被信任，避免服务中断

### 3. 证书权限

- 证书文件权限设置为只有运行服务的用户可以读取
- 证书密码使用安全的配置存储，不要明文硬编码

## Let's Encrypt 免费证书配置

可以使用 Let's Encrypt 颁发的免费 TLS 证书，适合生产环境使用：

### 1. 安装 Certbot

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install certbot

# CentOS/RHEL
sudo dnf install certbot
```

### 2. 申请证书

```bash
sudo certbot certonly --standalone -d your-domain.com
```

### 3. 在 .NET 中配置 Let's Encrypt 证书

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(443, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http2;
        listenOptions.UseHttps("/etc/letsencrypt/live/your-domain.com/fullchain.pem", 
                              "/etc/letsencrypt/live/your-domain.com/privkey.pem");
    });
});
```

### 4. 自动续期

Let's Encrypt 证书有效期为 90 天，Certbot 会自动配置定时任务续期证书，续期后需要重启 gRPC 服务加载新证书。

## TLS 安全配置

### 禁用不安全的 TLS 版本

建议只启用 TLS 1.2 和 TLS 1.3，禁用老旧不安全的版本：

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ConfigureHttpsDefaults(httpsOptions =>
    {
        httpsOptions.SslProtocols = SslProtocols.Tls12 | SslProtocols.Tls13;
    });
});
```

### 配置加密套件

可以自定义加密套件，优先使用安全的套件：

```csharp
httpsOptions.CipherSuitesPolicy = new CipherSuitesPolicy(new[]
{
    TlsCipherSuite.TLS_AES_256_GCM_SHA384,
    TlsCipherSuite.TLS_AES_128_GCM_SHA256,
    TlsCipherSuite.TLS_CHACHA20_POLY1305_SHA256,
    TlsCipherSuite.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
    TlsCipherSuite.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
});
```

## 常见问题排查

### Q: 客户端调用时提示 "The remote certificate is invalid according to the validation procedure."

A: 这是因为服务端证书不受客户端信任，解决方案：

1. 使用受信任的 CA 颁发的证书
2. 在客户端将服务端证书或 CA 证书加入信任存储
3. 开发环境可以临时禁用证书验证（不推荐生产环境使用）：

   ```csharp
   handler.ServerCertificateCustomValidationCallback = HttpClientHandler.DangerousAcceptAnyServerCertificateValidator;
   ```

### Q: 双向认证时服务端提示 "No client certificate provided."

A: 检查以下几点：

1. 客户端是否正确加载了客户端证书
2. 客户端证书是否包含私钥
3. 证书是否在有效期内
4. 服务端是否配置了正确的 ClientCertificateMode.RequireCertificate

### Q: 如何配置证书自动重新加载？

A: .NET 6+ 支持证书自动重新加载，配置如下：

```csharp
listenOptions.UseHttps(httpsOptions =>
{
    httpsOptions.ServerCertificateSelector = (context, host) =>
    {
        return new X509Certificate2("certificates/server.pfx", "password");
    };
    httpsOptions.OnAuthenticate = (context, options) =>
    {
        options.AllowRenegotiation = true;
    };
});
```

## 安全最佳实践

1. **生产环境必须启用 TLS**：永远不要在生产环境使用明文 HTTP 传输 gRPC 请求
2. **使用 TLS 1.2+**：禁用 TLS 1.0 和 TLS 1.1 等老旧不安全的版本
3. **定期轮换证书**：不要使用长期有效的证书，建议最长有效期不超过 1 年
4. **安全存储证书密码**：使用密钥管理服务存储证书密码，不要硬编码
5. **限制证书权限**：证书文件权限设置为最小必要权限，避免泄露
6. **启用证书吊销检查**：生产环境建议启用证书吊销列表（CRL）或 OCSP 检查
7. **双向认证用于内部通信**：内部服务间通信优先使用双向认证，提高安全性
8. **不要在生产环境禁用证书验证**：`DangerousAcceptAnyServerCertificateValidator` 仅用于开发测试
