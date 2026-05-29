---
title: "分布式缓存与 IDistributedCache"
description: "ASP.NET Core 分布式缓存与 IDistributedCache，包括 Redis、SQL Server 缓存提供程序。"
slug: "dotnet/webapi/asp.net-core/distributed-caching-idistributedcache"
draft: false
---

# 分布式缓存与 IDistributedCache

分布式缓存是高并发系统的核心组件，通过将热点数据存储在高速存储介质中，大幅减少数据库访问压力，提升接口响应速度和系统吞吐量。ASP.NET Core提供了`IDistributedCache`抽象接口，统一了分布式缓存的操作，支持多种底层存储实现。

## 1. 分布式缓存基础

### 1.1 什么是分布式缓存

分布式缓存是独立部署的缓存服务，多个应用实例可以共享同一个缓存服务，解决了本地缓存多实例不一致、容量有限、重启丢失的问题。

### 1.2 分布式缓存 vs 本地缓存

| 特性 | 本地缓存(IMemoryCache) | 分布式缓存(Redis) |
|------|-------------------------|---------------------|
| 存储位置 | 应用进程内存中 | 独立的缓存服务 |
| 多实例共享 | ❌ 每个实例有自己的缓存 | ✅ 所有实例共享同一份缓存 |
| 容量 | ⚠️ 受应用内存限制，小 | ✅ 支持大容量扩展 |
| 持久化 | ❌ 应用重启丢失 | ✅ 支持持久化，数据不丢失 |
| 高性能 | ✅ 内存访问，无网络开销 | ⚠️ 需要网络传输，比本地缓存慢 |
| 复杂功能 | ❌ 仅支持基础KV存储 | ✅ 支持丰富数据结构、分布式锁、事务等 |
| 适用场景 | 热点小数据、不需要共享 | 分布式部署场景、需要共享的数据、大容量缓存 |

### 1.3 常用分布式缓存对比

| 产品 | 数据结构 | 持久化 | 性能 | 特点 | 适用场景 |
|------|----------|--------|------|------|----------|
| **Redis** | 丰富（String、Hash、List、Set、ZSet等） | 支持RDB/AOF | 极高（10W+ QPS） | 功能强大，支持集群、主从、哨兵 | 绝大多数场景首选 |
| Memcached | 仅KV | 不支持 | 高 | 功能简单，内存管理优秀 | 纯KV缓存，不需要复杂功能的场景 |

> 绝大多数场景推荐使用Redis，功能丰富，生态完善，性能优异，是分布式缓存的事实标准。

### 1.4 分布式缓存适用场景

✅ 热点读多写少的数据：产品详情、用户信息、分类列表等
✅ 需要多实例共享的数据：用户会话、分布式锁、配置信息等
✅ 高并发场景：秒杀库存、计数器、限流等
✅ 降低DB压力：把数据库的热点查询结果缓存起来
✅ 分布式场景下的状态存储：登录态、权限信息等

❌ 不适用场景：

- 实时性要求极高的数据：比如股票价格、账户余额
- 写多读少的数据：缓存命中率低，增加复杂度
- 数据量小且访问频率低：缓存反而增加开销
- 敏感数据：比如密码、密钥等不要存在缓存中，除非加密

## 2. IDistributedCache 接口介绍

ASP.NET Core提供了`IDistributedCache`抽象接口，统一了分布式缓存的操作，底层可以切换不同的实现（Redis、NCache、SQL Server等），业务代码不需要修改。

### 2.1 常用方法

| 方法 | 功能 |
|------|------|
| `Get(string key)` | 根据key获取缓存值，返回byte[] |
| `GetString(string key)` | 获取字符串类型的缓存值 |
| `Set(string key, byte[] value, DistributedCacheEntryOptions options)` | 设置缓存 |
| `SetString(string key, string value, DistributedCacheEntryOptions options)` | 设置字符串类型的缓存 |
| `Remove(string key)` | 删除指定key的缓存 |
| `Refresh(string key)` | 刷新缓存的过期时间（滑动过期） |
| `Exists(string key)` | 判断key是否存在（.NET 7+ 支持） |
| `GetAsync(string key, CancellationToken token)` | 异步获取缓存 |
| `SetAsync(string key, byte[] value, DistributedCacheEntryOptions options, CancellationToken token)` | 异步设置缓存 |

### 2.2 缓存过期策略

```csharp
var options = new DistributedCacheEntryOptions
{
    // 绝对过期：从现在开始10分钟后过期，不管有没有访问
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10),
    
    // 滑动过期：如果10分钟内没有访问就过期，每次访问会刷新过期时间
    SlidingExpiration = TimeSpan.FromMinutes(10),
    
    // 也可以指定具体的过期时间点
    AbsoluteExpiration = new DateTimeOffset(2024, 12, 31, 23, 59, 59, TimeSpan.Zero)
};
```

> 注意：绝对过期和滑动过期可以同时使用，哪个先到就按哪个过期。比如滑动过期10分钟，绝对过期1小时，那么即使一直访问，1小时后也会过期，避免缓存永久不失效。

## 3. Redis 集成配置

### 3.1 安装NuGet包

```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

### 3.2 配置连接字符串

在`appsettings.json`中添加Redis配置：

```json
{
  "ConnectionStrings": {
    "Redis": "localhost:6379,password=yourpassword,defaultDatabase=0,connectTimeout=5000,syncTimeout=1000,allowAdmin=true"
  }
}
```

Redis连接字符串常用参数：

- `localhost:6379`：Redis服务器地址和端口
- `password`：Redis密码，没有密码可以省略
- `defaultDatabase`：默认使用的数据库号，0-15
- `connectTimeout`：连接超时时间，毫秒
- `syncTimeout`：同步操作超时时间，毫秒
- `allowAdmin`：允许执行一些管理命令
- `abortConnect`：连接失败是否终止，建议设为false

### 3.3 注册Redis缓存服务

在`Program.cs`中注册：

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    // 全局缓存键前缀，避免不同应用之间key冲突
    options.InstanceName = "WebAPI:";
});

// 如果需要使用StackExchange.Redis的原生IDatabase，可以注册：
builder.Services.AddSingleton<IConnectionMultiplexer>(sp =>
{
    var configuration = ConfigurationOptions.Parse(builder.Configuration.GetConnectionString("Redis"));
    return ConnectionMultiplexer.Connect(configuration);
});
```

## 4. 基础使用示例

### 4.1 字符串缓存操作

```csharp
public class ProductService
{
    private readonly IDistributedCache _cache;
    private const string ProductPrefix = "Product:";

    public ProductService(IDistributedCache cache)
    {
        _cache = cache;
    }

    public async Task SetProductCacheAsync(int productId, string value)
    {
        var key = $"{ProductPrefix}{productId}";
        await _cache.SetStringAsync(
            key, 
            value, 
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
            });
    }

    public async Task<string> GetProductCacheAsync(int productId)
    {
        var key = $"{ProductPrefix}{productId}";
        return await _cache.GetStringAsync(key);
    }

    public async Task RemoveProductCacheAsync(int productId)
    {
        var key = $"{ProductPrefix}{productId}";
        await _cache.RemoveAsync(key);
    }
}
```

### 4.2 对象缓存操作

IDistributedCache只支持byte[]和string，缓存对象需要自行序列化：

```csharp
public async Task<Product> GetProductByIdAsync(int productId)
{
    var key = $"{ProductPrefix}{productId}";
    // 尝试从缓存获取
    var cacheValue = await _cache.GetStringAsync(key);
    if (!string.IsNullOrEmpty(cacheValue))
    {
        // 反序列化
        return JsonSerializer.Deserialize<Product>(cacheValue);
    }

    // 缓存不存在，查询数据库
    var product = await _dbContext.Products.FindAsync(productId);
    if (product == null) return null;

    // 序列化后存入缓存
    await _cache.SetStringAsync(
        key,
        JsonSerializer.Serialize(product),
        new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
        });

    return product;
}
```

### 4.3 泛型缓存帮助类封装

为了简化序列化操作，可以封装一个泛型缓存帮助类：

```csharp
public interface ICacheService
{
    Task<T> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expireTime = null);
    Task RemoveAsync(string key);
    Task<bool> ExistsAsync(string key);
    Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan? expireTime = null);
}

public class CacheService : ICacheService
{
    private readonly IDistributedCache _cache;
    private readonly JsonSerializerOptions _jsonOptions = new()
    {
        PropertyNameCaseInsensitive = true,
        PropertyNamingPolicy = JsonNamingPolicy.CamelCase
    };

    public CacheService(IDistributedCache cache)
    {
        _cache = cache;
    }

    public async Task<T> GetAsync<T>(string key)
    {
        var value = await _cache.GetStringAsync(key);
        return string.IsNullOrEmpty(value) ? default : JsonSerializer.Deserialize<T>(value, _jsonOptions);
    }

    public async Task SetAsync<T>(string key, T value, TimeSpan? expireTime = null)
    {
        if (value == null) return;
        
        var options = new DistributedCacheEntryOptions();
        if (expireTime.HasValue)
        {
            options.AbsoluteExpirationRelativeToNow = expireTime.Value;
        }
        
        var json = JsonSerializer.Serialize(value, _jsonOptions);
        await _cache.SetStringAsync(key, json, options);
    }

    public async Task RemoveAsync(string key)
    {
        await _cache.RemoveAsync(key);
    }

    public async Task<bool> ExistsAsync(string key)
    {
        return await _cache.GetStringAsync(key) != null;
    }

    public async Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan? expireTime = null)
    {
        var value = await GetAsync<T>(key);
        if (value != null) return value;

        value = await factory();
        if (value != null)
        {
            await SetAsync(key, value, expireTime);
        }

        return value;
    }
}

// 注册服务
builder.Services.AddScoped<ICacheService, CacheService>();
```

使用帮助类后代码更简洁：

```csharp
public async Task<Product> GetProductByIdAsync(int productId)
{
    var key = $"{ProductPrefix}{productId}";
    return await _cacheService.GetOrCreateAsync(key, async () =>
    {
        return await _dbContext.Products.FindAsync(productId);
    }, TimeSpan.FromMinutes(10));
}
```

## 5. 缓存常见问题与解决方案

### 5.1 缓存穿透

**问题描述**：大量请求查询不存在的数据，缓存中没有对应key，请求直接打到数据库，导致数据库压力过大，常见于黑客攻击。

**解决方案**：

1. **缓存空值**：查询结果为空也缓存一个空值，过期时间短一点（比如1分钟），避免每次都查数据库
2. **布隆过滤器**：将所有可能存在的ID存入布隆过滤器，请求先经过过滤器，不存在直接返回，避免查数据库

#### 缓存空值实现

```csharp
public async Task<Product> GetProductByIdAsync(int productId)
{
    var key = $"{ProductPrefix}{productId}";
    var product = await _cacheService.GetAsync<Product>(key);
    
    if (product != null)
    {
        // 缓存的是空对象标记
        if (product.Id == 0) return null;
        return product;
    }

    // 查询数据库
    product = await _dbContext.Products.FindAsync(productId);
    
    if (product == null)
    {
        // 缓存空对象，过期时间短
        await _cacheService.SetAsync(key, new Product(), TimeSpan.FromMinutes(1));
        return null;
    }

    await _cacheService.SetAsync(key, product, TimeSpan.FromMinutes(10));
    return product;
}
```

### 5.2 缓存击穿

**问题描述**：某个热点key过期，大量请求同时访问该key，全部打到数据库，导致数据库压力骤增。

**解决方案**：

1. **分布式互斥锁**：缓存失效时，只有一个请求能查询数据库并更新缓存，其他请求等待重试
2. **热点key永不过期**：特别热点的key不设置过期时间，后台异步更新缓存
3. **二级缓存**：本地缓存+分布式缓存，分布式缓存过期还有本地缓存顶着

#### 分布式锁实现（RedLock）

```csharp
// 安装NuGet包：RedLock.net
public async Task<Product> GetProductByIdAsync(int productId)
{
    var key = $"{ProductPrefix}{productId}";
    var product = await _cacheService.GetAsync<Product>(key);
    if (product != null) return product;

    // 加分布式锁
    var lockKey = $"Lock:Product:{productId}";
    using (var redLock = await _redLockFactory.CreateLockAsync(lockKey, TimeSpan.FromSeconds(10)))
    {
        if (!redLock.IsAcquired)
        {
            // 没抢到锁，等待100ms重试
            await Task.Delay(100);
            return await GetProductByIdAsync(productId);
        }

        try
        {
            // 二次校验，避免其他请求已经更新了缓存
            product = await _cacheService.GetAsync<Product>(key);
            if (product != null) return product;

            // 查询数据库并更新缓存
            product = await _dbContext.Products.FindAsync(productId);
            if (product != null)
            {
                await _cacheService.SetAsync(key, product, TimeSpan.FromMinutes(10));
            }
            return product;
        }
        finally
        {
            // 释放锁
            await redLock.ReleaseAsync();
        }
    }
}
```

### 5.3 缓存雪崩

**问题描述**：大量缓存同时过期，导致大量请求直接打到数据库，导致数据库压力过大甚至崩溃。

**解决方案**：

1. **过期时间加随机值**：设置过期时间时增加1-5分钟的随机值，避免大量key同时过期
2. **二级缓存**：本地缓存+分布式缓存，不同层级过期时间不同
3. **缓存集群部署**：避免单点故障
4. **限流降级**：数据库压力过大时返回降级结果，保护数据库

#### 随机过期时间实现

```csharp
private readonly Random _random = new();

public async Task SetProductCacheAsync(int productId, Product product)
{
    var key = $"{ProductPrefix}{productId}";
    // 基础过期10分钟，加上0-3分钟的随机值
    var expireTime = TimeSpan.FromMinutes(10 + _random.Next(0, 3));
    await _cacheService.SetAsync(key, product, expireTime);
}
```

### 5.4 缓存一致性问题

**问题描述**：更新数据库后缓存没有及时更新，导致读取到旧数据。

**解决方案**：

1. **Cache Aside模式（推荐）**：先更新数据库，再删除缓存。读取时先读缓存，缓存不存在读数据库，然后写入缓存。
2. **延迟双删**：更新数据库后先删一次缓存，延迟1-2秒再删一次，避免并发场景下的脏数据。
3. **订阅binlog异步更新**：通过订阅数据库binlog异步更新缓存，适合一致性要求高的场景。

#### 延迟双删实现

```csharp
public async Task UpdateProductAsync(Product product)
{
    // 1. 更新数据库
    await _dbContext.Products.UpdateAsync(product);
    await _dbContext.SaveChangesAsync();
    
    var cacheKey = $"{ProductPrefix}{product.Id}";
    // 2. 第一次删除缓存
    await _cacheService.RemoveAsync(cacheKey);
    
    // 3. 延迟1秒二次删除，清除并发更新过程中可能写入的脏缓存
    _ = Task.Run(async () =>
    {
        await Task.Delay(1000);
        await _cacheService.RemoveAsync(cacheKey);
    });
}
```

## 6. 二级缓存实现

二级缓存是本地内存缓存+分布式缓存的组合方案，优势是：

- 性能更高：热点数据直接读本地内存，不需要网络请求
- 减少Redis压力：大部分请求直接从本地返回，减少Redis的访问量
- 高可用：Redis故障时本地缓存还能继续提供服务，提升系统可用性

### 6.1 二级缓存实现示例

```csharp
public class TwoLevelCacheService : ICacheService
{
    private readonly IMemoryCache _memoryCache;
    private readonly ICacheService _distributedCache;
    private readonly Random _random = new();
    // 本地缓存过期时间比分布式缓存短
    private const int LocalCacheMinutes = 1;

    public TwoLevelCacheService(IMemoryCache memoryCache, ICacheService distributedCache)
    {
        _memoryCache = memoryCache;
        _distributedCache = distributedCache;
    }

    public async Task<T> GetAsync<T>(string key)
    {
        // 先读本地缓存
        var localValue = _memoryCache.Get<T>(key);
        if (localValue != null)
        {
            return localValue;
        }

        // 本地缓存没有，读分布式缓存
        var distributedValue = await _distributedCache.GetAsync<T>(key);
        if (distributedValue != null)
        {
            // 写入本地缓存，加随机过期时间避免同时失效
            var localExpireTime = TimeSpan.FromMinutes(LocalCacheMinutes + _random.NextDouble());
            _memoryCache.Set(key, distributedValue, localExpireTime);
        }

        return distributedValue;
    }

    public async Task SetAsync<T>(string key, T value, TimeSpan? expireTime = null)
    {
        // 同时写入分布式缓存和本地缓存
        await _distributedCache.SetAsync(key, value, expireTime);
        if (value != null)
        {
            var localExpireTime = TimeSpan.FromMinutes(LocalCacheMinutes + _random.NextDouble());
            _memoryCache.Set(key, value, localExpireTime);
        }
    }

    public async Task RemoveAsync(string key)
    {
        // 同时删除两级缓存
        _memoryCache.Remove(key);
        await _distributedCache.RemoveAsync(key);
    }

    // 其他方法...
}
```

## 7. 最佳实践

### 7.1 键设计规范

- 统一命名格式：`{业务域}:{模块}:{功能}:{参数}`，比如`Product:Detail:1`、`User:Info:456`
- 不同环境加前缀：开发环境加`Dev:`、测试环境加`Test:`，避免不同环境互相影响
- 键名尽量简短，避免过长的key占用过多内存
- 避免特殊字符，使用小写字母、数字、冒号、下划线组合
- 不要用用户输入的内容作为key，防止key注入攻击

### 7.2 序列化选型

- **System.Text.Json**：.NET 内置，性能好，不需要额外依赖，推荐使用
- **MessagePack/Protobuf**：二进制序列化，体积小，性能高，适合缓存大对象，或者序列化性能要求高的场景
- **Newtonsoft.Json**：功能丰富，但性能比System.Text.Json稍差，新项目不推荐

> 注意：序列化要考虑版本兼容性，避免修改对象结构后旧缓存反序列化失败。

### 7.3 缓存使用规范

- 合理设置过期时间：根据数据更新频率设置，即使是极少更新的数据也要设置过期时间，避免垃圾数据
- 大key拆分：超过100KB的value拆分多个key存储，或者压缩后存储，避免阻塞Redis
- 热点key优化：特别热点的key可以用本地缓存、多副本存储，分散压力
- 缓存操作要做异常处理：缓存服务不可用时要降级，直接查询数据库，不要让缓存故障影响主业务
- 监控缓存命中率：正常命中率应该在90%以上，低于50%时要优化缓存策略
- 不要缓存敏感数据：比如密码、密钥、身份证号等，必须缓存的话要加密存储
- 避免缓存穿透：做好空值缓存或者布隆过滤器，防止恶意请求击穿缓存
- 批量操作：需要操作多个key时，使用批量操作（mget/mset）减少网络往返

### 7.4 生产环境Redis配置建议

- **持久化**：根据业务场景选择RDB或者AOF，重要数据开启混合持久化
- **高可用**：使用主从+哨兵或者集群模式，避免单点故障
- **内存淘汰策略**：设置合理的内存上限，根据业务选择合适的淘汰策略（比如allkeys-lru）
- **连接池配置**：合理设置连接池大小，避免连接不够用或者浪费
- **安全配置**：设置密码，禁用危险命令（flushall、keys等），绑定内网IP，不对外开放
- **监控告警**：监控Redis的内存使用率、命中率、响应时间、错误率等指标，异常时及时告警

## 总结

分布式缓存是高并发系统的必备组件，合理使用可以大幅提升系统性能：

1. ASP.NET Core的IDistributedCache接口提供了统一的抽象，切换缓存实现不需要修改业务代码
2. Redis是分布式缓存的首选，功能丰富，性能优异，生态完善
3. 注意缓存穿透、击穿、雪崩、一致性等常见问题，采用对应的解决方案
4. 二级缓存可以进一步提升性能，减少Redis压力
5. 遵守缓存设计规范，避免常见的坑，做好监控和告警

下一篇我们将学习单元测试与集成测试，保障代码质量。
