---
title: "JSON FlatFile Datastore - 轻量级 .NET JSON 文件数据库"
slug: "dotnet/third-party/json-flatfile-datastore"
draft: false
---

# JSON FlatFile Datastore - 轻量级 .NET JSON 文件数据库

JSON FlatFile Datastore 是一个开源的、轻量级的 .NET 库，它允许你使用 JSON 文件作为数据存储，提供类似 NoSQL 数据库的操作接口，无需额外的数据库服务器。这个库非常适合小型应用、原型开发、桌面应用和配置存储等场景，让你能够快速实现数据持久化而不需要复杂的数据库配置。

## 核心特性

- 🚀 **无服务器架构**: 不需要安装和配置任何数据库服务器，所有数据都存储在单个 JSON 文件中
- 📦 **零依赖**: 库本身不依赖任何第三方包，体积小巧，易于集成
- 🔷 **强类型支持**: 支持 C# 强类型实体，配合 LINQ 查询使用非常便捷
- 🔒 **线程安全**: 内置线程安全机制，支持多线程环境下的并发读写
- 🔐 **可选加密**: 支持 AES 加密存储，保护敏感数据
- 📝 **事务支持**: 支持 ACID 事务，确保数据操作的原子性
- ⚡ **高性能**: 内存级查询性能，适合中小规模数据量场景
- 🎯 **动态类型**: 支持动态类型集合，无需预先定义实体类
- 📱 **多平台兼容**: 支持 .NET Standard 2.0+，可在 .NET Core/.NET 5+、.NET Framework 4.6.1+、Mono 等平台运行

## 快速开始

### 安装

通过 NuGet 包管理器安装：

```bash
dotnet add package JsonFlatFileDataStore
```

或者在 Package Manager Console 中运行：

```powershell
Install-Package JsonFlatFileDataStore
```

### 基本使用

#### 1. 定义数据模型

首先定义你需要存储的实体类，实体类需要包含一个 `Id` 属性作为主键：

```csharp
public class Product
{
    // 主键，必须存在
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public DateTime CreatedAt { get; set; }
    public bool IsActive { get; set; }
}
```

#### 2. 初始化数据存储

创建 `DataStore` 实例，指定 JSON 文件的存储路径：

```csharp
// 使用默认配置，数据存储在 database.json 文件中
using var store = new DataStore("database.json");

// 如果需要加密数据，指定加密密钥
// using var store = new DataStore("database.json", "your-32-character-encryption-key");

// 可选配置：设置是否自动保存，默认值为 true（每次操作后自动写入文件）
// store.AutoSave = false;
// 手动调用保存
// store.Save();
```

#### 3. 获取集合

通过 `GetCollection<T>` 方法获取指定类型的集合实例：

```csharp
// 获取 Product 类型的集合
var products = store.GetCollection<Product>();
```

#### 4. 基本 CRUD 操作

##### 插入数据

```csharp
// 插入单个实体
var newProduct = new Product
{
    Id = 1,
    Name = "C# 高级编程（第12版）",
    Price = 128.00m,
    Stock = 150,
    CreatedAt = DateTime.Now,
    IsActive = true
};
products.Insert(newProduct);

// 批量插入多个实体
var bulkProducts = new List<Product>
{
    new()
    {
        Id = 2,
        Name = "ASP.NET Core 实战",
        Price = 99.00m,
        Stock = 80,
        CreatedAt = DateTime.Now,
        IsActive = true
    },
    new()
    {
        Id = 3,
        Name = "设计模式：可复用面向对象软件的基础",
        Price = 88.00m,
        Stock = 120,
        CreatedAt = DateTime.Now,
        IsActive = true
    }
};
products.Insert(bulkProducts);
```

##### 查询数据

支持 LINQ 查询，使用非常灵活：

```csharp
// 查询所有商品
var allProducts = products.AsQueryable().ToList();

// 条件查询：查询价格大于 100 元且在售的商品
var expensiveProducts = products.AsQueryable()
    .Where(p => p.Price > 100 && p.IsActive)
    .OrderByDescending(p => p.Price)
    .ToList();

// 分页查询：查询第 1 页，每页 10 条数据
var pageNumber = 1;
var pageSize = 10;
var pagedProducts = products.AsQueryable()
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToList();

// 按 ID 查询单个实体
var product = products.FindById(1);

// 获取符合条件的第一个实体
var firstCheapProduct = products.AsQueryable()
    .FirstOrDefault(p => p.Price < 100);

// 统计查询：获取在售商品的总库存
var totalStock = products.AsQueryable()
    .Where(p => p.IsActive)
    .Sum(p => p.Stock);
```

##### 更新数据

```csharp
// 完整更新实体
var productToUpdate = products.FindById(1);
productToUpdate.Price = 118.00m;
productToUpdate.Stock = 140;
products.Update(1, productToUpdate);

// 部分更新：只更新指定字段
products.Update(p => p.Id == 1, new 
{ 
    Price = 118.00m, 
    Stock = 140,
    UpdatedAt = DateTime.Now // 可以添加新字段，会自动序列化到 JSON 中
});

// 批量更新：将所有价格低于 100 元的商品打 9 折
products.Update(p => p.Price < 100, p => new Product 
{ 
    Price = p.Price * 0.9m 
});
```

##### 删除数据

```csharp
// 按 ID 删除
products.Delete(1);

// 条件删除：删除所有库存为 0 的商品
products.Delete(p => p.Stock == 0);

// 清空集合
products.DeleteAll();
```

## 高级功能

### 事务支持

库支持 ACID 事务，确保多个操作的原子性：

```csharp
using (var transaction = store.BeginTransaction())
{
    try
    {
        var orderCollection = transaction.GetCollection<Order>();
        var productCollection = transaction.GetCollection<Product>();

        // 1. 创建新订单
        var newOrder = new Order
        {
            Id = 1,
            ProductId = 2,
            Quantity = 2,
            TotalPrice = 198.00m,
            OrderTime = DateTime.Now
        };
        orderCollection.Insert(newOrder);

        // 2. 扣减商品库存
        var product = productCollection.FindById(2);
        if (product.Stock < 2)
        {
            throw new InvalidOperationException("库存不足");
        }
        product.Stock -= 2;
        productCollection.Update(2, product);

        // 3. 提交事务
        transaction.Commit();
        Console.WriteLine("订单创建成功");
    }
    catch (Exception ex)
    {
        // 发生异常时回滚事务，所有操作都会撤销
        transaction.Rollback();
        Console.WriteLine($"操作失败：{ex.Message}");
    }
}
```

### 动态类型集合

如果你不想预先定义实体类，可以使用动态类型集合：

```csharp
// 获取动态类型集合，不需要指定泛型参数
var dynamicProducts = store.GetCollection("products");

// 插入动态对象
dynamic newProduct = new ExpandoObject();
newProduct.id = 4; // 动态对象的主键默认是小写 id
newProduct.name = "Blazor 实战";
newProduct.price = 89.00m;
newProduct.stock = 60;
newProduct.createdAt = DateTime.Now;
dynamicProducts.Insert(newProduct);

// 查询动态数据
var blazorBooks = dynamicProducts.AsQueryable()
    .Where(p => p.name.Contains("Blazor"))
    .ToList();

// 访问动态属性
foreach (var book in blazorBooks)
{
    Console.WriteLine($"书名：{book.name}，价格：{book.price}");
}
```

### Upsert 操作

Upsert 操作会自动判断实体是否存在，存在则更新，不存在则插入：

```csharp
var product = new Product
{
    Id = 5,
    Name = ".NET 性能优化",
    Price = 79.00m,
    Stock = 90
};

// 如果 ID 为 5 的商品存在则更新，不存在则插入
products.Upsert(5, product);
```

### 自定义序列化配置

你可以自定义 JSON 序列化和反序列化的配置：

```csharp
var store = new DataStore("database.json", new JsonSerializerOptions
{
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    WriteIndented = true, // 格式化 JSON 输出，便于阅读
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull
});
```

## 最佳实践

### 适用场景

✅ **小型应用和工具**: 对于不需要复杂数据库功能的小型应用、CLI 工具、桌面应用非常适合
✅ **原型开发**: 快速搭建数据持久层，不需要提前设计数据库结构
✅ **配置存储**: 存储应用配置、用户偏好设置等结构化数据
✅ **离线应用**: 不需要网络连接的本地应用
✅ **测试和演示**: 单元测试、演示项目中的数据存储

### 不适用场景

❌ **高并发写入**: 由于是单文件存储，高并发写入场景下性能会下降
❌ **大数据量**: 建议数据量不超过 10 万条，否则查询和写入性能会受到影响
❌ **复杂关系查询**: 不支持外键、关联查询等关系型数据库特性
❌ **分布式系统**: 不支持多节点共享访问，适合单实例应用

### 性能优化建议

1. **批量操作**: 尽量使用批量插入、批量更新代替单条操作，减少磁盘 IO 次数
2. **关闭自动保存**: 对于大量连续操作，可以临时关闭 `AutoSave`，操作完成后手动调用 `Save()` 方法
3. **合理分页**: 避免一次性加载所有数据，使用分页查询减少内存占用
4. **定期备份**: 定期备份 JSON 数据文件，防止数据丢失
5. **加密敏感数据**: 存储敏感信息（如用户密码、API 密钥）时务必开启 AES 加密功能

## 总结

JSON FlatFile Datastore 是一个非常实用的轻量级数据存储方案，它极大地简化了 .NET 应用中的数据持久化工作，尤其适合小型项目和快速原型开发。它的 API 设计简洁直观，学习成本低，配合 LINQ 查询可以满足大多数简单数据存储需求。

如果你正在开发一个不需要复杂数据库功能的 .NET 应用，不妨试试这个库，它可以帮你节省大量的数据库配置和开发时间。

### 项目地址

- GitHub: [https://github.com/ttu/json-flatfile-datastore](https://github.com/ttu/json-flatfile-datastore)
- NuGet: [https://www.nuget.org/packages/JsonFlatFileDataStore](https://www.nuget.org/packages/JsonFlatFileDataStore)
