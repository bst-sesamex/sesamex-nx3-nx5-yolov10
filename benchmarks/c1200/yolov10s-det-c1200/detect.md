# YOLOv10 · `yolov10s-det-c1200`

Object detection · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov10s-det`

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
| Latency (median) | **15.023 ms** (rounds: 15.080, 15.023, 15.023 ms, 20 inferences per round) |
| Equivalent rate | **66.56 FPS** |
| Probe latency | 15.062 ms |
| NPU memory | 84.7 MiB (weights 8.3 MiB, internal 73.6 MiB, I/O 2.7 MiB) |
| Stability | 328 inferences in 5.01 s, 0 failures |
| Model UID | `0x1fca4f35` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.420 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.476 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/c1200/yolov10s-det-c1200/`, compiled from [`conversion/configs/c1200/yolov10s-det-c1200/detect.yaml`](../../../conversion/configs/c1200/yolov10s-det-c1200/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 8,734,272 | `4864e069a78b393a8bce905454e178220b4fae13faf23baab0d375b9c91cb7ce` |
| `yolov10s-det.ModelGraph.bin` | 1,288 | `8d99359ba57beb2ff6ae835816ee52c4356d452a554cbd5f51e3894f46fc7d4b` |
| `yolov10s-det.ModelGraph.bin.txt` | 22,856 | `dbe3137fba5d0a688ff6b5f664a82bdab530a98e1158efcd74210cabc8d249c2` |
| `yolov10s-det.meta` | 8,498 | `cc65294d19484b81871ca5a453a36a9e03befc454ebd61f90cb25d800bb5b566` |
| `yolov10s-det.sdag.bin` | 108,800 | `8865a6f29d3766752c490784c3e7eaba1896936437c537a2ad1caa43e3654061` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 yolov10s-det
sh tools/benchmark.sh yolov10s-det --chip c1200
```
