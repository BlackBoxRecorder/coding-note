---
title: "RESTful API 设计最佳实践"
description: "ASP.NET Core RESTful API 设计最佳实践，包括资源命名、HTTP 方法语义、HATEOAS。"
slug: "dotnet/webapi/asp.net-core/restful-api-best-practices"
draft: false
---

# RESTful API 设计最佳实践

RESTful API是目前最流行的API设计风格，具有结构清晰、符合HTTP语义、易用性好、扩展性强等优点。良好的API设计可以大幅提升前后端协作效率，降低维护成本，提升开发者体验。本文将介绍RESTful API的设计原则和最佳实践，结合ASP.NET Core给出实现示例。

## 1. RESTful 基础概念

### 1.1 什么是REST

REST (Representational State Transfer) 是一种软件架构风格，由Roy Fielding在2000年的博士论文中提出，核心是**面向资源**，所有操作都是对资源的增删改查，利用HTTP协议的原生特性来描述操作。

### 1.2 REST核心原则

- **客户端-服务端分离**：客户端和服务端独立演化，通过API交互
- **无状态**：每个请求包含所有必要信息，服务端不保存客户端会话状态
- **可缓存**：响应可以被缓存，提升性能
- **统一接口**：接口设计统一规范，降低耦合
- **分层系统**：系统可以分层部署，客户端不需要知道具体调用的是哪一层
- **按需代码（可选）**：服务端可以返回可执行代码给客户端执行

### 1.3 RESTful API的优势

- **简单易懂**：符合HTTP语义，开发者看到URL和方法就能猜到功能
- **扩展性好**：资源导向的设计方便扩展新功能
- **生态完善**：各种工具（Swagger、Postman）和框架都支持RESTful
- **前后端解耦**：前后端只需要约定API即可并行开发
- **跨语言兼容**：基于HTTP协议，任何语言都可以调用

## 2. 资源与URL设计

REST的核心是**资源**，所有的API都是对资源的操作，URL是资源的唯一标识。

### 2.1 资源命名规范

✅ **正确做法**：

- 使用**名词复数**表示资源集合，比如`/products`、`/users`、`/orders`
- 使用`/资源/{id}`表示单个资源，比如`/products/1`表示ID为1的产品
- 层级结构表示资源的从属关系，比如`/users/1/orders`表示用户1的所有订单
- 全部小写，单词之间用连字符`-`分隔，不要用驼峰或下划线，比如`/product-categories`（正确），`/productCategories`（错误）
- URL尽量简短，避免过长的嵌套层级，最多3-4层为宜

❌ **错误做法**：

- 用动词表示操作，比如`/getProducts`、`/createUser`、`/deleteOrder`
- 使用单数名词，比如`/product`、`/user`
- 混合大小写，比如`/ProductList`、`/getUserInfo`
- 使用下划线分隔，比如`/product_categories`
- 包含文件扩展名，比如`/products.json`、`/api.php`

### 2.2 URL设计示例

| 接口功能 | 正确URL | 错误URL |
|----------|---------|---------|
| 获取产品列表 | `GET /products` | `GET /getAllProducts`、`GET /product/list` |
| 获取单个产品 | `GET /products/1` | `GET /getProduct?id=1`、`POST /products/get` |
| 创建产品 | `POST /products` | `GET /products/create`、`POST /createProduct` |
| 更新产品 | `PUT /products/1` | `POST /products/update/1`、`GET /updateProduct?id=1` |
| 删除产品 | `DELETE /products/1` | `GET /products/delete/1`、`POST /deleteProduct` |
| 获取产品的评论 | `GET /products/1/reviews` | `GET /getProductReviews?productId=1` |
| 获取用户的订单 | `GET /users/1/orders` | `GET /getUserOrders?userId=1` |

### 2.3 非CRUD操作的处理

有些操作不是标准的增删改查，可以有两种处理方式：

1. 将操作转化为资源的属性更新，比如“激活用户”可以设计为`PUT /users/1/active`或者`PATCH /users/1`，请求体`{"active": true}`
2. 对于特殊的操作，可以在路径最后加动词，比如`POST /products/1/like`（点赞产品）、`POST /orders/1/cancel`（取消订单），尽量控制这种用法，不要滥用

## 3. HTTP 方法的正确使用

HTTP方法对应资源的CRUD操作，严格遵守方法的语义：

| 方法 | 语义 | 是否幂等 | 是否安全 | 使用场景 |
|------|------|----------|----------|----------|
| **GET** | 查询资源 | ✅ 是 | ✅ 是 | 获取单个或多个资源 |
| **POST** | 创建资源 | ❌ 否 | ❌ 否 | 新建资源、提交表单、复杂查询 |
| **PUT** | 全量更新资源 | ✅ 是 | ❌ 否 | 整体更新已有资源，需要提交完整的资源信息 |
| **PATCH** | 部分更新资源 | ✅ 是 | ❌ 否 | 只更新资源的部分字段，不需要提交完整信息 |
| **DELETE** | 删除资源 | ✅ 是 | ❌ 否 | 删除单个资源 |
| **OPTIONS** | 获取资源支持的方法 | ✅ 是 | ✅ 是 | 跨域预检、查询接口支持的操作 |
| **HEAD** | 获取资源响应头 | ✅ 是 | ✅ 是 | 检查资源是否存在、获取元数据 |

### 3.1 方法使用规范

- **GET**：不要用GET来做修改操作，GET请求应该是安全的，不会改变资源状态
- **POST**：不建议用POST来做更新、删除操作，POST应该只用于创建资源
- **PUT vs PATCH**：全量更新用PUT，部分更新用PATCH，PUT需要提交完整的资源对象，PATCH只需要提交要修改的字段
- **幂等性**：PUT、DELETE、GET是幂等的，调用多次和一次的效果是一样的，POST不是幂等的，多次调用会创建多个资源

### 3.2 ASP.NET Core 示例

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class ProductsController : ControllerBase
{
    /// <summary>
    /// 获取产品列表
    /// </summary>
    [HttpGet]
    public async Task<IActionResult> GetList([FromQuery] ProductQuery query)
    {
        var products = await _productService.GetListAsync(query);
        return Ok(products);
    }

    /// <summary>
    /// 获取单个产品
    /// </summary>
    [HttpGet("{id:int}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product == null) return NotFound();
        return Ok(product);
    }

    /// <summary>
    /// 创建产品
    /// </summary>
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateProductDto dto)
    {
        var product = await _productService.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    /// <summary>
    /// 全量更新产品
    /// </summary>
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateProductDto dto)
    {
        if (id != dto.Id) return BadRequest();
        await _productService.UpdateAsync(dto);
        return NoContent();
    }

    /// <summary>
    /// 部分更新产品
    /// </summary>
    [HttpPatch("{id:int}")]
    public async Task<IActionResult> Patch(int id, [FromBody] JsonPatchDocument<UpdateProductDto> patchDoc)
    {
        var dto = await _productService.GetDtoByIdAsync(id);
        patchDoc.ApplyTo(dto, ModelState);
        if (!TryValidateModel(dto)) return ValidationProblem(ModelState);
        
        await _productService.UpdateAsync(dto);
        return NoContent();
    }

    /// <summary>
    /// 删除产品
    /// </summary>
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _productService.DeleteAsync(id);
        return NoContent();
    }
}
```

## 4. HTTP 状态码规范

使用标准的HTTP状态码表示请求结果，不要自定义状态码或者所有请求都返回200。

### 4.1 常用状态码分类

| 分类 | 含义 | 常用状态码 |
|------|------|------------|
| **2xx 成功** | 请求正常处理完成 | 200 OK、201 Created、204 No Content |
| **3xx 重定向** | 需要进一步操作完成请求 | 301 Moved Permanently、302 Found、304 Not Modified |
| **4xx 客户端错误** | 客户端请求有问题 | 400 Bad Request、401 Unauthorized、403 Forbidden、404 Not Found、405 Method Not Allowed、409 Conflict、429 Too Many Requests |
| **5xx 服务端错误** | 服务端处理出错 | 500 Internal Server Error、501 Not Implemented、502 Bad Gateway、503 Service Unavailable |

### 4.2 状态码使用场景

✅ **正确用法**：

- **200 OK**：GET/PUT/PATCH请求成功，返回响应体
- **201 Created**：POST请求创建资源成功，响应头包含Location指向新资源地址
- **204 No Content**：PUT/PATCH/DELETE请求成功，不需要返回响应体
- **400 Bad Request**：请求参数错误、验证失败、格式错误等客户端错误
- **401 Unauthorized**：未认证，需要登录
- **403 Forbidden**：已认证但没有权限访问
- **404 Not Found**：请求的资源不存在
- **409 Conflict**：资源冲突，比如创建重复资源、并发更新冲突
- **429 Too Many Requests**：请求超过限流阈值
- **500 Internal Server Error**：服务端内部错误，非客户端问题

❌ **错误用法**：

- 所有接口都返回200，用响应体内的code字段表示错误状态
- 验证失败返回500错误
- 没有权限返回404而不是403
- 资源创建成功返回200而不是201
- 删除成功返回200而不是204

## 5. 请求与响应规范

### 5.1 请求参数设计

- **路径参数**：用于必选的资源标识，比如`/products/{id}`中的id，参数名有意义，使用合适的约束`{id:int}`
- **查询参数**：用于可选参数、过滤、分页、排序、搜索等，比如`/products?page=1&pageSize=20&keyword=phone&sortBy=price&isAsc=false`
- **请求体**：用于提交复杂数据，创建、更新资源时使用，不要用GET请求携带请求体
- **参数命名**：统一使用驼峰命名（camelCase），符合JSON规范，不要用下划线或者帕斯卡命名

### 5.2 分页、排序、过滤规范

统一查询参数命名：

```
GET /products
  ?page=1            # 页码，从1开始
  &pageSize=20       # 每页条数，默认20，最大100
  &keyword=phone     # 搜索关键词
  &categoryId=1      # 过滤条件：分类ID
  &minPrice=100      # 过滤条件：最低价格
  &maxPrice=1000     # 过滤条件：最高价格
  &sortBy=price      # 排序字段
  &isAsc=false       # 是否升序，默认false降序
```

分页响应格式：

```json
{
  "items": [/* 产品列表 */],
  "total": 100,
  "page": 1,
  "pageSize": 20,
  "totalPages": 5,
  "hasNext": true,
  "hasPrev": false
}
```

### 5.3 响应格式规范

- 统一使用JSON格式，UTF-8编码，响应头`Content-Type: application/json; charset=utf-8`
- 字段命名使用驼峰命名（camelCase），不要用下划线或者帕斯卡命名
- 日期时间使用ISO 8601格式，比如`2024-01-01T12:00:00+08:00`，统一用UTC时间或者明确时区
- 金额使用分作为单位的整数，或者用字符串表示，避免浮点数精度问题
- 空字段明确返回`null`或者空数组`[]`，不要省略字段或者返回""表示null
- 布尔值用true/false，不要用1/0或者"true"/"false"字符串

✅ **正确响应示例**：

```json
{
  "id": 1,
  "name": "iPhone 15",
  "price": 599900, // 单位：分
  "stock": 100,
  "isOnSale": true,
  "description": null,
  "tags": ["手机", "苹果"],
  "createdAt": "2024-01-01T12:00:00Z"
}
```

❌ **错误响应示例**：

```json
{
  "Id": 1, // 帕斯卡命名
  "product_name": "iPhone 15", // 下划线命名
  "price": 5999.00, // 浮点数金额，有精度问题
  "stock": "100", // 数字用字符串
  "isOnSale": 1, // 布尔值用数字
  "description": "", // 空值用空字符串而不是null
  "tags": "", // 空数组用空字符串
  "createdAt": "2024年1月1日" // 自定义时间格式
}
```

## 6. 错误响应规范

统一错误响应格式，方便客户端统一处理，推荐使用RFC 7807标准的ProblemDetails格式：

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "参数验证失败",
  "status": 400,
  "detail": "产品名称不能为空",
  "instance": "/api/v1/products",
  "requestId": "0HMSG71J9VQ4N",
  "timestamp": 1704067200,
  "errors": {
    "Name": ["产品名称不能为空", "产品名称长度不能超过100"]
  }
}
```

### 6.1 错误响应最佳实践

- 错误信息要友好，不要返回技术细节（比如堆栈、数据库错误信息）给客户端
- 开发环境可以返回详细错误信息方便调试，生产环境隐藏
- 错误码设计要分层，比如400开头是参数错误，401是认证错误，500是服务端错误
- 提供足够的错误信息，告诉客户端哪里错了，怎么修正，比如参数验证错误要说明哪个字段错了，错误原因
- 不要把错误信息直接返回给最终用户，客户端根据错误码显示对应的友好提示

### 6.2 ASP.NET Core 配置统一错误响应

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        // 添加请求ID和时间戳
        context.ProblemDetails.Extensions["requestId"] = context.HttpContext.TraceIdentifier;
        context.ProblemDetails.Extensions["timestamp"] = DateTimeOffset.Now.ToUnixTimeSeconds();
        
        // 开发环境添加堆栈信息
        if (context.HttpContext.RequestServices.GetRequiredService<IWebHostEnvironment>().IsDevelopment()
            && context.Exception != null)
        {
            context.ProblemDetails.Extensions["stackTrace"] = context.Exception.StackTrace;
        }
    };
});

// 中间件配置
var app = builder.Build();

app.UseExceptionHandler();
app.UseStatusCodePages();
```

## 7. 版本控制与兼容性

### 7.1 版本设计

- API从第一个版本开始就带上版本号，比如`/api/v1/products`
- 不兼容的升级发布新版本v2，v1和v2并行运行一段时间，逐步下线v1
- 小版本升级保持向下兼容，不要修改原有字段的含义和类型

### 7.2 兼容性处理

- 新增字段不要影响老客户端，老客户端可以忽略新字段
- 不要删除现有字段，废弃字段先标记为deprecated，等所有客户端升级后再删除
- 字段类型不要修改，比如原来的price是整数，不要改成字符串
- 接口返回不要少字段，即使字段为空也要返回null或者默认值

## 8. 安全设计规范

- 所有非公开API都需要认证，使用JWT或者API Key认证
- 基于角色的权限控制，不同用户角色有不同的接口权限
- 所有用户输入都要做验证，防止SQL注入、XSS、CSRF等攻击
- 敏感数据（密码、密钥、身份证号等）不要明文返回，需要脱敏
- 所有API都使用HTTPS，不要用HTTP传输敏感数据
- 涉及修改的接口要有防重放机制，比如nonce+timestamp或者幂等Token
- 接口要做限流，防止恶意请求打垮服务
- 记录接口访问日志，包含用户ID、IP、请求参数、响应状态、耗时等信息，方便审计和排查问题

## 9. 文档与易用性

### 9.1 API文档规范

- 每个接口都要有清晰的功能描述
- 完整的参数说明：参数名、类型、是否必填、含义、示例值
- 完整的响应说明：每个字段的含义、示例值
- 所有可能的错误状态码和错误说明
- 完整的请求示例和响应示例
- 接口的权限要求说明
- 版本变更日志，说明每个版本的变化和升级指南

### 9.2 Swagger/OpenAPI配置

ASP.NET Core中配置Swagger生成规范的API文档：

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "WebAPI v1",
        Version = "v1",
        Description = "产品管理系统API文档"
    });
    
    // 添加JWT认证支持
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT授权",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });
    
    // 包含XML注释
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath, true);
});
```

### 9.3 接口设计易用性原则

- 保持设计一致性，相同功能的接口命名、参数格式、响应格式要统一
- 接口粒度要合适，不要太细导致前端需要调用很多接口，也不要太粗导致通用性差
- 尽量减少客户端的计算，需要的数据直接返回，不要让客户端自己组装
- 对于复杂的查询接口，提供丰富的过滤、排序、字段选择功能，比如`?fields=id,name,price`只返回需要的字段

## 10. 常见反模式与避坑

❌ **不要做这些事**：

1. **动词URL**：比如`/getProducts`、`/createOrder`，应该用名词+HTTP方法
2. **过度嵌套**：比如`/users/1/orders/2/items/3/details`，层级太深不好理解，尽量控制在3层以内
3. **返回HTML/纯文本**：API统一返回JSON，不要返回HTML页面或者纯文本
4. **状态码滥用**：所有错误都返回200，用自定义code表示错误，浪费HTTP状态码的语义
5. **忽略HTTP缓存**：GET接口合理设置Cache-Control，提升性能
6. **忽略幂等性**：POST接口做好防重，避免重复提交导致数据问题
7. **版本缺失**：没有版本控制，接口随便修改导致客户端出错
8. **参数命名不一致**：有的接口用userId，有的用user_id，有的用Uid，增加客户端理解成本
9. **过于复杂的查询参数**：一个接口有几十个参数，功能混乱，应该拆分接口
10. **返回敏感信息**：比如返回用户密码、密钥、身份证号、银行卡号等，需要脱敏

## 11. 完整设计示例

产品管理API设计示例：

| 功能 | 方法 | URL | 状态码 |
|------|------|-----|--------|
| 获取产品列表 | GET | `/api/v1/products?page=1&pageSize=20` | 200 |
| 获取单个产品 | GET | `/api/v1/products/1` | 200/404 |
| 创建产品 | POST | `/api/v1/products` | 201/400 |
| 全量更新产品 | PUT | `/api/v1/products/1` | 204/400/404 |
| 部分更新产品 | PATCH | `/api/v1/products/1` | 204/400/404 |
| 删除产品 | DELETE | `/api/v1/products/1` | 204/404 |
| 获取产品评论 | GET | `/api/v1/products/1/reviews` | 200 |
| 创建产品评论 | POST | `/api/v1/products/1/reviews` | 201/400 |
| 点赞产品 | POST | `/api/v1/products/1/like` | 200/404 |
| 取消点赞 | DELETE | `/api/v1/products/1/like` | 204/404 |

## 总结

好的API设计是团队协作的基础，需要团队共同遵守规范：

1. RESTful API核心是面向资源，用HTTP方法表示操作
2. URL设计清晰易懂，使用名词复数，层级分明
3. 正确使用HTTP状态码，符合HTTP语义
4. 统一请求响应格式，错误处理规范
5. 充分考虑兼容性和扩展性，方便后续迭代
6. 完善的API文档，降低沟通成本
7. 保持设计一致性，降低学习成本

API设计是技术也是艺术，好的API就像优雅的代码，用起来自然流畅，不需要额外的文档就能猜到怎么用。

下一篇我们将学习分布式缓存与IDistributedCache的使用，提升系统性能。
