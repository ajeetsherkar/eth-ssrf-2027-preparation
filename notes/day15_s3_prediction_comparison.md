# Day 15 S3 (A) — Prefill and Decode Prediction Comparison

## Experiment

Study 2 measured Qwen2.5-0.5B-Instruct using Q4_K_M and Q8_0
quantization on an Apple M2 MacBook Air with 8 GB unified memory.

This session examined the split between prompt prefill time and
generation (decode) time.

## Working Predictions and Observations

| Working prediction | Observation | Assessment |
|---|---|---|
| Q4 at 512 prompt tokens would have TTFT around 250 ms | Mean client TTFT was 985.538 ms | Not supported |
| Q4 decode latency would be around 9.5 ms/token | Mean at 512 tokens was 9.648 ms/token | Close |
| Q8 decode latency at 32 tokens would be around 10 ms/token | Mean was 9.156 ms/token | Close |
| Longer prompts would increase prefill time | Q4 increased from 112.891 to 983.918 ms; Q8 increased from 40.040 to 715.816 ms | Supported |
| Larger Q8 weights might increase memory traffic | RSS was lower for Q8 in these measurements; memory traffic was not directly measured | Not established |

These are the working predictions used during this session. A separate
original Day 14 prediction document was not found in the inspected paths.

## Main Findings

1. Prompt length strongly affected prefill time for both quantizations.
2. Decode time changed less than prefill time as prompt length increased.
3. At 512 prompt tokens, prefill represented 76.69% of combined
   server time for Q4_K_M and 68.41% for Q8_0.
4. Q4_K_M showed higher measured generation throughput than Q8_0
   across the collected prompt-length groups.
5. Q8_0 showed lower measured peak RSS in these runs, but RSS is not
   a measurement of memory bandwidth or memory traffic.

## Limitations

- Results describe one machine and one experimental setup.
- Q4's 128-token group includes measurements from a second launch,
  while Q8 groups came from one launch.
- The experiment did not directly measure memory bandwidth or traffic.
- These observations should not be generalized to all models,
  hardware, workloads, or quantization methods.

## Supporting Benchmark Artifacts

Benchmark repository: `~/InferBench`

- `results/study2.csv`
- `results/study2_breakdown.csv`
- `results/study2_breakdown.png`
- `src/plot_study2_breakdown.py`
- `results/study2_observations.md`

Research record: Day 15 S3, option A.
