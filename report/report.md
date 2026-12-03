# Benchmarking CPU Inference for TransitNexus Pothole Detection

**Author:** Ajeet Sherkar  
**Date:** 4 December 2026

## 1. Introduction

Road-surface hazards such as potholes can create safety risks and require timely reporting. TransitNexus is a road-hazard detection system that uses computer vision to identify potholes and consolidate reports into actionable incidents. However, deploying object-detection models on resource-constrained edge devices introduces a practical question: how does the choice of inference runtime and model configuration affect detection performance and computational latency?

This study investigates the CPU inference behaviour of the TransitNexus pothole-detection model, focusing on PyTorch and ONNX Runtime, FP32 and INT8 precision, and different input resolutions. The central question is how these configurations affect inference latency and detection accuracy. The work uses a fixed evaluation dataset and a controlled local CPU environment. It records latency distributions rather than relying only on average execution time, and treats measurement variability and experimental limitations explicitly. The study aims to provide a reproducible, evidence-based comparison for this deployment setting, rather than claiming that one runtime is universally faster or that the results generalise to all edge hardware.

## 2. Set-up

### Hardware and operating environment

The experiments were conducted in the following hardware and operating environment:

| Component | Specification |
|---|---|
| CPU | Apple ARM-based, 8-core |
| RAM | 8 GB |
| Operating system | macOS 26.5.2 (ARM64) |
| Python | 3.11.13 |

### Software environment

The benchmark environment recorded the following library versions:

| Component | Version |
|---|---:|
| Python | 3.11.13 |
| PyTorch | 2.14.0 |
| ONNX Runtime | 1.30.0 |
| Ultralytics | 8.4.142 |
| OpenCV | 5.0.0.93 |
| NumPy | 2.4.6 |
| Pandas | 3.0.5 |
| psutil | 7.2.2 |

ONNX Runtime used the CPUExecutionProvider. PyTorch and ONNX Runtime FP32 configurations were evaluated on CPU.

### Model and dataset

The evaluated model is the TransitNexus pothole object detector, fine-tuned from the pretrained YOLOv8n model on the Multi-Weather Pothole Detection (MWPD) dataset. The PyTorch checkpoint path recorded by the Day 10 benchmark was:

`models/pothole/best.pt`

Its recorded SHA-256 was:

`4a1eba894263fea7874eb4ea9e4dd3887bcb4e8d2bed83ccaa098f5d3e35608f`

The corresponding ONNX FP32 model was:

`models/pothole/day7_dynamic_export/best.onnx`

The ONNX INT8 model was:

`models/pothole/best_int8.onnx`

The ONNX FP32 model SHA-256 is `da91105f75e3f99d0c59f68cf7c8c0495630c125fa9b63e9a54d014deb725113`. The ONNX INT8 model SHA-256 is `d547402b34c0a3787fd9e51a40b3204fe14edbedc835447abdc9e98f314e5586`.

The dataset records used in the study comprise 2,730 training images, 260 validation images and 97 test images. The Day 10 accuracy evaluation used the 260-image validation split, containing 573 ground-truth instances. The validation evaluation covered input resolutions of 320 × 320, 480 × 480 and 640 × 640. A filename-based dataset audit flagged potential source overlap with the training split for 89 validation images and 48 test images. This indicates that the evaluation splits are not fully source-independent; it does not establish that the images are identical.

### Metrics and measurement scope

Detection quality was evaluated using precision, recall, mAP@50 and mAP@50–95. These metrics describe detection correctness and localisation at the specified evaluation thresholds.

Latency was recorded in milliseconds. The Day 10 model-only measurement begins with a preprocessed FP32 input and ends with raw model predictions. Image preprocessing, video decoding and model loading are excluded. PyTorch inference receives a preprocessed FP32 tensor, whereas ONNX Runtime receives a NumPy array converted from that tensor. Both use the same preprocessed frame values, but the input representations differ. The benchmark records 20 warm-up calls followed by 200 timed observations for each configuration.

This model-only scope must not be confused with end-to-end application latency. End-to-end measurements include additional processing stages; their scope and runtime-specific conversions must be stated separately when those measurements are discussed. FPS values calculated as 1,000 divided by p50 latency are latency-derived equivalents, not measured video-stream throughput.

## 3. Method

### Experimental configurations

The Day 10 accuracy-latency sweep evaluated the following configurations:

| Runtime | Precision | Input resolution | Batch size |
|---|---|---:|---:|
| PyTorch | FP32 | 320 × 320 | 1 |
| PyTorch | FP32 | 480 × 480 | 1 |
| PyTorch | FP32 | 640 × 640 | 1 |
| ONNX Runtime | FP32 | 320 × 320 | 1 |
| ONNX Runtime | FP32 | 480 × 480 | 1 |
| ONNX Runtime | FP32 | 640 × 640 | 1 |
| ONNX Runtime | INT8 | 640 × 640 | 1 |

The benchmark decoded eight frames from the fixed input video `data/benchmark/bench_clip_fixed.mp4`. These eight preloaded frames were reused cyclically by the benchmark harness during 20 warm-up calls and 200 timed calls per configuration. Thus, eight is the number of input frames, not the number of latency observations. Each timed call processed one frame at batch size 1.

### Accuracy evaluation

The Day 10 accuracy-latency results file records precision, recall, mAP@50 and mAP@50–95 for seven configurations on a 260-image validation split containing 573 ground-truth instances. Six configurations use FP32: PyTorch and ONNX Runtime at 320 × 320, 480 × 480 and 640 × 640. The seventh uses ONNX Runtime INT8 at 640 × 640. The recorded FP32 mAP@50 and mAP@50–95 values match across the two runtimes at each resolution. Precision and recall differ slightly in the final reported decimal places.

The available Day 10 commit contains the results CSV, latency benchmark script and latency metadata, but no corresponding accuracy-evaluation script or metadata specifying the exact validation invocation, confidence threshold, IoU threshold or post-processing settings. The accuracy values are therefore reported as recorded experimental results; their complete evaluation procedure cannot be independently reconstructed from the available artifacts. The INT8 record reports zero for all four accuracy metrics and marks the accuracy check as failed. Its latency is retained as a measurement record only, not as evidence of a successful accuracy-preserving optimisation.

### Latency measurement and statistical treatment

For each Day 10 configuration, the latency summary reports the median (p50) and 95th percentile (p95) from 200 timed observations. The p50 represents the median observation, while p95 describes the upper tail of the observed latency distribution. The raw CSV files retain the individual latency observations.

The 200 timed observations belong to a single recorded run for each Day 10 configuration. They are repeated observations within a run, not 200 independent process launches. The Day 10 data therefore support within-run descriptive summaries, but do not by themselves establish between-launch variability or a run-level confidence interval.

Where a speed-up ratio is reported, it is calculated descriptively as the PyTorch FP32 p50 latency divided by the ONNX Runtime FP32 p50 latency at the same input resolution. Because the recorded comparisons were not perfectly matched in every implementation detail, this ratio must not be interpreted as a causal estimate of runtime-only speed-up.

### Controls, variability and reproducibility

The study records the hardware, operating system, software versions, model paths, model hashes, input resolution, batch size, warm-up count, timed-observation count and timing scope in benchmark metadata. These records support traceability and help identify differences between configurations.

Repeated observations within a process and measurements across separate launches are treated as different sources of variation. Results from different runtimes, precision modes, thread settings or timing scopes must not be pooled as though they came from one identical protocol.

The treatment of measurement variability is informed by TUNA (Tuning Unstable and Noisy Cloud Applications, EuroSys 2025), which motivates evaluating performance consistency alongside execution speed. The Day 10 raw CSV files retain all 200 recorded latency observations per configuration. No explicit noise-filtering or outlier-removal procedure is documented. However, the Day 10 sweep contains only one recorded process launch per configuration. It therefore does not implement TUNA's multi-fidelity sampling, unstable-configuration detection, or noise-modelling pipeline, and cannot establish between-launch variability. Coefficient of variation, p99 latency, system-level CPU and memory monitoring, and independent-launch confidence intervals are not claimed for this experiment.

### Provenance note

The Day 10 run metadata records code revision `2e2eb8f3980700367f532eb3951c769b82d3855f`. The separate environment snapshot records `13cec2553773d297f0f8b2c6f84666ce282ebdbe`, while the current TransitNexus repository revision is `d06c8fc2ae8e1f6d69515be4a44f19b2cce46f47`. These identifiers are retained as recorded; their relationship requires verification before the final report.

