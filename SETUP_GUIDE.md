# RKNPU 模型导出环境搭建指南

基于 [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) 的 RKNPU 适配版本，本文档记录从零搭建环境、导出 ONNX 模型、并转换为 RKNN 格式的完整流程。

> 关于模型结构的改动说明，请参见 [RKOPT_README.md](RKOPT_README.md) / [RKOPT_README.zh-CN.md](RKOPT_README.zh-CN.md)。

---

## 环境总览

| 项目 | Windows（仅 ONNX 导出） | Linux（ONNX 导出 + RKNN 转换） |
|------|--------------------------|--------------------------------|
| OS | Windows 10/11 | Ubuntu 20.04+ / CentOS 7+ |
| Python | 3.12 | **3.8**（RKNN-Toolkit2 兼容性最佳） |
| 环境工具 | venv | **Conda** |
| PyTorch | 2.2.1 (CPU) | 2.2.1 (CPU) |
| TorchVision | 0.17.1 | 0.17.1 |
| NumPy | 1.26.4 | 1.26.4 |
| RKNN-Toolkit2 | ❌ 不支持 | ✅ 2.3.2 |

> **核心思路**：Windows 上完成轻量级的 Pt → ONNX 导出；Linux 上用 **同一个 Conda 环境** 完成 Pt → ONNX 导出 + ONNX → RKNN 转换，避免维护两套环境。

---

## 目录

- [一、Windows：Pt → ONNX](#一windowspt--onnx)
- [二、Linux：Pt → ONNX → RKNN（一站式）](#二linuxpt--onnx--rknn一站式)
- [三、环境复现：导出与重建](#三环境复现导出与重建)
- [四、常见问题](#四常见问题)

---

## 一、Windows：Pt → ONNX

适用于只需导出 ONNX、不需要 RKNN 转换的场景。

### 1.1 环境信息

| 项目 | 版本/说明 |
|------|----------|
| OS | Windows 11 |
| Python | 3.12 |
| PyTorch | 2.2.1 (CPU) |
| TorchVision | 0.17.1 |
| NumPy | 1.26.4（<2，兼容 Torch 2.2.1） |
| OpenCV | 4.10.0 |
| SciPy | 1.13.1 |
| ONNX | 1.22.0 |

### 1.2 创建虚拟环境

```powershell
# 在项目根目录执行
python -m venv .venv

# 激活虚拟环境（PowerShell）
.\.venv\Scripts\Activate.ps1
```

> **注意**：如果系统同时安装了 Conda，`python` / `pip` 命令可能指向 Conda 环境而非 `.venv`。建议先 `conda deactivate` 退出 Conda base，再激活 venv；或直接使用完整路径 `.\.venv\Scripts\python.exe`。

### 1.3 安装 pip（如 venv 缺少）

```powershell
.\.venv\Scripts\python.exe -m ensurepip --upgrade
```

### 1.4 安装依赖

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

`requirements.txt` 内容如下（已锁定关键版本）：

```
numpy>=1.23.0,<2
matplotlib>=3.3.0
opencv-python>=4.6.0,<5
pillow>=7.1.2
pyyaml>=5.3.1
requests>=2.23.0
scipy>=1.4.1,<1.14
torch==2.2.1
torchvision==0.17.1
tqdm>=4.64.0
psutil
py-cpuinfo
pandas>=1.1.4
seaborn>=0.11.0
ultralytics-thop>=2.0.0
onnx>=1.12.0
onnxscript
```

### 1.5 导出 ONNX 模型

编辑 `./ultralytics/cfg/default.yaml`，修改 `model` 字段：

```yaml
model: yolo11n.pt       # 检测模型
# model: yolo11n-seg.pt  # 分割模型
# model: yolo11n-pose.pt # 姿态模型
# model: yolo11n-obb.pt  # 旋转框检测模型
```

执行导出：

```powershell
$Env:PYTHONPATH = './'
.\.venv\Scripts\python.exe ./ultralytics/engine/exporter.py
```

导出成功后，在当前目录生成 `.onnx` 文件（如 `yolo11n.onnx`）。

---

## 二、Linux：Pt → ONNX → RKNN（一站式）

在 Linux 服务器或虚拟机上，用 **一个 Conda 环境** 同时完成 ONNX 导出和 RKNN 转换。

> **参考**：Conda 环境搭建的官方流程见 `rknn-toolkit2/doc/01_Rockchip_RKNPU_Quick_Start_RKNN_SDK_V2.3.2_CN.pdf`。本章节在此基础上追加了 ultralytics 导出所需的额外包，实现一个环境同时支持 ONNX 导出 + RKNN 转换。

### 2.1 为什么选 Python 3.8 + Conda？

- RKNN-Toolkit2 提供 `cp36` ~ `cp312` 的 wheel，**Python 3.8 兼容性最广**，且 `requirements_cp38-2.3.2.txt` 中的包版本久经测试。
- Conda 的虚拟环境比 venv 更适合管理多 Python 版本，且可以方便地导出环境快照（见[第三章](#三环境复现导出与重建)）。

### 2.2 创建 Conda 环境

```bash
# 创建 Python 3.8 环境（环境名与官方 Quick Start 保持一致）
conda create -n toolkit2 python=3.8 -y

# 激活环境
conda activate toolkit2
```

### 2.3 安装依赖

在 RKNN-Toolkit2 官方依赖基础上，追加 ultralytics 导出所需的额外包。具体版本以实际导出的环境文件为准：

| 文件 | 说明 |
|------|------|
| `linux_conda_environment.yml` | 完整快照（conda env export） |
| `requirements_freeze.txt` | pip 包精确版本（pip freeze） |

```bash
# 推荐：从 requirements_freeze.txt 安装（跨平台兼容）
pip install -r requirements_freeze.txt
```

> 导出这些文件的方法见[第三章](#三环境复现导出与重建)。

### 2.4 安装 RKNN-Toolkit2

```bash
# 进入 RKNN Toolkit2 目录
cd rknn-toolkit2/rknn-toolkit2/packages/x86_64

# 安装对应 Python 3.8 的 wheel
pip install rknn_toolkit2-2.3.2-cp38-cp38-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
```

验证安装：

```bash
python -c "from rknn.api import RKNN; print('RKNN-Toolkit2 安装成功')"
```

### 2.5 导出 ONNX 模型

编辑 `./ultralytics/cfg/default.yaml`，修改 `model` 字段后执行：

```bash
cd ultralytics_yolo11
export PYTHONPATH=./
python ./ultralytics/engine/exporter.py
```

成功后生成 `.onnx` 文件。

### 2.6 转换 RKNN 模型

使用 RKNN-Toolkit2 将 ONNX 转为 RKNN 格式。请参考：

👉 [https://github.com/airockchip/rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo)

以及官方文档 `rknn-toolkit2/doc/` 目录下的 PDF。

---

## 三、环境复现：导出与重建

### 3.1 导出当前 Conda 环境

> **注意**：`conda env export --from-history` 对本项目无效——因为所有包都是 `pip install` 安装的，conda 只记录了 `python=3.8`。实际使用以下两种方式即可。

| 方式 | 命令 | 适用场景 |
|------|------|----------|
| **① 完整快照** | `conda env export -n toolkit2 > linux_conda_environment.yml` | 同 OS 精确复现，含 conda + pip 所有包 |
| **② pip 冻结** | `pip freeze > requirements_freeze.txt` | 跨平台分享，仅 pip 包，不含 conda/build 信息 |

#### 方式一：完整快照

```bash
conda env export -n toolkit2 > linux_conda_environment.yml
```

生成的 yml 中 pip 包位于 `- pip:` 字段下，包含所有间接依赖和 build 字符串。**同 OS 复现最精确，跨 OS 可能因 build 不兼容失败**。

#### 方式二：pip freeze

```bash
pip freeze > requirements_freeze.txt
```

仅导出 pip 包的精确版本，不含 conda 层和 build 信息，**跨平台兼容性最好**。

> **建议**：`requirements_freeze.txt` 提交 Git 供他人重建；`linux_conda_environment.yml` 留作个人备份。

### 3.2 在新机器上重建环境

```bash
# 创建 conda 环境
conda create -n toolkit2 python=3.8 -y
conda activate toolkit2

# 安装 pip 包
pip install -r requirements_freeze.txt

# 安装 RKNN Toolkit2
cd rknn-toolkit2/rknn-toolkit2/packages/x86_64
pip install rknn_toolkit2-2.3.2-cp38-cp38-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
```

> 也可直接用完整快照：`conda env create -f linux_conda_environment.yml`（仅限同 OS）。

---

## 四、常见问题

### Q: pip 指向了 Conda 而不是 venv（Windows）

```powershell
Get-Command pip | Select-Object Source
# 如果指向 miniconda3，先退出 conda
conda deactivate
.\.venv\Scripts\Activate.ps1
```

### Q: 导出时提示 `ModuleNotFoundError: No module named 'onnxscript'`

```bash
pip install onnxscript
```

### Q: NumPy 版本冲突警告

```
A module that was compiled using NumPy 1.x cannot be run in NumPy 2.x
```

确保 `numpy<=1.26.4`。检查：`python -c "import numpy; print(numpy.__version__)"`

### Q: 提示找不到 ultralytics 模块

确保设置了 `PYTHONPATH`：

```bash
# Linux
export PYTHONPATH=./
# Windows PowerShell
$Env:PYTHONPATH = './'
```

### Q: RKNN-Toolkit2 导入报错 `libGL.so.1: cannot open shared object`

缺少系统依赖，安装：

```bash
sudo apt install -y libgl1-mesa-glx libglib2.0-0
```

### Q: Conda 下载慢（国内网络）

配置清华镜像源：

```bash
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --set show_channel_urls yes
```

pip 同样可使用清华源：

```bash
pip install -r requirements_linux.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### Q: `git push` 连不上 GitHub

```bash
# 设置代理（Clash 默认 7890，V2Ray 默认 10809）
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy
```
