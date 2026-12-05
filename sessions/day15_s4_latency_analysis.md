# Day 15 — S4: Math and Statistics — Latency Analysis

**Date:** 5 December 2026
**Duration:** 30 minutes
**Study:** Study 2 — Qwen2.5-0.5B-Instruct
**Approach:** Option A — Quantization and prompt-length comparison
**Status:** Statistical tasks completed; concurrent-load objective not experimentally validated.

---

## 1. Objective

The Day 15 roadmap specifies:

1. Compute p50, p95 and p99 for each setting.
2. Bootstrap 95% confidence intervals for p50 and p95 of one headline setting.
3. Identify the point where latency starts rising sharply.

The analysis used the existing Study 2 inference measurements.

## 2. Dataset validation

**Source:** `~/InferBench/results/study2.csv`

- Total observations: 35
- Successful observations: 35
- Failed observations: 0
- Quantization levels: Q4_K_M and Q8_0
- Prompt lengths: 32, 128 and 512 tokens

| Quantization | Prompt tokens | Observations | Independent launches |
|---|---:|---:|---:|
| Q4_K_M | 32 | 5 | 1 |
| Q4_K_M | 128 | 10 | 2 |
| Q4_K_M | 512 | 5 | 1 |
| Q8_0 | 32 | 5 | 1 |
| Q8_0 | 128 | 5 | 1 |
| Q8_0 | 512 | 5 | 1 |

Q4_K_M at 128 tokens contains two independent launches:
- `day15-q4-run-01`: 5 repetitions
- `day15-q4-run-02`: 5 repetitions

Duplicate validation:
- Exact duplicate rows: 0
- Duplicate run/repetition combinations: 0

All 10 observations were retained.

## 3. Latency percentile analysis

**Primary metric:** `total_request_ms` (client-observed end-to-end request latency).

| Quantization | Prompt tokens | n | p50 (ms) | p95 (ms) | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Q4_K_M | 32 | 5 | 363.607 | 367.732 | 368.188 |
| Q4_K_M | 128 | 10 | 520.229 | 562.161 | 566.518 |
| Q4_K_M | 512 | 5 | 1242.511 | 1397.819 | 1421.961 |
| Q8_0 | 32 | 5 | 323.689 | 330.972 | 332.190 |
| Q8_0 | 128 | 5 | 442.686 | 447.290 | 447.608 |
| Q8_0 | 512 | 5 | 1048.527 | 1057.037 | 1058.263 |

Generated output:
`~/InferBench/results/s4_latency_percentiles.csv`

## 4. Bootstrap confidence intervals

**Headline setting:** Q4_K_M, 128 prompt tokens.

Reasons for selection:
- It has 10 observations, the largest sample among the six configurations.
- It contains two independent launches with five repetitions each.

Method:
- Statistic: p50 and p95
- Resampling: 5,000 bootstrap resamples
- Sampling: with replacement
- Random seed: 0
- Confidence level: 95%
- Interval method: percentile bootstrap interval

| Statistic | Observed estimate (ms) | 95% bootstrap CI (ms) |
|---|---:|---:|
| p50 | 520.229 | [516.396, 538.282] |
| p95 | 562.161 | [521.059, 567.607] |

Interpretation:
The intervals quantify resampling uncertainty for this small observed sample. In particular, the p95 interval is highly uncertain because the original sample contains only 10 observations. The 5,000 resamples do not represent additional independent measurements.

## 5. Point where latency rises sharply

Median end-to-end latency was compared across prompt lengths.

| Quantization | 32 → 128 tokens | 128 → 512 tokens |
|---|---:|---:|
| Q4_K_M | +43.08% | +138.84% |
| Q8_0 | +36.77% | +136.84% |

Finding:

The largest relative increase occurs between 128 and 512 prompt tokens for both quantization levels:
- Q4_K_M: median latency increases by approximately 138.84%.
- Q8_0: median latency increases by approximately 136.84%.

This identifies the 128-to-512-token interval as the sharpest observed latency increase in the tested prompt-length configurations.

## 6. Interpretation and limitations

1. End-to-end request latency increases substantially as prompt length increases for both quantization levels.
2. Q4_K_M has higher median latency than Q8_0 at all three tested prompt lengths in this dataset.
3. Most configurations contain only five observations. Their p95 and p99 values are descriptive estimates and should not be interpreted as robust tail-latency characterizations.
4. The Q4_K_M, 128-token headline setting has 10 observations across two launches, but this remains a small sample.
5. The experiment measures sequential inference requests. It does not measure concurrent request arrivals, queue waiting time, or server saturation.
6. Therefore, these results describe latency across quantization and prompt-length settings, not latency under concurrent load.

**Scope qualification:** The Day 15 S4 roadmap labels this session "Latency under load". The completed calculations use Option A's existing Study 2 quantization/prompt-length measurements. No separate concurrency/load-test experiment was found in the inspected InferBench files or Git history. The statistical calculations are complete, but the literal concurrent-load objective remains unvalidated. This deviation must remain explicit in any report or application claim.

## 7. S4 completion record

| Roadmap task | Status |
|---|---|
| Compute p50, p95 and p99 for each setting | Completed using Option A data |
| Bootstrap 95% intervals for p50 and p95 of one headline setting | Completed |
| Identify where latency starts rising sharply | Completed |
| Validate actual concurrent-load behaviour | Not performed |

**S4 statistical output:** Percentile table and bootstrap confidence intervals documented above.

**Next session:** Day 15 — S5, SiROP application form draft. Draft only; do not submit.

---

*Research integrity note: Do not describe these sequential inference measurements as concurrent-load or saturation measurements.*
