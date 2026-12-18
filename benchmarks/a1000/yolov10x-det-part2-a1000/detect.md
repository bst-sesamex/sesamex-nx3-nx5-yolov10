# YOLOv10 · `yolov10x-det-part2-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10x-det` · part 2 of 2 (`part2`)

Parts in execution order: [`yolov10x-det-part1-a1000`](../../../benchmarks/a1000/yolov10x-det-part1-a1000/detect.md) → **`yolov10x-det-part2-a1000`**

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **32.790 ms** (rounds: 32.766, 32.790, 32.794 ms, 20 inferences per round) |
| Equivalent rate | **30.50 FPS** |
| Probe latency | 32.760 ms |
| NPU memory | 161.2 MiB (weights 16.2 MiB, internal 139.6 MiB, I/O 5.5 MiB) |
| Stability | 148 inferences in 5.02 s, 0 failures |
| `yolov10x-det` (each package once) | **95.712 ms / 10.45 FPS** |
| Model UID | `0x8f19230a` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.522 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.565 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `p5` | 1x640x20x20 | INT8 | DEFAULT | DWH |
| input `p4` | 1x640x40x40 | INT8 | DEFAULT | DWH |
| input `p3` | 1x320x80x80 | INT8 | DEFAULT | DWH |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10x-det-part2-a1000/`, compiled from [`conversion/configs/a1000/yolov10x-det-part2-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10x-det-part2-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 16,942,592 | `b3c153fa831a05cbae7485f611e8c4d0c72a6da621ae5079ed2b2b71b304b62a` |
| `yolov10x-det-part2.ModelGraph.bin` | 1,388 | `c8c1d61970c4930271d505a8414a2da5e9fa5373a80ce6c61d2881be31410ac2` |
| `yolov10x-det-part2.ModelGraph.bin.txt` | 24,703 | `f1aba9ce89b8eb11f3d19e89a112077c59dcf2c0bb832e689d76ccc3eb120590` |
| `yolov10x-det-part2.meta` | 3,816 | `70d1e4df642bc7d1e4975b4a33ec5e7f676d9a919c44f899ce771f5dbc98441a` |
| `yolov10x-det-part2.sdag.bin` | 140,800 | `ee22762408b42955119439dbcd0e9966dda7f4a43a20fabaa9bb3c7c03014d52` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10x-det
sh tools/benchmark.sh yolov10x-det --chip a1000
```
