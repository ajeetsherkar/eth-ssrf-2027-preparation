# Day 10 S4 — Precision–Recall Trade-off

## Objective

Complete the 30-minute session:

1. Compute F1 from precision and recall for each configuration.
2. Sanity-check precision, recall and mAP@50 across configurations.
3. Write the F1 formula and explain when F1 can mislead.

Source: `notes/day10_s1_configuration.md`

All precision, recall and mAP values below are taken from the Day 10 S1 validation results.

---

## Task 1 — Calculate F1 for Every Configuration

### 1. What is F1 score?

F1 score combines precision and recall using their harmonic mean.

Formula:

F1 = 2 × (Precision × Recall) / (Precision + Recall)

Where:

- Precision measures how many predicted detections are correct.
- Recall measures how many actual ground-truth objects are detected.

The harmonic mean penalizes a large imbalance between precision and recall more strongly than the arithmetic mean.

### 2. Example calculation — PyTorch FP32 320

Given:

- Precision = 0.772918
- Recall = 0.696335

F1 = 2 × (0.772918 × 0.696335) / (0.772918 + 0.696335)

F1 = 0.7326306028

Therefore:

F1 ≈ 0.732631

Interpretation: The F1 score is approximately 73.26%.

### 3. F1 calculation sheet

| Configuration | Precision | Recall | F1 |
|---|---:|---:|---:|
| PyTorch FP32 320 | 0.772918 | 0.696335 | 0.732631 |
| PyTorch FP32 480 | 0.758700 | 0.687609 | 0.721407 |
| PyTorch FP32 640 | 0.700142 | 0.659686 | 0.679312 |
| ORT FP32 320 | 0.772917 | 0.696335 | 0.732630 |
| ORT FP32 480 | 0.758701 | 0.687609 | 0.721408 |
| ORT FP32 640 | 0.700142 | 0.659686 | 0.679312 |
| ORT INT8 640 | 0.000000 | 0.000000 | 0.000000 |

F1 values are calculated using the reported precision and recall and rounded to six decimal places.

For INT8, both precision and recall are zero. Its F1 is recorded as zero based on the reported validation failure.

---

## Task 2 — Sanity-check Across Configurations

### 1. Complete comparison

| Configuration | Precision | Recall | mAP@50 | F1 |
|---|---:|---:|---:|---:|
| PyTorch FP32 320 | 0.772918 | 0.696335 | 0.759396 | 0.732631 |
| PyTorch FP32 480 | 0.758700 | 0.687609 | 0.750479 | 0.721407 |
| PyTorch FP32 640 | 0.700142 | 0.659686 | 0.701279 | 0.679312 |
| ORT FP32 320 | 0.772917 | 0.696335 | 0.759396 | 0.732630 |
| ORT FP32 480 | 0.758701 | 0.687609 | 0.750479 | 0.721408 |
| ORT FP32 640 | 0.700142 | 0.659686 | 0.701279 | 0.679312 |
| ORT INT8 640 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |

### 2. Finding A — FP32 runtime consistency

PyTorch FP32 and ONNX Runtime FP32 produce virtually identical validation metrics at corresponding resolutions.

- At 320, precision, recall and mAP@50 match to the reported precision.
- At 480, the differences are extremely small.
- At 640, the reported values match.

This is a useful consistency check between the two FP32 runtimes.

### 3. Finding B — Resolution trend

As input resolution increases from 320 to 640, the reported validation metrics decrease.

For PyTorch FP32:

| Metric | 320 | 480 | 640 |
|---|---:|---:|---:|
| Precision | 0.772918 | 0.758700 | 0.700142 |
| Recall | 0.696335 | 0.687609 | 0.659686 |
| mAP@50 | 0.759396 | 0.750479 | 0.701279 |
| F1 | 0.732631 | 0.721407 | 0.679312 |

Interpretation:

Higher input resolution did not improve the measured validation metrics in this experiment.

This is an empirical observation for the tested model, dataset and configurations. It does not establish that higher resolution always reduces accuracy.

### 4. Finding C — INT8 anomaly

ORT INT8 640 reports:

- Precision = 0
- Recall = 0
- mAP@50 = 0
- F1 = 0

This is a severe validation failure.

Although INT8 had lower measured p50 latency (14.014 ms) than ORT FP32 640 (34.441 ms), speed alone does not make it a successful optimization.

The zero metrics require further investigation. Possible areas include calibration, model conversion, output handling, preprocessing compatibility and validation configuration.

These are investigation hypotheses, not confirmed root causes.

### 5. Finding D — F1 and mAP are different

F1 combines precision and recall at a particular operating point.

mAP@50 evaluates Average Precision at IoU 0.50 across confidence thresholds.

Therefore:

- F1 and mAP@50 do not need to have equal values.
- Their numerical difference does not automatically indicate an error.
- Both provide different information about model performance.

### 6. Sanity-check conclusion

The FP32 results are consistent across runtimes at corresponding resolutions. The reported precision, recall, mAP@50 and F1 decrease as resolution increases in this experiment. INT8 is the major anomaly because all its validation metrics are zero.

---

## Task 3 — F1 Formula and When It Can Mislead

### 1. Formula

F1 = 2 × (Precision × Recall) / (Precision + Recall)

F1 is the harmonic mean of precision and recall.

### 2. Why use the harmonic mean?

The harmonic mean penalizes imbalance between precision and recall.

For example, a model with very high precision but very low recall will not receive a high F1 score simply because one metric is strong.

A good F1 score generally requires both precision and recall to be reasonably high.

### 3. When can F1 mislead?

F1 can be misleading when precision and recall do not have equal importance, because it gives them equal weight and does not represent the different real-world costs of false positives and false negatives.

Example: In pothole detection, missing a dangerous pothole may be more costly than generating an extra false alert. In that situation, recall may deserve more importance than F1.

F1 also does not directly measure inference latency, throughput, memory usage or model size.

### 4. Interview-ready answer

"F1 score is the harmonic mean of precision and recall. It combines both metrics into one value and penalizes a large imbalance between them. However, F1 can be misleading when false positives and false negatives have different real-world costs. For example, in pothole detection, missing a dangerous pothole may be more serious than generating an extra alert. Therefore, we should also consider the individual precision and recall values."

---

## Final Revision Summary

1. F1 = 2 × (Precision × Recall) / (Precision + Recall).
2. F1 combines precision and recall using their harmonic mean.
3. A high F1 generally requires both precision and recall to be reasonably high.
4. PyTorch FP32 and ORT FP32 results are consistent at matching resolutions.
5. All measured FP32 validation metrics decrease as resolution increases in this experiment.
6. INT8 reports zero validation metrics and requires investigation.
7. F1 and mAP@50 are different evaluation metrics.
8. F1 can mislead when false positives and false negatives have different costs.

**One-line summary:** F1 balances precision and recall, but it should be interpreted alongside individual metrics and the real-world cost of detection errors.

---

## Roadmap Output

**Required output:** Calculation sheet.

**Created artifact:** `notes/day10_s4_precision_recall.md`

**Source results:** `notes/day10_s1_configuration.md`

**Status:** Calculation sheet drafted; pending final audit, commit and GitHub push.
