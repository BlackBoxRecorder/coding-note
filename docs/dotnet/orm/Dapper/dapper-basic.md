---
title: Dapper
slug: dotnet/orm/dapper
draft: false
---

Dapper 是一个轻量级、高性能的 .NET 对象关系映射（ORM）库，由 Stack Overflow 团队开发。它通过扩展 IDbConnection 接口，提供简单 API 将 SQL 查询结果自动映射到 C# 对象，支持强类型查询、多结果集、事务及存储过程。相比 Entity Framework 等重型 ORM，Dapper 几乎无性能损耗，接近原生 ADO.NET 速度，适合对性能敏感或需精细控制 SQL 的场景。其核心优势在于简洁、快速和灵活，广泛用于微服务和高并发应用中。

> [!note] 官方教程
> <https://www.learndapper.com/>
>
## 连接数据库

在C#中使用 Dapper ，需要安装 Dapper nuget 包。Dapper 不包含数据库驱动，除了安装 Dapper，你还需要一个对应的数据库驱动包。Dapper 支持常见的数据库：

| 数据库        | nuget包                                                                              |
| ---------- | ----------------------------------------------------------------------------------- |
| SQL Server | [Microsoft.Data.SqlClient](https://www.nuget.org/packages/Microsoft.Data.SqlClient) |
| SQLite     | [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite)       |
| MySql      | [MySqlConnector](https://www.nuget.org/packages/MySqlConnector)                     |
| PostgreSQL | [Npgsql](https://www.nuget.org/packages/Npgsql)                                     |
连接不同数据库的代码示例：

1. SQL Server

```csharp
var connectionString = "Server=localhost;Initial Catalog=DapperDB;Integrated Security=true;TrustServerCertificate=True";
using (var connection = new SqlConnection(connectionString)) 
{      
    var sql = "SELECT * FROM Books WHERE Author = @authorName";     
    var books = connection.Query<Book>(sql, new { authorName = "John Smith"}).ToList(); 
}
```

1. SQLite

```csharp
SQLitePCL.Batteries.Init(); // 需要先初始化

var connectionString = "Data Source=D:\\DapperDB.db;";
using (var connection = new SqliteConnection(connectionString))
{
    var sql = "SELECT * FROM Authors LIMIT 1;";  
    var author = connection.QueryFirst<Author>(sql).
}
```

1. MySql

```csharp
var connectionString = "Server=localhost;database=DapperDB;Uid=root;Pwd=;Charset=utf8;Port=3307;SslMode=none";

using (var connection = new MySqlConnection(connectionString))
{
    var sql = "SELECT * FROM Authors";     
    List<Author> authors = connection.Query<Author>(sql).ToList();
}
```

1. PostgreSQL

```csharp
var connectionString = "Server=127.0.0.1;Port=5432;Database=DapperDB;User Id=postgres;Password=z;";

using (var connection = new NpgsqlConnection(connectionString))
{ 
    var sql = "SELECT * FROM Authors"; 
    List<Author> authors = connection.Query<Author>(sql).ToList();
}
```

> [!note] 建议
> 数据库链接字符串可在此网站查找：<https://www.connectionstrings.com/>

## 创建表

```csharp
SQLitePCL.Batteries.Init();
var connStr = "Data Source=test.db";
{
    using var conn = new SqliteConnection(connStr);

    string sql = """
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                age INTEGER NOT NULL,
                created_at DATETIME NOT NULL
            );
        """;

    conn.Execute(sql);
}

```

## 查询数据

定义实体类如下：

```csharp
public class User
{
    public long Id { get; set; }
    public string Name { get; set; } = "";
    public int Age { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

> 列名默认大小写不敏感，`created_at` 可映射 `CreatedAt` 。

### 查询单行

查询单行有以下方法：

|Method|Description|Exception|
|---|---|---|
|`QuerySingle`|Use when only one row is expected to be returned. Returns a `dynamic` type|`InvalidOperationException`, when the query returns zero or more than one element|
|`QuerySingle<T>`|Use when only one row is expected to be returned. Returns an instance of the type specified by the `T` type parameter|`InvalidOperationException`, when the query returns zero or more than one element|
|`QuerySingleOrDefault`|Use when zero or one row is expected to be returned. Returns a `dynamic` type or `null`|`InvalidOperationException`, when the query returns more than one element|
|`QuerySingleOrDefault<T>`|Use when zero or one row is expected to be returned. Returns an instance of the type specified by the `T` type parameter or `null`|`InvalidOperationException`, when the query returns more than one element|
|`QueryFirst`|Returns the first row as a `dynamic` type|`InvalidOperationException`, when the query returns zero elements|
|`QueryFirst<T>`|Returns the first row as an instance of the type specified by the `T` type parameter|`InvalidOperationException`, when the query returns zero elements|
|`QueryFirstOrDefault`|Returns the first row as a `dynamic` type or `null` if no results are returned||
|`QueryFirstOrDefault<T>`|Returns the first row as an instance of the type specified by the `T` type parameter or `null` if no results are returned||

```csharp
using (var connection = new SqlConnection(connectionString))
{
    var sql = "SELECT * FROM User WHERE Id = @Id;";
    var user = connection.QuerySingle<User>(sql, new { Id = 1 });
}
```

### 查询多行

Querying Multiple Rows With Dapper

| Method          | Description                                                                     |
| --------------- | ------------------------------------------------------------------------------- |
| `Query`         | Returns an enumerable of `dynamic` types                                        |
| `Query<T>`      | Returns an enumerable of the type specified by the `T` parameter                |
| `QueryAsync`    | Returns an enumerable of `dynamic` types asynchronously                         |
| `QueryAsync<T>` | Returns an enumerable of the type specified by the `T` parameter asynchronously |

```csharp
using (var connection = new SqlConnection(connectionString))
{
    var sql = "SELECT * FROM User";
    var users = await connection.QueryAsync<User>(sql);
 
    foreach(var user in users)
    {
        Console.WriteLine($"{user.Id} {user.Name}");
    }
}
```

### 查询指定列

只需要在SQL中指定要查询的列，自动映射到类对象：

```csharp
using (var connection = new SqlConnection(connectionString))
{
    var sql = "SELECT Name FROM User WHERE Id = @Id;";
    var users = connection.Query<Product>(sql, new { Id = 1 });
 
    foreach (var user in users)
    {
        Console.WriteLine($"{user.Name}"); // 其他列值为空
    }
}
```

## 插入数据

```csharp
// 1. We will create a connection
using (var connection = new SqlConnection(connectionString))
{
 // 2. We will create an `INSERT` sql statement
 var sql = "INSERT INTO Customers (Name, Email) VALUES (@Name, @Email)";
 // 3. Call the `Execute` method
 {
  // 3a. The first time, we will pass parameters values with a list of anonymous objects
  var anonymousCustomers = new List<object>() {
   new { Name = "ZZZ Projects", Email = "zzzprojects@example.com" },
   new { Name = "Anonymous Object 2", Email = "anonymousobject2@example.com" },
   new { Name = "Anonymous Object 3", Email = "anonymousobject2@example.com" },
  };
  var rowsAffected = connection.Execute(sql, anonymousCustomers);
  Console.WriteLine($"{rowsAffected} row(s) inserted.");
 }
 {
  // 3b. The second time, we will pass parameters values by providing a list of customers
  var customers = new List<Customer>()
  {
   new Customer() { Name = "Learn Dapper", Email = "learndapper@example.com" },
   new Customer() { Name = "Entity 2", Email = "entity2@example.com" },
   new Customer() { Name = "Entity 3", Email = "entity3@example.com" }
  };
  var rowsAffected = connection.Execute(sql, customers);
  Console.WriteLine($"{rowsAffected} row(s) inserted.");
 }
 var insertedCustomers = connection.Query<Customer>("SELECT * FROM Customers").ToList();
```

## 删除数据

```csharp
var sql = "DELETE FROM Categories WHERE CategoryName = 'New Category'";
using (var connection = new SqlConnection(connectionString))
{
    var affectedRows =  connection.Execute(sql);
 
    Console.WriteLine($"Affected Rows: {affectedRows}");
}
```

## 更新数据

```csharp

```

## 查询参数

## 使用事务

```csharp
using (var connection = new SqlConnection(connectionString))
{
    connection.Open();
    using (var transaction = connection.BeginTransaction())
    {
        try
        {
            // 执行多个数据库操作
            connection.Execute("UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 1", transaction: transaction);
            connection.Execute("UPDATE Accounts SET Balance = Balance + 100 WHERE Id = 2", transaction: transaction);
            
            // 如果所有操作都成功，提交事务
            transaction.Commit();
        }
        catch (Exception)
        {
            // 如果发生任何错误，回滚事务
            transaction.Rollback();
            throw;
        }
    }
}

```

## 封装 Dapper 工具类

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using System.Linq;
using System.Threading.Tasks;
using Dapper;

public class DapperHelper
{
    private readonly string _connectionString;

    public DapperHelper(string connectionString)
    {
        _connectionString = connectionString ?? throw new ArgumentNullException(nameof(connectionString));
    }

    /// <summary>
    /// 获取一个已经打开的数据库连接。
    /// </summary>
    /// <returns>已打开的 IDbConnection 实例。</returns>
    private IDbConnection GetOpenConnection()
    {
        var connection = new SqlConnection(_connectionString);
        connection.Open();
        return connection;
    }

    #region Synchronous Methods

    /// <summary>
    /// 执行查询，并返回结果集中的第一个元素；如果序列不包含任何元素，则返回默认值。
    /// </summary>
    /// <typeparam name="T">返回的元素类型。</typeparam>
    /// <param name="sql">要执行的SQL查询语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>查询结果的第一个元素，或默认值。</returns>
    public T QuerySingleOrDefault<T>(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL query cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            return db.QuerySingleOrDefault<T>(sql, parameters);
        }
    }

    /// <summary>
    /// 执行查询，并返回结果集作为List集合。
    /// </summary>
    /// <typeparam name="T">返回的集合元素类型。</typeparam>
    /// <param name="sql">要执行的SQL查询语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>包含查询结果的List集合。</returns>
    public List<T> QueryList<T>(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL query cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            return db.Query<T>(sql, parameters).ToList();
        }
    }

    /// <summary>
    /// 执行一个非查询SQL语句（如INSERT, UPDATE, DELETE），并返回受影响的行数。
    /// </summary>
    /// <param name="sql">要执行的非查询SQL语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>受影响的行数。</returns>
    public int ExecuteNonQuery(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL command cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            return db.Execute(sql, parameters);
        }
    }

    #endregion

    #region Asynchronous Methods

    /// <summary>
    /// 异步执行查询，并返回结果集中的第一个元素；如果序列不包含任何元素，则返回默认值。
    /// </summary>
    /// <typeparam name="T">返回的元素类型。</typeparam>
    /// <param name="sql">要执行的SQL查询语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>一个包含查询结果的第一个元素，或默认值的Task。</returns>
    public async Task<T> QuerySingleOrDefaultAsync<T>(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL query cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            return await db.QuerySingleOrDefaultAsync<T>(sql, parameters);
        }
    }

    /// <summary>
    /// 异步执行查询，并返回结果集作为List集合。
    /// </summary>
    /// <typeparam name="T">返回的集合元素类型。</typeparam>
    /// <param name="sql">要执行的SQL查询语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>一个包含查询结果的List集合的Task。</returns>
    public async Task<List<T>> QueryListAsync<T>(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL query cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            var result = await db.QueryAsync<T>(sql, parameters);
            return result.ToList();
        }
    }

    /// <summary>
    /// 异步执行一个非查询SQL语句（如INSERT, UPDATE, DELETE），并返回受影响的行数。
    /// </summary>
    /// <param name="sql">要执行的非查询SQL语句。</param>
    /// <param name="parameters">SQL语句的参数。</param>
    /// <returns>一个包含受影响行数的Task。</returns>
    public async Task<int> ExecuteNonQueryAsync(string sql, object parameters = null)
    {
        if (string.IsNullOrWhiteSpace(sql))
            throw new ArgumentException("SQL command cannot be null or empty.", nameof(sql));

        using (IDbConnection db = GetOpenConnection())
        {
            return await db.ExecuteAsync(sql, parameters);
        }
    }

    #endregion
}

```
