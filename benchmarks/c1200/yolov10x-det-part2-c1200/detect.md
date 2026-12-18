# YOLOv10 · `yolov10x-det-part2-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10x-det` · part 2 of 2 (`part2`)

Parts in execution order: [`yolov10x-det-part1-c1200`](../../../benchmarks/c1200/yolov10x-det-part1-c1200/detect.md) → **`yolov10x-det-part2-c1200`**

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
| Latency (median) | **21.258 ms** (rounds: 21.254, 21.258, 21.260 ms, 20 inferences per round) |
| Equivalent rate | **47.04 FPS** |
| Probe latency | 21.331 ms |
| NPU memory | 176.0 MiB (weights 16.2 MiB, internal 154.3 MiB, I/O 5.5 MiB) |
| Stability | 229 inferences in 5.02 s, 0 failures |
| `yolov10x-det` (each package once) | **61.619 ms / 16.23 FPS** |
| Model UID | `0xd1634556` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.518 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.565 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `p5` | 1x640x20x20 | INT8 | DEFAULT | DWH |
| input `p4` | 1x640x40x40 | INT8 | DEFAULT | DWH |
| input `p3` | 1x320x80x80 | INT8 | DEFAULT | DWH |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10x-det-part2-c1200/`, compiled from [`conversion/configs/c1200/yolov10x-det-part2-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10x-det-part2-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 16,942,592 | `2b122026a6a1ea8cd7a67689c97c190dc61ad6e36b8290b608b310e5ad442f44` |
| `yolov10x-det-part2.ModelGraph.bin` | 1,388 | `c8c1d61970c4930271d505a8414a2da5e9fa5373a80ce6c61d2881be31410ac2` |
| `yolov10x-det-part2.ModelGraph.bin.txt` | 24,703 | `f1aba9ce89b8eb11f3d19e89a112077c59dcf2c0bb832e689d76ccc3eb120590` |
| `yolov10x-det-part2.meta` | 3,813 | `86de53c39b43c0fe6e118630230d89bd87ac1f8f984a69985ffe23d9c6fc0e97` |
| `yolov10x-det-part2.sdag.bin` | 118,784 | `a5c8467ad4808b426f92d60829cf466f9204d76adf20db2b40a4faf819e4a024` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10x-det
sh tools/benchmark.sh yolov10x-det --chip c1200
```
