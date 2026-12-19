English | [简体中文](./README_cn.md)

# YOLOv10

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

Real-time end-to-end object detection with YOLOv10 (n, s, m, b, l, x). The models are compiled with BSTNNX 8.3.1 for both platforms. This repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Object detection
- **Paper**: https://arxiv.org/abs/2405.14458
- **Upstream**: [THU-MIG/yolov10](https://github.com/THU-MIG/yolov10)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0
Training code is not part of this repository.

### Deployment notes

- Input: 640x640 letterbox, BGR planar uint8. The NPU input stage converts BGR to RGB and scales by 1/256, so the runtime must not convert colors.
- Output: raw per-stride heads; DFL decoding, sigmoid, mask / keypoint assembly and NMS run on the CPU.
- Each graph supports up to 256 DAGs. The demos support one or two parts. For two-part models, pass the second package with `--m2`.

### Upstream pretrained weights

- Ultralytics official Release v8.3.0 (`yolov10{n,s,m,b,l,x}.pt`): https://github.com/ultralytics/assets/releases/tag/v8.3.0 (upstream: https://github.com/THU-MIG/yolov10)

## Supported models

| Model | Task | Input | Parts | NX-3000-D008-M (FPS) | NX-5000-D016-M (FPS) |
|-|-|-|-:|-:|-:|
| `yolov10b-det` | Object detection | 1x3x640x640 | 1 | [17.27](benchmarks/a1000/yolov10b-det-a1000/detect.md) | [28.63](benchmarks/c1200/yolov10b-det-c1200/detect.md) |
| `yolov10l-det` | Object detection | 1x3x640x640 | 2 | 13.62 ([1](benchmarks/a1000/yolov10l-det-part1-a1000/detect.md) + [2](benchmarks/a1000/yolov10l-det-part2-a1000/detect.md)) | 22.69 ([1](benchmarks/c1200/yolov10l-det-part1-c1200/detect.md) + [2](benchmarks/c1200/yolov10l-det-part2-c1200/detect.md)) |
| `yolov10m-det` | Object detection | 1x3x640x640 | 1 | [18.80](benchmarks/a1000/yolov10m-det-a1000/detect.md) | [30.20](benchmarks/c1200/yolov10m-det-c1200/detect.md) |
| `yolov10n-det` | Object detection | 1x3x640x640 | 1 | [169.08](benchmarks/a1000/yolov10n-det-a1000/detect.md) | [296.24](benchmarks/c1200/yolov10n-det-c1200/detect.md) |
| `yolov10s-det` | Object detection | 1x3x640x640 | 1 | [37.27](benchmarks/a1000/yolov10s-det-a1000/detect.md) | [66.56](benchmarks/c1200/yolov10s-det-c1200/detect.md) |
| `yolov10x-det` | Object detection | 1x3x640x640 | 2 | 10.45 ([1](benchmarks/a1000/yolov10x-det-part1-a1000/detect.md) + [2](benchmarks/a1000/yolov10x-det-part2-a1000/detect.md)) | 16.23 ([1](benchmarks/c1200/yolov10x-det-part1-c1200/detect.md) + [2](benchmarks/c1200/yolov10x-det-part2-c1200/detect.md)) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. For split models, each package contributes its independently measured latency once. This sum excludes inter-stage processing and repeated calls. It does not measure full task throughput. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `yolov10b-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.568 | 0.524 | 0.524 |
| `yolov10l-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.578 | 0.512 | 0.508 |
| `yolov10m-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.535 | 0.456 | 0.460 |
| `yolov10n-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.403 | 0.388 | 0.389 |
| `yolov10s-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.476 | 0.410 | 0.420 |
| `yolov10x-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.565 | 0.522 | 0.518 |

INT8 results are measured on the boards; the FP32 reference runs the float ONNX model in ONNX Runtime on the same images. Where the dataset column names a subset, the figures compare INT8 with FP32 and are not comparable with full-set results published upstream. Image lists and commands are in [evaluator/README.md](./evaluator/README.md).

## Model packages

| Platform | Model | Package directories (execution order) | Size | Config | Report |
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

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT
├── manifest.yaml                          # model index and per-file SHA256
├── model/<chip>/<package>/                # compiled model packages
├── conversion/                            # export scripts and compile configs
├── benchmarks/<chip>/<package>/<task>.md  # per-package test report
├── runtime/{common,cpp,python}/           # Python and C++ samples, shared headers
├── evaluator/                             # benchmark and accuracy instructions
├── test_data/                             # sample inputs and reference outputs
├── tools/                                 # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

```bash
# On the board, from the repository root (use --chip a1000 on NX-3000-D008-M)
python3 tools/zoo.py list
sh tools/verify.sh --chip c1200 yolov10b-det
sh tools/run.sh yolov10b-det --chip c1200
sh tools/benchmark.sh yolov10b-det --chip c1200

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
sh tools/build.sh
(cd runtime/cpp && bash run_demo.sh)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| Model code | [THU-MIG/yolov10](https://github.com/THU-MIG/yolov10) | AGPL-3.0 |
| Weights | [Ultralytics release v8.3.0](https://github.com/ultralytics/assets/releases/tag/v8.3.0) | AGPL-3.0 |
| Training data | [COCO (annotations CC BY 4.0; images remain with their owners)](https://cocodataset.org/#termsofuse) | CC BY 4.0 (annotations) |
