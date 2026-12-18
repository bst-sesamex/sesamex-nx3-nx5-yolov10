# YOLOv10 · `yolov10b-det-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10b-det`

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
| Latency (median) | **34.929 ms** (rounds: 34.930, 34.929, 34.911 ms, 20 inferences per round) |
| Equivalent rate | **28.63 FPS** |
| Probe latency | 35.050 ms |
| NPU memory | 241.4 MiB (weights 20.1 MiB, internal 217.9 MiB, I/O 3.5 MiB) |
| Stability | 143 inferences in 5.03 s, 0 failures |
| Model UID | `0x5d44da06` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.524 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.568 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10b-det-c1200/`, compiled from [`conversion/configs/c1200/yolov10b-det-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10b-det-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 21,067,072 | `d944f5d1134a26e315a99088e20b4f1c3e02a40b699bed1bd6aa8ea7d37e2b48` |
| `yolov10b-det.ModelGraph.bin` | 1,964 | `bb6a8769fdb50c9878d4161389cc162f95ded93a1382d2ad022d340c272fa511` |
| `yolov10b-det.ModelGraph.bin.txt` | 35,283 | `f53e29bb8a8fcd767ea8b7af0abf5c0ccc00f117739436473fae12a56cd23c1a` |
| `yolov10b-det.meta` | 2,709 | `9dbed34a3a85502e208cb57c8f62f982fac5c054b70aa897133fdc942648b798` |
| `yolov10b-det.sdag.bin` | 175,616 | `4d7112cd3103070f87d5feca479a650ba7d1ea3b45a6dfaa0ba22825ee685831` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10b-det
sh tools/benchmark.sh yolov10b-det --chip c1200
```
