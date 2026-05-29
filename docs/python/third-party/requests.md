---
title: requests 模块
description: Python requests 库使用指南，包括 HTTP 请求、会话管理、认证、异常处理等。
slug: python/third-party/requests
draft: false
---

`requests` 是 Python 中最常用的 HTTP 客户端库，用于发送各种 HTTP 请求（GET、POST、PUT、DELETE 等）。它简化了与 Web 服务的交互，支持会话保持、认证、超时设置、文件上传等功能。以下是其详细用法：

### 1. 安装与导入

```bash
pip install requests
```

```python
import requests
```

### 2. 发送基本请求

#### GET 请求

```python
response = requests.get('https://api.github.com/users/octocat')

# 获取响应内容
print(response.text)          # 文本形式
print(response.json())        # JSON 解析（自动转换为字典）
print(response.status_code)   # 状态码：200, 404 等
print(response.headers)       # 响应头
print(response.url)           # 请求的 URL
```

#### POST 请求

```python
data = {'key': 'value'}
response = requests.post('https://httpbin.org/post', data=data)

# 发送 JSON 数据
json_data = {'name': 'Alice', 'age': 30}
response = requests.post('https://httpbin.org/post', json=json_data)
```

### 3. 请求参数

#### 查询参数（URL 参数）

```python
# 方式一：直接在 URL 中拼接
response = requests.get('https://httpbin.org/get?key1=value1&key2=value2')

# 方式二：使用 params 参数
params = {'key1': 'value1', 'key2': ['value2', 'value3']}
response = requests.get('https://httpbin.org/get', params=params)
# 生成 URL: https://httpbin.org/get?key1=value1&key2=value2&key2=value3
```

#### 请求头

```python
headers = {
    'User-Agent': 'Mozilla/5.0',
    'Content-Type': 'application/json'
}
response = requests.get('https://httpbin.org/get', headers=headers)
```

### 4. 响应处理

#### 状态码检查

```python
response = requests.get('https://httpbin.org/status/404')

# 方式一：手动检查
if response.status_code == 200:
    print('成功')
else:
    print(f'错误: {response.status_code}')

# 方式二：自动抛出异常
response.raise_for_status()  # 状态码非 200 时抛出 HTTPError
```

#### 响应内容

```python
# 文本响应
text = response.text  # 自动解码（基于响应头的 charset）

# 二进制响应（如图片、文件）
with open('image.jpg', 'wb') as f:
    f.write(response.content)

# JSON 响应
data = response.json()  # 等价于 json.loads(response.text)
```

### 5. 高级特性

#### 会话保持（Cookie 管理）

```python
# 创建会话对象
session = requests.Session()

# 登录（保存 Cookie）
session.post('https://example.com/login', data={'user': 'admin', 'pass': '123'})

# 使用相同会话发送后续请求（自动携带 Cookie）
response = session.get('https://example.com/dashboard')
```

#### 文件上传

```python
# 上传单个文件
files = {'file': open('report.pdf', 'rb')}
response = requests.post('https://httpbin.org/post', files=files)

# 上传多个文件
files = [
    ('file', ('report1.pdf', open('report1.pdf', 'rb'))),
    ('file', ('report2.pdf', open('report2.pdf', 'rb')))
]
response = requests.post('https://httpbin.org/post', files=files)
```

#### 超时设置

```python
# 设置连接超时和读取超时（秒）
response = requests.get('https://httpbin.org/delay/5', timeout=(2, 5))
# 连接超时 2 秒，读取超时 5 秒
```

#### 认证

```python
# 基本认证
response = requests.get('https://api.github.com/user', auth=('user', 'pass'))

# OAuth2 认证（使用 requests-oauthlib 库）
from requests_oauthlib import OAuth2Session

client_id = 'your_client_id'
client_secret = 'your_client_secret'
token = {'access_token': 'your_token'}

oauth = OAuth2Session(client_id, token=token)
response = oauth.get('https://api.example.com/protected')
```

#### 代理设置

```python
proxies = {
    'http': 'http://proxy.example.com:8080',
    'https': 'http://proxy.example.com:8080'
}

response = requests.get('https://httpbin.org/get', proxies=proxies)
```

### 6. 异常处理

```python
try:
    # 网络错误（如 DNS 失败、连接拒绝）
    response = requests.get('https://non-existent-domain.com', timeout=5)
    
    # 超时错误
    response = requests.get('https://httpbin.org/delay/10', timeout=2)
    
    # 状态码错误
    response.raise_for_status()
    
except requests.exceptions.Timeout:
    print('请求超时')
except requests.exceptions.ConnectionError:
    print('连接错误')
except requests.exceptions.HTTPError as e:
    print(f'HTTP 错误: {e}')
except requests.exceptions.RequestException as e:
    print(f'其他错误: {e}')
```

### 7. 完整示例：爬取并解析网页

```python
import requests
from bs4 import BeautifulSoup  # 需要安装: pip install beautifulsoup4

url = 'https://news.ycombinator.com'
headers = {'User-Agent': 'Mozilla/5.0'}  # 模拟浏览器请求

try:
    # 发送请求
    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()  # 检查状态码
    
    # 解析 HTML
    soup = BeautifulSoup(response.text, 'html.parser')
    
    # 提取标题
    for item in soup.select('.titleline'):
        title = item.get_text(strip=True)
        link = item.a['href']
        print(f'{title}\n{link}\n{"-" * 50}')

except requests.exceptions.RequestException as e:
    print(f'请求出错: {e}')
```

### 8. 注意事项

1. **性能优化**：
   - 对于大量请求，使用 `Session` 对象复用连接。
   - 设置合理的超时时间，避免程序挂起。

2. **安全问题**：
   - 避免在代码中硬编码敏感信息（如 API 密钥）。
   - 使用环境变量或配置文件存储认证信息。

3. **HTTP 方法对应**：
   - `requests.get()`：获取资源
   - `requests.post()`：创建资源
   - `requests.put()`：更新资源
   - `requests.delete()`：删除资源
   - `requests.patch()`：部分更新资源

### 9. 进阶工具

- **异步请求**：使用 `aiohttp` 或 `requests-html`（基于 `asyncio`）。
- **流式响应**：处理大文件下载（使用 `stream=True` 参数）。
- **重试机制**：结合 `requests` 和 `tenacity` 库实现自动重试。

```python
# 流式下载示例
url = 'https://example.com/large-file.zip'
with requests.get(url, stream=True) as r:
    r.raise_for_status()
    with open('large-file.zip', 'wb') as f:
        for chunk in r.iter_content(chunk_size=8192):
            f.write(chunk)
```

`requests` 是 Python 网络编程的必备工具，掌握其用法能大幅提升开发效率。建议配合官方文档（<https://requests.readthedocs.io/）深入学习。>

## POST请求

在使用 `requests` 库发送 POST 请求时，`data` 和 `json` 参数的主要区别在于请求体的格式和处理方式：

### 1. **核心区别**

| 参数   | 请求体格式                          | Content-Type 头                     | 适用场景                  |
|--------|-------------------------------------|-------------------------------------|---------------------------|
| `data` | 字典、列表、元组 → 表单编码（form-encoded）<br>字符串 → 原始数据 | 默认 `application/x-www-form-urlencoded`<br>或手动指定 | 表单提交、非 JSON 数据    |
| `json` | 字典、列表 → JSON 字符串            | 自动设置为 `application/json`      | REST API、JSON 数据交互  |

### 2. **示例对比**

#### 使用 `data` 参数

```python
import requests

# 字典 → 表单编码
data = {'name': 'Alice', 'age': 30}
response = requests.post('https://httpbin.org/post', data=data)
# 请求体: name=Alice&age=30
# Content-Type: application/x-www-form-urlencoded

# 字符串 → 原始数据
data = 'raw text data'
response = requests.post('https://httpbin.org/post', data=data)
# 请求体: raw text data
# Content-Type: 无（需手动设置）
```

#### 使用 `json` 参数

```python
import requests

# 字典 → JSON 字符串
json_data = {'name': 'Bob', 'age': 25}
response = requests.post('https://httpbin.org/post', json=json_data)
# 请求体: {"name": "Bob", "age": 25}
# Content-Type: application/json

# 列表 → JSON 数组
response = requests.post('https://httpbin.org/post', json=[1, 2, 3])
# 请求体: [1, 2, 3]
```

### 3. **关键差异点**

#### 3.1 Content-Type 头

- **`data`**：默认使用 `application/x-www-form-urlencoded`，适合传统表单提交。
- **`json`**：自动设置为 `application/json`，适合现代 REST API。

#### 3.2 数据处理

- **`data`**：
  - 字典/列表：自动转换为表单编码字符串（如 `key1=value1&key2=value2`）。
  - 字符串：直接作为原始数据发送（需手动设置 `Content-Type`）。
- **`json`**：
  - 字典/列表：使用 `json.dumps()` 转换为 JSON 字符串。
  - 不支持直接发送字符串（会报错）。

#### 3.3 兼容性

- **`data`**：适合与要求表单编码的服务通信（如 HTML 表单提交）。
- **`json`**：适合与要求 JSON 格式的 API 通信（如大多数现代 Web API）。

### 4. **特殊场景**

#### 4.1 手动指定 JSON

若需自定义 `Content-Type` 或处理复杂 JSON，可以结合 `data` 和 `json.dumps()`：

```python
import json
import requests

data = json.dumps({'name': 'Charlie'})
headers = {'Content-Type': 'application/json; charset=utf-8'}
response = requests.post('https://httpbin.org/post', data=data, headers=headers)
```

#### 4.2 发送嵌套数据

- **`data`**：嵌套结构会被扁平化处理（如字典的字典会转换为 `key[subkey]=value`）。
- **`json`**：完整保留嵌套结构（推荐用于复杂数据）。

### 5. **选择建议**

- **使用 `json` 参数**：
  - 当 API 明确要求 `Content-Type: application/json`。
  - 发送复杂数据结构（如嵌套字典、列表）。
- **使用 `data` 参数**：
  - 与传统表单处理服务通信。
  - 发送非 JSON 格式数据（如 XML、原始文本）。

### 6. **常见错误案例**

#### 6.1 用 `data` 发送 JSON 但未设置 Content-Type

```python
# 错误方式：使用 data 但未设置 Content-Type
requests.post('https://api.example.com', data={'key': 'value'})
# 服务端可能无法正确解析 JSON

# 正确方式：使用 json 参数
requests.post('https://api.example.com', json={'key': 'value'})
```

#### 6.2 用 `json` 发送非字典/列表类型

```python
# 错误：json 参数只接受字典或列表
requests.post('https://api.example.com', json='not a dict')  # 报错

# 正确：使用 data 参数发送原始字符串
requests.post('https://api.example.com', data='raw data', headers={'Content-Type': 'text/plain'})
```

### 总结

| 场景                          | 推荐参数    | 示例代码                                                                 |
|-------------------------------|-------------|--------------------------------------------------------------------------|
| REST API（JSON 格式）         | `json`      | `requests.post(url, json={'key': 'value'})`                             |
| 表单提交（form-encoded）      | `data`      | `requests.post(url, data={'key': 'value'})`                             |
| 自定义格式（如 XML、文本）    | `data`      | `requests.post(url, data='<xml>...</xml>', headers={'Content-Type': 'application/xml'})` |

选择 `data` 还是 `json` 取决于服务端期望的请求格式，优先使用 `json` 处理现代 API。
