---
title: "EFCore 性能优化指南"
description: "EF Core 性能优化，包括批量操作、编译查询、AsNoTracking 和查询优化技巧。"
slug: "dotnet/orm/entityframeworkcore/performance-optimization"
draft: false
sidebar:
  order: 8
---

EF Core 性能优化是一个系统工程，涉及查询优化、配置优化、架构优化等多个层面。本文汇总了 EF Core 性能优化的最佳实践，帮助你写出高性能的 EF Core 代码。

## 1. 性能优化原则

### 1.1 先测量再优化

不要凭感觉优化，先通过性能测试和 profiling 找到真正的性能瓶颈，再针对性优化。

常用性能分析工具：

- EF Core 日志：查看查询执行时间、生成的 SQL
- 数据库性能分析工具：SQL Server Profiler、MySQL Slow Query Log、PostgreSQL Explain Analyze
- .NET 性能分析工具：dotTrace、PerfView、Visual Studio 性能分析器
- MiniProfiler：轻量级性能分析工具，可以集成到 ASP.NET Core 应用中

### 1.2 优化优先级

1. **架构层面优化**：数据模型设计、分库分表、缓存策略，优化效果最明显
2. **查询层面优化**：索引优化、避免 N+1 查询、减少数据加载，性价比最高
3. **配置层面优化**：连接池、DbContext 池、批量操作，实现简单效果明显
4. **代码层面优化**：小的代码优化，积少成多

## 2. 查询性能优化

### 2.1 索引优化

索引是数据库查询性能的关键，需要为常用的查询字段添加合适的索引。

```csharp
// 配置索引
modelBuilder.Entity<Product>(entity =>
{
    // 为 Name 字段添加唯一索引
    entity.HasIndex(p => p.Name).IsUnique();
    
    // 为 CategoryId 和 Price 添加组合索引
    entity.HasIndex(p => new { p.CategoryId, p.Price });
    
    // 为经常搜索的字段添加全文索引（SQL Server）
    entity.HasIndex(p => p.Description).IsFullText();
});
```

索引设计原则：

- 为 WHERE、JOIN、ORDER BY 字段添加索引
- 组合索引的字段顺序很重要，选择性高的字段放在前面
- 不要创建过多索引，索引会降低写入性能
- 定期检查索引使用情况，删除未使用的索引

### 2.2 避免 N+1 查询

N+1 查询是最常见的性能问题，先查询主列表（1次），然后循环查询关联数据（N次）。

```csharp
// 反面例子：N+1 查询
var products = await dbContext.Products.ToListAsync();
foreach (var product in products)
{
    // 每次循环都执行一次查询
    var categoryName = product.Category.Name; 
}

// 解决方案1：预先加载 Include
var products = await dbContext.Products
    .Include(p => p.Category)
    .ToListAsync();

// 解决方案2：投影查询
var productDtos = await dbContext.Products
    .Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        CategoryName = p.Category.Name
    })
    .ToListAsync();
```

### 2.3 使用无跟踪查询

只读查询使用 `AsNoTracking()`，禁用变更跟踪，性能提升 30% 以上。

```csharp
var products = await dbContext.Products
    .AsNoTracking() // 无跟踪
    .Where(p => p.Price > 100)
    .ToListAsync();
```

### 2.4 只查询需要的字段

使用投影查询避免加载不必要的字段，减少数据传输和内存占用。

```csharp
// 不好：加载所有字段
var products = await dbContext.Products.ToListAsync();

// 好：只加载需要的字段
var productDtos = await dbContext.Products
    .Select(p => new ProductListDto
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price,
        Stock = p.Stock
    })
    .ToListAsync();
```

### 2.5 分页查询大数据量

大数据量查询必须分页，避免一次性加载过多数据。

```csharp
public async Task<PagedResult<ProductDto>> GetPagedProductsAsync(int page, int pageSize)
{
    var totalCount = await dbContext.Products.CountAsync();
    
    var items = await dbContext.Products
        .OrderBy(p => p.Id)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        })
        .ToListAsync();
    
    return new PagedResult<ProductDto>(items, totalCount, page, pageSize);
}
```

### 2.6 使用批量操作

EF Core 7.0+ 原生支持批量更新和删除，性能比先查询再修改高 10~100 倍。

```csharp
// 批量更新：所有商品涨价 10%
await dbContext.Products
    .Where(p => p.CategoryId == 1)
    .ExecuteUpdateAsync(p => p.SetProperty(x => x.Price, x => x.Price * 1.1m));

// 批量删除：删除所有库存为 0 的商品
await dbContext.Products
    .Where(p => p.Stock == 0)
    .ExecuteDeleteAsync();
```

这些操作直接在数据库层面执行，不需要将实体加载到内存。

### 2.7 避免客户端评估

客户端评估会将大量数据加载到内存中过滤，性能极差。

```csharp
// 反面例子：客户端评估，GetLocalTime() 无法翻译成 SQL
var products = await dbContext.Products
    .Where(p => p.CreatedAt > GetLocalTime(DateTime.UtcNow))
    .ToListAsync();

// 正确做法：先计算出变量，再传入查询
var localTime = GetLocalTime(DateTime.UtcNow);
var products = await dbContext.Products
    .Where(p => p.CreatedAt > localTime)
    .ToListAsync();
```

EF Core 日志会警告客户端评估，开发时要注意查看日志。

## 3. 配置层面优化

### 3.1 启用 DbContext 池

重用 DbContext 实例，减少对象创建开销，性能提升 10%~30%。

```csharp
builder.Services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString),
    poolSize: 1024); // 根据并发量调整池大小
```

> 详细介绍请参考 [DbContext 池](/dotnet/orm/entityframeworkcore/efcore/DbContext%20池)

### 3.2 优化数据库连接池

数据库连接是昂贵的资源，合理配置连接池大小。

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString, sqlOpts =>
    {
        sqlOpts.MaxPoolSize(100); // 连接池大小，默认是 100
        sqlOpts.MinPoolSize(10);  // 最小连接数
        sqlOpts.ConnectionTimeout(15); // 连接超时时间，秒
    }));
```

连接池大小配置原则：

- 太小会导致连接不够用，请求等待
- 太大会浪费数据库资源，一般配置为最大并发数的 1~2 倍

### 3.3 启用查询缓存

EF Core 8.0+ 支持查询缓存，缓存 LINQ 查询的解析结果。

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString)
           .EnableQueryCaching()); // 启用查询缓存
```

对于频繁执行的相同查询，性能提升明显。

### 3.4 关闭不必要的功能

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString);
    
    // 生产环境关闭敏感数据日志和详细错误
    if (!builder.Environment.IsDevelopment())
    {
        options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking); // 默认无跟踪
    }
});
```

## 4. 架构层面优化

### 4.1 使用缓存

对于热点数据，使用缓存减少数据库查询。

```csharp
public class ProductService
{
    private readonly AppDbContext _dbContext;
    private readonly IDistributedCache _cache;
    private const string ProductCacheKeyPrefix = "Product:";
    
    public async Task<Product?> GetProductByIdAsync(int id)
    {
        // 先查缓存
        var cacheKey = $"{ProductCacheKeyPrefix}{id}";
        var cachedProduct = await _cache.GetStringAsync(cacheKey);
        if (!string.IsNullOrEmpty(cachedProduct))
        {
            return JsonSerializer.Deserialize<Product>(cachedProduct);
        }
        
        // 缓存没有，查数据库
        var product = await _dbContext.Products.FindAsync(id);
        if (product != null)
        {
            // 写入缓存，过期时间 10 分钟
            await _cache.SetStringAsync(cacheKey, JsonSerializer.Serialize(product), 
                new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) });
        }
        
        return product;
    }
}
```

缓存使用原则：

- 优先缓存读多写少、不经常变化的数据
- 设置合理的过期时间
- 注意缓存更新策略，避免缓存和数据库不一致
- 缓存击穿、雪崩、穿透问题的处理

### 4.2 读写分离

对于高并发系统，可以配置读写分离，主库写，从库读。

```csharp
// 配置读库 DbContext
public class ReadOnlyAppDbContext : AppDbContext
{
    public ReadOnlyAppDbContext(DbContextOptions<ReadOnlyAppDbContext> options)
        : base(options)
    {
        ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
    }
}

// 注册读库和写库
builder.Services.AddDbContext<AppDbContext>(options => 
    options.UseSqlServer(writeConnectionString));
builder.Services.AddDbContext<ReadOnlyAppDbContext>(options => 
    options.UseSqlServer(readConnectionString));
```

使用时，查询用读库，写入用写库。

### 4.3 分库分表

当单表数据量过大（比如超过 1000 万）时，可以考虑分库分表。
常用分库分表方案：

- 按时间分表：比如每月一张表
- 按范围分表：比如 ID 范围分表
- 按哈希分表：根据某个字段的哈希值分表
- 使用分库分表中间件：ShardingCore、MyCat、ShardingSphere 等

### 4.4 使用物化视图/索引视图

对于复杂的统计查询，可以创建数据库的物化视图（PostgreSQL）或索引视图（SQL Server），预先计算统计结果，提高查询性能。

## 5. 批量操作优化

### 5.1 批量插入优化

对于大量数据插入，使用 `AddRange` 而不是循环 `Add`，并合理控制批次大小。

```csharp
// 不好：循环 Add，每次 SaveChanges 都提交一次
foreach (var product in products)
{
    dbContext.Products.Add(product);
    await dbContext.SaveChangesAsync();
}

// 好：批量插入，每 1000 条提交一次
const int batchSize = 1000;
for (int i = 0; i < products.Count; i += batchSize)
{
    var batch = products.Skip(i).Take(batchSize);
    await dbContext.Products.AddRangeAsync(batch);
    await dbContext.SaveChangesAsync();
    // 清理跟踪，避免内存占用过高
    dbContext.ChangeTracker.Clear();
}
```

更大的批量可以使用 EFCore.BulkExtensions 库：

```csharp
// 使用 BulkExtensions 批量插入，性能更高
await dbContext.BulkInsertAsync(products);
```

### 5.2 批量更新优化

优先使用 EF Core 原生的 `ExecuteUpdateAsync` 或者 SQL 语句。

```csharp
// 最好：原生批量更新
await dbContext.Products
    .Where(p => p.CategoryId == 1)
    .ExecuteUpdateAsync(p => p.SetProperty(x => x.Price, x => x.Price * 1.1m));

// 次之：批量操作库
await dbContext.BulkUpdateAsync(products);

// 避免：先查询再循环修改
var products = await dbContext.Products.Where(p => p.CategoryId == 1).ToListAsync();
foreach (var product in products)
{
    product.Price *= 1.1m;
}
await dbContext.SaveChangesAsync();
```

## 6. 性能问题排查

### 6.1 常见性能问题现象

- 接口响应慢，数据库 CPU 占用高：一般是慢查询导致
- 内存占用高，GC 频繁：加载了大量不需要的数据
- 连接池耗尽：连接泄漏，或者连接池配置太小
- 吞吐量上不去：可能是锁等待、数据库瓶颈

### 6.2 排查步骤

1. **查看 EF Core 日志**：找到慢查询，查看生成的 SQL 是否合理
2. **分析执行计划**：将 SQL 放到数据库中执行，查看执行计划，确认是否有索引缺失、全表扫描等问题
3. **查看数据库状态**：查看数据库 CPU、IO、连接数等指标，确认是否是数据库瓶颈
4. **代码分析**：查看代码是否有 N+1 查询、客户端评估、批量操作不合理等问题
5. **性能 profiling**：使用性能分析工具定位热点代码

### 6.3 常用性能指标

- 查询响应时间：一般简单查询应该在 100ms 以内
- 每秒查询数（QPS）：根据业务需求不同，一般几百到几千
- 数据库连接数：不超过连接池大小
- 内存占用：没有持续增长的内存泄漏

## 7. EF Core 版本升级

EF Core 每个版本都有大量性能优化，建议尽量使用最新版本：

- EF Core 3.0：查询引擎重写，性能大幅提升
- EF Core 5.0：多对多支持，性能优化
- EF Core 6.0：性能提升 40%，原生 AOT 支持
- EF Core 7.0：批量更新删除，性能优化
- EF Core 8.0：查询缓存、原生 AOT 改进，性能进一步提升

升级版本通常能获得免费的性能提升，建议定期升级。

## 8. 性能优化 checklist

- [ ] 为常用查询字段添加了合适的索引
- [ ] 所有查询都没有 N+1 问题
- [ ] 只读查询都使用了 AsNoTracking()
- [ ] 查询只加载需要的字段，没有加载整个实体
- [ ] 大数据量查询使用了分页
- [ ] 批量操作使用了 ExecuteUpdateAsync/ExecuteDeleteAsync
- [ ] 没有客户端评估的情况
- [ ] 启用了 DbContext 池
- [ ] 数据库连接池配置合理
- [ ] 热点数据使用了缓存
- [ ] 批量插入使用了 AddRange 和合理的批次大小
- [ ] 定期检查慢查询并优化

## 下一步学习

- 掌握 EF Core 查询技巧：[EFCore 查询最佳实践](/dotnet/orm/entityframeworkcore/query-best-practices)
- 学习 EF Core 迁移功能：[EFCore 迁移完整指南](/dotnet/orm/entityframeworkcore/migrations-complete-guide)
- 学习在 ASP.NET Core 中使用 EF Core：[在 ASP.NET Core 中集成 EFCore](/dotnet/orm/entityframeworkcore/aspnetcore-integration)
