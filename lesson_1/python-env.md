## Lesson 1：Python 环境配置与包管理

本课目标：
- 理解不同安装方案（普通 Python、Anaconda、Miniconda）的差异与适用场景。
- 会用 Miniconda 创建与管理虚拟环境，并在其中安装包。
- 理解虚拟环境的意义，掌握 `conda` 与 `pip` 的基本用法。
- 能在 VS Code/Jupyter 中选择并使用对应环境。

---

### 1) 安装选项对比：普通 Python / Anaconda / Miniconda

要点：
- 普通 Python（常说的“系统/原生 Python”或 CPython）：从 python.org（或系统包管理器）安装，体积小，干净。适合开发者自行用 `venv`/`pip` 管理环境与依赖。
- Anaconda：带图形化工具与大量科学计算包（numpy/pandas/…）的“大全套”发行版，安装体积大（>3GB），开箱即用，适合需要现成科学栈的用户。
- Miniconda：精简的 Conda 发行版，只含 Python + conda 的最小集合，体积小，灵活度高。推荐多数学习与开发场景使用。

补充：
- Conda 是“环境+包”管理器（支持 Python 版本、本地库依赖等）；`pip` 是 Python 包管理器（只管 Python 包）。
- 若追求更快的求解速度，可用 mamba（Conda 的替代解析器）：`conda install -n base -c conda-forge mamba` 或直接安装 Mambaforge。

何时选哪种？
- 初学/通用开发：Miniconda（最灵活、体积小）。
- 重科学计算且不想折腾：Anaconda（自带大量科学包）。
- 极简或生产容器：普通 Python + `venv`（自给自足，体积最小）。

---

### 2) Miniconda 安装与初始化（Win/macOS/Linux）

步骤（建议优先使用 conda-forge 社区源，包全且新）：
1. 下载 Miniconda 或 Mambaforge 安装包（根据系统选择）。
2. 安装时勾选“将 conda 添加到 PATH”（若无此选，安装后用 `conda init`）。
3. 打开终端，初始化并更新：

```bash
# 初始化 shell（Windows PowerShell 使用）
conda init powershell
# 或 CMD： conda init cmd.exe
# macOS/Linux (bash/zsh)：conda init

# 关闭并重开终端后，更新 conda
conda update -n base -c defaults conda

# 建议切到 conda-forge 作为主要源
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --set show_channel_urls true
```

国内网络可设置镜像（任选其一，加快下载）：
- 清华 conda-forge 镜像文档（tuna）可按其指引设置镜像 URL。
- `pip` 镜像：`pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple`

Windows 可能需要启用脚本执行（PowerShell）：
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

### 3) 用 conda 管理环境（推荐）

要点：
- 虚拟环境是“隔离的 Python 解释器 + 依赖集合”，避免不同项目相互污染。
- Conda 环境可同时管理“Python 版本 + 原生库依赖（如 C/Fortran 库）”。

常用命令：
```bash
# 创建：指定环境名与 Python 版本
conda create -n py311 python=3.11

# 激活/退出
conda activate py311
conda deactivate

# 查看环境列表 / 删除环境
conda env list
conda remove -n py311 --all

# 在环境中安装包（尽量优先用 conda 安装“重包”）
conda install numpy pandas jupyterlab

# 找不到的包再用 pip（仅在已激活的环境里用）
pip install fastapi uvicorn

# 导出/恢复依赖（可用于分享或复现）
conda env export > environment.yml
conda env create -f environment.yml
```

与 `pip` 混用建议：
- 先用 conda 安装可用的包，再用 pip 安装剩余的；尽量避免在未激活环境时使用 `pip`。
- 不要在同一个环境中频繁“来回切源/跨渠道安装”导致依赖冲突；若已混乱，导出需求、重建环境通常更快。

为 Jupyter/VS Code 暴露内核：
```bash
conda activate py311
python -m pip install ipykernel
python -m ipykernel install --user --name py311 --display-name "Python 3.11 (conda)"
```

---

### 4) 用 venv 管理环境（原生、轻量）

要点：
- `venv` 是 Python 自带的虚拟环境工具，轻量快速；但不管理系统级依赖，仅管 Python 包。
- 适合体量较小或对原生依赖要求不高的项目。

创建与使用：
```bash
# 基于当前可用的 python 解释器创建
python -m venv .venv

# 激活
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# Windows CMD
.\.venv\Scripts\activate.bat
# macOS/Linux
source .venv/bin/activate

# 升级 pip 并安装依赖
python -m pip install --upgrade pip
pip install requests

# 导出/安装依赖
pip freeze > requirements.txt
pip install -r requirements.txt

# 退出
deactivate
```

建议：
- 在项目根目录添加 `.gitignore` 忽略虚拟环境目录（如 `.venv/`）。
- Windows 同时安装“Python Launcher”：可用 `py -3.11 -m venv .venv` 精确选择版本。

---

### 5) pip 基础用法与技巧

要点：
- `pip` 仅管理 Python 包；作用范围取决于“当前使用的解释器/激活的环境”。
- 在已激活的 conda/venv 环境中使用 `python -m pip ...` 更稳妥。

常用：
```bash
python -m pip install --upgrade pip
pip install requests "pydantic<2"  # 版本约束
pip show requests
pip list
pip uninstall package_name
pip freeze > requirements.txt
pip install -r requirements.txt
```

镜像/缓存：
```bash
# 设置默认镜像（全局）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 临时指定镜像
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple somepkg
```

避免踩坑：
- 不要在系统 Python 上用 `sudo pip install`（Linux/macOS）或未激活环境下全局安装。
- 不要混用 `--user` 与虚拟环境；尽量在激活的环境内安装。

---

### 6) VS Code / Jupyter 配置要点

VS Code：
- 安装官方 Python 扩展，使用状态栏选择解释器（会列出 conda/venv 环境）。
- 在项目 `.vscode/settings.json` 中固定解释器路径可提升一致性。

Jupyter / JupyterLab：
- 在目标环境安装 `ipykernel` 后，选择对应内核进行运行。
- 若内核列表不更新，重启 Jupyter 或用命令移除/重装内核。

---

### 7) 常见问题排查（FAQ）

- PowerShell 激活失败（执行策略）：运行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 后重开终端。
- `conda` 不在路径：重新打开新终端或执行 `conda init <your-shell>`。
- 依赖冲突安装失败：优先 `conda-forge`，必要时重建环境；重包优先用 conda。
- pip 安装很慢：设置镜像；或先用 `pip wheel` 预构建轮子。
- Jupyter 找不到环境：确保安装 `ipykernel` 并注册了内核名。

---

### 8) 课后小练习

1) 使用 Miniconda：
- 创建 `py311` 环境并安装 `numpy`, `pandas`, `jupyterlab`。
- 用 `ipykernel` 注册内核，启动 JupyterLab，选择该内核运行 `import sys; print(sys.version)`。

2) 使用 venv：
- 在一个新文件夹创建 `.venv`，激活后安装 `requests`，写一个脚本请求 `https://httpbin.org/get` 并打印状态码。
- 导出 `requirements.txt`，删除 `.venv` 后用 `pip install -r requirements.txt` 复现。

3) 依赖管理：
- 用 `conda env export > environment.yml` 导出你的 conda 环境；在另一台电脑（或新目录）用 `conda env create -f environment.yml` 复现。

---

附录：命令速查
```bash
# Conda
conda create -n <name> python=3.11
conda activate <name>
conda install <pkg>
conda env export > environment.yml
conda env create -f environment.yml
conda remove -n <name> --all

# venv
python -m venv .venv
source .venv/bin/activate  # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
deactivate

# pip
python -m pip install --upgrade pip
pip install <pkg> [==/</<=/>/>=/~= version]
pip freeze > requirements.txt
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

