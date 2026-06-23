深度学习在智慧电力设备输电线上的应用-无人机电力场景输电线路植被被侵占输电线树障检测数据集 无人机电力设备输电线异物检测数据集 无人机电力设备输电线异物入侵检测数据集
@[toc]


**数据集文字描述：**

无人机电力场景输电线路植输电线树障检测数据集
VOC+YOLO格式2981张2类别。
数据集中有部分增强图片

数据集格式：Pascal VOC格式+YOLO格式(不包含分割路径的txt文件，仅仅包含jpg图片以及对应的VOC格式xml文件和yolo格式txt文件)

图片数量(jpg文件个数)：2981

标注数量(xml文件个数)：2981

标注数量(txt文件个数)：2981

标注类别数：2

标注类别名称(注意yolo格式类别顺序不和这个对应，而以labels文件夹classes.txt为准):["normal","tree_barrier"]

类别标注的框数：

normal 框数 = 16

tree_barrier 框数 = 3360

总框数：3376

标注工具：labelImg
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/07ad58c791fc42268fef3410de578d91.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/383fa888342f4ad08f4f8e966850ab8b.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/88d328bd6afe4fc3b34c621a0cdc501e.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/869da4d6fbbb49bfa3687c8e0dbb2338.png)

---

### 📁 无人机电力场景输电线路树障检测数据集 描述表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | 无人机电力场景输电线路植被侵占（树障）检测数据集 |
| **图像总数（.jpg 文件数）** | 2,981 张 |
| **标注文件总数（.xml 文件数）** | 2,981 个（Pascal VOC 格式） |
| **标注文件总数（.txt 文件数）** | 2,981 个（YOLO 格式） |
| **数据集格式** | 同时提供 **Pascal VOC XML** 和 **YOLO TXT** 格式标注<br>（不含分割路径信息，仅包含图像与对应标签） |
| **标注工具** | [labelImg](https://github.com/tzutalin/labelImg) |
| **标注类别数** | 2 类 |
| **类别名称（原始标注）** | `["normal", "tree_barrier"]`<br>⚠️ 注意：YOLO 格式中类别索引以 `classes.txt` 为准，顺序可能不同 |
| **类别说明** | - `normal`：输电线路周围无植被侵占，安全状态<br>- `tree_barrier`：树木/植被靠近或接触导线，存在安全隐患 |
| **总标注框数** | **3,376 个** |
| **各类别标注框数量** | - `normal`：16 个框<br>- `tree_barrier`：3,360 个框 |
| **每图平均标注框数** | 约 **1.13 个/图**（3,376 ÷ 2,981） |
| **图像来源** | 无人机巡检拍摄的输电线路沿线图像 |
| **应用场景** | - 输电线路树障智能识别<br>- 电力通道安全隐患自动检测<br>- 电网运维辅助决策系统 |
| **数据增强** | 包含部分增强图像（如旋转、亮度调整、镜像等），提升模型泛化能力 |
| **训练/验证/测试划分** | 未预定义，需用户自行划分（建议比例：80%/10%/10%） |

---

### 🧩 类别明细表

| **类别ID（YOLO）** | **类别名称** | **中文含义** | **标注框数量** | **占比** | **说明** |
|--------------------|--------------|----------------|----------------|----------|----------|
| 0 | normal | 正常（无树障） | 16 | **0.47%** | 极少数图像中仅标注“正常区域”，多数图像不含此类别 |
| 1 | tree_barrier | 树障（植被侵占） | 3,360 | **99.53%** | 主要关注类别，表示树木接近或触碰输电线 |

> 🔔 **注意**：  
> - `normal` 类别样本极少，实际使用中可能仅用于对比学习或负样本分析。  
> - 多数图像只包含 `tree_barrier` 类别，属于典型的 **正样本主导型数据集**。  
> - YOLO 格式中类别索引由 `labels/classes.txt` 决定，请检查文件内容确认映射关系。

---

### 📁 博主推荐目录结构

```bash
power_line_tree_barrier/
├── images/
│   ├── img_0001.jpg
│   └── ...        # 共 2981 张 .jpg 图像
├── annotations_voc/
│   ├── img_0001.xml
│   └── ...        # Pascal VOC 格式 XML 文件
├── labels/
│   ├── img_0001.txt
│   └── ...        # YOLO 格式 .txt 文件（每行：class_id x_center y_center w h）
│   └── classes.txt # 内容应为：normal\ntree_barrier（或按实际顺序）
├── train.txt      # 训练集图像路径列表（需自行生成）
├── val.txt        # 验证集图像路径列表
├── test.txt       # 测试集图像路径列表
└── README.md
```

---

### 📄 YOLO 配置文件 `tree_barrier.yaml` 示例

```yaml
# tree_barrier.yaml
path: ./power_line_tree_barrier
train: ./train.txt
val: ./val.txt
test: ./test.txt

# 类别数量
nc: 2

# 类别名称（必须与 labels/classes.txt 一致）
names:
  - normal         # 正常区域（极少）
  - tree_barrier   # 树障（主要目标）
```

---


当然可以！以下是针对您提供的 **无人机电力场景输电线路树障检测数据集**（含 2 类：`normal`, `tree_barrier`，2981 张图像，VOC + YOLO 格式），使用 **YOLOv8** 进行目标检测的 **完整详细训练代码与全流程说明**。

我们使用 [Ultralytics YOLOv8 官方库](https://github.com/ultralytics/ultralytics) 作为训练框架。

---

## ✅ 一、项目目录结构建议

```bash
tree_barrier_detection/
├── dataset/
│   ├── images/
│   │   ├── img_0001.jpg
│   │   └── ...
│   ├── labels/
│   │   ├── img_0001.txt
│   │   └── ...
│   └── classes.txt        # 内容：normal\ntree_barrier
├── data.yaml              # 数据集配置文件
├── train.py               # 自定义训练脚本
├── split_dataset.py       # 划分训练/验证/测试集
└── README.md
```

---

## ✅ 二、安装 YOLOv8 环境

```bash
# 安装 ultralytics（含 YOLOv8）
pip install ultralytics

# 或从源码安装（推荐）
git clone https://github.com/ultralytics/ultralytics.git
cd ultralytics
pip install -e .
```

> ✅ 支持 PyTorch 1.8+，CUDA 加速（GPU）

---

## ✅ 三、生成训练/验证/测试集划分

创建 `split_dataset.py` 脚本，自动划分数据集（如 80% 训练，10% 验证，10% 测试）：

```python
# split_dataset.py
import os
import random
from pathlib import Path

# 数据集路径
image_dir = 'dataset/images'
train_txt = 'train.txt'
val_txt = 'val.txt'
test_txt = 'test.txt'

# 获取所有图像文件（.jpg）
images = [f for f in os.listdir(image_dir) if f.endswith('.jpg')]
random.shuffle(images)

# 划分比例
train_ratio = 0.8
val_ratio = 0.1
test_ratio = 0.1

train_size = int(len(images) * train_ratio)
val_size = int(len(images) * val_ratio)

train_images = images[:train_size]
val_images = images[train_size:train_size + val_size]
test_images = images[train_size + val_size:]

# 写入文件列表
def write_list(lst, filename):
    with open(filename, 'w') as f:
        for img in lst:
            f.write(f"dataset/images/{img}\n")

write_list(train_images, train_txt)
write_list(val_images, val_txt)
write_list(test_images, test_txt)

print(f"Split completed: train={len(train_images)}, val={len(val_images)}, test={len(test_images)}")
```

运行：
```bash
python split_dataset.py
```

---

## ✅ 四、创建 YOLO 配置文件 `data.yaml`

```yaml
# data.yaml
path: ./dataset
train: train.txt
val: val.txt
test: test.txt

# 类别数量
nc: 2

# 类别名称（必须与 labels/classes.txt 一致）
names:
  - normal         # 正常（极少）
  - tree_barrier   # 树障（主要目标）
```

---

## ✅ 五、自定义训练脚本 `train.py`

```python
# train.py
from ultralytics import YOLO
import torch

def main():
    # 检查 GPU
    device = '0' if torch.cuda.is_available() else 'cpu'
    print(f"Using device: {device}")

    # 加载预训练模型（推荐使用 yolo8n 或 yolo8s）
    model = YOLO('yolov8s.pt')  # 可选: yolov8n.pt, yolov8m.pt, yolov8l.pt

    # 开始训练
    results = model.train(
        data='data.yaml',           # 数据配置文件
        epochs=100,                 # 训练轮数
        imgsz=640,                  # 输入图像大小
        batch=16,                   # 批次大小（根据显存调整）
        name='tree_barrier_exp',    # 实验名称
        project='runs/train',       # 日志保存路径
        exist_ok=False,             # 不覆盖已有实验
        device=device,              # 使用 GPU 或 CPU
        workers=4,                  # 数据加载线程数
        optimizer='AdamW',          # 优化器（适合小数据集）
        lr0=0.001,                  # 初始学习率
        patience=10,                # 早停：验证损失连续10轮不下降则停止
        save_period=1,              # 每轮都保存
        val=True,                   # 每轮验证
        plots=True                  # 保存训练过程可视化图（PR曲线、混淆矩阵等）
    )

    print("Training completed.")
    return results

if __name__ == '__main__':
    main()
```

---

## ✅ 六、启动训练

```bash
python train.py
```

---

## ✅ 七、训练结果说明

训练完成后，日志保存在：

```
runs/train/tree_barrier_exp/
├── weights/
│   ├── best.pt    # mAP 最高的模型
│   └── last.pt    # 最后一轮模型
├── results.png    # loss, mAP, precision, recall 曲线
├── confusion_matrix.png  # 混淆矩阵
├── PR_curve.png   # 各类别 Precision-Recall 曲线
└── labels_correlogram.jpg  # 标注分布图
```

---

## ✅ 八、模型推理（检测新图像）

```python
# detect.py
from ultralytics import YOLO

# 加载训练好的模型
model = YOLO('runs/train/tree_barrier_exp/weights/best.pt')

# 推理
results = model.predict(
    source='dataset/images/',     # 图像路径
    save=True,                    # 保存结果图像
    project='runs/detect',
    name='tree_barrier_test',
    conf=0.4,                     # 置信度阈值
    iou=0.45,                     # NMS IOU 阈值
    imgsz=640,
    device='0' if torch.cuda.is_available() else 'cpu'
)

print("Detection completed.")
```

运行：
```bash
python detect.py
```

---

## ✅ 九、评估模型性能

```bash
# 评估验证集性能
yolo task=detect mode=val model=runs/train/tree_barrier_exp/weights/best.pt data=data.yaml
```

输出：
- **mAP@0.5**
- **Precision, Recall, F1-score**
- **每类别的 AP**

---

## ✅ 十、导出模型（用于部署）

```python
# export.py
from ultralytics import YOLO

model = YOLO('runs/train/tree_barrier_exp/weights/best.pt')
model.export(format='onnx', dynamic=True)   # 支持 onnx, engine, tflite, torchscript 等
```

生成 `best.onnx`，可用于：
- C++ 推理（ONNX Runtime）
- 边缘设备部署（TensorRT, Jetson）
- Web 应用（ONNX.js）

---

## ✅ 十一、关键训练建议（针对本数据集）

| 问题 | 建议 |
|------|------|
| **类别极度不平衡**<br>`normal`:16, `tree_barrier`:3360 | - 忽略 `normal` 类（可设为背景）<br>- 重点优化 `tree_barrier` 的 Recall |
| **小目标检测** | - 使用 `imgsz=640` 或更高<br>- 启用 Mosaic 数据增强（YOLOv8 默认开启） |
| **数据增强** | YOLOv8 默认增强已足够，也可自定义 `augment=True` |
| **早停机制** | 设置 `patience=10` 防止过拟合 |
| **学习率** | `lr0=0.001` 适合 AdamW；若用 SGD 可设为 0.01 |

---

