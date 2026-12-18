# YOLOv10 · `yolov10x-det-part1-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10x-det` · part 1 of 2 (`part1`)

Parts in execution order: **`yolov10x-det-part1-a1000`** → [`yolov10x-det-part2-a1000`](../../../benchmarks/a1000/yolov10x-det-part2-a1000/detect.md)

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
| Latency (median) | **62.922 ms** (rounds: 62.922, 62.915, 62.923 ms, 20 inferences per round) |
| Equivalent rate | **15.89 FPS** |
| Probe latency | 62.977 ms |
| NPU memory | 243.2 MiB (weights 16.1 MiB, internal 222.5 MiB, I/O 4.6 MiB) |
| Stability | 79 inferences in 5.01 s, 0 failures |
| `yolov10x-det` (each package once) | **95.712 ms / 10.45 FPS** |
| Model UID | `0xdee73191` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.522 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.565 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10x-det-part1-a1000/`, compiled from [`conversion/configs/a1000/yolov10x-det-part1-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10x-det-part1-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 16,890,944 | `755b9cd3b1ec228e826e4e1bdcbb7e468b2201fd49aabd1fafebd21b1c68193f` |
| `yolov10x-det-part1.ModelGraph.bin` | 1,476 | `07c13057bae2a9d0d01056080de3002a94365aa999eb530ffbc7fc731d926a89` |
| `yolov10x-det-part1.ModelGraph.bin.txt` | 26,351 | `2d49e8dd7d2523946a849f84f9daa9832bb193dbd4865be4f93caa7d9fa730b3` |
| `yolov10x-det-part1.meta` | 2,675 | `ab3e04ebba86aacf469c73bd291091bf090e21e0c28187c9aeb49c7f0dcf6758` |
| `yolov10x-det-part1.sdag.bin` | 201,216 | `52363da2eab80a57bd2456e89f02c5f603d2efbfc6d196bbb0b2400e034a1cce` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10x-det
sh tools/benchmark.sh yolov10x-det --chip a1000
```
