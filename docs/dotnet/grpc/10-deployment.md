---
title: "gRPC 服务部署指南 (Docker/K8s/IIS)"
description: "gRPC 服务部署指南，包括 Docker 容器化、Kubernetes 部署和 CI/CD 集成。"
slug: "dotnet/grpc/deployment"
draft: false
---

# gRPC 服务部署指南 (Docker/K8s/IIS)

## 概述

gRPC 服务可以部署在多种环境中，包括 Docker 容器、Kubernetes 集群、IIS 服务器、传统虚拟机等。不同的部署环境有不同的配置要求和最佳实践，本文将详细介绍在主流环境中部署 gRPC 服务的方法和注意事项。

## 基础要求

### 运行时依赖

- .NET 10 Runtime（或 SDK，如果是自包含部署）
- 操作系统支持：Windows 10+ / Windows Server 2016+ / Linux（Ubuntu 18.04+, CentOS 7+, Debian 9+ 等）
- 网络支持：需要启用 HTTP/2 协议支持

### 端口配置

gRPC 默认使用 HTTPS 端口 5001，HTTP 端口 5000，生产环境建议使用标准 HTTPS 端口 443。

## Docker 容器化部署

### 1. 编写 Dockerfile

使用官方 .NET 10 镜像作为基础镜像：

```dockerfile
# 构建阶段
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# 复制项目文件
COPY ["MyGrpcService/MyGrpcService.csproj", "MyGrpcService/"]
RUN dotnet restore "MyGrpcService/MyGrpcService.csproj"

# 构建项目
COPY . .
WORKDIR "/src/MyGrpcService"
RUN dotnet build "MyGrpcService.csproj" -c Release -o /app/build

# 发布阶段
FROM build AS publish
RUN dotnet publish "MyGrpcService.csproj" -c Release -o /app/publish /p:UseAppHost=false

# 最终镜像阶段
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 80
EXPOSE 443
EXPOSE 5001

# 安装 CA 证书（如果需要调用内部 HTTPS 服务）
RUN apt-get update && apt-get install -y ca-certificates && update-ca-certificates

# 配置时区
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

COPY --from=publish /app/publish .

# 非 root 用户运行，提高安全性
USER $APP_UID

ENTRYPOINT ["dotnet", "MyGrpcService.dll"]
```

### 2. 构建和运行镜像

```bash
# 构建镜像
docker build -t my-grpc-service:v1 .

# 运行容器，挂载证书
docker run -d -p 5001:5001 \
  -v /path/to/certificates:/app/certificates \
  -e ASPNETCORE_URLS="https://+:5001" \
  -e ASPNETCORE_Kestrel__Certificates__Default__Path="/app/certificates/server.pfx" \
  -e ASPNETCORE_Kestrel__Certificates__Default__Password="your_cert_password" \
  --name my-grpc-service \
  my-grpc-service:v1
```

### 3. Docker Compose 配置

```yaml
version: '3.8'

services:
  grpc-service:
    image: my-grpc-service:v1
    ports:
      - "5001:5001"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ASPNETCORE_URLS=https://+:5001
      - ASPNETCORE_Kestrel__Certificates__Default__Path=/app/certificates/server.pfx
      - ASPNETCORE_Kestrel__Certificates__Default__Password=your_cert_password
      - ConnectionStrings__Default=Server=db;Database=myapp;User Id=sa;Password=your_db_password;
    volumes:
      - ./certificates:/app/certificates
      - ./logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "grpcurl", "-plaintext", "localhost:5001", "grpc.health.v1.Health/Check"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
    networks:
      - grpc-network

networks:
  grpc-network:
    driver: bridge
```

## Kubernetes 部署

### 1. Deployment 配置

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-grpc-service
  labels:
    app: my-grpc-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-grpc-service
  template:
    metadata:
      labels:
        app: my-grpc-service
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "5001"
        prometheus.io/path: "/metrics"
    spec:
      containers:
      - name: my-grpc-service
        image: my-grpc-service:v1
        ports:
        - name: grpc
          containerPort: 5001
        - name: metrics
          containerPort: 80
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "Production"
        - name: ASPNETCORE_URLS
          value: "https://+:5001;http://+:80"
        # 证书配置
        - name: ASPNETCORE_Kestrel__Certificates__Default__Path
          value: "/app/certificates/tls.pfx"
        - name: ASPNETCORE_Kestrel__Certificates__Default__Password
          valueFrom:
            secretKeyRef:
              name: grpc-cert-secret
              key: password
        # 资源限制
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "2000m"
            memory: "2Gi"
        # 健康检查
        livenessProbe:
          grpc:
            port: 5001
            service: "myapp.Greeter"
          initialDelaySeconds: 10
          periodSeconds: 30
          timeoutSeconds: 5
        readinessProbe:
          grpc:
            port: 5001
          initialDelaySeconds: 5
          periodSeconds: 10
          timeoutSeconds: 3
        # 证书挂载
        volumeMounts:
        - name: grpc-cert
          mountPath: "/app/certificates"
          readOnly: true
        - name: logs
          mountPath: "/app/logs"
      volumes:
      - name: grpc-cert
        secret:
          secretName: grpc-cert-secret
      - name: logs
        emptyDir: {}
```

### 2. Service 配置

#### ClusterIP 服务（集群内部访问）

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-grpc-service
  labels:
    app: my-grpc-service
spec:
  type: ClusterIP
  ports:
  - port: 5001
    targetPort: 5001
    name: grpc
    appProtocol: grpc
  selector:
    app: my-grpc-service
```

#### LoadBalancer 服务（对外暴露）

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-grpc-service-lb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: tcp
spec:
  type: LoadBalancer
  ports:
  - port: 443
    targetPort: 5001
    name: grpc
    appProtocol: grpc
  selector:
    app: my-grpc-service
```

### 3. Ingress 配置（HTTP API + gRPC 同时暴露）

如果同时需要暴露 gRPC 服务和转码后的 REST API，可以使用 Ingress Nginx：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-grpc-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
    nginx.ingress.kubernetes.io/grpc-backend: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - grpc.example.com
    secretName: grpc-tls
  rules:
  - host: grpc.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-grpc-service
            port:
              number: 5001
---
# REST API Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-grpc-rest-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-grpc-service
            port:
              number: 80
```

### 4. HPA 自动扩缩容配置

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-grpc-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-grpc-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  # 自定义指标：基于 QPS 扩缩容
  - type: Pods
    pods:
      metric:
        name: grpc_server_requests_per_second
      target:
        type: AverageValue
        averageValue: 1000
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 20
        periodSeconds: 60
```

### 5. Kubernetes 部署最佳实践

1. **启用 gRPC 探针**：Kubernetes 1.23+ 原生支持 gRPC 健康检查，避免自定义脚本
2. **配置合理的资源限制**：gRPC 是 CPU 密集型应用，根据实际负载配置 CPU 和内存限制
3. **使用 HPA 自动扩缩容**：根据 CPU、内存或自定义 QPS 指标自动调整副本数
4. **启用 Pod 拓扑分布约束**：将 Pod 分布在不同的可用区，提高可用性
5. **使用滚动更新策略**：确保服务升级期间零停机

```yaml
spec:
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
    type: RollingUpdate
```

1. **配置优雅停机**：gRPC 服务需要处理正在进行的请求，配置足够的终止宽限期：

```yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60 # 给足够的时间处理完正在进行的请求
```

1. **TLS 证书管理**：使用 cert-manager 自动颁发和续期 TLS 证书
2. **Sidecar 注入**：如果使用服务网格（如 Istio），启用 Sidecar 注入实现流量管理、可观测性等功能

## IIS 部署（Windows Server）

### 1. 环境要求

- Windows Server 2016 或更高版本
- IIS 10.0 或更高版本
- 安装 .NET 10 Hosting Bundle
- 启用 HTTP/2 支持（默认在 IIS 10 中已启用）
- 安装 Application Request Routing (ARR) 和 URL Rewrite 模块（如果需要反向代理）

### 2. 部署步骤

1. **安装 .NET 10 Hosting Bundle**：
   下载地址：<https://dotnet.microsoft.com/download/dotnet/10.0>
   安装后重启 IIS 服务。

2. **配置应用程序池**：
   - 创建新的应用程序池，.NET CLR 版本选择 "无托管代码"
   - 托管管道模式选择 "集成"
   - 启动模式设置为 "AlwaysRunning"
   - 闲置超时设置为 0（避免应用池被回收）
   - 启用 "预加载" 功能

3. **发布服务到 IIS**：
   - 使用 Visual Studio 发布或 dotnet publish 命令发布到文件夹
   - 在 IIS 中创建网站，指向发布文件夹
   - 配置网站绑定：HTTPS 绑定，选择 SSL 证书，端口 443
   - 确保站点认证中启用了匿名认证

4. **配置 web.config**：

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
     <location path="." inheritInChildApplications="false">
       <system.webServer>
         <handlers>
           <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
         </handlers>
         <aspNetCore processPath="dotnet" arguments=".\MyGrpcService.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="inprocess">
           <environmentVariables>
             <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Production" />
             <environmentVariable name="ASPNETCORE_URLS" value="https://*:443" />
           </environmentVariables>
         </aspNetCore>
         <httpProtocol>
           <customHeaders>
             <add name="Strict-Transport-Security" value="max-age=31536000; includeSubDomains" />
           </customHeaders>
         </httpProtocol>
         <security>
           <requestFiltering>
             <requestLimits maxAllowedContentLength="4194304" /> <!-- 4MB -->
           </requestFiltering>
         </security>
       </system.webServer>
     </location>
   </configuration>
   ```

### 3. IIS 反向代理配置

如果需要在 IIS 后面托管多个 gRPC 服务，可以配置反向代理：

1. 安装 Application Request Routing (ARR) 和 URL Rewrite 模块
2. 启用 ARR 代理功能
3. 创建反向代理规则：

   ```xml
   <rule name="GRPC Reverse Proxy" enabled="true" stopProcessing="true">
     <match url="(.*)" />
     <conditions>
       <add input="{HTTP_HOST}" pattern="^grpc.example.com$" />
     </conditions>
     <action type="Rewrite" url="https://localhost:5001/{R:1}" />
     <serverVariables>
       <set name="HTTP_X_FORWARDED_PROTO" value="https" />
       <set name="HTTP_X_FORWARDED_HOST" value="{HTTP_HOST}" />
     </serverVariables>
   </rule>
   ```

4. 配置 HTTPS 卸载：

   ```csharp
   // 在 Program.cs 中配置转发头
   builder.Services.Configure<ForwardedHeadersOptions>(options =>
   {
       options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
       options.KnownProxies.Add(IPAddress.Parse("127.0.0.1")); // IIS 地址
   });

   app.UseForwardedHeaders(); // 放在其他中间件之前
   ```

## 虚拟机部署（传统部署）

### Linux 虚拟机部署

1. **安装 .NET 10 Runtime**：

   ```bash
   wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   sudo dpkg -i packages-microsoft-prod.deb
   sudo apt-get update && sudo apt-get install -y aspnetcore-runtime-10.0
   ```

2. **创建服务用户**：

   ```bash
   sudo useradd --system --create-home --shell /sbin/nologin grpcuser
   ```

3. **部署应用程序**：

   ```bash
   sudo mkdir -p /opt/grpc-service
   sudo unzip publish.zip -d /opt/grpc-service
   sudo chown -R grpcuser:grpcuser /opt/grpc-service
   sudo chmod -R 755 /opt/grpc-service
   ```

4. **配置 Systemd 服务**：
   创建 `/etc/systemd/system/grpc-service.service`：

   ```ini
   [Unit]
   Description=My gRPC Service
   After=network.target

   [Service]
   Type=notify
   User=grpcuser
   WorkingDirectory=/opt/grpc-service
   ExecStart=/usr/bin/dotnet /opt/grpc-service/MyGrpcService.dll
   Restart=always
   RestartSec=5
   KillSignal=SIGINT
   TimeoutStopSec=60
   SyslogIdentifier=grpc-service
   Environment=ASPNETCORE_ENVIRONMENT=Production
   Environment=ASPNETCORE_URLS=https://*:5001
   Environment=ASPNETCORE_Kestrel__Certificates__Default__Path=/etc/ssl/certs/grpc.pfx
   Environment=ASPNETCORE_Kestrel__Certificates__Default__Password=your_cert_password

   # 安全配置
   NoNewPrivileges=true
   PrivateTmp=true
   ProtectSystem=strict
   ProtectHome=true
   ReadWritePaths=/opt/grpc-service/logs

   [Install]
   WantedBy=multi-user.target
   ```

5. **启动服务**：

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable grpc-service
   sudo systemctl start grpc-service
   sudo systemctl status grpc-service
   ```

6. **配置 Nginx 反向代理（可选）**：

   ```nginx
   server {
       listen 443 ssl http2;
       server_name grpc.example.com;

       ssl_certificate /etc/nginx/ssl/fullchain.pem;
       ssl_certificate_key /etc/nginx/ssl/privkey.pem;
       ssl_protocols TLSv1.2 TLSv1.3;

       location / {
           grpc_pass grpcs://127.0.0.1:5001;
           grpc_socket_keepalive on;
           grpc_connect_timeout 300s;
           grpc_send_timeout 300s;
           grpc_read_timeout 300s;

           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }

       access_log /var/log/nginx/grpc.access.log;
       error_log /var/log/nginx/grpc.error.log;
   }
   ```

## 生产环境部署清单

### 安全配置

- [ ] 启用 HTTPS，使用受信任的 CA 颁发的证书
- [ ] 配置适当的防火墙规则，仅开放必要的端口
- [ ] 使用非 root 用户运行服务
- [ ] 禁用不必要的服务和功能
- [ ] 配置认证和授权（如 JWT、OAuth2）
- [ ] 启用请求限流，防止 DDoS 攻击
- [ ] 定期更新操作系统和依赖包，修复安全漏洞

### 高可用配置

- [ ] 多节点部署，避免单点故障
- [ ] 配置负载均衡，分发流量到多个节点
- [ ] 启用健康检查，自动剔除故障节点
- [ ] 配置自动扩缩容，应对流量波动
- [ ] 部署在多个可用区，提高容灾能力
- [ ] 配置数据备份策略
- [ ] 制定灾难恢复预案

### 可观测性配置

- [ ] 配置结构化日志，集中收集和存储
- [ ] 暴露 Prometheus 监控指标，配置监控面板
- [ ] 配置分布式追踪，使用 OpenTelemetry 或 Jaeger
- [ ] 设置告警规则，及时发现异常
- [ ] 配置访问日志和审计日志
- [ ] 定期进行性能分析和容量规划

### CI/CD 配置

- [ ] 自动化构建和测试流程
- [ ] 自动化镜像构建和推送
- [ ] 自动化部署流程，支持灰度发布和回滚
- [ ] 部署前进行安全扫描和漏洞检测
- [ ] 保留部署历史和变更记录
- [ ] 配置自动化测试，在部署前验证功能

## 常见问题排查

### Q: 客户端连接 gRPC 服务时出现 "HTTP/2 support is required" 错误？

A: 这是因为客户端无法通过 HTTP/2 协议连接到服务端，排查步骤：

1. 确认服务端已启用 HTTP/2 支持
2. 确认中间代理（负载均衡、Nginx、Ingress 等）支持 HTTP/2 和 gRPC
3. 确认网络中没有设备拦截或降级 HTTP/2 协议
4. 对于浏览器客户端，确认使用 gRPC-Web 而不是原始 gRPC 协议

### Q: Kubernetes 中 gRPC 负载不均衡？

A: gRPC 使用长连接，默认的 Kubernetes Service 是四层负载均衡，在连接建立时分配后端，后续请求都走同一个连接，导致负载不均。解决方案：

1. 使用客户端负载均衡配合服务发现
2. 使用支持 gRPC 感知的七层负载均衡（如 Envoy、Istio、Nginx Plus）
3. 配置合理的最大连接生命周期，让客户端定期重新连接
4. 使用 gRPC 内置的 `round_robin` 负载均衡策略

### Q: IIS 部署 gRPC 服务时出现 "415 Unsupported Media Type" 错误？

A: 这是因为 IIS 没有正确处理 gRPC 的 Content-Type，需要：

1. 确认安装了 ASP.NET Core 模块
2. 确认 web.config 中的 handler 配置正确
3. 确认应用程序池使用无托管代码模式
4. 检查是否有其他模块拦截了 gRPC 请求

### Q: 长时间运行的流式调用被中断？

A: 可能的原因：

1. 中间代理的连接超时时间过短，配置代理的超时时间大于最长的流式调用时间
2. 操作系统的 TCP 超时设置过短，启用 TCP keep-alive
3. 服务端或客户端配置的最大调用时间过短，调整 `grpc.max_receive_message_length` 和超时配置

### Q: Docker 容器中运行的 gRPC 服务无法被外部访问？

A: 排查步骤：

1. 确认容器端口已正确映射：`docker ps` 查看端口映射
2. 确认服务监听的是 0.0.0.0 而不是 127.0.0.1：`ASPNETCORE_URLS=https://+:5001`
3. 确认防火墙没有阻止端口访问
4. 确认 TLS 证书配置正确，客户端信任证书
