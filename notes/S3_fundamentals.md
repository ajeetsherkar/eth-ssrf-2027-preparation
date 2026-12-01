# Day 1 — S3: Performance Fundamentals

## Experiment 1: Matrix size 256 × 256

### Observations

1. The first iteration was slower than the remaining iterations in both updated runs.
2. The overall mean latency was approximately 0.0306 ms in both runs.
3. The p50 was approximately 0.0318 ms, showing consistent typical performance.
4. The p99 varied more between runs than the mean and p50.
5. The last 100 iterations had relatively stable latency measurements.

### Conclusion

Initial iterations may include first-call overhead and should not automatically be treated as representative of steady-state performance. Warm-up helps reduce this effect. Repeated runs and percentiles help us understand performance consistency and occasional slow operations.

## Experiment 2: Matrix size 1024 × 1024

### Results

- Mean latency: 1.55985 ms
- p50 latency: 1.54377 ms
- p95 latency: 1.61299 ms
- p99 latency: 1.74879 ms
- Last 100 mean: 1.54985 ms
- Last 100 p99: 1.60335 ms

### Comparison with 256 × 256

- Mean increased from approximately 0.03059 ms to 1.55985 ms (about 51 times).
- p95 increased from approximately 0.03196 ms to 1.61299 ms.
- p99 increased from approximately 0.03534 ms to 1.74879 ms.

### Three-line Takeaway

1. Warm-up is necessary because initial iterations can include overhead and may not represent steady-state performance.
2. Reporting only mean latency can hide occasional slow operations, so p50, p95 and p99 should also be reported.
3. Repeated measurements and percentiles help evaluate both performance and consistency.

## Fundamental Definitions

- **Latency:** The time taken by a system to complete one operation or respond to one request.
- **Throughput:** The number of operations or requests a system can process in a given amount of time.
- **Warm-up:** Running a system before measurement to reduce the effect of initial overhead.
- **Tail latency:** The latency of the slowest portion of requests, commonly described using p95 and p99.
- **p50:** The median; 50% of operations complete within this time.
- **p95:** 95% of operations complete within this time; the slowest 5% take longer.
- **p99:** 99% of operations complete within this time; the slowest 1% take longer.

**Why mean can hide poor user experience:** A few very slow requests can affect some users significantly even when the average latency looks acceptable.

# Day 6 S3: Quantization Basics

## 1. Quantization Formula

Quantization converts a floating-point value (FP32) into a smaller integer representation (INT8).

Formula:

x_q = round(x / scale) + zero_point

Where:
- x: Original floating-point value.
- scale: Size of each quantization step.
- zero_point: Integer value representing real-world zero.
- x_q: Quantized integer value.

## 2. Dequantization Formula

Dequantization converts the quantized integer back into an approximate floating-point value.

Formula:

x ≈ (x_q - zero_point) × scale

## 3. Tiny Numerical Example

Given:
- Original value (x) = 2.3
- Scale = 0.1
- Zero point = 128

Quantization:

x_q = round(2.3 / 0.1) + 128
x_q = 23 + 128
x_q = 151

Therefore, the INT8 representation is 151.

Dequantization:

x ≈ (151 - 128) × 0.1
x ≈ 23 × 0.1
x ≈ 2.3

The original value is recovered in this example.

## 4. Scale and Zero Point

- Scale controls the size of each step between integer values. A smaller scale gives finer precision.
- Zero point shifts the integer representation so that real zero maps to a selected integer value.

## 5. Key Takeaways

1. Quantization converts FP32 values into lower-precision integer values.
2. Dequantization converts integer values back into approximate floating-point values.
3. Scale controls the precision of representation.
4. Zero point determines where real zero is represented in the integer range.
5. Quantization can reduce model size and computation requirements, but may introduce numerical errors.

**One-line summary:** Quantization compresses numerical values into a smaller representation using scale and zero point, while dequantization approximately reconstructs the original values.

## 6. Comparison of Quantization Methods

| Method | How It Works | When Quantization Happens |
|---|---|---|
| Post-Training Static Quantization (PTSQ) | Uses representative calibration data to determine quantization parameters for weights and activations. | After training |
| Dynamic Quantization | Quantizes weights beforehand and calculates activation quantization parameters dynamically during inference. | After training |
| Quantization-Aware Training (QAT) | Simulates quantization effects during training so the model can learn to reduce accuracy loss. | During training |
### Easy Way to Remember

1. Static: Activation ranges are determined beforehand using calibration.
2. Dynamic: Activation quantization parameters are calculated during inference.
3. QAT: The model learns to handle quantization during training.

**One-line summary:** Static uses calibration, dynamic calculates activation parameters during inference, and QAT simulates quantization during training.

## 7. Calibration and Representative Data

### What is Calibration?
Calibration means running sample images through a trained model to observe the range of values produced by its layers.

In INT8 static quantization, this information helps ONNX Runtime choose suitable scale and zero-point values for activations.

### Why Do We Need Representative Data?
Calibration images should resemble the images the model will receive in real-world deployment.

For the TransitNexus pothole detection model, representative images should include:
- Different lighting conditions: daylight, shadows and night.
- Different weather conditions: sunny, rainy and foggy.
- Different road conditions: dry, wet and damaged roads.

### What Happens If We Use the Wrong Images?
Suppose we calibrate using only bright, sunny road images but deploy the model in rainy or dark conditions.

The calibration data may not capture the actual activation ranges. This can result in unsuitable quantization parameters, increased quantization error and potentially reduced detection accuracy.

### Key Takeaway
Calibration data should represent real deployment conditions. Poor calibration data can lead to poor quantization and accuracy loss.

## 8. Why INT8 Can Be Slower Than FP32 on Some CPUs

### 1. Lack of Efficient INT8 Vector Instructions

Some CPUs do not support specialized instructions for performing INT8 operations efficiently.

In such cases, INT8 operations may not run efficiently, while FP32 operations may benefit from better hardware support.

### 2. Quantization and Dequantization Overhead

- Quantization converts FP32 values into INT8.
- Dequantization converts INT8 values back into FP32.

These conversion operations require additional processing time.

If a model frequently switches between INT8 and FP32, conversion overhead can reduce or eliminate the expected speed improvement.

### 3. Measure, Don't Assume

For TransitNexus, compare FP32 and INT8 under the same conditions:

- Same input images and input dimensions.
- Same hardware and execution provider.
- Same warm-up and timed iterations.
- Measure mean, median and P95 latency, and FPS.

### Key Takeaway

INT8 models are smaller, but not always faster. Hardware support and quantization/dequantization overhead affect actual inference speed.
