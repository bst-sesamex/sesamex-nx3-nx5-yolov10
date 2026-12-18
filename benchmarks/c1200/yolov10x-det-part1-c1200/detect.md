# YOLOv10 · `yolov10x-det-part1-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10x-det` · part 1 of 2 (`part1`)

Parts in execution order: **`yolov10x-det-part1-c1200`** → [`yolov10x-det-part2-c1200`](../../../benchmarks/c1200/yolov10x-det-part2-c1200/detect.md)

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
| Latency (median) | **40.361 ms** (rounds: 40.386, 40.356, 40.361 ms, 20 inferences per round) |
| Equivalent rate | **24.78 FPS** |
| Probe latency | 40.312 ms |
| NPU memory | 287.9 MiB (weights 16.1 MiB, internal 267.2 MiB, I/O 4.6 MiB) |
| Stability | 124 inferences in 5.04 s, 0 failures |
| `yolov10x-det` (each package once) | **61.619 ms / 16.23 FPS** |
| Model UID | `0x088a179c` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.518 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.565 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10x-det-part1-c1200/`, compiled from [`conversion/configs/c1200/yolov10x-det-part1-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10x-det-part1-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 16,890,944 | `e8d888b27c22188d41a1ab1f239a2d0a0c590fcc0dbf5f7a82abbc9f1a39e210` |
| `yolov10x-det-part1.ModelGraph.bin` | 1,468 | `aaabcdcd0e8483635169bc84c29b60c9731be5b3d35dd0f6b08097e449e65ca5` |
| `yolov10x-det-part1.ModelGraph.bin.txt` | 26,206 | `b51e6818449c4b6c466bf13e54f86903c36a1939dd19b4918d14bc2aeba1e881` |
| `yolov10x-det-part1.meta` | 2,671 | `108b758e69d255107baa0f227d8b1eae6df4603fc041bb3b32354be03ec164dc` |
| `yolov10x-det-part1.sdag.bin` | 132,096 | `8f7356ba3408f0011f57dcdcb2be8ee13f3675a04d60338830dd26e3d625e5c8` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10x-det
sh tools/benchmark.sh yolov10x-det --chip c1200
```
