# YOLOv10 · `yolov10m-det-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10m-det`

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
| Latency (median) | **33.110 ms** (rounds: 33.110, 33.102, 33.125 ms, 20 inferences per round) |
| Equivalent rate | **30.20 FPS** |
| Probe latency | 33.278 ms |
| NPU memory | 213.8 MiB (weights 16.2 MiB, internal 194.1 MiB, I/O 3.5 MiB) |
| Stability | 150 inferences in 5.00 s, 0 failures |
| Model UID | `0x63db5266` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.460 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.535 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10m-det-c1200/`, compiled from [`conversion/configs/c1200/yolov10m-det-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10m-det-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 16,974,272 | `203143709e9ded905f57daa4dfc4449723633203b71b854fb996866039e98410` |
| `yolov10m-det.ModelGraph.bin` | 1,900 | `b3b1a7e84fe7102127eb6154b9399b1ee24c7980dd6076f482c776844d6c68dc` |
| `yolov10m-det.ModelGraph.bin.txt` | 34,123 | `88611bb3d96ecf4b5349c27082804a0091200074130e5c89838fe4d0aaf0c403` |
| `yolov10m-det.meta` | 2,710 | `385714dfa69a884be4eb394649b87cb237d623b006ff989a0b2f871ba7bc6ff9` |
| `yolov10m-det.sdag.bin` | 169,216 | `adbed1479058a5508b4494e34edd0ecc76c548d2a7093169020ceb46059cdd0d` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10m-det
sh tools/benchmark.sh yolov10m-det --chip c1200
```
