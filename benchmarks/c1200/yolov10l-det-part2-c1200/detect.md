# YOLOv10 · `yolov10l-det-part2-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10l-det` · part 2 of 2 (`part2`)

Parts in execution order: [`yolov10l-det-part1-c1200`](../../../benchmarks/c1200/yolov10l-det-part1-c1200/detect.md) → **`yolov10l-det-part2-c1200`**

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
| Latency (median) | **16.968 ms** (rounds: 16.968, 16.955, 16.968 ms, 20 inferences per round) |
| Equivalent rate | **58.93 FPS** |
| Probe latency | 16.951 ms |
| NPU memory | 127.3 MiB (weights 10.7 MiB, internal 111.7 MiB, I/O 4.8 MiB) |
| Stability | 287 inferences in 5.02 s, 0 failures |
| `yolov10l-det` (each package once) | **44.068 ms / 22.69 FPS** |
| Model UID | `0x7ec475fe` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.508 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.578 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `p5` | 1x512x20x20 | INT8 | DEFAULT | DWH |
| input `p4` | 1x512x40x40 | INT8 | DEFAULT | DWH |
| input `p3` | 1x256x80x80 | INT8 | DEFAULT | DWH |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10l-det-part2-c1200/`, compiled from [`conversion/configs/c1200/yolov10l-det-part2-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10l-det-part2-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 11,245,184 | `b4fdbb1097f3627142c6e9e4bcfc91dcb44404445cff8da2a0bf57465243e5d9` |
| `yolov10l-det-part2.ModelGraph.bin` | 1,388 | `c8c1d61970c4930271d505a8414a2da5e9fa5373a80ce6c61d2881be31410ac2` |
| `yolov10l-det-part2.ModelGraph.bin.txt` | 24,703 | `f1aba9ce89b8eb11f3d19e89a112077c59dcf2c0bb832e689d76ccc3eb120590` |
| `yolov10l-det-part2.meta` | 3,813 | `c250a173e2adf42ac127dfa217d7b2f7973019beb316a97a84a15a5886a1c42f` |
| `yolov10l-det-part2.sdag.bin` | 118,784 | `12e5793ece8a425dff4c2694658e9ccae71028cb65fcceb5ecbfa200b3740b10` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10l-det
sh tools/benchmark.sh yolov10l-det --chip c1200
```
