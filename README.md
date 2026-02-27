# Global venv

一个通用的、高版本的 Python 虚拟环境配置，基于 [UV](https://docs.astral.sh/uv/) 管理，支持跨设备同步。

## 项目目的

维护一套统一的 Python 依赖环境，涵盖数据分析、NLP、机器学习等常用库，通过 `pyproject.toml` + `uv.lock` 实现不同设备间的环境精确复现。

---

## 前置要求

在目标设备上安装 UV：

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## 在新设备上初始化环境

```bash
# 1. 克隆仓库
git clone <your-repo-url>
cd global_venv

# 2. 同步环境（UV 会自动安装对应 Python 版本并创建 .venv）
uv sync
```

完成后，激活虚拟环境：

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

---

## 添加新的依赖包

```bash
# 添加包（会自动更新 pyproject.toml 和 uv.lock）
uv add <package-name>

# 示例
uv add requests
uv add "pandas>=2.0"
```

添加完成后，将变更提交到 GitHub：

```bash
git add pyproject.toml uv.lock
git commit -m "add: <package-name>"
git push
```

其他设备 pull 后执行 `uv sync` 即可同步新包。

---

## 移除依赖包

```bash
uv remove <package-name>

git add pyproject.toml uv.lock
git commit -m "remove: <package-name>"
git push
```

---

## 日常使用流程

| 场景 | 命令 |
|------|------|
| 初次克隆后安装环境 | `uv sync` |
| 其他设备 pull 后同步 | `uv sync` |
| 添加新包 | `uv add <package>` |
| 移除包 | `uv remove <package>` |
| 仅更新锁文件（不更改依赖声明） | `uv lock` |
| 查看已安装包 | `uv pip list` |

---

## 注意事项

- **不要**将 `.venv/` 目录提交到 Git，确保 `.gitignore` 中已包含 `.venv/`
- `uv.lock` **必须**提交，它保证了跨设备的版本一致性
- UV 会根据 `.python-version` 自动下载并使用对应的 Python 版本，无需手动安装
- `uv.lock` 是跨平台的，Windows / macOS / Linux 之间可以互相同步
