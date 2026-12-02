# Day 10 S1 — Model Configuration and Validation Inventory

## Task 1 — Configuration Inventory

### Model inspection

- Task: Object detection
- Class: Potholes
- Model stride: 8, 16, 32
- PyTorch checkpoint: `models/pothole/day7_dynamic_export/best.pt`
- Checkpoint SHA-256: `4a1eba894263fea7874eb4ea9e4dd3887bcb4e8d2bed83ccaa098f5d3e35608f`

### Dataset

| Split | Images |
|---|---:|
| Train | 2730 |
| Validation | 260 |
| Test | 97 |

Validation source: `Multi-Weather Pothole Detection (MWPD)/MWPD/valid/images`

### Model configurations inspected

| Model | Input shape | Decision |
|---|---|---|
| Dynamic FP32 ONNX | Dynamic batch, height and width | Selected for resolution comparison |
| Fixed FP32 ONNX (`best_benchmark.onnx`) | 1 x 3 x 640 x 640 | 640-only reference |
| Fixed INT8 ONNX (`best_int8.onnx`) | 1 x 3 x 640 x 640 | Excluded from resolution sweep |
| FP16 | Conversion failed validation | Excluded |

### Provisional controlled configuration

- Runtime: ONNX Runtime 1.30.0
- Provider: CPUExecutionProvider
- Precision: FP32
- Model: `models/pothole/day7_dynamic_export/best.onnx`
- Batch size: 1
- Input resolutions: 320, 480, 640
- Validation split: 260 images

### Evidence and limitations

The Day 7 resolution sweep contains historical inference latency measurements at 320, 480, 640 and 960. These are not new Day 10 validation results.

The INT8 model has a fixed 640 x 640 input shape. Its previous raw-output equivalence comparison does not establish detection accuracy or mAP preservation.

The dynamic FP32 ONNX input shape establishes shape flexibility, not successful detection evaluation at every resolution.

Day 10 validation was subsequently completed for all seven configurations. See the actual results below.

## Task 1 status

Model files, input shapes, model task, class names, stride and dataset counts have been inspected. The provisional configuration was identified, and validation was subsequently completed for all seven configurations.

## Final S1 Evaluation Matrix

| Configuration | 320 | 480 | 640 |
|---|---|---|---|
| PyTorch FP32 | Evaluated | Evaluated | Evaluated |
| ONNX Runtime FP32 (dynamic ONNX) | Evaluated | Evaluated | Evaluated |
| ONNX Runtime INT8 (fixed-shape ONNX) | Excluded: fixed 640 input | Excluded: fixed 640 input | Evaluated |
| FP16 | Excluded: conversion validation failed | Excluded | Excluded |

All included configurations will use the same 260-image validation split and consistent evaluation settings.

INT8 is evaluated at 640 only because its ONNX input shape is fixed at 640 x 640. FP16 is excluded because conversion validation failed.

This matrix records the configurations that were evaluated. The measured validation metrics are documented in the results section below.


## Tasks 2–6 — Actual Day 10 Evaluation Results

All seven configurations were evaluated using the same 260-image validation split containing 573 ground-truth instances.

### Validation accuracy

| Runtime / precision | Resolution | Precision | Recall | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|---:|---:|
| PyTorch FP32 | 320 | 0.772918 | 0.696335 | 0.759396 | 0.374180 |
| PyTorch FP32 | 480 | 0.758700 | 0.687609 | 0.750479 | 0.363947 |
| PyTorch FP32 | 640 | 0.700142 | 0.659686 | 0.701279 | 0.310337 |
| ONNX Runtime FP32 | 320 | 0.772917 | 0.696335 | 0.759396 | 0.374180 |
| ONNX Runtime FP32 | 480 | 0.758701 | 0.687609 | 0.750479 | 0.363947 |
| ONNX Runtime FP32 | 640 | 0.700142 | 0.659686 | 0.701279 | 0.310337 |
| ONNX Runtime INT8 | 640 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |

### Controlled model-only latency

| Runtime / precision | Resolution | p50 (ms) | p95 (ms) | FPS-equivalent |
|---|---:|---:|---:|---:|
| PyTorch FP32 | 320 | 15.604 | 16.349 | 64.08 |
| PyTorch FP32 | 480 | 31.574 | 36.709 | 31.67 |
| PyTorch FP32 | 640 | 53.009 | 73.594 | 18.86 |
| ONNX Runtime FP32 | 320 | 9.717 | 9.796 | 102.91 |
| ONNX Runtime FP32 | 480 | 19.968 | 29.084 | 50.08 |
| ONNX Runtime FP32 | 640 | 34.441 | 53.534 | 29.04 |
| ONNX Runtime INT8 | 640 | 14.014 | 21.590 | 71.36 |

Controlled latency used 20 warm-up iterations and 200 timed iterations, batch size 1, CPU execution. Timing covers preprocessed input to raw predictions; preprocessing is outside the timed region.

FPS-equivalent is calculated as 1000 / p50_ms. It is not measured stream throughput.

Ultralytics validation-reported inference_ms_per_image is a separate measurement and must not be confused with controlled p50/p95 latency.

### FP32 equivalence check

PyTorch FP32 and ONNX Runtime FP32 produced matching validation accuracy metrics to the reported precision at all three resolutions.

### Best measured trade-off

ONNX Runtime FP32 at 320x320 provided the strongest measured accuracy–latency trade-off: mAP@50 of 0.759396 and controlled p50 latency of 9.717 ms.

### Configuration to avoid

ONNX Runtime INT8 at 640x640 produced zero precision, recall, mAP@50 and mAP@50–95. It is not a usable optimization in its current state.

### Limitations

- One validation run was performed per configuration.
- Controlled latency is model-only, not end-to-end application latency.
- Results apply to the tested hardware, software, model and dataset.
- INT8 requires investigation before deployment consideration.

## Evidence Location and Repository Separation

The detailed technical artifacts are maintained in the TransitNexus repository:

- Repository: https://github.com/ajeetsherkar/transitnexus-sih
- Commit: `54109426bc82ae71c8950863ce21e09a63226059`
- Commit message: Complete Day 10 accuracy vs latency evaluation

The commit contains the benchmark script, accuracy–latency CSV, plot, conclusion and raw controlled latency measurements.

This ETH preparation note records the research interpretation and results summary. The TransitNexus repository remains the source of the technical benchmark artifacts.
