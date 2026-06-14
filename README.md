# PCB Fault Detection with YOLO

本项目已改为 YOLO 目标检测方案，用整张 PCB 图片直接检测缺陷位置和缺陷类别。

原始数据集仍使用 `datasets/VOC2007`：

- `Annotations/*.xml`：VOC 标注，包含缺陷框和类别。
- `JPEGImages/*.jpg`：PCB 图片。

YOLO 输出为：

```text
缺陷类别 + 缺陷框 + 置信度
```

类别共 6 类：

```text
0 missing_hole
1 mouse_bite
2 open_circuit
3 short
4 spur
5 spurious_copper
```

## 1. 安装依赖

```powershell
pip install -r requirements.txt
```

如果机器有 NVIDIA GPU，请优先按 PyTorch 官方说明安装对应 CUDA 版本的 `torch`，再安装本项目依赖。

## 2. VOC 转 YOLO 并划分数据集

```powershell
python src\prepare_yolo_dataset.py --voc-root datasets\VOC2007 --output datasets\pcb_yolo --clean
```

默认按图片级别分层划分：

- train：70%
- val：15%
- test：15%

生成结构：

```text
datasets/pcb_yolo
  data.yaml
  splits.csv
  summary.json
  images/train
  images/val
  images/test
  labels/train
  labels/val
  labels/test
```

脚本默认使用硬链接写入图片，避免重复占用磁盘空间；如果硬链接失败会自动改为复制。

## 3. 训练 YOLO

```powershell
python src\train_yolo.py --data datasets\pcb_yolo\data.yaml --model yolov8n.pt --epochs 100 --imgsz 640 --batch 8
```

训练结果默认输出到：

```text
runs/pcb_yolo/train
```

最佳权重：

```text
runs/pcb_yolo/train/weights/best.pt
```

显存较小可以把 `--batch` 改成 `4` 或 `2`。没有 GPU 可以加：

```powershell
--device cpu
```

## 4. 测试集评估

```powershell
python src\evaluate_yolo.py --data datasets\pcb_yolo\data.yaml --weights runs\pcb_yolo\train\weights\best.pt --split test
```

评估会输出 YOLO 检测指标，包括 precision、recall、mAP50、mAP50-95，并生成混淆矩阵和 PR 曲线等图表。

## 5. 预测图片

```powershell
python src\predict_yolo.py --weights runs\pcb_yolo\train\weights\best.pt --source datasets\pcb_yolo\images\test
```

预测可视化结果默认输出到：

```text
runs/pcb_yolo/predict
```

## 文件说明

- `src/prepare_yolo_dataset.py`：VOC XML 转 YOLO 标签，按图片级别分层划分 train/val/test。
- `src/train_yolo.py`：调用 Ultralytics YOLO 训练。
- `src/evaluate_yolo.py`：在 val/test 集上评估模型。
- `src/predict_yolo.py`：对图片或目录进行检测预测。
- `datasets/pcb_yolo/data.yaml`：YOLO 数据配置文件。

## 当前环境说明

本机已安装 `ultralytics`、`torch`、`torchvision`，但当前 PyTorch 是 CPU 版，`torch.cuda.is_available()` 为 `False`。完整训练可以运行，但会明显慢于 GPU。项目脚本已内置 Anaconda 下常见 OpenMP DLL 重复初始化问题的兼容设置。
