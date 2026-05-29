---
title: uv 包管理器
description: Python uv 包管理器的使用指南，包括安装、配置、依赖管理等最佳实践。
slug: python/uv
draft: false
---

## 为什么选择uv？

在尝试了pip、conda、poetry等工具后，我选择uv主要有三个原因：

1. **性能优势**：在大型项目中，依赖解析时间从原来的10秒+缩短到不到1秒
2. **功能整合**：一个工具解决所有问题，不再需要拼凑多个工具
3. **未来导向**：Rust编写、MIT许可证、社区活跃度高（GitHub 30k+ stars）

## 安装与全局配置

1. 安装方式（推荐）

```bash
# 使用官方安装脚本（最可靠）
curl -LsSf https://astral.sh/uv/install.sh | sh
```

1. 全局配置

我会先设置好全局默认值，避免每个项目重复配置：

```bash
# 设置默认 Python 版本（我通常用 3.11+）
uv python install 3.11 3.12  # 一次性安装多个版本

# 配置默认 Python 解释器路径
uv python pin 3.11  # 在 ~ 目录下创建 .python-version 文件

# 设置 PyPI 镜像（国内开发必备）
echo "index-url = \"https://pypi.tuna.tsinghua.edu.cn/simple\"" >> ~/.config/uv/uv.toml

# 配置缓存目录（可选，SSD 用户建议设置）
export UV_CACHE_DIR=/path/to/fast/ssd/cache
```

## 项目初始化

### 初始化项目

```bash
# 创建新项目
uv init my_project
cd my_project

# 查看生成的文件
ls
```

生成的文件包括：

- `pyproject.toml`：项目配置文件
- `.python-version`：指定Python版本
- `README.md`：项目说明
- `main.py`：示例代码（可删除）

```toml
# pyproject.toml 示例
[project]
name = "my_project"
version = "0.1.0"
description = "My awesome project"
requires-python = ">=3.11"
dependencies = [
    "requests",
    "fastapi",
]
```

### 指定Python版本

uv通过`.python-version`文件和`--python`参数完美管理Python版本：

```bash
# 指定Python版本初始化项目
uv init --python 3.11 my_project_311

# 在现有项目中切换Python版本
uv venv --python 3.12 .venv
```

**重要提示**：uv会自动使用系统中已安装的Python版本，如果指定版本未安装，它会尝试下载并安装（需要`--python`参数）。

项目级 Python 版本锁定：

```bash
# 在项目根目录执行
uv python pin 3.11.5  # 精确到补丁版本

# 查看当前项目 Python 信息
uv python list
```

我的实践：我会在 `.python-version` 文件中明确指定，团队统一：

```
3.11.5
```

## 依赖管理与锁定

### 安装依赖

```bash
# 添加生产依赖
uv add requests
uv add "pydantic>=2.0"
uv add fastapi[all]  # 支持 extras

# 添加开发依赖
uv add --dev pytest
uv add --dev ruff mypy black

# 添加分组依赖（uv 0.4.0+ 特性）
uv add --group docs mkdocs mkdocs-material
```

我的习惯：我总是显式指定版本范围，避免"依赖地狱"：

```bash
uv add "requests>=2.31.0,<3.0"
```

### 删除依赖

```bash
uv remove requests
uv remove --dev pytest
```

### 更新依赖

```bash
# 更新单个包到最新兼容版本
uv update requests

# 更新所有依赖到最新兼容版本
uv update

# 强制更新到最新版本（可能破坏兼容性）
uv update --latest

# 查看哪些包可以更新
uv pip list --outdated
```

### 锁定依赖

1. 生成锁定文件

```bash
uv lock  # 生成 uv.lock 文件
```

关键理解：

- `uv.lock` 是跨平台的，团队共享
- 它精确锁定所有依赖（包括传递依赖）的版本和哈希
- 替代了 `requirements.txt` 和 `pip-tools` 的 `requirements*.txt` 链

1. 从锁定文件安装依赖

```bash
# 在 CI 或部署时使用
uv sync  # 根据 uv.lock 安装所有依赖
```

**为什么锁定文件如此重要**：在团队协作中，`uv.lock`确保了所有开发者使用完全相同的依赖版本，避免了"在我机器上能运行"的问题。

## 环境管理

虚拟环境管理

```bash
# 创建虚拟环境（比venv快2-5倍）
uv venv .venv

# 激活环境
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

```

**与传统venv的区别**：uv venv自动使用系统最优Python版本，无需手动指定。**最佳实践是：不激活虚拟环境，而是使用 `uv run`。**

## 迁移旧项目

从 pip-tools 迁移：

```bash
# 1. 备份
cp requirements.txt requirements.txt.bak
cp requirements-dev.txt requirements-dev.txt.bak

# 2. 初始化 uv
uv init --python 3.11

# 3. 批量导入
uv add $(cat requirements.txt)
uv add --dev $(cat requirements-dev.txt)

# 4. 验证
uv lock
uv sync

# 5. 清理旧文件
rm requirements*.txt
```

## 使用 uv 运行内联脚本

**核心命令：`uv add --script`**

---

**基本用法：**

```bash
# 为指定脚本添加依赖（自动创建内联元数据）
uv add --script your_script.py requests rich "pydantic>=2.0"
```

这个命令会自动在脚本顶部添加特殊的注释块，声明其依赖：

```python
# /// script
# dependencies = [
#     "requests<3",
#     "rich",
#     "pydantic>=2.0",
# ]
# ///

import requests
from rich import print
# ... 你的代码
```

你也可以手动或使用 `uv add` 指定 Python 版本：

```bash
uv add --script api_call.py --python ">=3.11" httpx
```

脚本元数据会更新为：

```python
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "httpx",
# ]
# ///
```

添加依赖后，使用 `uv run` 即可自动创建隔离环境并运行：

```bash
uv run your_script.py
```

uv 会：

1. 读取脚本顶部的内联元数据
2. 自动下载所需 Python 版本（如果未安装）
3. 创建临时虚拟环境（默认在 `~/.cache/uv`）
4. 安装所有声明的依赖
5. 执行脚本

---

### 高级功能

**对于关键脚本，建议生成锁定文件：**

```bash
# 创建脚本级别的锁定文件
uv lock --script your_script.py

# 这会生成 your_script.py.lock 文件
# 后续运行时使用 --with-lock 确保版本一致
uv run --with-lock your_script.py
```

使用 Shebang 使脚本可执行，直接通过 `./script.py` 运行：

```python
#!/usr/bin/env -S uv run --script
# /// script
# dependencies = ["rich", "requests"]
# ///
import requests
from rich import print

data = requests.get("https://httpbin.org/json").json()
print(data)
```

然后赋予执行权限：

```bash
chmod +x script.py
./script.py  # 自动处理所有依赖
```

### CLI 小工具分发

```python
#!/usr/bin/env -S uv run --script
# /// script
# dependencies = ["click", "rich"]
# ///
import click
from rich.console import Console
# ... 工具代码
```

用户只需：

```bash
curl -O https://example.com/tool.py
chmod +x tool.py
./tool.py --help
```

管理已添加的依赖

```bash
# 查看脚本的依赖
uv export --script your_script.py

# 移除某个依赖
uv remove --script your_script.py requests

# 更新所有依赖到最新兼容版本
uv update --script your_script.py

# 清空脚本的所有依赖元数据
uv remove --script your_script.py --all
```

## 全局工具包

uv 已经内置了强大的全局工具管理功能，可以完全替代 pipx。核心命令：`uv tool`

uv 的 `tool` 命令专为全局命令行工具设计，每个工具安装在隔离环境中，不会污染系统 Python。

### `uv tool install` - 安装全局工具

```bash
# 安装 ruff 代码检查工具
uv tool install ruff

# 安装特定版本
uv tool install "black>=23.0"

# 从 Git 安装
uv tool install git+https://github.com/psf/black

# 安装并指定 Python 版本
uv tool install --python 3.11 jupyterlab

# 安装时包含额外依赖
uv tool install "httpx[cli]"
```

安装后效果：

- 工具安装在 `~/.local/share/uv/tools/` 下的独立目录
- 可执行文件自动链接到 `~/.local/bin/` (Unix) 或 `~/.local/bin/` (Windows)
- 无需手动添加到 PATH（uv 会自动处理）

### `uvx` / `uv tool run` - 运行工具

uv 提供了两种运行方式：

方式 A：`uv tool run`（已安装工具）

```bash
# 运行已安装的工具
uv tool run ruff check .

# 如果工具未安装，会报错提示
uv tool run bandit -r src/  # Error: bandit is not installed
```

方式 B：`uvx` - 临时运行（最强大！）
`uvx` 是 `uv tool run` 的别名，类似于 `npx`，无需安装即可运行：

```bash
# 临时运行 pycowsay（自动创建临时环境，运行后清理）
uvx pycowsay "Hello UV!"

# 指定版本运行
uvx "ruff@0.1.0" check .

# 运行 GitHub 上的工具
uvx https://github.com/psf/black/archive/main.zip black --check .

# 运行本地脚本（带内联依赖）
uvx --from ./my_tool.py my-tool
```

关键优势：

- 无需预先安装，即用即走
- 版本隔离，不同项目可用不同版本
- 无残留，不会占用磁盘空间

### `uv tool list` - 查看已安装工具

```bash
# 列出所有全局工具
uv tool list

# 输出示例：
ruff v0.1.5
  - ruff
black v23.10.1
  - black
  - blackd
jupyterlab v4.0.8
  - jupyter-lab
  - jupyter-labextension
```

### `uv tool uninstall` - 卸载工具

```bash
uv tool uninstall ruff
```

### `uv tool upgrade` - 升级工具

```bash
# 升级单个工具
uv tool upgrade ruff

# 升级所有工具
uv tool upgrade --all
```

### `uv tool update-shell` - PATH 配置

首次使用时，确保工具目录在 PATH 中：

```bash
uv tool update-shell  # 自动修改 ~/.bashrc 或 ~/.zshrc

# 手动查看目录
uv tool dir
# 输出: /Users/username/.local/share/uv/tools
```

## 常见问题

Q1: uv.lock 冲突怎么办？

```bash
# 当合并分支出现冲突时，不要手动解决
git checkout --theirs uv.lock  # 或 --ours
uv lock  # 重新生成正确的锁定文件
```

Q2: 如何强制重新安装所有包？

```bash
uv sync --reinstall
```

TIPS：**使用 `uv add`  而不是 `uv pip install`**

陷阱 1：混用导致环境不一致

```bash
# ❌ 错误示范
uv add requests
uv pip install urllib3==1.0  # 强行降级传递依赖

# 结果：uv.lock 记录的 urllib3 版本与实际环境不一致
# 下次 uv sync 会覆盖手动变更
```

陷阱 2：忘记 `uv add` 导致部署失败

```bash
# 开发时
uv pip install pandas  # 快速测试

# 代码中 import pandas
# git commit -m "feat: add data processing"

# CI/CD 失败：ModuleNotFoundError: No module named 'pandas'
```

解决方案：养成习惯，所有生产依赖必须用 `uv add`。

陷阱 3：过度使用 `uv pip install`

```bash
# ❌ 在团队项目中
uv pip install -r requirements.txt  # 遗留文件

# 结果：requirements.txt 和 pyproject.toml 不同步
# 解决方案：迁移到 uv，删除 requirements.txt
uv add $(cat requirements.txt)
rm requirements.txt
```
