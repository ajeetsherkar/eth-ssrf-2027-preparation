# TransitNexus — Evidence-Based Claims Table

## Purpose

This table records candidate research claims for the TransitNexus evaluation.
Each claim is linked to its source evidence and interpretation boundary.
Claims are limited to the recorded experiments and must not be generalised
beyond their measurement conditions.

Hardware recorded for the benchmark figures: Apple ARM CPU (8 cores), 8 GB
RAM, macOS 26.5.2. The Day 10 experiment used the same recorded hardware.

## Claim 1 — Model-only latency percentiles (F1)
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), PyTorch model-only p50 latency was 45.3142 ms (95% within-launch CI 45.0278–45.5431) and 44.9209 ms (44.5845–45.1721); ONNX Runtime recorded 35.1867 ms (34.9783–35.4091) and 34.9349 ms (34.8465–35.2750). Each launch had n=200 observations. These are within-launch bootstrap intervals, not between-launch confidence intervals.
- **Evidence:** PyTorch raw files:
  - `benchmark/results/pytorch_baseline/model_only/model-only-run-1/20261126_120013_latency.csv`
  - `benchmark/results/pytorch_baseline/model_only/model-only-run-2/20261126_120117_latency.csv`
  ONNX Runtime raw files:
  - `project-studies/transitnexus/benchmark/results/ort_fp32/model_only/launch1/20261127_223702_latency.csv`
  - `project-studies/transitnexus/benchmark/results/ort_fp32/model_only/launch2/20261127_223837_latency.csv`
- **Figure:** `figures/F1_latency_percentiles_final_v2.png`
- **Caveat:** F1 also reports p95 and p99, whose ordering is not uniformly
  better for ONNX Runtime. Error bars are 95% within-launch bootstrap
  intervals, not between-launch uncertainty. Launch counts are unequal
  in the end-to-end scope.
- **Decision:** Supported with caveat. Limit the claim to the observed
  model-only p50 values.

## Claim 2 — Median-latency ratios (F2)
- **Quantitative claim:** On the same Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), PyTorch-median / ONNX-median ratios were 1.2878x (95% within-launch CI 1.2759–1.2987) and 1.2858x (1.2711–1.2939) for model-only comparisons, and 1.2940x (1.2854–1.2996) and 1.3185x (1.3129–1.3263) for end-to-end comparisons. Each launch contained n=200 timed observations.
- **Evidence:** The same four launch-level raw latency files listed under
  Claim 1, plus:
  - `benchmark/results/pytorch_baseline/end_to_end/end-to-end-run-1/20261126_120207_latency.csv`
  - `project-studies/transitnexus/benchmark/results/ort_fp32/end_to_end/launch1/20261127_223746_latency.csv`
  - `project-studies/transitnexus/benchmark/results/ort_fp32/end_to_end/launch2/20261127_223927_latency.csv`
  The 95% intervals are calculated by independently resampling observations
  within each launch.
- **Figure:** `figures/F2_speedup_bootstrap_final_v2.png`
- **Caveat:** These are descriptive median-latency ratios, not causal
  runtime-only speed-up estimates. Input representation, thread settings
  and code revisions are not fully matched. Intervals represent
  within-launch measurement uncertainty, not between-launch uncertainty.
  The end-to-end comparison reuses one PyTorch launch for both ONNX launches.
- **Decision:** Supported with caveat. Do not call the ratios causal speed-up.

## Claim 3 — Day 10 FP32 latency comparison
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), ONNX Runtime FP32 p50 latency at 320, 480 and 640 resolution was 9.7174, 19.9681 and 34.4411 ms, compared with PyTorch FP32 at 15.6045, 31.5737 and 53.0094 ms. Descriptive ratios were 1.6058x, 1.5812x and 1.5391x. Each runtime/configuration had n=200 timed observations.
- **Evidence:**
  - `benchmark/results/day10_latency/day10_latency_summary.csv`
  - Raw observations under `benchmark/results/day10_latency/`
- **Figure:** F4 shows validated accuracy versus latency; it is not a
  dedicated display of all Day 10 latency percentiles.
- **Caveat:** One recorded run and 200 timed observations per configuration.
  PyTorch receives a tensor while ONNX Runtime receives a NumPy array
  converted from that tensor. Both represent the same preprocessed frame
  values, but implementation details are not fully matched. Ratios are
  descriptive, not causal.
- **Decision:** Supported with caveat.

## Claim 4 — FP32 detection metrics
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), the validation set (n=260 images, 573 ground-truth instances) produced matching PyTorch and ONNX Runtime FP32 mAP@50 and mAP@50–95 at each tested resolution: 320: 0.759396 and 0.374180; 480: 0.750479 and 0.363947; 640: 0.701279 and 0.310337. Confidence intervals for these validation metrics are unavailable.
- **Evidence:** `benchmark/results/accuracy_vs_latency.csv`
- **Figure:** `figures/F4_accuracy_vs_latency_final_v2.png`
- **Caveat:** The figure plots mAP@50–95 against p50 latency. Precision and
  recall differ slightly in some final reported decimal places. The
  available Day 10 artifacts do not contain the accuracy evaluation script
  or complete validation invocation details, so the full procedure cannot
  be independently reconstructed. Dataset audit flags potential source
  overlap with training; this is not proof of identical images.
- **Decision:** Supported as recorded validation results, with caveats.
  Do not describe this as proof of universal accuracy equivalence.

## Claim 5 — INT8 accuracy-preserving optimisation
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), ONNX Runtime INT8 at 640 recorded p50 latency of 14.0141 ms and p95 latency of 21.5897 ms (n=200 timed observations). On the validation set (260 images, 573 ground-truth instances), precision, recall, mAP@50 and mAP@50–95 were all 0.0; the accuracy check failed. No latency confidence interval is available.
- **Evidence:** The Day 10 accuracy row for ONNX Runtime INT8 at 640
  records zero for precision, recall, mAP@50 and mAP@50–95, and the
  accuracy check is marked failed.
  - `benchmark/results/accuracy_vs_latency.csv`
  - `benchmark/results/day10_latency/day10_latency_summary.csv`
- **Figure:** F4 excludes INT8 because validation failed.
- **Caveat:** The INT8 latency measurement is retained as a measurement
  record only. The failed accuracy validation does not establish a
  successful accuracy-preserving optimisation; the root cause is not
  established by these results.
- **Decision:** Unsupported. Reject the accuracy-preserving optimisation
  claim.

## Claim 6 — Pipeline stage contribution (F3)
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), the measured two-model pipeline had mean total latency of 42.9712 ms per frame (n=200 observations per stage). Inference accounted for 40.3622 ms (93.93%); decode 0.7524 ms (1.75%); preprocessing 1.0959 ms (2.55%); NMS 0.3636 ms (0.85%); ByteTrack 0.3931 ms (0.91%); event creation 0.0040 ms (0.01%). No independent-launch confidence interval is available.
- **Evidence:** `benchmark/results/stage_breakdown.csv`
- **Figure:** `figures/F3_stage_breakdown_final_v2.png`
- **Caveat:** 200 samples per stage. This is a specific two-model pipeline
  experiment using a 1280x720 source and detector size 480. It is not
  directly comparable to the Day 10 single-model inference experiment.
- **Decision:** Supported with scope caveat.

## Claim 7 — ONNX Runtime thread scaling (F5)
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), the 640-pixel FP32 thread sweep (n=200 per setting) recorded p50 latencies of 110.3574 ms (1 thread), 59.5609 ms (2), 33.2435 ms (4) and 34.2533 ms (8). Four threads had the lowest observed p50; eight threads had a slightly lower p95 than four threads, 39.1156 ms versus 39.6404 ms. No independent-launch confidence intervals are available.
- **Evidence:**
  - `benchmark/results/day8_s1/thread_sweep.csv`
  - Raw latency files under `benchmark/results/day8_s1/threads_1/`,
    `threads_2/`, `threads_4/` and `threads_8/`
- **Figure:** `figures/F5_thread_scaling_final_v2.png`
- **Caveat:** One run and 200 observations per setting. Four threads are
  the best observed p50 setting in this experiment, not a universal
  optimum or best setting for every percentile. The fitted Amdahl curve
  is illustrative, not measured.
- **Decision:** Supported with caveat.

## Claim 8 — Resolution scaling (Day 7)
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), the Day 7 batch-1 resolution sweep (n=200 timed observations per resolution) recorded p50 latency of 9.9799 ms at 320, 20.0202 ms at 480, 33.9218 ms at 640 and 77.3831 ms at 960. No independent-launch confidence intervals are available.
- **Evidence:** `benchmark/results/sweep_res_batch.csv`
- **Figure:** No dedicated F1–F5 figure; use the source table if this
  result is retained.
- **Caveat:** This is a separate Day 7 experiment and must not be pooled
  with Day 10 runtime comparisons. RSS was recorded in this table only
  for the 960 setting, so do not infer a complete memory-versus-resolution
  trend from it.
- **Decision:** Supported as an observed sweep trend, with experiment
  caveat.

## Claim 9 — Larger batches improve throughput
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), the Day 7 640-pixel batch sweep (n=200 timed observations per batch size) recorded p50 batch latency of 33.0789 ms (batch 1), 119.3084 ms (batch 2), 137.9164 ms (batch 4) and 290.1121 ms (batch 8). Derived throughput was 30.2308, 16.7633, 29.0031 and 27.5756 frames/s, respectively. The results do not show monotonic throughput improvement. No independent-launch confidence intervals are available.
- **Evidence:** The recorded 640-pixel sweep reports p50 latency of
  33.0789 ms (batch 1), 119.3084 ms (batch 2), 137.9164 ms (batch 4)
  and 290.1121 ms (batch 8).
  - `benchmark/results/sweep_res_batch.csv`
- **Figure:** No dedicated F1–F5 figure.
- **Caveat:** These are per-batch latency measurements; the table's FPS
  field should not be treated as a validated throughput comparison
  without checking its calculation and measurement scope. The p50
  latency increases with batch size in the recorded rows.
- **Decision:** Unsupported as a throughput-improvement claim. Reject
  this wording. A narrower statement about the observed per-batch
  latency increase may be used if relevant.

## Claim 10 — Independent-launch variability (Day 8)
- **Quantitative claim:** On the recorded Apple ARM CPU (8 cores, 8 GB RAM, macOS 26.5.2), three analysed ONNX Runtime process launches recorded p50 latencies of 33.3308 ms, 33.4959 ms and 74.6789 ms, respectively (n=200 observations per launch). These are three launch-level observations; they do not establish a long-term performance distribution. No independent-launch confidence interval is available.
- **Evidence:**
  - `benchmark/results/day8_s1/repeated_runs/launch_1/20261202_010441_latency.csv`
  - `benchmark/results/day8_s1/repeated_runs/launch_1/20261202_010441_meta.json`
  - `benchmark/results/day8_s1/repeated_runs/launch_2/20261202_015017_latency.csv`
  - `benchmark/results/day8_s1/repeated_runs/launch_2/20261202_015017_meta.json`
  - `benchmark/results/day8_s1/repeated_runs/launch_3/20261202_113149_latency.csv`
  - `benchmark/results/day8_s1/repeated_runs/launch_3/20261202_113149_meta.json`
  - `benchmark/results/day8_s1/S1_REPORT.md`
- **Figure:** No F1–F5 figure represents this Day 8 repeated-run experiment.
- **Caveat:** The runs used the same recorded model, runtime, provider,
  precision, input size, batch size and thread settings. Launch 3 occurred
  after an approximately 10-hour gap. No CPU temperature or thermal-state
  telemetry was captured, so the cause of its higher latency is unknown.
  The Launch 2 folder contains an additional earlier output pair
  (`20261202_010542`); the Day 8 report explicitly selects
  `20261202_015017` for the analysed Launch 2.
- **Decision:** Supported with caveat as evidence of substantial
  between-launch variability in this small three-launch sample.
  The broad claim that repeated launches are identical or consistently
  stable is rejected. Do not infer the cause of Launch 3's higher latency.

## Final claim filter

### Claims that may be used with stated caveats
- Claim 1: F1 model-only p50 observations.
- Claim 2: F2 descriptive median-latency ratios.
- Claim 3: Day 10 FP32 p50 comparisons.
- Claim 4: Recorded FP32 validation metrics.
- Claim 6: F3 pipeline stage contribution.
- Claim 7: F5 thread-sweep observations.
- Claim 8: Day 7 resolution-sweep trend.
- Claim 10: Day 8 between-launch variability, with caveats.

### Claims rejected in their broad form
- Claim 5: INT8 as a successful accuracy-preserving optimisation.
- Claim 9: Larger batches improve throughput.
- Claim 10 broad form: Repeated launches show identical/stable latency.

## Reporting rules

1. Keep Day 7, Day 8, November F1/F2 and Day 10 experiments separate.
2. State the hardware, configuration, measurement scope and sample count.
3. Label F1/F2 intervals as within-launch bootstrap intervals.
4. Do not interpret descriptive ratios as causal runtime-only speed-up.
5. Do not present failed INT8 validation as successful accuracy.
6. Do not infer a universal thread optimum from one run per setting.
7. Do not infer throughput from per-batch latency without a verified
   throughput calculation.
8. Preserve anomalous or high-latency launches; do not silently remove them.
9. Distinguish source-overlap flags from proof of duplicate images or leakage.
10. Do not claim cross-device generalisation from one machine.

## Status

Drafted for Day 12 S3. Numerical claims and evidence paths are tied to
the currently inspected benchmark artifacts. Review and final audit remain
before this file is considered complete.
