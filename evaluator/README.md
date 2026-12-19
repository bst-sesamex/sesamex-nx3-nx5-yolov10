English | [简体中文](./README_cn.md)

# YOLOv10 evaluation

This document describes how the performance and accuracy figures of this repository are produced.

## Prerequisites

- Board: NX-3000-D008-M or NX-5000-D016-M with libbsnnrt 0.13.0 and PyBSNN.
- Model packages under `model/<chip>/` checked with `sh tools/verify.sh --chip <chip>`.
- For accuracy: Python 3 with numpy and opencv-python on the board; onnxruntime (FP32 reference) and pycocotools (COCO scoring) on a host PC.

## NPU inference benchmark

2026-12-18 · libbsnnrt 0.13.0 · firmware master-v8.0.0 · automatic engine selection.

| Board | System | Kernel | bstnpu driver |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. For split models, each package contributes its independently measured latency once. This sum excludes inter-stage processing and repeated calls. It does not measure full task throughput.

An independent two-call probe sets N to 50 below 15 ms, 20 from 15 to under 80 ms, 8 from 80 to under 300 ms, or 3 at 300 ms and above. Single-package rates use unrounded latency. Split estimates add the reported millisecond values. A separate stability test runs for at least five seconds and counts calls by completion status. Numbered links lead to the reports. Timing does not verify accuracy.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `yolov10b-det` | 1 | 57.916 / 17.27 ([1](../benchmarks/a1000/yolov10b-det-a1000/detect.md)) | 34.929 / 28.63 ([1](../benchmarks/c1200/yolov10b-det-c1200/detect.md)) |
| `yolov10l-det` | 2 | 73.396 / 13.62 ([1](../benchmarks/a1000/yolov10l-det-part1-a1000/detect.md) [2](../benchmarks/a1000/yolov10l-det-part2-a1000/detect.md)) | 44.068 / 22.69 ([1](../benchmarks/c1200/yolov10l-det-part1-c1200/detect.md) [2](../benchmarks/c1200/yolov10l-det-part2-c1200/detect.md)) |
| `yolov10m-det` | 1 | 53.188 / 18.80 ([1](../benchmarks/a1000/yolov10m-det-a1000/detect.md)) | 33.110 / 30.20 ([1](../benchmarks/c1200/yolov10m-det-c1200/detect.md)) |
| `yolov10n-det` | 1 | 5.914 / 169.08 ([1](../benchmarks/a1000/yolov10n-det-a1000/detect.md)) | 3.376 / 296.24 ([1](../benchmarks/c1200/yolov10n-det-c1200/detect.md)) |
| `yolov10s-det` | 1 | 26.833 / 37.27 ([1](../benchmarks/a1000/yolov10s-det-a1000/detect.md)) | 15.023 / 66.56 ([1](../benchmarks/c1200/yolov10s-det-c1200/detect.md)) |
| `yolov10x-det` | 2 | 95.712 / 10.45 ([1](../benchmarks/a1000/yolov10x-det-part1-a1000/detect.md) [2](../benchmarks/a1000/yolov10x-det-part2-a1000/detect.md)) | 61.619 / 16.23 ([1](../benchmarks/c1200/yolov10x-det-part1-c1200/detect.md) [2](../benchmarks/c1200/yolov10x-det-part2-c1200/detect.md)) |

### Reproduce on the board

Install g++ with C++17 support and the libbsnnrt and libbsrpc development files on the board. Start Bash at the repository root and select the target platform.

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
sh tools/verify.sh --chip "$CHIP" yolov10b-det
sh tools/benchmark.sh yolov10b-det --chip "$CHIP"
```

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `yolov10b-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.568 | 0.524 | 0.524 |
| `yolov10l-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.578 | 0.512 | 0.508 |
| `yolov10m-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.535 | 0.456 | 0.460 |
| `yolov10n-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.403 | 0.388 | 0.389 |
| `yolov10s-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.476 | 0.410 | 0.420 |
| `yolov10x-det` | COCO val2017 (first 200 images) | box mAP50-95 | 0.565 | 0.522 | 0.518 |

### Datasets

- COCO: the first 200 images of val2017 sorted by file name, with the official annotations.

Datasets are not included in this repository; obtain them from their official sources under their licenses.

### Usage

```bash
read -r -p "COCO directory: " COCO
python3 evaluator/eval_yolo_det_coco.py --backend pybsnn --model model/c1200/yolov10b-det-c1200 --images "$COCO"/val2017 --ann "$COCO"/annotations/instances_val2017.json --limit 200
```

Run this FP32 example on the host from the repository root using the same data. The ONNX backend requires an unsplit float graph. For a split variant, use the export before partitioning and check the output layout. The first part alone is insufficient.

```bash
read -r -p "COCO directory: " COCO
python3 evaluator/eval_yolo_det_coco.py --backend onnx --model conversion/assets/yolov10b-det/yolov10b-det.onnx --images "$COCO"/val2017 --ann "$COCO"/annotations/instances_val2017.json --limit 200
```

## Files

- [`eval_yolo_det_coco.py`](./eval_yolo_det_coco.py): COCO val2017 mAP for YOLO detection models with raw per-stride heads.
