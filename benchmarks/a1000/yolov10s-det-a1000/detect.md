# YOLOv10 · `yolov10s-det-a1000`

Object detection · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov10s-det`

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
| Latency (median) | **26.833 ms** (rounds: 26.833, 26.834, 26.832 ms, 20 inferences per round) |
| Equivalent rate | **37.27 FPS** |
| Probe latency | 26.852 ms |
| NPU memory | 83.8 MiB (weights 8.3 MiB, internal 73.1 MiB, I/O 2.3 MiB) |
| Stability | 184 inferences in 5.00 s, 0 failures |
| Model UID | `0xaf2e65f6` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | box mAP50-95 0.410 on COCO val2017 (first 200 images) |
| FP32 reference (ONNX Runtime, same images) | box mAP50-95 0.476 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x640x640 | UINT8 | RGB888P | WHD |
| outputs | 3 tensors | | | |

## Package

Directory `model/a1000/yolov10s-det-a1000/`, compiled from [`conversion/configs/a1000/yolov10s-det-a1000/detect.yaml`](../../../conversion/configs/a1000/yolov10s-det-a1000/detect.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `weights.bin` | 8,734,272 | `a0d6b1dffb2f8b81c7c7a66c760afa127f688df8f7332f147e460a91cb4765a2` |
| `yolov10s-det.ModelGraph.bin` | 1,288 | `8d99359ba57beb2ff6ae835816ee52c4356d452a554cbd5f51e3894f46fc7d4b` |
| `yolov10s-det.ModelGraph.bin.txt` | 22,856 | `dbe3137fba5d0a688ff6b5f664a82bdab530a98e1158efcd74210cabc8d249c2` |
| `yolov10s-det.meta` | 8,501 | `ac2252c08f21f63b4733c32f558d23fe703135c097fb9d29a1c035f71bdc21c0` |
| `yolov10s-det.sdag.bin` | 108,800 | `d41fb76e75db8db8383e71b6dd4d179532ac67dd0ee4e99ee4d17207460c4daa` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 yolov10s-det
sh tools/benchmark.sh yolov10s-det --chip a1000
```
