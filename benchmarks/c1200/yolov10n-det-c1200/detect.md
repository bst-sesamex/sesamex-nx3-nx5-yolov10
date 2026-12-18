# YOLOv10 · `yolov10n-det-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10n-det`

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
| Latency (median) | **3.376 ms** (rounds: 3.376, 3.383, 3.372 ms, 50 inferences per round) |
| Equivalent rate | **296.24 FPS** |
| Probe latency | 3.388 ms |
| NPU memory | 12.3 MiB (weights 2.7 MiB, internal 6.9 MiB, I/O 2.7 MiB) |
| Stability | 1397 inferences in 5.00 s, 0 failures |
| Model UID | `0xe012f7ff` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.389 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.403 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10n-det-c1200/`, compiled from [`conversion/configs/c1200/yolov10n-det-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10n-det-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 2,845,376 | `941af9815c045f7a3995a03f7b3aecea641747f80cfbac0024c64dfb0669f9e8` |
| `yolov10n-det.ModelGraph.bin` | 160 | `b599a6e75537b731cf68bf8857b9b7155b9834abb406fe81dca453435b52828b` |
| `yolov10n-det.ModelGraph.bin.txt` | 2,495 | `ee726af080f955d2abe97d26ff6dd546b2b5df2c757708158ca418eee70e355e` |
| `yolov10n-det.meta` | 8,854 | `d46df65518a1f325c401a6be6ffd23581dede4a5b0c9934c1cd9e86f40de091d` |
| `yolov10n-det.sdag.bin` | 23,552 | `f7378547d3e6dd36bee7a7160b21d66af3111f9a8fa338cfb5cb9b4a601a9932` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10n-det
sh tools/benchmark.sh yolov10n-det --chip c1200
```
