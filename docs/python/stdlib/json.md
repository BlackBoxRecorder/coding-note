---
title: json 模块
description: Python json 模块使用指南，包括序列化、反序列化、自定义编解码器等。
slug: python/stdlib/json
draft: false
---

在 Python 中，`json` 模块用于处理 JSON（JavaScript Object Notation）数据。JSON 是一种轻量级的数据交换格式，常用于 Web API 和配置文件。以下是 `json` 模块的详细用法：

### 1\. JSON 与 Python 数据类型的映射

JSON 支持以下基本数据类型，与 Python 的映射关系如下：

| JSON 类型 | Python 类型 |
| --- | --- |
| 对象（Object） | dict |
| 数组（Array） | list |
| 字符串（String） | str |
| 数字（Number） | int, float |
| 布尔值（Boolean） | True/False |
| 空值（null） | None |

### 2\. 序列化（Python → JSON）

使用 `json.dumps()` 或 `json.dump()` 将 Python 对象转换为 JSON 字符串。

#### `json.dumps(obj, indent=None, sort_keys=False)`

将 Python 对象转换为 JSON 字符串。

```python
import json

data = {
    "name": "Alice",
    "age": 30,
    "hobbies": ["reading", "swimming"],
    "is_student": False,
    "address": {
        "city": "New York",
        "zip": "10001"
    }
}

# 转换为 JSON 字符串
json_str = json.dumps(data)
print(json_str)
# 输出: {"name": "Alice", "age": 30, "hobbies": ["reading", "swimming"], "is_student": false, "address": {"city": "New York", "zip": "10001"}}

# 格式化输出（使用 indent 参数）
formatted_json = json.dumps(data, indent=2, sort_keys=True)
print(formatted_json)
# 输出:
# {
#   "address": {
#     "city": "New York",
#     "zip": "10001"
#   },
#   "age": 30,
#   "hobbies": [
#     "reading",
#     "swimming"
#   ],
#   "is_student": false,
#   "name": "Alice"
# }
```

#### `json.dump(obj, fp, indent=None)`

将 Python 对象写入文件。

```python
with open('data.json', 'w') as f:
    json.dump(data, f, indent=2)  # 写入格式化的 JSON 到文件
```

### 3\. 反序列化（JSON → Python）

使用 `json.loads()` 或 `json.load()` 将 JSON 字符串转换为 Python 对象。

#### `json.loads(json_str)`

从字符串解析 JSON。

```python
json_data = '{"name": "Bob", "age": 25, "is_student": true}'
python_obj = json.loads(json_data)
print(python_obj)
# 输出: {'name': 'Bob', 'age': 25, 'is_student': True}
```

#### `json.load(fp)`

从文件读取并解析 JSON。

```python
with open('data.json', 'r') as f:
    data_from_file = json.load(f)
    print(data_from_file)
```

### 4\. 处理特殊类型

#### 自定义对象序列化

默认情况下，`json` 模块无法直接序列化自定义对象。需要通过 `default` 参数指定转换函数。

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

# 定义转换函数
def person_to_dict(obj):
    if isinstance(obj, Person):
        return {"name": obj.name, "age": obj.age, "class": "Person"}
    return obj  # 其他类型使用默认处理

p = Person("Charlie", 35)
json_str = json.dumps(p, default=person_to_dict)
print(json_str)
# 输出: {"name": "Charlie", "age": 35, "class": "Person"}
```

#### 反序列化时自定义对象创建

通过 `object_hook` 参数实现。

```python
def dict_to_person(d):
    if 'class' in d and d['class'] == 'Person':
        return Person(d['name'], d['age'])
    return d

data = '{"name": "David", "age": 40, "class": "Person"}'
obj = json.loads(data, object_hook=dict_to_person)
print(type(obj))  # 输出: <class '__main__.Person'>
```

### 5\. 处理非标准 JSON 数据

#### 处理单引号字符串

JSON 要求使用双引号，单引号字符串需先转换：

```python
import json
from ast import literal_eval

single_quote_json = "{'name': 'Eve', 'age': 28}"
data = literal_eval(single_quote_json)  # 转换为 Python 对象
json_str = json.dumps(data)  # 转换为标准 JSON
```

#### 处理带注释的 JSON

标准 JSON 不支持注释，需先移除注释：

```python
import re

json_with_comments = '''
{
    "name": "Frank",  // 姓名
    "age": 32         // 年龄
}
'''

# 移除注释
cleaned_json = re.sub(r'//.*$', '', json_with_comments, flags=re.M)
data = json.loads(cleaned_json)
```

### 6\. 常见参数说明

- **序列化参数**：

  - `indent`：指定缩进空格数，用于美化输出。
  - `sort_keys`：是否按键排序，布尔值。
  - `ensure_ascii`：是否确保所有非 ASCII 字符被转义，默认 `True`。
  - `separators`：指定分隔符，如 `(',', ':')`。
- **反序列化参数**：

  - `object_hook`：自定义对象转换函数。
  - `parse_float`：自定义浮点数解析函数。

### 7\. 异常处理

JSON 解析可能抛出以下异常：

- `json.JSONDecodeError`：JSON 格式错误。
- `TypeError`：对象不可序列化。

```python
try:
    invalid_json = '{"name": "Grace", age: 30}'  # 缺少双引号
    data = json.loads(invalid_json)
except json.JSONDecodeError as e:
    print(f"解析错误: {e}")
```

### 8\. 与文件交互的完整示例

#### 写入 JSON 文件

```python
data = {
    "students": [
        {"name": "Hank", "score": 95},
        {"name": "Ivy", "score": 88}
    ]
}

with open('students.json', 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
```

#### 读取 JSON 文件

```python
with open('students.json', 'r', encoding='utf-8') as f:
    students = json.load(f)
    for s in students['students']:
        print(f"{s['name']}: {s['score']}")
```

### 总结

- **序列化**：`json.dumps()`（转字符串）和 `json.dump()`（写入文件）。
- **反序列化**：`json.loads()`（解析字符串）和 `json.load()`（读取文件）。
- **处理自定义对象**：使用 `default` 和 `object_hook` 参数。
- **注意事项**：JSON 严格要求双引号，不支持注释。

如果需要处理更复杂的场景（如嵌套对象、日期类型），可以结合自定义编码器/解码器或使用第三方库（如 `simplejson`、`orjson`）。
