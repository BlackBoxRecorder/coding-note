---
title: "EFCore 快速上手"
description: "EF Core 快速入门指南，包括 DbContext 配置、实体配置、数据迁移和基本 CRUD 操作。"
slug: "dotnet/orm/entityframeworkcore/quick-start"
draft: false
sidebar:
  order: 2
---

本文将带你从零开始搭建一个 EF Core 项目，实现基础的 CRUD（增删改查）操作，让你快速掌握 EF Core 的基本使用方法。

## 前置准备

- 安装 [.NET SDK](https://dotnet.microsoft.com/zh-cn/download) 6.0 或更高版本
- 任意代码编辑器（推荐 Visual Studio 2022 或 Rider）
- 数据库（本文使用 SQLite 作为示例，无需额外安装数据库服务）

## 步骤 1：创建项目

首先创建一个控制台应用项目，打开命令行执行以下命令：

```bash
# 创建控制台应用
dotnet new console -n EFCoreDemo
cd EFCoreDemo
```

## 步骤 2：安装 NuGet 包

安装 EF Core 相关的 NuGet 包，根据你使用的数据库选择对应的包：

```bash
# 核心包（必装）
dotnet add package Microsoft.EntityFrameworkCore
# SQLite 数据库提供程序（本文使用）
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
# 迁移工具（可选，用于管理数据库架构）
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

其他常用数据库提供程序：

```bash
# SQL Server
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
# MySQL / MariaDB
dotnet add package Pomelo.EntityFrameworkCore.MySql
# PostgreSQL
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```

## 步骤 3：创建实体类

实体类是映射到数据库表的 C# 类，我们先创建一个简单的 `Product` 实体：

```csharp
// Product.cs
public class Product
{
    // 主键，EF Core 会自动识别名为 Id 或 ProductId 的属性作为主键
    public int Id { get; set; }
    
    // 商品名称
    public required string Name { get; set; }
    
    // 商品价格
    public decimal Price { get; set; }
    
    // 库存数量
    public int Stock { get; set; }
    
    // 商品描述
    public string? Description { get; set; }
    
    // 创建时间
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

## 步骤 4：创建 DbContext

DbContext 是 EF Core 的核心类，负责管理实体对象、数据库连接、数据操作和事务处理：

```csharp
// AppDbContext.cs
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    // DbSet 代表数据库中的表
    public DbSet<Product> Products { get; set; }

    // 配置数据库连接
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // 使用 SQLite 数据库，数据库文件会保存在项目目录下
        optionsBuilder.UseSqlite("Data Source=demo.db");
        
        // 可选：配置日志输出，查看生成的 SQL 语句
        // optionsBuilder.LogTo(Console.WriteLine, Microsoft.Extensions.Logging.LogLevel.Information);
    }

    // 可选：配置实体映射规则
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // 给 Name 字段添加唯一索引
        modelBuilder.Entity<Product>()
            .HasIndex(p => p.Name)
            .IsUnique();
            
        // 配置 Price 字段的精度
        modelBuilder.Entity<Product>()
            .Property(p => p.Price)
            .HasPrecision(18, 2);
    }
}
```

> 更多查看生成 SQL 的方法请参考 [LINQ查看SQL](/dotnet/orm/entityframeworkcore/efcore/LINQ%E6%9F%A5%E7%9C%8SQL)

## 步骤 5：创建数据库

现在我们可以通过 EF Core 的迁移功能来创建数据库和表：

```bash
# 添加第一个迁移
dotnet ef migrations add InitialCreate

# 应用迁移到数据库
dotnet ef database update
```

执行完成后，你会看到项目目录下生成了一个 `demo.db` 的 SQLite 数据库文件，以及一个 `Migrations` 文件夹，包含自动生成的迁移代码。
> 迁移功能的详细使用请参考 [数据库迁移](/dotnet/orm/entityframeworkcore/efcore/数据库迁移)

## 步骤 6：实现 CRUD 操作

现在我们可以在 `Program.cs` 中编写代码来操作数据库了。

### 6.1 添加数据（Create）

```csharp
// Program.cs
using var dbContext = new AppDbContext();

// 添加单个商品
var product = new Product
{
    Name = "华为 Mate 60 Pro",
    Price = 6999.00m,
    Stock = 100,
    Description = "华为最新旗舰手机"
};
dbContext.Products.Add(product);

// 批量添加多个商品
dbContext.Products.AddRange(new List<Product>
{
    new() { Name = "小米 14", Price = 3999.00m, Stock = 200 },
    new() { Name = "iPhone 15 Pro", Price = 7999.00m, Stock = 150 },
    new() { Name = "OPPO Find X7", Price = 4999.00m, Stock = 180 }
});

// 保存更改到数据库
await dbContext.SaveChangesAsync();
Console.WriteLine("数据添加成功！");
```

### 6.2 查询数据（Read）

```csharp
// 查询所有商品
var allProducts = await dbContext.Products.ToListAsync();
Console.WriteLine($"所有商品数量：{allProducts.Count}");

// 根据 ID 查询单个商品
var productById = await dbContext.Products.FindAsync(1);
if (productById != null)
{
    Console.WriteLine($"ID为1的商品：{productById.Name}, 价格：{productById.Price}");
}

// 条件查询：查询价格大于 5000 的商品
var expensiveProducts = await dbContext.Products
    .Where(p => p.Price > 5000)
    .OrderByDescending(p => p.Price)
    .ToListAsync();
Console.WriteLine("价格大于5000的商品：");
foreach (var p in expensiveProducts)
{
    Console.WriteLine($"- {p.Name}: {p.Price}");
}

// 分页查询
var pageSize = 2;
var pageNumber = 1;
var pagedProducts = await dbContext.Products
    .OrderBy(p => p.Price)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
Console.WriteLine($"第{pageNumber}页商品：");
foreach (var p in pagedProducts)
{
    Console.WriteLine($"- {p.Name}: {p.Price}");
}
```

### 6.3 更新数据（Update）

```csharp
// 查询要更新的商品
var productToUpdate = await dbContext.Products.FindAsync(1);
if (productToUpdate != null)
{
    // 修改属性
    productToUpdate.Price = 6499.00m;
    productToUpdate.Stock -= 1;
    
    // 保存更改
    await dbContext.SaveChangesAsync();
    Console.WriteLine("商品更新成功！");
}
```

### 6.4 删除数据（Delete）

```csharp
// 查询要删除的商品
var productToDelete = await dbContext.Products.FindAsync(4);
if (productToDelete != null)
{
    dbContext.Products.Remove(productToDelete);
    await dbContext.SaveChangesAsync();
    Console.WriteLine("商品删除成功！");
}

// 批量删除
var productsToDelete = await dbContext.Products
    .Where(p => p.Stock == 0)
    .ToListAsync();
dbContext.Products.RemoveRange(productsToDelete);
await dbContext.SaveChangesAsync();
```

## 运行项目

执行以下命令运行项目：

```bash
dotnet run
```

如果一切正常，你会看到操作成功的输出信息，数据库中已经有了我们添加的数据。

## 完整示例代码

你可以在 [EFCore使用示例](/dotnet/orm/entityframeworkcore/efcore/EFCore%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B) 中查看更多完整的使用示例。

## 下一步学习

- 深入了解 EF Core 的核心概念：[EFCore 核心概念](/dotnet/orm/entityframeworkcore/core-concepts)
- 学习如何在 ASP.NET Core 中集成 EF Core：[在 ASP.NET Core 中集成 EFCore](/dotnet/orm/entityframeworkcore/aspnetcore-integration)
- 掌握 EF Core 查询技巧：[EFCore 查询最佳实践](/dotnet/orm/entityframeworkcore/query-best-practices)
