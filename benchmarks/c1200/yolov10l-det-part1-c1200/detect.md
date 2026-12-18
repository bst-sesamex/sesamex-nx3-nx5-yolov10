# YOLOv10 · `yolov10l-det-part1-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10l-det` · part 1 of 2 (`part1`)

Parts in execution order: **`yolov10l-det-part1-c1200`** → [`yolov10l-det-part2-c1200`](../../../benchmarks/c1200/yolov10l-det-part2-c1200/detect.md)

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **27.100 ms** (rounds: 27.100, 27.082, 27.117 ms, 20 inferences per round) |
| Equivalent rate | **36.90 FPS** |
| Probe latency | 27.073 ms |
| NPU memory | 176.1 MiB (weights 15.0 MiB, internal 157.2 MiB, I/O 3.9 MiB) |
| Stability | 183 inferences in 5.01 s, 0 failures |
| `yolov10l-det` (each package once) | **44.068 ms / 22.69 FPS** |
| Model UID | `0x41d42872` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.508 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.578 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10l-det-part1-c1200/`, compiled from [`conversion/configs/c1200/yolov10l-det-part1-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10l-det-part1-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 15,743,680 | `3a6b53b388d5c5d0439e1cf74be50f18bd30de18af2e252f3a4cd49b364bcbd5` |
| `yolov10l-det-part1.ModelGraph.bin` | 1,180 | `ae7f2abcc2d659b39a3ec71bd8ce720bd7d8b682136f8e1b2a6ad25b8acb8ad1` |
| `yolov10l-det-part1.ModelGraph.bin.txt` | 20,979 | `1645edfb111b74b3e9129b64ea458f98f50274e8e5af9d4bb659cc778127add0` |
| `yolov10l-det-part1.meta` | 2,672 | `823bdde0d36367774d110c4977f2c82e7bf7360d1033158ce8249dfedec14b40` |
| `yolov10l-det-part1.sdag.bin` | 107,520 | `d4127930c8a89c892cc2a666febe6b3a4157f508dc3b8a4765637e172470ef1e` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10l-det
sh tools/benchmark.sh yolov10l-det --chip c1200
```
