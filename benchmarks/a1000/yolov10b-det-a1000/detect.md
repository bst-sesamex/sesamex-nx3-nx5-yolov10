# YOLOv10 · `yolov10b-det-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10b-det`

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
| Latency (median) | **57.916 ms** (rounds: 57.916, 57.914, 57.922 ms, 20 inferences per round) |
| Equivalent rate | **17.27 FPS** |
| Probe latency | 57.919 ms |
| NPU memory | 239.9 MiB (weights 20.1 MiB, internal 216.4 MiB, I/O 3.5 MiB) |
| Stability | 86 inferences in 5.02 s, 0 failures |
| Model UID | `0xfa72b96c` |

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

Directory `model/a1000/yolov10b-det-a1000/`, compiled from [`conversion/configs/a1000/yolov10b-det-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10b-det-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 21,067,072 | `03abecce7272d6875204ba74373510ccba3a4960dbd07f8fcf78661de4118931` |
| `yolov10b-det.ModelGraph.bin` | 1,972 | `d6335718ac6070eb1a91e5d00fcfafd18d0d646f090b2b95d3657ece7df5762a` |
| `yolov10b-det.ModelGraph.bin.txt` | 35,428 | `1aa4983287d02f0c44f24815a6fb86f9464eb0cce806e27bd77a777e4461a961` |
| `yolov10b-det.meta` | 2,712 | `458f4f282eb0324aa43ae11738f77130134674c24a351d4c5960b356277bac36` |
| `yolov10b-det.sdag.bin` | 261,632 | `dfa63c4c48f38f5383be27a4b68c0046bb7bf85a2065a5db2589bd7e2a104fa7` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10b-det
sh tools/benchmark.sh yolov10b-det --chip a1000
```
