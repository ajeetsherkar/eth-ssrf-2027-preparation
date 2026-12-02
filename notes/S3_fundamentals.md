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

---

# Day 9 S3 — Fundamentals: Profiling Methods

## 1. Sampling Profiler vs Tracing Profiler

### 1. What is a Sampling Profiler?

A sampling profiler periodically takes snapshots of a running program to identify which functions are executing. It estimates where the program spends most of its execution time.

**Example:** `py-spy` periodically samples a Python program without requiring changes to its source code.

### 2. What is a Tracing Profiler?

A tracing profiler records function calls and returns during program execution. It provides detailed information about function execution, call counts and time spent in functions.

**Example:** `cProfile` tracks function calls and collects execution statistics.

### 3. Why does py-spy generally have lower overhead?

- py-spy samples the running process periodically instead of recording every function call.
- It generally introduces less overhead than tracing profilers.
- It can profile Python applications externally without modifying their source code.

### 4. When would you choose cProfile over py-spy?

Choose cProfile when you need detailed function-level statistics, including the number of function calls and time spent in individual functions.

Choose py-spy when you want to identify performance hotspots with relatively low profiling overhead, especially in a running application.

## 2. Quick Comparison
| Feature | py-spy | cProfile |
|---|---|---|
| Profiling method | Sampling | Tracing |
| Tracks | Periodic execution snapshots | Function calls and returns |
| Overhead | Generally low | Generally higher |
| Main purpose | Identify performance hotspots | Detailed function-level analysis |
| Example use | Profiling a running application | Investigating function execution costs |

**Key takeaway:** Sampling provides an estimate of where execution time is spent, while tracing provides detailed function-call statistics. Both are useful, but profiling overhead should be considered when interpreting results.


---

## 3. Practical Profiling — TransitNexus

### 1. Profiling Setup

- Tool: py-spy 0.4.4
- Sampling rate: 100 samples per second
- Workload: TransitNexus edge-processing pipeline
- Warm-up frames: 20
- Timed frames: 200
- Total sampled frames: 220
- Flame graph: `benchmark/results/day9_s3_transitnexus_flamegraph.svg`

### 2. How to Read a Flame Graph

- Width: Represents how frequently a function appears in sampled stack traces.
- Height: Represents the depth of the call stack.
- Bottom: Represents the entry point or caller.
- Top: Represents deeper function calls.

A wider block indicates that a function appears in more sampled stack traces. It does not necessarily mean that one individual call takes longer.

### 3. TransitNexus Execution Path

The observed execution path includes:

`stage_profile.py → main() → Detector.detect() → Ultralytics prediction → PyTorch model execution`

The flame graph shows substantial activity inside the model execution path.

### 4. Stage Profiling Results
| Stage | Mean Time (ms) | Time Share |
|---|---:|---:|
| Decode | 0.74 | 1.7% |
| Preprocessing | 1.13 | 2.5% |
| Inference | 42.03 | 94.1% |
| NMS | 0.38 | 0.8% |
| ByteTrack | 0.40 | 0.9% |
| Event creation | 0.00 | 0.0% |

The event creation result is rounded to two decimal places.

### 5. Interpretation

Inference accounts for 94.1% of the measured stage time. This makes model inference the first area to investigate for potential performance improvements.

The other measured stages contribute relatively little to the total measured stage time.

The flame graph provides sampled call-stack evidence that complements the stage timing measurements.

### Key Takeaway

Profiling helps identify where a program spends its execution time. In TransitNexus, both stage timing and the flame graph point towards model inference as the dominant performance area. Performance optimization should be guided by measured evidence rather than assumptions.


---

## 4. When to Trust Stage Timers vs a Profiler

### Trust Stage Timers When:
- You want to measure the execution time of predefined pipeline stages.
- You need to compare stage-level latency, such as preprocessing and inference.
- You use consistent measurement boundaries, warm-up, and repeated timed runs.
- You want to identify which pipeline stage consumes the most time.

### Trust a Profiler When:
- You want to investigate why a particular stage is slow.
- You need to identify expensive functions and deeper execution paths.
- You want to discover unexpected performance bottlenecks.

### Key Difference

Stage timers measure how long predefined stages take. A profiler helps investigate where execution time is spent inside those stages.

For TransitNexus, stage timers showed that inference accounted for 94.1% of measured stage time. The py-spy flame graph helped inspect the underlying execution path.

Use stage timers to identify the slow stage, and use a profiler to investigate its internal hotspots. Remember that sampling profilers provide estimates and may not capture every short-lived function.


---

# Day 9 S4 — Math and Statistics: Stage Shares and Amdahl's Law

## 1. Stage Percentage of Total Mean Latency

The percentage contribution of each stage is calculated using:

Stage Share = (Stage Mean / Total Mean) × 100

Using the Day 9 profiling summary:

| Stage | Mean Latency (ms) | Share |
|---|---:|---:|
| Decode | 0.74 | 1.66% |
| Preprocessing | 1.13 | 2.53% |
| Inference | 42.03 | 94.07% |
| NMS | 0.38 | 0.85% |
| ByteTrack | 0.40 | 0.90% |
| Event creation | 0.00 | 0.00% |
| Total | 44.68 | 100.00% |

Verification: The calculated stage percentages sum to 100.00%.

Inference is the dominant stage, accounting for approximately 94.07% of the total summed stage means.

## 2. Summed Stage Means vs End-to-End Mean

The sum of stage means measures the individually instrumented pipeline stages.

An end-to-end measurement captures the complete operation between explicitly defined start and end boundaries.

The difference may include:
- Untimed orchestration and glue code.
- Operations outside the instrumented stages.
- Measurement overhead.

The current Day 9 profiling script does not measure complete per-frame end-to-end latency. Therefore, an exact numerical gap cannot be calculated from the available evidence.

The stage timing CSV contains a more precise total of 42.9712 ms, based on its recorded values. This is a separate measurement summary from the rounded 44.68 ms values used in the stage-share and Amdahl's Law exercises. These datasets should not be mixed.

## 3. Amdahl's Law — 2× Faster Inference

Amdahl's Law illustrates how optimizing one component affects total execution time.

Original total latency = 44.68 ms

Original inference latency = 42.03 ms

Other stages = 44.68 - 42.03 = 2.65 ms

If inference becomes 2× faster:

New inference latency = 42.03 / 2 = 21.015 ms

New total latency = 2.65 + 21.015 = 23.665 ms

Overall speedup = 44.68 / 23.665 ≈ 1.89×

| Metric | Result |
|---|---:|
| Original total | 44.68 ms |
| Original inference | 42.03 ms |
| Other stages | 2.65 ms |
| New inference | 21.015 ms |
| New total | 23.665 ms |
| Overall speedup | 1.89× |

### Key Takeaway

Even when inference becomes twice as fast, the complete pipeline improves by approximately 1.89× rather than 2× because the other stages still consume time.

Amdahl's Law shows that the overall benefit of an optimization is limited by the portion of execution time that remains unchanged.

## 4. S4 Conclusions

1. Inference accounts for approximately 94.07% of the rounded total stage mean.
2. Stage timers measure predefined stages, while end-to-end timing measures a complete operation.
3. A matching end-to-end measurement is required to calculate the actual timing gap.
4. Optimizing inference by 2× gives an estimated overall speedup of approximately 1.89× under the stated assumptions.

