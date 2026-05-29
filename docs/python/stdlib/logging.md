---
title: logging 模块
description: Python logging 模块使用指南，包括日志级别、处理器、格式化器、配置方式等。
slug: python/stdlib/logging
draft: false
---

### **一、logging 模块简介**

#### **1. 核心优势**

- **灵活性**：可自定义日志级别、格式、输出目标（控制台、文件、网络等）。
- **可扩展性**：支持多处理器（Handler）、过滤器（Filter）和日志轮转。
- **结构化日志**：通过格式字段（如时间、级别、文件名）生成标准化日志。
- **性能优化**：生产环境中比 `print` 更高效，支持条件日志记录。

#### **2. 核心组件**

| 组件         | 作用描述                                                                 |
|--------------|--------------------------------------------------------------------------|
| **Logger**   | 日志记录器，负责发送日志消息（通过 `getLogger(name)` 获取）。             |
| **Handler**  | 处理器，决定日志输出位置（如 `StreamHandler` 输出到控制台，`FileHandler` 输出到文件）。 |
| **Formatter**| 格式化器，定义日志输出格式（如时间、级别、消息内容）。                  |
| **Filter**   | 过滤器，精细控制日志是否被记录（如仅记录特定级别或模块的日志）。        |

### **二、基础用法**

#### **1. 快速入门流程**

1. **导入模块**：  

   ```python
   import logging
   ```

2. **配置基础日志**（通过 `basicConfig` 一次性配置）：  

```python
logging.basicConfig(
   level=logging.DEBUG,       # 设置日志级别（DEBUG/INFO/WARNING/ERROR/CRITICAL）
   format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",  # 日志格式
   datefmt="%Y-%m-%d %H:%M:%S",  # 时间格式
   filename="app.log"        # 输出到文件（默认输出到控制台）
)
```

1. **记录日志**：  

```python
logging.debug("调试信息")   # 开发阶段详细信息（级别最低）
logging.info("正常信息")    # 程序运行状态
logging.warning("警告信息")  # 潜在问题（默认级别）
logging.error("错误信息")   # 功能异常
logging.critical("严重错误") # 程序可能崩溃
```

#### **2. 日志级别**

| 级别        | 数值 | 用途说明                     |
|-------------|------|------------------------------|
| `CRITICAL`  | 50   | 严重错误，程序可能终止       |
| `ERROR`     | 40   | 功能错误，但程序继续运行     |
| `WARNING`   | 30   | 警告（默认级别）             |
| `INFO`      | 20   | 正常运行信息                 |
| `DEBUG`     | 10   | 开发调试信息                 |
| `NOTSET`    | 0    | 继承父记录器级别             |

**注意**：设置级别为 `INFO` 时，低于该级别的 `DEBUG` 日志会被忽略。

### **三、高级用法**

#### **1. 多日志记录器（Logger）**

用于分模块管理日志（如为不同组件创建独立记录器）：  

```python
# 创建自定义记录器
logger = logging.getLogger("my_module")
logger.setLevel(logging.DEBUG)  # 记录器级别

# 创建处理器（控制台 + 文件）
console_handler = logging.StreamHandler()  # 输出到控制台
file_handler = logging.FileHandler("debug.log")  # 输出到文件

# 设置处理器级别
console_handler.setLevel(logging.WARNING)  # 控制台仅记录 WARNING 及以上
file_handler.setLevel(logging.DEBUG)       # 文件记录所有级别

# 设置日志格式
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
console_handler.setFormatter(formatter)
file_handler.setFormatter(formatter)

# 添加处理器到记录器
logger.addHandler(console_handler)
logger.addHandler(file_handler)

# 记录日志
logger.debug("调试信息")  # 仅写入文件
logger.warning("警告信息")  # 同时输出到控制台和文件
```

#### **2. 日志过滤器（Filter）**

过滤特定级别的日志（如仅记录错误日志）：  

```python
class ErrorFilter(logging.Filter):
    def filter(self, record):
        return record.levelno >= logging.ERROR  # 仅允许 ERROR 及以上级别通过

logger.addFilter(ErrorFilter())  # 将过滤器添加到记录器
```

#### **3. 日志轮转（Log Rotation）**

避免日志文件过大，支持按文件大小或时间分割：  

```python
from logging.handlers import RotatingFileHandler, TimedRotatingFileHandler

# 按文件大小轮转（单个文件最大 1MB，保留 3 个备份）
rotating_handler = RotatingFileHandler(
    "app.log", maxBytes=1024*1024, backupCount=3
)

# 按时间轮转（每天午夜生成新文件）
timed_handler = TimedRotatingFileHandler(
    "app.log", when="midnight", interval=1, backupCount=7
)

logger.addHandler(rotating_handler)
```

### **四、常用格式与字段**

#### **1. Formatter 格式字段**

| 字段          | 说明                     | 示例输出                 |
|---------------|--------------------------|--------------------------|
| `%(asctime)s` | 日志创建时间             | `2023-10-01 14:30:00,123`|
| `%(levelname)s`| 日志级别名称            | `WARNING`                |
| `%(message)s`  | 日志内容                 | `磁盘空间不足`           |
| `%(name)s`     | 记录器名称               | `my_module`              |
| `%(filename)s` | 生成日志的文件名         | `main.py`                |
| `%(lineno)d`   | 代码行号                 | `42`                     |
| `%(funcName)s` | 函数名                   | `load_config`            |

**示例格式**：  

```python
format="%(asctime)s [%(levelname)s] %(filename)s:%(lineno)d - %(message)s"
```

### **五、核心类与方法**

#### **1. Logger 对象方法**

| 方法                | 作用描述                         | 示例                          |
|---------------------|----------------------------------|-------------------------------|
| `setLevel(level)`   | 设置记录器级别                   | `logger.setLevel(logging.INFO)`|
| `debug/info/warning/error/critical(msg)` | 记录对应级别日志 | `logger.error("操作失败")`     |
| `addHandler(handler)`| 添加处理器                       | `logger.addHandler(file_handler)` |
| `addFilter(filter)` | 添加过滤器                       | `logger.addFilter(ErrorFilter())` |

#### **2. Handler 类型**

| 类型                | 作用描述                     | 示例                          |
|---------------------|------------------------------|-------------------------------|
| `StreamHandler`     | 输出到流（如控制台）         | `logging.StreamHandler()`      |
| `FileHandler`       | 输出到文件                   | `logging.FileHandler("app.log")` |
| `RotatingFileHandler` | 按大小轮转文件         | `RotatingFileHandler("app.log", maxBytes=1e6)` |
| `TimedRotatingFileHandler` | 按时间轮转文件       | `TimedRotatingFileHandler("app.log", when="h")` |
| `SMTPHandler`       | 通过邮件发送日志             | 需配置 SMTP 服务器参数        |

### **六、典型配置示例**

#### **1. 基础文件日志配置**

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    filename="app.log",
    filemode="a"  # "a" 表示追加模式（默认），"w" 表示覆盖
)

logging.info("程序启动")
logging.warning("内存使用率过高")
```

#### **2. 复杂多处理器配置**

```python
import logging

# 创建记录器
logger = logging.getLogger("my_app")
logger.setLevel(logging.DEBUG)

# 控制台处理器（仅显示 WARNING 及以上）
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.WARNING)

# 文件处理器（记录所有级别）
file_handler = logging.FileHandler("all.log", encoding="utf-8")
file_handler.setLevel(logging.DEBUG)

# 格式化器
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(filename)s:%(lineno)d - %(message)s')
console_handler.setFormatter(formatter)
file_handler.setFormatter(formatter)

# 添加处理器
logger.addHandler(console_handler)
logger.addHandler(file_handler)

# 使用记录器
logger.debug("调试信息，仅写入文件")
logger.warning("警告信息，同时输出到控制台和文件")
```

### **七、最佳实践建议**

1. **避免使用根记录器**：通过 `getLogger("module_name")` 创建命名记录器，便于分模块管理。
2. **生产环境配置**：
   - 设置级别为 `INFO` 或 `WARNING`，禁用 `DEBUG`。
   - 使用日志轮转（如 `RotatingFileHandler`）避免文件过大。
   - 考虑将日志输出到专用日志服务（如 ELK 栈）。
3. **调试阶段**：
   - 启用 `DEBUG` 级别，输出到控制台。
   - 使用 `%(filename)s:%(lineno)d` 字段定位问题。
4. **结构化日志**：结合 JSON 格式（如 `python-json-logger` 库），便于后续分析。

通过合理使用 `logging` 模块，可有效跟踪程序状态、定位问题，并满足不同环境（开发、测试、生产）的日志需求。
