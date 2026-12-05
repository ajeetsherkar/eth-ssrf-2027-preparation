# Day 15 — Session S1: Study 2 Research Record

**Date:** 5 December 2026  
**Session:** Day 15, S1 — Run the Study 2 sweep  
**Status:** Completed  
**Experiment repository:** `~/InferBench`

## 1. Objective

Compare CPU-based local LLM inference performance across two
quantization formats, Q4_K_M and Q8_0, at prompt lengths of
32, 128 and 512 tokens.

The experiment records:
- Time to first token (TTFT)
- Decode latency per token
- Generation throughput (tokens/second)
- Peak resident memory (RSS)
- Environment and server metadata

## 2. Experimental setup

- Hardware: Apple MacBook Air, Apple M2
- System memory: 8 GB unified memory
- Inference: CPU configuration, 4 threads
- Context size: 1024
- GPU layers: 0
- Model family: Qwen 2.5 0.5B Instruct
- Quantizations: Q4_K_M and Q8_0
- Prompt lengths: 32, 128 and 512 tokens

## 3. Dataset

The consolidated Study 2 dataset contains 35 successful
measurements:

| Quantization | 32 tokens | 128 tokens | 512 tokens | Total |
|---|---:|---:|---:|---:|
| Q4_K_M | 5 | 10 | 5 | 20 |
| Q8_0 | 5 | 5 | 5 | 15 |
| Total | 10 | 15 | 10 | 35 |

The Q4 128-token configuration includes five measurements
from a second launch. The Q8 main sweep was conducted in
one launch.

An additional Q8 pilot measurement was retained separately
and excluded from the consolidated main-study dataset.

## 4. Main findings

### Q4_K_M

| Prompt length | Mean TTFT (ms) | Mean decode latency (ms/token) | Mean throughput (tokens/s) |
|---|---:|---:|---:|
| 32 | 114.092 | 8.066 | 123.976 |
| 128 | 267.320 | 8.380 | 119.342 |
| 512 | 985.538 | 9.648 | 103.651 |

### Q8_0

| Prompt length | Mean TTFT (ms) | Mean decode latency (ms/token) | Mean throughput (tokens/s) |
|---|---:|---:|---:|
| 32 | 41.257 | 9.156 | 109.224 |
| 128 | 154.537 | 9.338 | 107.095 |
| 512 | 717.376 | 10.661 | 93.815 |

### Memory observations

Mean measured peak RSS:

| Prompt length | Q4_K_M (MB) | Q8_0 (MB) |
|---|---:|---:|
| 32 | 589.291 | 535.278 |
| 128 | 610.792 | 546.200 |
| 512 | 627.797 | 579.409 |

## 5. Interpretation

Increasing prompt length increased TTFT and reduced generation
throughput for both quantization formats.

Q4_K_M achieved lower decode latency and higher generation
throughput across all three prompt lengths.

Q8_0 showed lower measured peak RSS and lower average TTFT
in the collected measurements.

These observations apply to this specific hardware, model,
runtime and experimental configuration. They should not be
treated as universal rankings of quantization formats.

## 6. Experimental limitations

- The Q4 128-token group contains measurements from two launches.
- Q8 measurements come from one main-sweep launch.
- Run-to-run variation was therefore not measured equally
  across both quantization formats.
- The Q8 pilot is exploratory and excluded from the main
  dataset.
- Results are specific to the tested Apple M2 system and
  software environment.

## 7. Experiment artifacts

The actual experiment artifacts remain in the InferBench
repository:

- `results/study2.csv`
- `results/study2_observations.md`
- `results/study2_q8_pilot.csv`
- `results/study2_q8_remaining.csv`
- `results/study2_sweep_raw.csv`
- `results/study2_sweep_run02.csv`
- `src/run_sweep.py`

InferBench GitHub commit:
`af4245f` — Complete Day 15 S1 Study 2 quantization sweep

Repository:
https://github.com/ajeetsherkar/InferBench

## 8. Session outcome

Day 15 S1 was completed. The consolidated dataset passed
the final automated audit, the observation note was saved,
and the experiment artifacts were committed and pushed
to InferBench.

This document records the research context and findings.
It does not duplicate the experiment code or raw datasets.

## 9. Repository separation

- InferBench: actual code, profiling scripts, CSV results
  and experimental figures.
- eth-ssrf-2027-preparation: research notes, paper
  connections, experiment interpretation and figure plans.
