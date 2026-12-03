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


---

# Day 10 S3.1 — Detection Metrics from First Principles

## 1. Intersection over Union (IoU)

### What is IoU?

Intersection over Union measures how much a predicted bounding box overlaps with the actual ground-truth bounding box.

Formula:

IoU = Area of Intersection / Area of Union

Where:

- Intersection: Area shared by the predicted box and ground-truth box.
- Union: Total area covered by both boxes combined.

### Numerical Example

Given:

- Ground-truth box area = 100
- Predicted box area = 100
- Intersection area = 60

Union = 100 + 100 - 60 = 140

IoU = 60 / 140 = 0.429

Therefore, IoU = 42.9%.

### Interpretation

- IoU = 1: Perfect overlap.
- IoU = 0: No overlap.
- Higher IoU: Better bounding-box alignment.

**Key takeaway:** IoU measures how accurately the predicted bounding box matches the actual object's location.

## 2. True Positive, False Positive and False Negative

In object detection, predictions are evaluated by comparing them with ground-truth objects.

### True Positive (TP)

A prediction is a TP when:

- Its predicted class is correct.
- Its IoU meets the evaluation threshold.
- It matches a ground-truth object that has not already been matched.

Example: A pothole is correctly detected and its predicted box has IoU above the required threshold.

### False Positive (FP)

A prediction is an FP when it is incorrect.

Examples:

- Detecting an object that does not exist.
- Predicting the wrong class.
- Producing a duplicate detection for an already matched ground-truth object.
- Producing a box whose IoU is below the required threshold.

### False Negative (FN)

An FN occurs when an actual ground-truth object is missed by the model.

Example: A pothole exists in an image, but the model does not detect it.

### Important Rule

One ground-truth object can match only one prediction at a particular evaluation threshold. Additional duplicate predictions count as false positives.

**Key takeaway:** TP means a correct detection, FP means an incorrect detection, and FN means a missed actual object.

## 3. Precision

### What is Precision?

Precision tells us how many of the model's predictions are correct.

Formula:

Precision = TP / (TP + FP)

### Example

Suppose:

- TP = 8
- FP = 2

Precision = 8 / (8 + 2)

Precision = 8 / 10 = 0.8 = 80%

### Interpretation

Out of 10 predicted objects, 8 were correct.

Higher precision means fewer false positive detections.

**Interview explanation:** Precision tells us how reliable the model's positive predictions are.

## 4. Recall

### What is Recall?

Recall tells us how many actual objects the model successfully detects.

Formula:

Recall = TP / (TP + FN)

### Example

Suppose:

- TP = 8
- FN = 2

Recall = 8 / (8 + 2)

Recall = 8 / 10 = 0.8 = 80%

### Interpretation

Out of 10 actual objects, the model successfully detected 8.

Higher recall means fewer missed objects.

**Interview explanation:** Recall tells us how well the model finds the objects that actually exist.

## 5. Precision-Recall (PR) Curve

### What is a Confidence Threshold?

An object detection model assigns a confidence score to each prediction.

The confidence threshold determines which predictions are accepted.

For example:

- Threshold = 0.90: Accept predictions with confidence at least 0.90.
- Threshold = 0.50: Accept predictions with confidence at least 0.50.
- Threshold = 0.20: Accept predictions with confidence at least 0.20.

### How Does Changing the Threshold Affect Precision and Recall?

High confidence threshold:

- Fewer predictions are accepted.
- Weak predictions are filtered out.
- Precision may increase.
- Recall may decrease because some real objects are missed.

Low confidence threshold:

- More predictions are accepted.
- More actual objects may be detected.
- Recall generally increases.
- False positives may also increase, reducing precision.

These are common trends, not guaranteed outcomes for every threshold change.

### What is a PR Curve?

A Precision-Recall curve shows the relationship between precision and recall at different confidence thresholds.

- X-axis: Recall.
- Y-axis: Precision.

Each point represents the precision and recall obtained at a particular confidence threshold.

Simple illustration:

Precision
   |
1.0|       *
   |      * *
   |    *    *
   |  *       *
0.0+---------------- Recall
   0.0              1.0

The actual curve depends on the model's predictions and evaluation dataset.

**Key takeaway:** The PR curve helps evaluate the trade-off between finding more actual objects and avoiding incorrect detections.

## 6. Average Precision (AP)

### What is AP?

Average Precision summarizes a model's precision-recall performance into a single score.

In simplified terms:

AP = Area under the Precision-Recall curve

A higher AP generally indicates better detection performance across confidence thresholds.

### How is AP calculated?

AP is calculated using precision values across recall levels, typically with an interpolated precision-recall curve.

It is not always calculated using a simple trapezoidal area calculation.

### Why is AP useful?

A model's precision and recall change when the confidence threshold changes.

Instead of evaluating only one threshold, AP summarizes performance across the precision-recall curve.

**Key takeaway:** AP measures object detection performance by summarizing precision and recall across confidence thresholds.

## 7. Important Formula Sheet

| Metric | Formula |
|---|---|
| IoU | Intersection Area / Union Area |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| AP | Area under the interpolated Precision-Recall curve |

## 8. Interview-Ready Explanations

**Q1. What is IoU?**

IoU measures the overlap between a predicted bounding box and the ground-truth bounding box. It is calculated by dividing their intersection area by their union area.

**Q2. What is the difference between precision and recall?**

Precision measures how many predicted objects are correct, while recall measures how many actual objects the model successfully detects.

**Q3. What is a false positive in object detection?**

A false positive is an incorrect detection, such as detecting a nonexistent object, predicting the wrong class, or producing a duplicate detection.

**Q4. What is a PR curve?**

A PR curve plots precision against recall at different confidence thresholds. It helps us understand the trade-off between false detections and missed objects.

**Q5. What is Average Precision?**

Average Precision summarizes the precision-recall curve into a single score, representing detection performance across confidence thresholds.

## 9. Connection to TransitNexus

In TransitNexus, the object detection model identifies road hazards such as potholes.

- IoU evaluates how closely a predicted bounding box matches the actual road-hazard box.
- TP represents a correctly detected road hazard.
- FP represents an incorrect or duplicate detection.
- FN represents a road hazard missed by the model.
- Precision measures the reliability of detected road hazards.
- Recall measures how many actual road hazards are detected.
- AP summarizes precision-recall performance across confidence thresholds.

These metrics help evaluate detection quality rather than relying only on inference speed.

## 10. Final Revision Summary

1. IoU measures the overlap between predicted and ground-truth bounding boxes.
2. TP is a correct detection, FP is an incorrect detection, and FN is a missed object.
3. Precision = TP / (TP + FP).
4. Recall = TP / (TP + FN).
5. Changing the confidence threshold changes precision and recall, producing a PR curve.
6. AP summarizes the precision-recall curve into one score.

**One-line summary:** IoU evaluates bounding-box overlap, precision and recall evaluate detection correctness and coverage, and AP summarizes their performance across confidence thresholds.



# Day 10 S3.2 — mAP@50 vs mAP@50–95

## 1. What is mAP?

Mean Average Precision (mAP) is an object detection evaluation metric.

It calculates Average Precision (AP) for each class and takes the mean across classes.

It helps evaluate how well an object detection model identifies objects and localizes their bounding boxes.

## 2. What is mAP@50?

mAP@50 evaluates object detection using an IoU threshold of 0.50.

A prediction can be considered a True Positive when:

- The predicted class is correct.
- Its IoU with the ground-truth box is at least 0.50.
- It is matched to an unmatched ground-truth object.

This metric is relatively lenient about bounding-box localization.

## 3. What is mAP@50–95?

mAP@50–95 evaluates Average Precision at ten different IoU thresholds:

0.50, 0.55, 0.60, 0.65, 0.70, 0.75, 0.80, 0.85, 0.90, 0.95.

The AP values across these thresholds are averaged, along with the mean across classes.

This metric evaluates detection performance under increasingly strict localization requirements.

## 4. Why is mAP@50–95 stricter?

At IoU 0.50, a predicted bounding box needs to overlap the ground-truth box by at least 50%.

At IoU 0.90, the prediction needs at least 90% overlap.

A prediction may pass at IoU 0.50 but fail at IoU 0.75 or 0.90.

Therefore, higher IoU thresholds penalize poorly localized bounding boxes more strongly.

Important: mAP@50–95 averages AP across ten separate thresholds. It does not require every individual prediction to pass all ten thresholds.

## 5. Simple Example

Suppose a model predicts a car bounding box with an IoU of 0.65.

| IoU threshold | Prediction result |
|---|---|
| 0.50 | Pass |
| 0.55 | Pass |
| 0.60 | Pass |
| 0.65 | Pass |
| 0.70 | Fail |
| 0.75 | Fail |
| 0.80 | Fail |
| 0.85 | Fail |
| 0.90 | Fail |
| 0.95 | Fail |

This illustrates why a prediction can be accepted at a lower IoU threshold but rejected at higher thresholds.

The overall AP values depend on all predictions, confidence scores, matching and ground-truth objects, not just this one example.

## 6. Comparison

| Feature | mAP@50 | mAP@50–95 |
|---|---|---|
| IoU thresholds | 0.50 only | 0.50 to 0.95 |
| Evaluation | More lenient | More strict |
| Localization requirement | Lower | Increasingly higher |
| Purpose | Detection performance at IoU 0.50 | Detection performance across multiple localization thresholds |

## 7. Connection to TransitNexus

Our PyTorch FP32 320 configuration produced:

| Metric | Result |
|---|---:|
| mAP@50 | 0.759396 |
| mAP@50–95 | 0.374180 |

Interpretation:

- The model achieved approximately 75.94% mAP at IoU 0.50.
- Its mAP across IoU thresholds 0.50–0.95 was approximately 37.42%.
- The difference indicates that performance is weaker under stricter localization requirements.
- This suggests an opportunity to investigate bounding-box localization quality.

The metric difference alone does not establish the exact cause of the localization weakness.

## 8. Interview-Ready Explanations

**Q1. Why is mAP@50 generally higher than mAP@50–95?**

mAP@50 uses only one relatively lenient IoU threshold of 0.50. mAP@50–95 averages AP across ten thresholds, including much stricter thresholds, so its score is generally lower.

**Q2. What does IoU 0.90 test?**

It tests whether predicted bounding boxes overlap ground-truth boxes very closely, requiring at least 90% IoU for a match.

**Q3. What does high mAP@50 but low mAP@50–95 indicate?**

The model may identify objects reasonably well, but its bounding-box localization performance may be weaker under stricter IoU requirements.

**Q4. Which metric is stricter?**

mAP@50–95, because it evaluates performance across ten IoU thresholds from 0.50 to 0.95.

## 9. Final Revision Summary

1. mAP means Mean Average Precision.
2. mAP@50 evaluates AP at an IoU threshold of 0.50.
3. mAP@50–95 averages AP across ten IoU thresholds.
4. Higher IoU thresholds require more accurate bounding-box localization.
5. mAP@50–95 gives a stricter evaluation than mAP@50.
6. A large gap between these metrics can indicate weaker performance at stricter localization thresholds.

**One-line summary:** mAP@50 evaluates detection at IoU 0.50, whereas mAP@50–95 evaluates detection across ten increasingly strict IoU thresholds.


# Day 10 — S3.3: Hand Calculation of Precision and Recall

## 1. Objective

Calculate True Positives (TP), False Positives (FP), False Negatives (FN), precision and recall manually using five predictions and four ground-truth objects.

## 2. Given Scenario

Imagine TransitNexus is detecting potholes.

- Ground-truth objects: 4 actual potholes.
- Model predictions: 5 predicted potholes.
- IoU threshold: 0.50.
- Correct class and one-to-one matching are required.

| Prediction | IoU / Matching information | Confidence |
|---|---|---:|
| P1 | IoU = 0.85 | 0.98 |
| P2 | IoU = 0.72 | 0.92 |
| P3 | IoU = 0.30; no qualifying match | 0.87 |
| P4 | IoU = 0.65 | 0.81 |
| P5 | Duplicate of P1 | 0.76 |

Assume P1, P2 and P4 match three different ground-truth objects. P3 does not meet the IoU threshold, and P5 overlaps an already matched ground-truth object.

## 3. Classifying Predictions

| Prediction | Reason | Classification |
|---|---|---|
| P1 | Correct match; IoU 0.85 >= 0.50 | TP |
| P2 | Correct match; IoU 0.72 >= 0.50 | TP |
| P3 | IoU 0.30 is below 0.50 | FP |
| P4 | Correct match; IoU 0.65 >= 0.50 | TP |
| P5 | Duplicate detection of an already matched object | FP |

Therefore:

- TP = 3 (P1, P2 and P4).
- FP = 2 (P3 and P5).
- Three out of four ground-truth objects were detected.
- FN = 1 (one ground-truth object was not detected).

## 4. Precision Calculation

Precision measures how many predicted positive detections are correct.

Formula:

Precision = TP / (TP + FP)

Substituting the values:

Precision = 3 / (3 + 2)

Precision = 3 / 5 = 0.60 = 60%

Interpretation: Out of five predictions, three are correct. Therefore, precision is 60%.

## 5. Recall Calculation

Recall measures how many actual ground-truth objects were detected.

Formula:

Recall = TP / (TP + FN)

Substituting the values:

Recall = 3 / (3 + 1)

Recall = 3 / 4 = 0.75 = 75%

Interpretation: Out of four actual potholes, the model detected three. Therefore, recall is 75%.

## 6. Final Answer

| Metric | Result |
|---|---:|
| True Positives (TP) | 3 |
| False Positives (FP) | 2 |
| False Negatives (FN) | 1 |
| Precision | 0.60 (60%) |
| Recall | 0.75 (75%) |

## 7. Important Concepts

**Why is P3 a false positive?**

Its IoU is 0.30, which is below the required threshold of 0.50. Therefore, it is not accepted as a correct detection.

**Why is P5 a false positive?**

P5 is a duplicate detection of P1. A ground-truth object can only be matched once under one-to-one matching. The duplicate cannot count as another true positive.

**Why is FN equal to 1?**

There are four ground-truth objects, but only three different objects have been matched. One actual object remains undetected.

**Important distinction:** A false positive is an incorrect or unmatched prediction. A false negative is an actual ground-truth object that the model failed to detect.

## 8. Interview-Ready Explanation

If asked how to calculate precision and recall:

"First, I identify true positives by checking whether predictions match different ground-truth objects and satisfy the IoU threshold. Predictions that fail the threshold or duplicate an existing match are false positives. Any unmatched ground-truth object is a false negative. Then I calculate precision as TP divided by TP plus FP, and recall as TP divided by TP plus FN."

## 9. Final Revision Summary

1. TP = correct prediction matched to a ground-truth object.
2. FP = incorrect prediction, including a duplicate detection.
3. FN = ground-truth object that was not detected.
4. Precision = TP / (TP + FP).
5. Recall = TP / (TP + FN).
6. One ground-truth object can only be matched once in one-to-one matching.

**One-line summary:** Precision measures the correctness of predictions, while recall measures how many actual objects were detected.


# Day 10 — S3.4: How INT8 Quantization Can Change mAP

## 1. Objective

Explain how and why a model's mAP can change after INT8 quantization.

## 2. What Is INT8 Quantization?

Quantization converts model weights and, depending on the implementation, activations from higher-precision numerical representations into lower-precision representations such as INT8 (8-bit integers).

For example:

- FP32 uses 32-bit floating-point values.
- INT8 uses 8-bit integer values.

INT8 quantization can reduce model memory requirements and improve inference speed. However, converting numerical values introduces rounding and quantization errors.

## 3. Why Can INT8 Quantization Change mAP?

Quantization can change the numerical computations performed by a model. This may affect its predictions in several ways.

### A. Bounding-Box Changes

Small numerical differences can change predicted bounding-box coordinates.

For example:

- Before quantization, a predicted box may have IoU = 0.52.
- After quantization, its IoU may become 0.48.
- At an IoU threshold of 0.50, the prediction changes from a qualifying match to a non-qualifying match.

This can change TP, FP and FN.

### B. Confidence-Score Changes

Quantization can change confidence scores.

This may affect prediction ranking and which detections are retained at a particular confidence threshold. It can therefore change the precision-recall curve and Average Precision.

### C. Classification Changes

Small numerical changes may affect class scores or the predicted class. A prediction may consequently be assigned the wrong class or fail to detect an object correctly.

### D. Calibration Quality

Post-training quantization commonly uses calibration data to estimate numerical ranges for quantization.

If the calibration data does not represent the actual input distribution well, quantization may introduce larger errors and reduce model accuracy.

## 4. How Does This Affect mAP?

The relationship can be summarized as:

INT8 quantization
-> Numerical rounding and quantization errors
-> Possible changes in bounding boxes, confidence scores and class predictions
-> Changes in IoU matching and TP, FP, FN
-> Changes in the precision-recall curve
-> Possible changes in Average Precision and mAP

Therefore, mAP may decrease, increase or remain similar after quantization. The actual result must be measured through validation.

## 5. TransitNexus Experiment

Our Day 10 evaluation showed the following results.

### ORT FP32 640 vs ORT INT8 640

| Metric | ORT FP32 640 | ORT INT8 640 |
|---|---:|---:|
| Precision | 0.700142 | 0 |
| Recall | 0.659686 | 0 |
| mAP@50 | 0.701279 | 0 |
| mAP@50–95 | 0.310337 | 0 |
| Controlled latency p50 | 34.441 ms | 14.014 ms |

### Interpretation

- ORT INT8 640 had lower measured p50 inference latency than ORT FP32 640.
- However, the INT8 validation metrics were all zero.
- This is a severe validation failure, not a small accuracy reduction.
- The speed improvement alone does not make INT8 a successful optimization.

The zero metrics require further investigation. Possible areas to inspect include quantization calibration, model conversion, output handling, preprocessing compatibility and validation configuration.

These are investigation hypotheses, not confirmed root causes.

**Research conclusion:** We should not accept an optimized model based only on latency. Accuracy and inference performance must be evaluated together.

## 6. Interview-Ready Answer

**Q1. How can INT8 quantization affect mAP?**

INT8 quantization converts higher-precision model values into 8-bit integer representations. This can reduce memory usage and improve inference speed, but rounding errors may change bounding-box coordinates, confidence scores and class predictions. These changes can affect IoU matching, true positives, false positives and the precision-recall curve, ultimately changing mAP.

**Q2. Why can a small bounding-box change affect detection accuracy?**

A small coordinate change can reduce IoU. If the IoU falls below the evaluation threshold, a prediction that previously counted as a true positive may become a false positive, while the corresponding ground-truth object may become a false negative.

**Q3. Why is calibration important?**

Calibration helps estimate the numerical ranges used when converting values to INT8. Representative calibration data helps reduce quantization errors.

**Q4. Why should we not accept INT8 based only on speed?**

Because faster inference does not guarantee acceptable detection accuracy. We must evaluate both latency and validation metrics such as precision, recall and mAP.

## 7. Final Revision Summary

1. INT8 quantization uses lower-precision integer representations.
2. It can reduce memory usage and improve inference speed.
3. Quantization introduces rounding and numerical errors.
4. These errors can affect bounding boxes, confidence scores and class predictions.
5. Changes in predictions can affect TP, FP, FN, precision, recall and mAP.
6. Calibration quality can influence quantization accuracy.
7. Always validate accuracy and latency together.

**One-line summary:** INT8 quantization can make inference faster, but numerical errors may change predictions and reduce mAP, so both speed and accuracy must be validated.
