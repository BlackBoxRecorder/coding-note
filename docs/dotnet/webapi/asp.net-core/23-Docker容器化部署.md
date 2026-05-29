---
title: "Docker 容器化部署"
description: "ASP.NET Core Docker 容器化部署，包括 Dockerfile 编写、docker-compose 和 CI/CD 集成。"
slug: "dotnet/webapi/asp.net-core/docker-containerized-deployment"
draft: false
---

# Docker 容器化部署

Docker是目前最流行的容器化技术，将应用和其依赖打包成独立的镜像，实现一次构建到处运行，解决了开发生产环境不一致、部署复杂、环境管理麻烦等问题。本文将介绍ASP.NET Core应用的Docker容器化部署最佳实践。

## 1. Docker 基础

### 1.1 什么是容器化

容器化是将应用及其所有依赖（运行时、库、配置文件等）打包成一个独立的可执行单元（镜像），可以在任何安装了Docker的环境中运行，保证应用在不同环境中运行行为完全一致。

### 1.2 容器化优势

✅ **环境一致性**：开发、测试、生产环境完全一致，避免"在我机器上能跑"的问题
✅ **部署高效**：镜像可以秒级启动，部署速度快，扩容方便
✅ **隔离性好**：应用之间互相隔离，互不影响
✅ **易于迁移**：可以在任何支持Docker的环境运行，不用关心底层操作系统
✅ **DevOps友好**：镜像版本管理方便，易于CI/CD集成，自动化部署
✅ **资源利用率高**：比传统虚拟机更轻量，占用资源更少

### 1.3 核心概念

| 概念 | 说明 |
|------|------|
| **镜像(Image)** | 应用的只读模板，包含运行应用需要的所有文件和配置 |
| **容器(Container)** | 镜像的运行实例，是独立运行的应用进程，有自己的文件系统、网络 |
| **仓库(Registry)** | 存储和分发镜像的服务，比如Docker Hub、阿里云镜像服务、Harbor |
| **Dockerfile** | 构建镜像的脚本文件，包含一系列构建步骤 |
| **docker-compose.yml** | 多容器编排配置文件，定义多个服务的运行配置、依赖关系 |

## 2. 基础 Dockerfile 编写

### 2.1 基础镜像选择

微软官方提供了.NET的官方镜像，常用的有三类：

| 镜像类型 | 用途 | 特点 |
|----------|------|------|
| `mcr.microsoft.com/dotnet/sdk` | 构建阶段使用 | 包含完整的.NET SDK，用于编译和发布应用，体积较大 |
| `mcr.microsoft.com/dotnet/aspnet` | 运行ASP.NET Core应用 | 包含ASP.NET Core运行时，体积较小，优化了Web服务性能 |
| `mcr.microsoft.com/dotnet/runtime` | 运行控制台应用 | 包含.NET Core运行时，比aspnet镜像更小 |

> 推荐优先选择Alpine版本的镜像，体积更小，更安全，比如`mcr.microsoft.com/dotnet/aspnet:8.0-alpine`

### 2.2 基础 Dockerfile 示例

在项目根目录创建`Dockerfile`文件：

```dockerfile
# 1. 使用SDK镜像作为构建阶段
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# 2. 复制.csproj文件并还原依赖（利用Docker缓存，只在csproj变化时才还原）
COPY ["WebAPI/WebAPI.csproj", "WebAPI/"]
RUN dotnet restore "WebAPI/WebAPI.csproj"

# 3. 复制所有文件并发布
COPY . .
WORKDIR "/src/WebAPI"
RUN dotnet publish "WebAPI.csproj" -c Release -o /app/publish /p:UseAppHost=false

# 4. 运行阶段，使用aspnet基础镜像
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
# 暴露80和443端口（ASP.NET Core 8+默认端口是8080，注意版本差异）
EXPOSE 8080
EXPOSE 8081

# 5. 复制构建阶段的发布文件
FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .

# 6. 设置环境变量
ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:8080

# 7. 使用非root用户运行，提升安全性
USER $APP_UID

# 8. 启动应用
ENTRYPOINT ["dotnet", "WebAPI.dll"]
```

### 2.3 Dockerfile 说明

- **多阶段构建**：分为build阶段和base/final阶段，build阶段用于编译发布，final阶段只包含运行时和发布后的文件，大幅减小镜像体积
- **分层缓存**：先复制csproj还原依赖，再复制代码，这样代码变化时不需要重新还原依赖，加快构建速度
- **端口暴露**：ASP.NET Core 8+默认监听8080端口，之前的版本默认是80端口，要根据版本调整
- **非root用户**：官方镜像已经预置了`APP_UID`用户，使用非root用户运行可以提升安全性
- **UseAppHost=false**：禁用生成可执行文件，只生成跨平台的dll，减小发布体积

### 2.4 .dockerignore 文件

创建`.dockerignore`文件，忽略不需要复制到镜像中的文件：

```
**/.dockerignore
**/.git
**/.gitignore
**/.vs
**/.vscode
**/bin
**/obj
**/node_modules
**/npm-debug.log
**/Dockerfile*
**/docker-compose*
**/README.md
**/*.md
**/*.log
**/secrets
**/appsettings.*.json
!appsettings.json
```

## 3. Dockerfile 优化最佳实践

### 3.1 选择更小的基础镜像

使用Alpine版本的镜像，比默认的Debian镜像小很多：

```dockerfile
# 运行阶段使用Alpine镜像
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS base
```

Alpine镜像需要额外安装时区和ICU包支持全球化：

```dockerfile
RUN apk add --no-cache icu-libs tzdata
ENV TZ=Asia/Shanghai
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
```

### 3.2 减少镜像层数

合并同类命令，减少镜像层数：

```dockerfile
# 不好的写法：多个RUN命令
RUN apk update
RUN apk add icu-libs
RUN apk add tzdata
RUN rm -rf /var/cache/apk/*

# 好的写法：合并成一个RUN命令
RUN apk add --no-cache icu-libs tzdata \
    && rm -rf /var/cache/apk/*
```

### 3.3 清理不必要的文件

构建完成后清理不需要的文件，减小镜像体积：

```dockerfile
RUN dotnet publish "WebAPI.csproj" -c Release -o /app/publish /p:UseAppHost=false \
    && rm -rf /app/publish/*.pdb \  # 删除调试文件
    && rm -rf /app/publish/*.xml     # 删除XML注释文件
```

### 3.4 添加健康检查

在Dockerfile中添加健康检查，监控应用运行状态：

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1
```

健康检查参数说明：

- `--interval=30s`：每30秒检查一次
- `--timeout=3s`：检查超时时间3秒
- `--start-period=30s`：应用启动30秒后开始检查，给应用留启动时间
- `--retries=3`：连续失败3次标记为不健康

### 3.5 优化后的完整Dockerfile

```dockerfile
# 构建阶段
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src

# 还原依赖
COPY ["WebAPI/WebAPI.csproj", "WebAPI/"]
RUN dotnet restore "WebAPI/WebAPI.csproj"

# 构建发布
COPY . .
WORKDIR "/src/WebAPI"
RUN dotnet publish "WebAPI.csproj" -c Release -o /app/publish /p:UseAppHost=false \
    && rm -rf /app/publish/*.pdb \
    && rm -rf /app/publish/*.xml

# 运行阶段
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS base
WORKDIR /app
EXPOSE 8080

# 安装依赖
RUN apk add --no-cache icu-libs tzdata curl \
    && rm -rf /var/cache/apk/*

# 环境变量
ENV TZ=Asia/Shanghai
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:8080

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# 复制发布文件
FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .

# 非root用户运行
USER $APP_UID

ENTRYPOINT ["dotnet", "WebAPI.dll"]
```

优化后的镜像体积通常可以控制在100MB以内，比优化前减小50%以上。

## 4. 镜像构建与运行

### 4.1 构建镜像

在项目根目录执行：

```bash
# 构建镜像，指定仓库和标签
docker build -t webapi:v1.0.0 -f WebAPI/Dockerfile .
```

参数说明：

- `-t webapi:v1.0.0`：指定镜像名称和标签，格式为`仓库:版本`
- `-f WebAPI/Dockerfile`：指定Dockerfile路径，如果在项目根目录可以省略
- `.`：构建上下文路径，Docker会把这个路径下的文件发送给Docker引擎

### 4.2 查看镜像

```bash
docker images
```

### 4.3 运行容器

```bash
# 后台运行容器，映射端口5000到容器的8080
docker run -d -p 5000:8080 --name webapi webapi:v1.0.0
```

常用参数：

- `-d`：后台运行
- `-p 宿主端口:容器端口`：端口映射
- `--name 容器名`：指定容器名称
- `-e 环境变量名=值`：设置环境变量
- `-v 宿主路径:容器路径`：挂载卷，用于持久化数据或者挂载配置文件
- `--restart=always`：容器自动重启，宕机或者Docker重启时自动启动

### 4.4 常用操作命令

```bash
# 查看运行中的容器
docker ps

# 查看所有容器
docker ps -a

# 查看容器日志
docker logs webapi

# 实时查看日志
docker logs -f webapi

# 进入容器内部
docker exec -it webapi sh

# 停止容器
docker stop webapi

# 启动容器
docker start webapi

# 重启容器
docker restart webapi

# 删除容器
docker rm webapi

# 删除镜像
docker rmi webapi:v1.0.0
```

## 5. docker-compose 多容器编排

对于包含多个服务的应用（API + Redis + MySQL），可以使用docker-compose统一管理。

### 5.1 安装 docker-compose

Docker Desktop默认已经包含docker-compose，Linux环境需要单独安装：

```bash
# Ubuntu/Debian
sudo apt install docker-compose-plugin
```

### 5.2 docker-compose.yml 示例

在项目根目录创建`docker-compose.yml`：

```yaml
version: '3.8'

services:
  # WebAPI服务
  webapi:
    build:
      context: .
      dockerfile: WebAPI/Dockerfile
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__Redis=redis:6379,password=redispassword
      - ConnectionStrings__MySQL=server=mysql;database=webapi;user=root;password=mysqlpassword;
    depends_on:
      redis:
        condition: service_healthy
      mysql:
        condition: service_healthy
    restart: always
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 30s
    networks:
      - webapi-network

  # Redis服务
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --requirepass redispassword --appendonly yes
    volumes:
      - redis-data:/data
    restart: always
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
    networks:
      - webapi-network

  # MySQL服务
  mysql:
    image: mysql:8.0
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=mysqlpassword
      - MYSQL_DATABASE=webapi
      - TZ=Asia/Shanghai
    volumes:
      - mysql-data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql # 初始化脚本
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-pmysqlpassword"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 30s
    networks:
      - webapi-network

# 卷定义，用于持久化数据
volumes:
  redis-data:
  mysql-data:

# 网络定义
networks:
  webapi-network:
    driver: bridge
```

### 5.3 docker-compose 常用命令

```bash
# 启动所有服务，后台运行
docker-compose up -d

# 重新构建镜像并启动
docker-compose up -d --build

# 停止所有服务
docker-compose stop

# 停止并删除所有容器
docker-compose down

# 查看服务状态
docker-compose ps

# 查看服务日志
docker-compose logs webapi

# 实时查看日志
docker-compose logs -f webapi

# 进入服务容器
docker-compose exec webapi sh
```

## 6. 环境配置与敏感信息管理

### 6.1 环境变量配置

通过环境变量覆盖appsettings配置，ASP.NET Core支持自动读取环境变量，层级用双下划线`__`表示：

```yaml
environment:
  - ConnectionStrings__Redis=redis:6379,password=redispassword
  - ConnectionStrings__MySQL=server=mysql;database=webapi;user=root;password=mysqlpassword;
  - Logging__LogLevel__Default=Warning
```

### 6.2 配置文件挂载

对于复杂的配置，可以把配置文件挂载到容器中：

```yaml
volumes:
  - ./appsettings.Production.json:/app/appsettings.Production.json
  - ./appsettings.json:/app/appsettings.json
```

### 6.3 敏感信息管理

不要把密码、密钥等敏感信息硬编码到Dockerfile或者docker-compose.yml中，推荐使用：

1. **环境变量文件**：创建`.env`文件，docker-compose会自动读取：

```env
# .env文件
REDIS_PASSWORD=redispassword
MYSQL_PASSWORD=mysqlpassword
JWT_SECRET=yourjwtsecret
```

在docker-compose.yml中引用：

```yaml
environment:
  - ConnectionStrings__Redis=redis:6379,password=${REDIS_PASSWORD}
```

`.env`文件不要提交到Git仓库，需要加入`.gitignore`。

1. **Docker Secrets**：生产环境使用Docker Swarm或者Kubernetes的Secret管理敏感信息。

2. **配置中心**：使用Apollo、Nacos等配置中心管理配置和敏感信息。

## 7. 生产环境部署最佳实践

### 7.1 镜像管理

- 镜像版本使用语义化版本号，比如`v1.0.0`、`v1.1.0`，不要用`latest`标签，`latest`是可变的，部署时版本不可控
- 镜像推送到私有镜像仓库，不要使用公共仓库存储内部镜像
- 镜像构建时加入Git提交哈希、构建时间等元信息，方便追溯
- 定期清理旧的无用镜像，节省存储空间

### 7.2 容器配置

- 设置合理的CPU和内存限制，防止单个服务占用太多资源影响其他服务：

```yaml
services:
  webapi:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

- 总是设置`restart=always`，保证服务异常退出时自动重启
- 使用非root用户运行容器，提升安全性
- 不要在容器中存储持久化数据，需要持久化的数据挂载到外部卷

### 7.3 反向代理与负载均衡

生产环境不要直接暴露API服务到公网，前面需要加反向代理（Nginx、Traefik）：

```nginx
# Nginx配置示例
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;
    
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    
    location / {
        proxy_pass http://webapi:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
    }
}
```

### 7.4 高可用部署

- 多实例部署，通过负载均衡分发流量
- 使用滚动更新，部署时不中断服务：

```bash
docker-compose up -d --no-deps --scale webapi=3 webapi
```

- 结合容器编排工具（Docker Swarm、Kubernetes）实现自动扩缩容、故障自愈

### 7.5 可观测性

- 统一收集容器日志到日志平台（ELK、Loki）
- 集成监控（Prometheus + Grafana），监控CPU、内存、接口指标
- 配置告警，异常时及时通知

## 8. CI/CD 集成示例（GitHub Actions）

`.github/workflows/docker-build.yml`：

```yaml
name: Docker Build and Push

on:
  push:
    tags:
      - 'v*'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Registry
        uses: docker/login-action@v3
        with:
          registry: registry.yourdomain.com
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: registry.yourdomain.com/webapi
          tags: |
            type=semver,pattern={{version}}
            type=sha

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./WebAPI/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

## 9. 常见问题排查

### 9.1 容器启动失败

```bash
# 查看容器日志，找错误信息
docker logs <容器名或ID>
# 查看退出容器的日志
docker logs <容器ID>
```

### 9.2 网络不通

```bash
# 进入容器，ping其他服务
docker exec -it <容器名> ping <其他服务名>
# 测试端口连通性
docker exec -it <容器名> curl http://<服务名>:<端口>/health
```

### 9.3 性能问题排查

```bash
# 查看容器资源使用情况
docker stats
# 查看容器内进程
docker top <容器名>
# 查看容器详细信息
docker inspect <容器名>
```

## 总结

Docker容器化是现代应用部署的标准方式：

1. 多阶段构建可以大幅减小镜像体积，提升构建和部署效率
2. docker-compose可以方便地编排多个服务，适合开发测试环境
3. 生产环境需要考虑镜像管理、安全、高可用、监控、日志等问题
4. 结合CI/CD可以实现自动化构建部署，提升发布效率
5. 容器化后环境一致性问题得到彻底解决，不用再关心环境差异

下一篇我们将学习日志配置与故障排查，提升线上问题排查效率。
