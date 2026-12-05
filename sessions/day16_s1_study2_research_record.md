# Day 16 — S1: Study 2 Experimental Evaluation Research Record

**Date:** 5 December 2026
**Project:** ETH Student Summer Research Fellowship 2027
**Technical repository:** `~/InferBench`
**Research repository:** `~/eth-ssrf-2027-preparation`

## 1. Objective

Evaluate how Q4_K_M and Q8_0 quantization configurations affect prompt processing, time to first token (TTFT), generation latency, throughput, and measured memory usage for Qwen2.5-0.5B-Instruct on an Apple M2 CPU.

## 2. Experimental Environment

- Hardware: Apple MacBook Air, Apple M2, 8-core CPU, 8 GB unified memory.
- OS: macOS 26.5.2, arm64.
- Python: 3.11.13.
- Runtime: llama.cpp 1.1.0, build 12774, commit 171527522.
- Execution: CPU-only, 4 threads, 0 GPU layers.
- Context size: 1024 tokens.
- Maximum generated tokens: 32.
- Prompt lengths: 32, 128 and 512 tokens.
- Quantizations: Q4_K_M and Q8_0.

## 3. Dataset and Methodology

The historical Study 2 dataset contains 35 successful measurements:

| Quantization | 32-token prompts | 128-token prompts | 512-token prompts | Total |
|---|---:|---:|---:|---:|
| Q4_K_M | 5 | 10 | 5 | 20 |
| Q8_0 | 5 | 5 | 5 | 15 |
| **Total** | **10** | **15** | **10** | **35** |

The runner constructs prompts with exact token counts, uses streaming completion requests, and records TTFT, request time, server prompt-processing and generation times, decode latency, throughput, RSS and CPU measurements. RSS and CPU are sampled approximately every 100 ms.

The Q4_K_M 128-token group contains two launches; other groups contain one launch.

## 4. Main Results

Mean values and sample standard deviations:

| Quantization | Prompt | n | Mean TTFT ± SD (ms) | Decode latency ± SD (ms/token) | Throughput ± SD (tokens/s) |
|---|---:|---:|---:|---:|---:|
| Q4_K_M | 32 | 5 | 114.092 ± 1.969 | 8.066 ± 0.028 | 123.976 ± 0.426 |
| Q4_K_M | 128 | 10 | 267.320 ± 18.793 | 8.380 ± 0.068 | 119.342 ± 0.966 |
| Q4_K_M | 512 | 5 | 985.538 ± 80.475 | 9.648 ± 0.050 | 103.651 ± 0.535 |
| Q8_0 | 32 | 5 | 41.257 ± 5.422 | 9.156 ± 0.058 | 109.224 ± 0.689 |
| Q8_0 | 128 | 5 | 154.537 ± 0.321 | 9.338 ± 0.073 | 107.095 ± 0.829 |
| Q8_0 | 512 | 5 | 717.376 ± 4.492 | 10.661 ± 0.135 | 93.815 ± 1.166 |

### Key observations

1. Increasing prompt length was associated with higher TTFT and lower generation throughput for both quantizations.
2. Q4_K_M achieved higher measured throughput and lower decode latency in all three prompt groups.
3. Q8_0 showed lower measured peak RSS and lower mean TTFT in all three prompt groups.
4. At a 32-token prompt length, Q4_K_M achieved 123.976 tokens/s compared with 109.224 tokens/s for Q8_0.
5. These results describe the tested workload and hardware; they do not establish a universal ranking of quantization methods.

## 5. Prefill and Decode Analysis

The existing breakdown figure compares 32-token and 512-token prompts; it does not include the 128-token group.

At 32 tokens, prefill represented 31.10% of combined server time for Q4_K_M and 12.36% for Q8_0.

At 512 tokens, prefill represented 76.69% for Q4_K_M and 68.41% for Q8_0.

Technical figure: `~/InferBench/results/study2_breakdown.png`

## 6. Additional Latency Percentile Analysis

The separate S4 analysis reported total request latency percentiles:

| Quantization | Prompt | n | p50 (ms) | p95 (ms) | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Q4_K_M | 32 | 5 | 363.607 | 367.732 | 368.188 |
| Q4_K_M | 128 | 10 | 520.229 | 562.161 | 566.518 |
| Q4_K_M | 512 | 5 | 1242.511 | 1397.819 | 1421.961 |
| Q8_0 | 32 | 5 | 323.689 | 330.972 | 332.190 |
| Q8_0 | 128 | 5 | 442.686 | 447.290 | 447.608 |
| Q8_0 | 512 | 5 | 1048.527 | 1057.037 | 1058.263 |

The small sample sizes require cautious interpretation, particularly for percentile estimates.

## 7. Limitations

1. Most groups contain only five measurements.
2. Q4_K_M at 128 tokens contains two launches, while other groups contain one.
3. Only one Apple M2 hardware platform was tested.
4. No GPU or accelerator comparison was performed.
5. RSS and CPU sampling at approximately 100 ms intervals may miss brief peaks.
6. No concurrent-load experiment was performed; results represent sequential requests.
7. Historical CSV runtime-version metadata is empty. The installed version was verified in a later audit.
8. The breakdown figure includes only the shortest and longest prompt groups.

## 8. Fresh-Terminal Reproduction Verification

The documented workflow was executed from a fresh Terminal session on the same Apple M2 machine.

| Quantization | Run ID | Measurements | Successful |
|---|---|---:|---:|
| Q4_K_M | `day15-0a111291` | 15 | 15 |
| Q8_0 | `day15-f74bec46` | 15 | 15 |

Both runs contained five measurements at each prompt length: 32, 128 and 512 tokens. Both CSV audits passed with no failed rows.

Output files:

- `~/InferBench/results/reproduced_q4.csv`
- `~/InferBench/results/reproduced_q8.csv`

The historical dataset was not overwritten. Its SHA256 remained:

`08dad98a848b991e4dc8301533309e968c9581a0771c7321c590ae8dc5e5e10d`

Both server processes were stopped after testing and port 8081 was confirmed free.

The reproduction verifies successful execution in the tested environment; it does not establish identical performance across runs or hardware.

## 9. Technical Deliverables and Git Record

Technical artifacts remain in `~/InferBench`:

- `EVALUATION.md`
- `src/run_sweep.py`
- `src/measure_inference.py`
- `src/plot_study2_breakdown.py`
- `results/study2_breakdown.png`
- Historical and reproduction CSV data.

Final technical repository commit:

- Commit: `75665a6`
- Message: `Finalize Day 16 S1 evaluation findings`
- Branch: `main`
- Push: successful; local and remote synchronization verified as `0 0`.

No separate historical experiment log files were available in the repository during the evaluation.

## 10. Research Interpretation and Follow-up

The experiment demonstrates a workload-dependent trade-off between measured throughput, decode latency, TTFT and memory usage for the two quantization configurations.

The next research step should investigate the robustness of these observations through more balanced repeated runs and additional workload conditions. Concurrent-load behavior remains untested and should not be inferred from the current sequential measurements.

## 11. Repository Separation

- `~/InferBench`: actual code, profiling scripts, benchmark CSV results, figures and technical evaluation.
- `~/eth-ssrf-2027-preparation`: research notes, paper connections, analysis, interpretation and figure plans.

This research record belongs in the ETH preparation repository. The benchmark implementation and raw technical artifacts remain in InferBench.

**Day 16 S1 status:** Technical evaluation, reproduction verification and GitHub publication completed. The report is seven pages rather than the roadmap's 1–2-page target; this deviation was consciously retained.
