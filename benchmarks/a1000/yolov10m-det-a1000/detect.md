# YOLOv10 · `yolov10m-det-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10m-det`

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
| Latency (median) | **53.188 ms** (rounds: 53.162, 53.403, 53.188 ms, 20 inferences per round) |
| Equivalent rate | **18.80 FPS** |
| Probe latency | 53.166 ms |
| NPU memory | 187.4 MiB (weights 16.3 MiB, internal 167.7 MiB, I/O 3.5 MiB) |
| Stability | 94 inferences in 5.03 s, 0 failures |
| Model UID | `0x3acaafea` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.456 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.535 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10m-det-a1000/`, compiled from [`conversion/configs/a1000/yolov10m-det-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10m-det-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 17,063,872 | `3546234c0503e71d4b01289b2156656cdcbca2b22cbe33f48c679ed2d11667a2` |
| `yolov10m-det.ModelGraph.bin` | 1,908 | `e6c7e8e763b93c2acf827c456daf3c21e0a74e6599e73870c6904cea1d479cd3` |
| `yolov10m-det.ModelGraph.bin.txt` | 34,268 | `cd0bfdaf5a9b0601b6cdaacf6a5630312558986064edefc921956f5278191ab4` |
| `yolov10m-det.meta` | 2,712 | `2b22dad17d9ac72937ee0b8127475456dcf65ec6a1583e2739e834f692d02f8d` |
| `yolov10m-det.sdag.bin` | 259,840 | `99632d8f03b6851296bf585dff8fea11523a77e4a5309cef99d0ac8a7a9447cf` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10m-det
sh tools/benchmark.sh yolov10m-det --chip a1000
```
