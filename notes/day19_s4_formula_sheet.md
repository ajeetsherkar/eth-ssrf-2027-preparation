# Day 19 S4 — Math and Statistics Formula Sheet

## 1. Percentile

The p-th percentile is the value below which approximately p% of observations fall.

- p50 = median
- p95 = 95% of observations are at or below this value.
- p99 = 99% of observations are at or below this value.

For inference latency, lower p95 and p99 generally indicate better tail latency.

## 2. Speed-up

Speed-up = Baseline latency / New latency

Example:

15.604 / 9.717 = approximately 1.606×

Percentage latency reduction:

((Baseline latency - New latency) / Baseline latency) × 100

## 3. Bootstrap Confidence Interval

Bootstrap estimates uncertainty by repeatedly sampling observations with replacement.

Steps:
1. Start with the original observations.
2. Draw bootstrap samples with replacement.
3. Calculate the statistic for each sample.
4. Repeat many times.
5. Use the 2.5th and 97.5th percentiles for a percentile-based 95% confidence interval.

95% CI = [P2.5, P97.5]

A confidence interval describes uncertainty in the estimated statistic. It is not a guarantee that 95% of individual observations lie inside it.

## 4. Amdahl's Law

S = 1 / ((1 - P) + P/N)

Where:
- P = parallelisable fraction
- N = number of processors
- 1 - P = serial fraction

For infinitely many processors:

S_max = 1 / (1 - P)

## 5. Little's Law

L = λW

Where:
- L = average number of items in the system
- λ = average arrival or throughput rate
- W = average time spent in the system

Example: 10 requests/second × 0.2 seconds = 2 average requests in the system.

## 6. Utilisation

Utilisation = (Busy time / Total time) × 100

Example: CPU busy for 8 seconds in a 10-second interval:

Utilisation = 80%

## 7. Precision

Precision = TP / (TP + FP)

Out of all positive predictions, how many were correct?

## 8. Recall

Recall = TP / (TP + FN)

Out of all actual positives, how many were detected?

## 9. F1 Score

F1 = 2 × (Precision × Recall) / (Precision + Recall)

F1 is the harmonic mean of precision and recall.

## 10. Intersection over Union (IoU)

IoU = Area of Intersection / Area of Union

Used to measure overlap between predicted and ground-truth bounding boxes.

- IoU = 1: perfect overlap.
- IoU = 0: no overlap.
- Higher IoU means better bounding-box alignment.

---

## Quick revision

| Concept | Formula or key meaning |
|---|---|
| Percentile | p95: 95% of observations are at or below this value |
| Speed-up | Baseline latency / New latency |
| Bootstrap 95% CI | [P2.5, P97.5] of bootstrap estimates |
| Amdahl | 1 / ((1-P) + P/N) |
| Little's Law | L = λW |
| Utilisation | (Busy time / Total time) × 100 |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| F1 | 2 × (Precision × Recall) / (Precision + Recall) |
| IoU | Intersection area / Union area |
