# YOLOv10 · `yolov10l-det-part1-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10l-det` · part 1 of 2 (`part1`)

Parts in execution order: **`yolov10l-det-part1-a1000`** → [`yolov10l-det-part2-a1000`](../../../benchmarks/a1000/yolov10l-det-part2-a1000/detect.md)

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
| Latency (median) | **48.290 ms** (rounds: 48.290, 48.290, 48.287 ms, 20 inferences per round) |
| Equivalent rate | **20.71 FPS** |
| Probe latency | 48.345 ms |
| NPU memory | 173.4 MiB (weights 15.0 MiB, internal 154.5 MiB, I/O 3.9 MiB) |
| Stability | 103 inferences in 5.02 s, 0 failures |
| `yolov10l-det` (each package once) | **73.396 ms / 13.62 FPS** |
| Model UID | `0xeeeef057` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.512 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.578 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10l-det-part1-a1000/`, compiled from [`conversion/configs/a1000/yolov10l-det-part1-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10l-det-part1-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 15,743,680 | `97cf29d51cc9bb96229eadbafdfc9ef7d9f3daaeaebb4880fa71d6926121a204` |
| `yolov10l-det-part1.ModelGraph.bin` | 1,188 | `c8b8118a343629e5003fe8107794a982432063dd3cdd59e71e052f19635b7cb3` |
| `yolov10l-det-part1.ModelGraph.bin.txt` | 21,124 | `2dc5ec46418de08f4cbac84d0784cd1fb99f44ada1d2bc134bd39ebffc95e29b` |
| `yolov10l-det-part1.meta` | 2,675 | `c3a6ea109a10a0404956f78369cb64e25f5b310e417156aec7e4d708eb9fef3f` |
| `yolov10l-det-part1.sdag.bin` | 176,640 | `b068aeda48bc9a4f63a04c49f95355933fc82bebb4de8ba3aa92f71fb2357b2e` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10l-det
sh tools/benchmark.sh yolov10l-det --chip a1000
```
