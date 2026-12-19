[English](./README.md) | 简体中文

# YOLOv10

适用平台为 **NX-3000-D008-M** 和 **NX-5000-D016-M**。

YOLOv10 实时端到端目标检测（n / s / m / b / l / x）。模型由 BSTNNX 8.3.1 为这两个平台编译。本仓库提供编译后的模型包、Python 与 C++ 示例、转换配置和测试报告。

## 概述

- **任务**：目标检测
- **论文**：https://arxiv.org/abs/2405.14458
- **上游实现**：[THU-MIG/yolov10](https://github.com/THU-MIG/yolov10)
- **工具链**：BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **板端运行时**：libbsnnrt 0.13.0
训练代码不包含在本仓库中。

### 部署说明

- 输入：640x640 letterbox，BGR 平面排布 uint8。BGR→RGB 与 1/256 缩放由 NPU 输入级完成，运行时不能再做颜色转换。
- 输出：各 stride 的原始检测头；DFL 解码、sigmoid、mask / 关键点组装与 NMS 在 CPU 上完成。
- 单图上限为 256 个 DAG。示例支持单段和两段推理，两段模型用 `--m2` 指定第二段。

### 上游预训练权重下载

- Ultralytics 官方 Release v8.3.0（`yolov10{n,s,m,b,l,x}.pt`）：https://github.com/ultralytics/assets/releases/tag/v8.3.0 （上游：https://github.com/THU-MIG/yolov10 ）

## 支持的模型

| 模型 | 任务 | 输入 | 段数 | NX-3000-D008-M (FPS) | NX-5000-D016-M (FPS) |
|-|-|-|-:|-:|-:|
| `yolov10b-det` | 目标检测 | 1x3x640x640 | 1 | [17.27](benchmarks/a1000/yolov10b-det-a1000/detect.md) | [28.63](benchmarks/c1200/yolov10b-det-c1200/detect.md) |
| `yolov10l-det` | 目标检测 | 1x3x640x640 | 2 | 13.62 ([1](benchmarks/a1000/yolov10l-det-part1-a1000/detect.md) + [2](benchmarks/a1000/yolov10l-det-part2-a1000/detect.md)) | 22.69 ([1](benchmarks/c1200/yolov10l-det-part1-c1200/detect.md) + [2](benchmarks/c1200/yolov10l-det-part2-c1200/detect.md)) |
| `yolov10m-det` | 目标检测 | 1x3x640x640 | 1 | [18.80](benchmarks/a1000/yolov10m-det-a1000/detect.md) | [30.20](benchmarks/c1200/yolov10m-det-c1200/detect.md) |
| `yolov10n-det` | 目标检测 | 1x3x640x640 | 1 | [169.08](benchmarks/a1000/yolov10n-det-a1000/detect.md) | [296.24](benchmarks/c1200/yolov10n-det-c1200/detect.md) |
| `yolov10s-det` | 目标检测 | 1x3x640x640 | 1 | [37.27](benchmarks/a1000/yolov10s-det-a1000/detect.md) | [66.56](benchmarks/c1200/yolov10s-det-c1200/detect.md) |
| `yolov10x-det` | 目标检测 | 1x3x640x640 | 2 | 10.45 ([1](benchmarks/a1000/yolov10x-det-part1-a1000/detect.md) + [2](benchmarks/a1000/yolov10x-det-part2-a1000/detect.md)) | 16.23 ([1](benchmarks/c1200/yolov10x-det-part1-c1200/detect.md) + [2](benchmarks/c1200/yolov10x-det-part2-c1200/detect.md)) |

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。单包速率采用工具未舍入的时延换算，分段合计采用报告中各段的毫秒值。稳定性测试独立计数。多段模型按每个包独立测得的时延各计一次后求和，未计入段间处理和重复调用。此值不能代表完整任务吞吐量。 [测试方法](./evaluator/README_cn.md)

## 精度

| 模型 | 评测集 | 指标 | FP32（ONNX Runtime） | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `yolov10b-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.568 | 0.524 | 0.524 |
| `yolov10l-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.578 | 0.512 | 0.508 |
| `yolov10m-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.535 | 0.456 | 0.460 |
| `yolov10n-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.403 | 0.388 | 0.389 |
| `yolov10s-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.476 | 0.410 | 0.420 |
| `yolov10x-det` | COCO val2017（前 200 张） | box mAP50-95 | 0.565 | 0.522 | 0.518 |

INT8 结果为板端实测；FP32 参考为浮点 ONNX 模型在 ONNX Runtime 上对同一批图像的结果。评测集为子集时，数据用于比较 INT8 与 FP32，不能与上游发布的全量结果直接比较。图像列表与命令见 [evaluator/README_cn.md](./evaluator/README_cn.md)。

## 模型包

| 平台 | 模型 | 包目录（按执行顺序） | 大小 | 编译配置 | 测试报告 |
|-|-|-|-:|-|-|
| NX-3000-D008-M | `yolov10b-det` | `yolov10b-det-a1000` | 20.4 MiB | [1](conversion/configs/a1000/yolov10b-det-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10b-det-a1000/detect.md) |
| NX-5000-D016-M | `yolov10b-det` | `yolov10b-det-c1200` | 20.3 MiB | [1](conversion/configs/c1200/yolov10b-det-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10b-det-c1200/detect.md) |
| NX-3000-D008-M | `yolov10l-det` | `yolov10l-det-part1-a1000` → `yolov10l-det-part2-a1000` | 26.1 MiB | [1](conversion/configs/a1000/yolov10l-det-part1-a1000/detect.yaml) [2](conversion/configs/a1000/yolov10l-det-part2-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10l-det-part1-a1000/detect.md) [2](benchmarks/a1000/yolov10l-det-part2-a1000/detect.md) |
| NX-5000-D016-M | `yolov10l-det` | `yolov10l-det-part1-c1200` → `yolov10l-det-part2-c1200` | 26.0 MiB | [1](conversion/configs/c1200/yolov10l-det-part1-c1200/detect.yaml) [2](conversion/configs/c1200/yolov10l-det-part2-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10l-det-part1-c1200/detect.md) [2](benchmarks/c1200/yolov10l-det-part2-c1200/detect.md) |
| NX-3000-D008-M | `yolov10m-det` | `yolov10m-det-a1000` | 16.6 MiB | [1](conversion/configs/a1000/yolov10m-det-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10m-det-a1000/detect.md) |
| NX-5000-D016-M | `yolov10m-det` | `yolov10m-det-c1200` | 16.4 MiB | [1](conversion/configs/c1200/yolov10m-det-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10m-det-c1200/detect.md) |
| NX-3000-D008-M | `yolov10n-det` | `yolov10n-det-a1000` | 2.7 MiB | [1](conversion/configs/a1000/yolov10n-det-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10n-det-a1000/detect.md) |
| NX-5000-D016-M | `yolov10n-det` | `yolov10n-det-c1200` | 2.7 MiB | [1](conversion/configs/c1200/yolov10n-det-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10n-det-c1200/detect.md) |
| NX-3000-D008-M | `yolov10s-det` | `yolov10s-det-a1000` | 8.5 MiB | [1](conversion/configs/a1000/yolov10s-det-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10s-det-a1000/detect.md) |
| NX-5000-D016-M | `yolov10s-det` | `yolov10s-det-c1200` | 8.5 MiB | [1](conversion/configs/c1200/yolov10s-det-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10s-det-c1200/detect.md) |
| NX-3000-D008-M | `yolov10x-det` | `yolov10x-det-part1-a1000` → `yolov10x-det-part2-a1000` | 32.6 MiB | [1](conversion/configs/a1000/yolov10x-det-part1-a1000/detect.yaml) [2](conversion/configs/a1000/yolov10x-det-part2-a1000/detect.yaml) | [1](benchmarks/a1000/yolov10x-det-part1-a1000/detect.md) [2](benchmarks/a1000/yolov10x-det-part2-a1000/detect.md) |
| NX-5000-D016-M | `yolov10x-det` | `yolov10x-det-part1-c1200` → `yolov10x-det-part2-c1200` | 32.6 MiB | [1](conversion/configs/c1200/yolov10x-det-part1-c1200/detect.yaml) [2](conversion/configs/c1200/yolov10x-det-part2-c1200/detect.yaml) | [1](benchmarks/c1200/yolov10x-det-part1-c1200/detect.md) [2](benchmarks/c1200/yolov10x-det-part2-c1200/detect.md) |

模型包在本仓库 `model/<芯片>/<包目录>/` 下，克隆后可直接在板端使用。执行 `sh tools/verify.sh --chip <芯片> <模型>` 按 `manifest.yaml` 校验每个文件的 SHA256。

## 目录结构

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT 许可
├── manifest.yaml                          # 模型索引与逐文件 SHA256
├── model/<chip>/<package>/                # 编译后的模型包
├── conversion/                            # 导出脚本与编译配置
├── benchmarks/<chip>/<package>/<task>.md  # 逐包测试报告
├── runtime/{common,cpp,python}/           # Python 与 C++ 示例、公共头文件
├── evaluator/                             # 性能与精度评测说明
├── test_data/                             # 示例输入与参考输出
├── tools/                                 # zoo.py、校验 / 运行 / 测速脚本、bsnn_bench
```

## 快速开始

板端需要：libbsnnrt 0.13.0 与 PyBSNN，Python 3 及 numpy、opencv-python、PyYAML，C++ 示例需要 g++ / CMake。

在板端执行 `python3 -c "import pybsnn"` 检查依赖。若未安装，请从目标板系统镜像配套的 SDK 发布包获取匹配 Python ABI 和 libbsnnrt 的 wheel，复制到板端后执行以下命令。仓库不含 wheel。

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

```bash
# 板端，在仓库根目录执行（在 NX-3000-D008-M 平台上使用 --chip a1000）
python3 tools/zoo.py list
sh tools/verify.sh --chip c1200 yolov10b-det
sh tools/run.sh yolov10b-det --chip c1200
sh tools/benchmark.sh yolov10b-det --chip c1200

# Python 示例（PyBSNN）
(cd runtime/python && python3 pybsnn_demo.py)

# C++ 示例（板端原生编译）
sh tools/build.sh
(cd runtime/cpp && bash run_demo.sh)
```

自行转换与编译模型见 [conversion/README_cn.md](./conversion/README_cn.md)。

## 许可

本仓库的代码与文档采用 MIT 许可，见 [LICENSE](./LICENSE)。

模型源自下列第三方项目与数据集，使用、再分发编译后的模型时须同时遵守其许可：

| 组件 | 来源 | 许可 |
|-|-|-|
| 模型代码 | [THU-MIG/yolov10](https://github.com/THU-MIG/yolov10) | AGPL-3.0 |
| 权重 | [Ultralytics release v8.3.0](https://github.com/ultralytics/assets/releases/tag/v8.3.0) | AGPL-3.0 |
| 训练数据 | [COCO (annotations CC BY 4.0; images remain with their owners)](https://cocodataset.org/#termsofuse) | CC BY 4.0 (annotations) |
