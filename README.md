# Python 入门课程（讲义与练习）

本仓库包含课程配套讲义、示例代码与作业，覆盖从环境配置到基础语法的内容。

## 课程导航

- Lesson 1：环境与包管理 → [lesson_1/python-env.md](lesson_1/python-env.md)
- Lesson 2：Python 基础语法与示例 → [lesson_2/python-guide.md](lesson_2/python-guide.md)
- Lesson 2 作业与参考答案 → [lesson_2/homework_with_solutions.md](lesson_2/homework_with_solutions.md)

## 目录结构

```
lesson_1/
  python-env.md        # 环境配置、conda/venv、pip、Jupyter/VSCode
lesson_2/
  python-guide.md      # 函数/IO/条件/循环/字符串/列表等基础
  homework_with_solutions.md  # 练习题与示例解答
```

## 快速开始

方式 A（推荐）：Miniconda/Conda 创建独立环境

```bash
conda create -n py313 python=3.13
conda activate py313
python -m pip install --upgrade pip
```

方式 B：使用 venv（原生、轻量）

```bash
# Windows PowerShell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

更多环境与包管理细节请见 Lesson 1 文档。

## 运行与学习

- 浏览讲义：从 Lesson 1 开始，按顺序阅读到 Lesson 2。
- 运行示例：激活环境后执行 `python lesson_2/test.py`。
- Jupyter：在目标环境中安装 `ipykernel`，选择对应内核运行代码。
- 作业练习：按 [lesson_2/homework_with_solutions.md](lesson_2/homework_with_solutions.md) 完成题目，并对照示例解答自查。

## 建议

- 每个项目使用独立虚拟环境（conda/venv），避免依赖污染。
- 将虚拟环境目录（如 `.venv/`）加入 `.gitignore`。

