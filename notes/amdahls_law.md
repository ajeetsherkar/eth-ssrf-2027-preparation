# Day 8 S4 — Amdahl's Law and Thread Scaling

## 1. Amdahl's Law

Amdahl's Law estimates the theoretical speedup when a portion of a workload can run in parallel.

Formula:

S(n) = 1 / ((1 - p) + (p / n))

- S(n): Theoretical speedup using n processors or threads.
- p: Parallel fraction of the workload.
- 1-p: Serial fraction.
- n: Number of threads.

## 2. Measured Speedup

The 1-thread p50 latency is the baseline.

Measured speedup = 1-thread latency / n-thread latency

| Threads | p50 latency (ms) | Measured speedup |
|---:|---:|---:|
| 1 | 110.3574 | 1.0000x |
| 2 | 59.5609 | 1.8528x |
| 4 | 33.2435 | 3.3197x |
| 8 | 34.2533 | 3.2218x |

## 3. Estimating the Parallel Fraction

Rearranged Amdahl's Law:

p = (1 - 1/S(n)) / (1 - 1/n)

At 2 threads:

- Measured speedup = 1.8528x
- Parallel fraction = 92.0582%
- Estimated serial fraction = 7.9418%

At 4 threads:

- Measured speedup = 3.3197x
- Parallel fraction = 93.1687%
- Estimated serial fraction = 6.8313%

These are effective estimates based on measured inference latency, not direct measurements of individual serial code sections.

## 4. Predicted vs Measured Speedup

Using the parallel fraction estimated from the 4-thread result (p = 0.931687):

| Threads | Predicted speedup | Measured speedup |
|---:|---:|---:|
| 1 | 1.0000x | 1.0000x |
| 2 | 1.8721x | 1.8528x |
| 4 | 3.3197x | 3.3197x |
| 8 | 5.4120x | 3.2218x |

## 5. Interpretation

The model predicts a speedup of 5.4120x at 8 threads, but the measured speedup is only 3.2218x.

The measured performance does not follow the ideal theoretical prediction at 8 threads. Additional overhead, shared-resource contention, memory bandwidth limitations, or other hardware and runtime effects may contribute.

The experiment does not isolate which factor caused the difference.

## 6. Serial Portion Estimate

The estimated serial fraction at 4 threads is approximately 6.83%.

This is an effective Amdahl-model estimate. It should not be interpreted as a direct measurement of the percentage of Python code or pipeline stages that are sequential.

## 7. Research Takeaway

Amdahl's Law provides a useful theoretical upper bound for parallel speedup. Actual performance must be measured because runtime overhead and hardware constraints can prevent real systems from reaching theoretical predictions.

For TransitNexus, four intra-op threads provided the best measured p50 latency and throughput among the tested settings.
