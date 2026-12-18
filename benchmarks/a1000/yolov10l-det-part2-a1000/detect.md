# YOLOv10 · `yolov10l-det-part2-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10l-det` · part 2 of 2 (`part2`)

Parts in execution order: [`yolov10l-det-part1-a1000`](../../../benchmarks/a1000/yolov10l-det-part1-a1000/detect.md) → **`yolov10l-det-part2-a1000`**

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
| Latency (median) | **25.106 ms** (rounds: 25.225, 25.106, 25.056 ms, 20 inferences per round) |
| Equivalent rate | **39.83 FPS** |
| Probe latency | 24.995 ms |
| NPU memory | 126.9 MiB (weights 10.7 MiB, internal 111.3 MiB, I/O 4.8 MiB) |
| Stability | 193 inferences in 5.00 s, 0 failures |
| `yolov10l-det` (each package once) | **73.396 ms / 13.62 FPS** |
| Model UID | `0xd180b6c3` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.512 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.578 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `p5` | 1x512x20x20 | INT8 | DEFAULT | DWH |
| input `p4` | 1x512x40x40 | INT8 | DEFAULT | DWH |
| input `p3` | 1x256x80x80 | INT8 | DEFAULT | DWH |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10l-det-part2-a1000/`, compiled from [`conversion/configs/a1000/yolov10l-det-part2-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10l-det-part2-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 11,245,184 | `ad76854ad10212d70aeabca2684472b3ef3b8d2e2dcbd12a983b361a2d172156` |
| `yolov10l-det-part2.ModelGraph.bin` | 1,388 | `c8c1d61970c4930271d505a8414a2da5e9fa5373a80ce6c61d2881be31410ac2` |
| `yolov10l-det-part2.ModelGraph.bin.txt` | 24,703 | `f1aba9ce89b8eb11f3d19e89a112077c59dcf2c0bb832e689d76ccc3eb120590` |
| `yolov10l-det-part2.meta` | 3,816 | `c373dcad52ae0e4f3e2e78b086729c49c3873d4e9afa006b95f3af4c4a021b4f` |
| `yolov10l-det-part2.sdag.bin` | 140,800 | `4c95fc5cc31991abd422bb882ce790a75c93910cfdb27a87daf0a5794ba0d29e` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10l-det
sh tools/benchmark.sh yolov10l-det --chip a1000
```
