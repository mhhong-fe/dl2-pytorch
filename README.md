# 动手学深度学习 — pytorch 记事本

本压缩包收录了本书已执行完毕的 pytorch Jupyter 记事本，包含预计算输出、配套插图、
对应的 `d2l` 辅助库源码以及版本锁定的依赖环境文件。

最新源码托管于 <https://github.com/smolix/d2l-neu>。

## 配置 CPU 环境（推荐首先使用）

安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后运行以下命令：

    uv venv --python 3.12
    uv pip sync pylock.cpu.toml
    uv run --no-sync jupyter lab

“语言模型”分篇（`chapter_lm-*`）除 PyTorch 外还依赖 Transformers 与 OpenAI 客户端。
请使用独立虚拟环境（例如执行 `uv venv --python 3.12 .venv-lm` 后运行
`VIRTUAL_ENV=.venv-lm uv pip sync pylock.lm-cpu.toml`），安装 `pylock.lm-cpu.toml`
（或 GPU 下的 `pylock.lm-gpu.toml`）。
## 配置 NVIDIA GPU 环境

在安装了兼容 NVIDIA 驱动的 Linux/x86-64 机器上，可用 GPU 锁文件替代上述 CPU 锁文件：

    uv pip sync pylock.gpu.toml
    uv run --no-sync jupyter lab

各深度学习框架使用各自独立的 GPU 锁文件；运行前请先确认 `nvidia-smi` 工作正常。
每个记事本通过如下方式导入对应后端：

    from d2l import torch as d2l

所有记事本均支持离线阅读已保存的输出。首次重新运行涉及数据集或预训练权重的记事本时，
会自动联网下载所需资源并占用额外磁盘空间。
