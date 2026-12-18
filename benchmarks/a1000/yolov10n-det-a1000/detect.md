# YOLOv10 · `yolov10n-det-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10n-det`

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
| Latency (median) | **5.914 ms** (rounds: 5.920, 5.914, 5.913 ms, 50 inferences per round) |
| Equivalent rate | **169.08 FPS** |
| Probe latency | 5.934 ms |
| NPU memory | 11.5 MiB (weights 2.7 MiB, internal 6.4 MiB, I/O 2.3 MiB) |
| Stability | 800 inferences in 5.00 s, 0 failures |
| Model UID | `0x7473d76c` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.388 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.403 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10n-det-a1000/`, compiled from [`conversion/configs/a1000/yolov10n-det-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10n-det-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 2,845,376 | `10366100dda86079ab32d985a9de073d4006e768918b9c6e434423f568d6b93f` |
| `yolov10n-det.ModelGraph.bin` | 160 | `b599a6e75537b731cf68bf8857b9b7155b9834abb406fe81dca453435b52828b` |
| `yolov10n-det.ModelGraph.bin.txt` | 2,495 | `ee726af080f955d2abe97d26ff6dd546b2b5df2c757708158ca418eee70e355e` |
| `yolov10n-det.meta` | 8,856 | `8d228f08fa2e41b3ad443867d84751c2dd0defda6df1a1dfa5897e33abeb757e` |
| `yolov10n-det.sdag.bin` | 23,808 | `4cc8c690a6f8c44d8986820ba223acb8483d0b07c05fdd5e31838a1c6d3b1139` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10n-det
sh tools/benchmark.sh yolov10n-det --chip a1000
```
