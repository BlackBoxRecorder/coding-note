---
title: "EFCore 查询最佳实践"
description: "EF Core 查询最佳实践，包括延迟加载、预先加载、拆分查询和性能优化技巧。"
slug: "dotnet/orm/entityframeworkcore/query-best-practices"
draft: false
sidebar:
  order: 6
---

本文详细介绍 EF Core 查询的最佳实践，包括 LINQ 查询技巧、性能优化、常见陷阱等内容，帮助你写出高效、稳定的查询代码。

## 1. 查询基础

EF Core 使用 LINQ 来构造查询，LINQ 查询会被翻译成对应的 SQL 语句在数据库中执行。

### 1.1 查询执行时机

LINQ 查询是延迟执行的，只有在以下情况才会实际执行：

- 调用 `ToList()`、`ToArray()`、`ToDictionary()` 等方法时
- 调用 `First()`、`Single()`、`Count()`、`Any()` 等方法时
- 遍历查询结果时（`foreach`）
- 使用 `await` 异步执行方法时

```csharp
// 这里只是构造查询，不会执行
var query = dbContext.Products.Where(p => p.Price > 100);

// 这里才会真正执行查询，生成 SQL 并从数据库获取数据
var products = query.ToList();
```

### 1.2 查看生成的 SQL

在开发过程中，建议查看 EF Core 生成的 SQL 语句，确保查询符合预期：

- 配置日志输出 SQL 语句
- 使用 SQL Server Profiler 或数据库监控工具
- 使用 EF Core 的 `ToQueryString()` 方法获取 SQL

```csharp
var query = dbContext.Products.Where(p => p.Price > 100);
// 获取生成的 SQL 语句
var sql = query.ToQueryString();
Console.WriteLine(sql);
```

> 更多查看 SQL 的方法请参考 [LINQ查看SQL](/dotnet/orm/entityframeworkcore/efcore/LINQ%E6%9F%A5%E7%9C%8SQL)

## 2. 查询性能优化

### 2.1 使用无跟踪查询

对于只读查询，使用 `AsNoTracking()` 可以禁用变更跟踪，显著提高查询性能：

```csharp
// 无跟踪查询，性能更好
var products = await dbContext.Products
    .AsNoTracking()
    .Where(p => p.Price > 100)
    .ToListAsync();
```

性能提升幅度通常在 30% 以上，特别是大数据量查询时效果更明显。

### 2.2 只查询需要的字段

不要直接查询整个实体，使用投影（`Select`）只查询需要的字段，减少数据传输：

```csharp
// 不好：查询所有字段
var products = await dbContext.Products.ToListAsync();

// 好：只查询需要的字段
var productDtos = await dbContext.Products
    .Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price
    })
    .ToListAsync();
```

### 2.3 合理使用预先加载

使用 `Include` 加载关联数据时，只加载需要的关联，避免加载不必要的数据：

```csharp
// 不好：加载所有关联数据，可能导致查询变慢和数据冗余
var categories = await dbContext.Categories
    .Include(c => c.Products)
        .ThenInclude(p => p.Supplier)
    .Include(c => c.OtherInfo)
    .ToListAsync();

// 好：只加载需要的关联
var categories = await dbContext.Categories
    .Include(c => c.Products)
    .ToListAsync();
```

### 2.4 避免 N+1 查询问题

N+1 查询是指先查询主实体列表（1次查询），然后循环遍历每个主实体查询关联数据（N次查询），总共执行 N+1 次查询。

#### 反面例子

```csharp
var products = await dbContext.Products.ToListAsync();
foreach (var product in products)
{
    // 每次循环都会执行一次查询
    var category = product.Category; 
}
```

#### 解决方案

1. 使用预先加载 `Include` 一次性加载关联数据
2. 使用投影查询加载需要的字段

```csharp
// 解决方案1：使用 Include 预先加载
var products = await dbContext.Products
    .Include(p => p.Category)
    .ToListAsync();

// 解决方案2：使用投影
var productDtos = await dbContext.Products
    .Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        CategoryName = p.Category.Name
    })
    .ToListAsync();
```

### 2.5 分页查询大数据量

当数据量很大时，一定要使用分页查询，避免一次性加载所有数据：

```csharp
public async Task<List<Product>> GetPagedProductsAsync(int pageNumber, int pageSize)
{
    return await dbContext.Products
        .OrderBy(p => p.Id)
        .Skip((pageNumber - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();
}
```

> **注意**：分页查询必须配合排序，否则结果可能不正确。

### 2.6 使用编译查询

对于高频使用的查询，可以使用编译查询来提高性能，避免每次都重新解析 LINQ 表达式：

```csharp
// 定义编译查询
private static readonly Func<AppDbContext, int, Task<Product?>> GetProductByIdQuery =
    EF.CompileAsyncQuery((AppDbContext context, int id) =>
        context.Products.FirstOrDefault(p => p.Id == id));

// 使用编译查询
public async Task<Product?> GetProductByIdAsync(int id)
{
    return await GetProductByIdQuery(dbContext, id);
}
```

编译查询的性能提升通常在 10%~30% 左右，适合执行频率很高的查询。

### 2.7 批量操作优化

EF Core 7.0+ 支持原生批量更新和删除操作，不需要先查询再修改：

```csharp
// 批量更新：将所有价格大于 100 的商品涨价 10%
await dbContext.Products
    .Where(p => p.Price > 100)
    .ExecuteUpdateAsync(p => p.SetProperty(x => x.Price, x => x.Price * 1.1m));

// 批量删除：删除所有库存为 0 的商品
await dbContext.Products
    .Where(p => p.Stock == 0)
    .ExecuteDeleteAsync();
```

这种方式不需要将实体加载到内存，直接在数据库层面执行操作，性能提升非常显著。

## 3. 常见查询技巧

### 3.1 条件查询

根据条件动态拼接查询：

```csharp
public async Task<List<Product>> SearchProductsAsync(string? keyword, decimal? minPrice, decimal? maxPrice)
{
    var query = dbContext.Products.AsQueryable();
    
    if (!string.IsNullOrEmpty(keyword))
    {
        query = query.Where(p => p.Name.Contains(keyword) || p.Description.Contains(keyword));
    }
    
    if (minPrice.HasValue)
    {
        query = query.Where(p => p.Price >= minPrice.Value);
    }
    
    if (maxPrice.HasValue)
    {
        query = query.Where(p => p.Price <= maxPrice.Value);
    }
    
    return await query.ToListAsync();
}
```

### 3.2 分组查询

```csharp
// 按分类分组统计商品数量和平均价格
var categoryStats = await dbContext.Products
    .GroupBy(p => p.CategoryId)
    .Select(g => new
    {
        CategoryId = g.Key,
        ProductCount = g.Count(),
        AveragePrice = g.Average(p => p.Price),
        MaxPrice = g.Max(p => p.Price)
    })
    .ToListAsync();
```

### 3.3 连接查询

```csharp
// 内连接查询商品和分类信息
var productWithCategory = await dbContext.Products
    .Join(
        dbContext.Categories,
        p => p.CategoryId,
        c => c.Id,
        (p, c) => new { Product = p, Category = c }
    )
    .Where(x => x.Category.Name == "手机")
    .ToListAsync();
```

### 3.4 原生 SQL 查询

对于复杂查询，可以直接执行原生 SQL：

```csharp
// 查询商品，支持参数化查询
var products = await dbContext.Products
    .FromSql($"SELECT * FROM Products WHERE Price > {minPrice} AND Stock > 0")
    .ToListAsync();

// 执行非查询 SQL
await dbContext.Database
    .ExecuteSqlAsync($"UPDATE Products SET Stock = Stock - 1 WHERE Id = {productId}");
```

> **注意**：始终使用参数化查询，避免 SQL 注入风险，EF Core 的字符串插值会自动生成参数化查询。

## 4. 常见陷阱和避免方法

### 4.1 客户端评估

客户端评估是指 EF Core 无法将部分 LINQ 表达式翻译成 SQL，只能将数据加载到内存中在客户端执行过滤，这会导致严重的性能问题。

#### 反面例子

```csharp
// GetLocalTime() 是自定义方法，EF Core 无法翻译成 SQL，会导致所有数据加载到内存
var products = await dbContext.Products
    .Where(p => p.CreatedAt > GetLocalTime(DateTime.UtcNow))
    .ToListAsync();
```

#### 解决方法

1. 避免在 LINQ 查询中使用无法翻译的方法
2. 先计算出变量值再传入查询
3. 使用 EF Core 支持的函数

```csharp
// 好：先计算出时间，再传入查询
var localTime = GetLocalTime(DateTime.UtcNow);
var products = await dbContext.Products
    .Where(p => p.CreatedAt > localTime)
    .ToListAsync();
```

> EF Core 会在日志中警告客户端评估的情况，开发时要注意查看日志。

### 4.2 隐式类型转换

隐式类型转换会导致索引失效，严重影响查询性能：

```csharp
// 不好：Id 是 int 类型，转换为 string 会导致索引失效
var product = await dbContext.Products
    .Where(p => p.Id.ToString() == idString)
    .FirstOrDefaultAsync();

// 好：将字符串转换为 int 类型
var id = int.Parse(idString);
var product = await dbContext.Products
    .Where(p => p.Id == id)
    .FirstOrDefaultAsync();
```

### 4.3 使用 `Any()` 代替 `Count()` 判断存在

```csharp
// 不好：需要统计所有匹配的记录
var exists = await dbContext.Products.CountAsync(p => p.Id == id) > 0;

// 好：找到第一个匹配的记录就返回，性能更好
var exists = await dbContext.Products.AnyAsync(p => p.Id == id);
```

### 4.4 避免使用 `Contains` 大量参数

当 `Contains` 的参数列表很大时，会导致生成的 SQL 语句很长，执行效率低：

```csharp
// 不好：idList 有 1000 个元素时，生成的 SQL 会非常长
var products = await dbContext.Products
    .Where(p => idList.Contains(p.Id))
    .ToListAsync();
```

解决方案：

- 分批查询
- 使用表值参数（TVP）
- 重构为连接查询

### 4.5 小心使用 `FirstOrDefault()` 的默认值

`FirstOrDefault()` 在没有找到匹配数据时会返回类型的默认值，对于值类型可能会导致逻辑错误：

```csharp
// 不好：如果没有找到，id 会是 0，可能和实际的 Id=0 混淆
var id = await dbContext.Products
    .Where(p => p.Name == "xxx")
    .Select(p => p.Id)
    .FirstOrDefaultAsync();

// 好：使用可空类型，可以区分不存在的情况
var id = await dbContext.Products
    .Where(p => p.Name == "xxx")
    .Select(p => (int?)p.Id)
    .FirstOrDefaultAsync();
if (id == null)
{
    // 处理不存在的情况
}
```

## 5. 查询性能诊断

### 5.1 使用 EF Core 日志

配置 EF Core 日志输出查询执行时间，可以发现慢查询：

```csharp
optionsBuilder.LogTo(
    msg =>
    {
        if (msg.Contains("Executed DbCommand"))
        {
            // 记录执行时间超过 100ms 的慢查询
            if (msg.Contains("ms"))
            {
                var ms = int.Parse(msg.Split(' ')[1]);
                if (ms > 100)
                {
                    Console.WriteLine($"慢查询：{msg}");
                }
            }
        }
    },
    LogLevel.Information);
```

### 5.2 使用数据库分析工具

- SQL Server：SQL Server Profiler、Query Store
- MySQL：Slow Query Log、Explain
- PostgreSQL：Explain Analyze

通过这些工具可以分析查询的执行计划，发现索引缺失、全表扫描等问题。

## 下一步学习

- 学习 EF Core 迁移功能：[EFCore 迁移完整指南](/dotnet/orm/entityframeworkcore/migrations-complete-guide)
- 掌握 EF Core 性能优化：[EFCore 性能优化指南](/dotnet/orm/entityframeworkcore/performance-optimization)
- 学习 EF Core 高级用法：[在 ASP.NET Core 中集成 EFCore](/dotnet/orm/entityframeworkcore/aspnetcore-integration)
