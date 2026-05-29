---
title: "EFCore 迁移完整指南"
description: "EF Core 迁移完整指南，包括迁移创建、应用、回滚和生产环境迁移策略。"
slug: "dotnet/orm/entityframeworkcore/migrations-complete-guide"
draft: false
sidebar:
  order: 5
---

EF Core Migrations（迁移）是一套管理数据库架构版本迭代的工具，允许你通过代码来定义数据模型的变化，然后自动更新数据库架构，是 EF Core 最重要的功能之一。

## 1. 迁移功能介绍

### 1.1 核心作用

- 跟踪数据模型的变化，自动生成数据库更新脚本
- 支持数据库架构的版本管理，可以升级和回滚
- 保证开发、测试、生产环境的数据库架构一致性
- 避免手动修改数据库导致的错误和不一致

### 1.2 工作原理

EF Core 通过比较当前数据模型和上一次迁移时生成的模型快照（`ModelSnapshot.cs`），自动计算出模型的变化，然后生成对应的迁移代码。

每个迁移包含两个主要方法：

- `Up()`：应用迁移时执行的操作（创建表、添加列等）
- `Down()`：回滚迁移时执行的操作（删除表、删除列等）

## 2. 前置准备

### 2.1 安装迁移工具

首先需要安装 EF Core 命令行工具：

```bash
# 全局安装 dotnet ef 工具
dotnet tool install --global dotnet-ef

# 更新到最新版本
dotnet tool update --global dotnet-ef
```

验证安装是否成功：

```bash
dotnet ef --version
```

### 2.2 安装 NuGet 包

在项目中安装迁移工具包：

```bash
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

## 3. 基本使用流程

### 3.1 初始化迁移

当你第一次创建完 DbContext 和实体类后，执行以下命令创建第一个迁移：

```bash
# 创建迁移，名称通常是 InitialCreate
dotnet ef migrations add InitialCreate
```

执行完成后，项目中会生成一个 `Migrations` 文件夹，包含：

- `XXXXXXXXXXXXXX_InitialCreate.cs`：迁移文件，包含 `Up` 和 `Down` 方法
- `XXXXXXXXXXXXXX_InitialCreate.Designer.cs`：迁移的元数据文件
- `AppDbContextModelSnapshot.cs`：当前数据模型的快照文件，用于和下一次迁移做对比

### 3.2 应用迁移到数据库

执行以下命令将迁移应用到数据库：

```bash
dotnet ef database update
```

这个命令会执行迁移文件中的 `Up` 方法，创建数据库和对应的表结构。

### 3.3 修改模型后添加新的迁移

当你修改了数据模型（添加实体、修改属性、添加关系等），需要创建新的迁移：

```bash
# 添加新的迁移，名称描述修改的内容
dotnet ef migrations add AddProductDescription
```

然后再次应用迁移到数据库：

```bash
dotnet ef database update
```

### 3.4 查看迁移列表

查看所有迁移和应用状态：

```bash
dotnet ef migrations list
```

输出结果中，前面有 `[x]` 标记的表示已经应用到数据库的迁移。

### 3.5 回滚迁移

如果需要回滚到之前的版本，可以指定迁移名称：

```bash
# 回滚到 InitialCreate 迁移
dotnet ef database update InitialCreate

# 回滚所有迁移，清空数据库
dotnet ef database update 0
```

### 3.6 删除未应用的迁移

如果创建的迁移还没有应用到数据库，可以删除它：

```bash
dotnet ef migrations remove
```

如果已经应用到数据库，需要先回滚迁移再删除。

> 更多迁移命令请参考 [数据库迁移命令](/dotnet/orm/entityframeworkcore/efcore/数据库迁移命令)

## 4. 迁移脚本生成

### 4.1 生成 SQL 脚本

在生产环境中，建议通过生成 SQL 脚本来部署迁移，而不是直接执行 `database update` 命令，这样可以审核 SQL 脚本的安全性和正确性。

```bash
# 生成从空白数据库到最新迁移的所有 SQL 脚本
dotnet ef migrations script --output migrations.sql

# 生成从指定迁移到最新迁移的 SQL 脚本
dotnet ef migrations script InitialCreate AddProductDescription --output update.sql

# 生成幂等性脚本（可以重复执行，不会报错）
dotnet ef migrations script --idempotent --output migrations.sql
```

幂等性脚本会检查迁移是否已经应用，避免重复执行导致错误，推荐在生产环境使用。

### 4.2 脚本示例

生成的 SQL 脚本类似这样：

```sql
IF OBJECT_ID(N'[__EFMigrationsHistory]') IS NULL
BEGIN
    CREATE TABLE [__EFMigrationsHistory] (
        [MigrationId] nvarchar(150) NOT NULL,
        [ProductVersion] nvarchar(32) NOT NULL,
        CONSTRAINT [PK___EFMigrationsHistory] PRIMARY KEY ([MigrationId])
    );
END;
GO

BEGIN TRANSACTION;
GO

CREATE TABLE [Products] (
    [Id] int NOT NULL IDENTITY,
    [Name] nvarchar(max) NOT NULL,
    [Price] decimal(18,2) NOT NULL,
    CONSTRAINT [PK_Products] PRIMARY KEY ([Id])
);
GO

INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
VALUES (N'20240101120000_InitialCreate', N'8.0.0');
GO

COMMIT;
GO
```

> `__EFMigrationsHistory` 表是 EF Core 用来跟踪迁移应用状态的系统表，不要手动修改。

## 5. 生产环境部署最佳实践

### 5.1 推荐的部署流程

1. **开发环境**：开发人员在本地创建迁移，提交到代码仓库
2. **测试环境**：CI 自动生成 SQL 脚本，应用到测试环境，运行测试验证
3. **生产环境**：审核 SQL 脚本，手动执行或通过自动化工具部署

### 5.2 部署方式

#### 方式1：SQL 脚本部署（推荐）

- 生成幂等性 SQL 脚本
- 审核脚本内容，确认没有破坏性操作
- 在生产数据库执行脚本
- 优点：安全、可控，可以回滚
- 缺点：需要手动干预

#### 方式2：命令行部署

在生产环境执行 `dotnet ef database update` 命令：

- 优点：简单方便
- 缺点：不够安全，需要生产环境安装 SDK 和工具

#### 方式3：应用启动时自动迁移

在应用启动时自动应用迁移：

```csharp
// Program.cs
var app = builder.Build();

// 自动应用迁移（谨慎使用在生产环境）
using (var scope = app.Services.CreateScope())
{
    var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    // 自动应用所有未应用的迁移
    await dbContext.Database.MigrateAsync();
}
```

> **注意**：这种方式在多实例部署时可能会有并发问题，并且如果迁移出错会导致应用无法启动，生产环境谨慎使用。
> 详细使用方法请参考 [数据库迁移](/dotnet/orm/entityframeworkcore/efcore/数据库迁移) 中的自动迁移部分。

### 5.3 生产环境注意事项

1. **永远备份数据库**：在执行迁移前一定要备份数据库
2. **先在测试环境验证**：确保迁移在测试环境运行正常后再应用到生产
3. **避免破坏性变更**：不要做删除表、删除列等破坏性操作，如果必须做，先确认数据已经备份
4. **大表变更要小心**：对于数据量很大的表，添加列、修改列等操作可能会锁表很长时间，影响业务
5. **分阶段部署**：对于复杂的变更，可以分多次迁移完成，避免一次性变更太大
6. **监控迁移执行时间**：对于大表的迁移，要预估执行时间，避免影响业务

## 6. 高级用法

### 6.1 自定义迁移操作

除了 EF Core 自动生成的迁移操作，你还可以手动添加自定义操作，比如插入种子数据：

```csharp
public partial class AddSeedData : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // 插入种子数据
        migrationBuilder.InsertData(
            table: "Categories",
            columns: new[] { "Id", "Name" },
            values: new object[,]
            {
                { 1, "手机" },
                { 2, "电脑" },
                { 3, "配件" }
            });
        
        // 执行自定义 SQL
        migrationBuilder.Sql("CREATE INDEX IX_Products_Name ON Products (Name)");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // 删除种子数据
        migrationBuilder.DeleteData(
            table: "Categories",
            keyColumn: "Id",
            keyValues: new object[] { 1, 2, 3 });
    }
}
```

### 6.2 多 DbContext 支持

如果项目中有多个 DbContext，需要在命令中指定 DbContext 名称：

```bash
# 指定 DbContext 创建迁移
dotnet ef migrations add InitialCreate --context AppDbContext

# 指定 DbContext 应用迁移
dotnet ef database update --context AppDbContext
```

### 6.3 迁移项目分离

可以将迁移文件放在单独的项目中，避免和业务代码混在一起：

```bash
# 指定迁移项目
dotnet ef migrations add InitialCreate --project ../EFCoreDemo.Migrations --startup-project ./EFCoreDemo
```

### 6.4 忽略表迁移

如果有些表不是 EF Core 管理的，可以忽略这些表，避免迁移时删除它们：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<LegacyTable>().ToTable("LegacyTable", t => t.ExcludeFromMigrations());
}
```

## 7. 常见问题和解决方案

### 7.1 迁移冲突

多人开发时可能会出现迁移冲突，两个人同时创建了迁移，导致迁移编号重复。

**解决方案：**

1. 先回滚自己的本地迁移
2. 拉取最新代码
3. 重新创建迁移
4. 确保迁移的顺序是正确的

### 7.2 模型快照冲突

多人修改同一部分模型时，可能会导致 `ModelSnapshot.cs` 文件冲突。

**解决方案：**

1. 保留对方的快照版本
2. 删除自己的迁移
3. 重新创建迁移
4. 不要手动修改快照文件

### 7.3 迁移执行失败

迁移执行失败时，数据库可能处于不一致的状态。

**解决方案：**

1. 查看错误信息，定位失败原因
2. 如果是 SQL 执行错误，手动修复数据库
3. 回滚到上一个成功的迁移
4. 修复迁移代码后重新执行

### 7.4 生产环境数据迁移

迁移时需要处理现有数据，比如添加新字段后需要填充默认值。

**解决方案：**

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    // 添加可空字段
    migrationBuilder.AddColumn<string>("Description", "Products", nullable: true);
    
    // 填充默认值
    migrationBuilder.Sql("UPDATE Products SET Description = '默认描述' WHERE Description IS NULL");
    
    // 修改字段为必填
    migrationBuilder.AlterColumn<string>("Description", "Products", nullable: false);
}
```

## 8. 迁移命令速查表

| 命令 | 作用 |
|------|------|
| `dotnet ef migrations add <名称>` | 创建新的迁移 |
| `dotnet ef database update` | 应用所有未应用的迁移 |
| `dotnet ef database update <迁移名称>` | 回滚到指定迁移 |
| `dotnet ef migrations list` | 列出所有迁移 |
| `dotnet ef migrations remove` | 删除最后一个未应用的迁移 |
| `dotnet ef migrations script` | 生成 SQL 脚本 |
| `dotnet ef dbcontext info` | 查看 DbContext 信息 |

## 下一步学习

- 学习在 ASP.NET Core 中使用 EF Core：[在 ASP.NET Core 中集成 EFCore](/dotnet/orm/entityframeworkcore/aspnetcore-integration)
- 掌握 EF Core 性能优化：[EFCore 性能优化指南](/dotnet/orm/entityframeworkcore/performance-optimization)
- 学习 EF Core 高级配置：[EFCore 配置指南](/dotnet/orm/entityframeworkcore/configuration-guide)
