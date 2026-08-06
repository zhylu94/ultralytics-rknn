# RKNPU 模型导出环境搭建指南

基于 [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) 的 RKNPU 适配版本，本文档记录从零搭建 Python 虚拟环境、安装依赖、并成功导出 ONNX 模型的完整流程。

> 关于模型结构的改动说明，请参见 [RKOPT_README.md](RKOPT_README.md) / [RKOPT_README.zh-CN.md](RKOPT_README.zh-CN.md)。

---

## 环境信息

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

---

## 1. 创建虚拟环境

```powershell
# 在项目根目录执行
python -m venv .venv

# 激活虚拟环境（PowerShell）
.\.venv\Scripts\Activate.ps1
```

> **注意**：如果系统同时安装了 Conda，`python` / `pip` 命令可能指向 Conda 环境而非 `.venv`。建议先 `conda deactivate` 退出 Conda base，再激活 venv；或直接使用完整路径 `.\.venv\Scripts\python.exe`。

---

## 2. 安装 pip（如 venv 缺少）

```powershell
.\.venv\Scripts\python.exe -m ensurepip --upgrade
```

---

## 3. 安装依赖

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

---

## 4. 版本兼容性说明

### 为什么锁定 torch==2.2.1？

- Torch 2.2.1 是最后一个编译时使用 NumPy 1.x C API 的版本。
- 如果使用 torch>=2.3，需搭配 `numpy>=2`，但某些旧算子可能存在兼容问题。
- **torch 2.2.1 + numpy 1.26.4** 是最稳定的组合。

### 为什么需要 onnxscript？

- PyTorch 2.x 的 `torch.onnx.export` 内部依赖 `onnxscript` 模块。
- 如果遗忘安装，导出时会报 `ModuleNotFoundError: No module named 'onnxscript'`。

### numpy 版本冲突解决

不同包对 NumPy 版本要求不同：

| 包 | NumPy 要求 |
|----|-----------|
| torch 2.2.1 | numpy 1.x（编译时） |
| opencv-python 5.x | numpy >= 2 |
| scipy 1.18+ | numpy >= 2 |

解决方案：将 opencv-python 限制在 4.x、scipy 限制在 1.13.x，统一使用 numpy 1.26.4。

---

## 5. 导出 ONNX 模型

### 5.1 配置模型路径

编辑 `./ultralytics/cfg/default.yaml`，修改 `model` 字段：

```yaml
model: yolo11n.pt       # 检测模型
# model: yolo11n-seg.pt  # 分割模型
# model: yolo11n-pose.pt # 姿态模型
# model: yolo11n-obb.pt  # 旋转框检测模型
```

### 5.2 执行导出

```powershell
$Env:PYTHONPATH = './'
.\.venv\Scripts\python.exe ./ultralytics/engine/exporter.py
```

导出成功后，会在当前目录生成 `.onnx` 文件（如 `yolo11n.onnx`）。

---

## 6. 转 RKNN 模型

将生成的 ONNX 模型送入 RKNN-Toolkit2 转换为 RKNN 格式。请参考：

👉 [https://github.com/airockchip/rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo)

---

## 7. 常见问题

### Q: pip 指向了 Conda 而不是 venv

```powershell
# 查看当前 pip/python 来源
Get-Command pip | Select-Object Source
Get-Command python | Select-Object Source

# 如果指向 miniconda3，先退出 conda
conda deactivate
.\.venv\Scripts\Activate.ps1
```

### Q: 导出时提示 `ModuleNotFoundError: No module named 'onnxscript'`

```powershell
.\.venv\Scripts\python.exe -m pip install onnxscript
```

### Q: NumPy 版本冲突警告

```
A module that was compiled using NumPy 1.x cannot be run in NumPy 2.x
```

确保 `numpy<2`（当前锁定 1.26.4）。

### Q: 提示找不到 ultralytics 模块

确保设置了 `$Env:PYTHONPATH = './'` 或在项目根目录执行。

### Q: `git push` 连不上 GitHub（国内网络）

```powershell
# 设置代理（Clash 默认 7890，V2Ray 默认 10809）
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy
```
