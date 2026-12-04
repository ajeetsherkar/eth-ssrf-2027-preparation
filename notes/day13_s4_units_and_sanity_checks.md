# Day 13 — S4: Math and Statistics — Units and Sanity Checks

**Date:** 4 December 2026
**Duration:** 30 minutes
**Status:** Completed
**Final audit:** 12/12 checks passed

## 1. Session Objective

Perform mathematical and statistical sanity checks on the TransitNexus Study 1 report.

The session followed three roadmap tasks:

1. Check units used in the report.
2. Recompute three speed-up ratios manually.
3. Verify that the numerical values represented by the five figures agree with their source data and report.

**Required output:** A sanity-check list with all applicable items verified.

## 2. Task 1 — Unit Checks

### Latency

- Latency measurements are reported in milliseconds (ms).
- p50, p95 and p99 are expressed in milliseconds.
- The report explicitly states that latency was recorded in milliseconds.

### FPS-equivalent

The report calculates FPS-equivalent as:

FPS-equivalent = 1,000 / p50 latency (ms)

This is an arithmetic transformation of median latency. It is not measured video-stream throughput.

The report correctly distinguishes FPS-equivalent from actual application throughput.

### Memory

- Hardware memory is documented as 8 GB RAM.
- No bytes-to-MB conversion was required for the reported results.
- No byte-to-megabyte conversion was found in the extracted report values.

**Task 1 result:** Applicable unit checks passed.

## 3. Task 2 — Manual Speed-up Calculations

Formula:

Speed-up ratio = PyTorch p50 latency / ONNX Runtime p50 latency

All latency values below are in milliseconds.

| Input resolution | PyTorch p50 | ONNX Runtime p50 | Recomputed ratio |
|---|---:|---:|---:|
| 320 | 15.6045 | 9.7174 | 1.606x |
| 480 | 31.5737 | 19.9681 | 1.581x |
| 640 | 53.0094 | 34.4411 | 1.539x |

The report rounds these values to:

- 320: 1.61x
- 480: 1.58x
- 640: 1.54x

All three manually recomputed ratios agree with the report after rounding.

**Task 2 result:** 3/3 ratios verified.

## 4. Task 3 — Figure-to-Data Verification

The five figures referenced in the report were checked against their source data.

### Figure 1 — Latency Percentiles

- Seven raw launch CSVs were inspected.
- Each contained 200 observations.
- p50, p95 and p99 were recomputed from raw latency observations.
- Latency values are in milliseconds.

Result: Numerical source-data checks passed.

### Figure 2 — Speed-up Comparison

Recomputed launch ratios:

| Comparison | Ratio |
|---|---:|
| Model-only launch 1 | 1.2878x |
| Model-only launch 2 | 1.2858x |
| End-to-end launch 1 | 1.2940x |
| End-to-end launch 2 | 1.3185x |

These are separate launch comparisons and should not be confused with the Day 10 resolution-sweep ratios in Table 1.

Result: All four ratios agree with the reported range of approximately 1.2878x–1.3185x.

### Figure 3 — Pipeline Stage Breakdown

| Stage | Mean latency | Share |
|---|---:|---:|
| Decode | 0.7524 ms | 1.75% |
| Preprocessing | 1.0959 ms | 2.55% |
| Inference | 40.3622 ms | 93.93% |
| NMS | 0.3636 ms | 0.85% |
| ByteTrack | 0.3931 ms | 0.91% |
| Event creation | 0.0040 ms | 0.01% |
| **Total** | **42.9712 ms** | **100.00%** |

Result: Stage latency values sum to 42.9712 ms and stage shares sum to 100%.

### Figure 4 — Accuracy Versus Latency

Six validated FP32 points were checked.

| Runtime | Input | p50 latency | mAP@50–95 |
|---|---:|---:|---:|
| PyTorch | 320 | 15.6045 ms | 0.374180 |
| PyTorch | 480 | 31.5737 ms | 0.363947 |
| PyTorch | 640 | 53.0094 ms | 0.310337 |
| ONNX Runtime | 320 | 9.7174 ms | 0.374180 |
| ONNX Runtime | 480 | 19.9681 ms | 0.363947 |
| ONNX Runtime | 640 | 34.4411 ms | 0.310337 |

The corresponding accuracy values match between runtimes at each resolution.

INT8 is excluded because its validation failed.

Result: Six FP32 source points verified.

### Figure 5 — Thread Scaling

| Intra-op threads | p50 (ms) | p95 (ms) | p99 (ms) |
|---:|---:|---:|---:|
| 1 | 110.3574 | 124.8829 | 142.8445 |
| 2 | 59.5609 | 66.1010 | 77.1049 |
| 4 | 33.2435 | 39.6404 | 48.1291 |
| 8 | 34.2533 | 39.1156 | 44.8407 |

All four thread configurations agree with the source CSV values.

Result: Four configurations verified.

## 5. Final Sanity-Check Checklist

### Task 1 — Units

- [x] Latency expressed in milliseconds.
- [x] FPS-equivalent formula checked.
- [x] FPS-equivalent distinguished from measured throughput.
- [x] Hardware memory expressed in GB.
- [x] Bytes-to-MB conversion checked for applicability; not applicable to extracted report values.

### Task 2 — Speed-up Ratios

- [x] 320 resolution: 1.606x.
- [x] 480 resolution: 1.581x.
- [x] 640 resolution: 1.539x.
- [x] All three agree with report rounding.

### Task 3 — Figures

- [x] F1 — Latency percentiles.
- [x] F2 — Speed-up comparison.
- [x] F3 — Pipeline stage breakdown.
- [x] F4 — Accuracy versus latency.
- [x] F5 — Thread scaling.
- [x] All five report-referenced figure files exist.

## 6. Final Audit

The final terminal audit reported:

- Task 1 unit checks: passed.
- Task 2 three speed-up checks: passed.
- F3 total and stage-share checks: passed.
- F4 validated FP32 point count: passed.
- F5 thread configuration check: passed.
- Five report-referenced figure existence check: passed.

**Final result: 12/12 checks passed.**

`S4 AUDIT PASSED — SESSION COMPLETE.`

## 7. Scope and Limitations

- This session was a numerical and source-data consistency audit.
- The report and figure files were not modified.
- The numerical source-data checks do not constitute independent pixel-by-pixel visual inspection of every rendered figure.
- No new benchmark experiments were conducted.
- No changes were made to the original benchmark datasets.

## 8. Session Outcome

Day 13 — S4: Math and Statistics — Units and Sanity Checks is completed.

The required sanity-check list was produced, and all applicable checks passed.
