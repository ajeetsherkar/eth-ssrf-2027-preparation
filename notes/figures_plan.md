# Day 9 S5 — Research Report Figure Plan

## F1 — Latency Percentiles per Configuration

**Purpose:** Compare inference latency across input resolutions.

- X-axis: Input resolution (pixels)
- Y-axis: Inference latency (ms)
- Series: p50, p95, p99
- Data files:
  - `benchmark/results/day7_resolution/imgsz_320/20261201_222340_meta.json`
  - `benchmark/results/day7_resolution/imgsz_480/20261201_222345_meta.json`
  - `benchmark/results/day7_resolution/imgsz_640/20261201_222352_meta.json`
  - `benchmark/results/day7_resolution/imgsz_960/20261201_222410_meta.json`
- Generating script: `benchmark/plot_latency_percentiles.py` (planned)
- Measurement scope: Preprocessed input to ONNX inference.
- Controlled variable: Input resolution (320, 480, 640, 960 pixels).

## F2 — Speed-up with Confidence Intervals

**Purpose:** Compare ONNX INT8 end-to-end performance against the FP32 baseline.

- X-axis: Precision configuration (FP32 baseline, INT8 optimized)
- Y-axis: Speed-up relative to FP32 (×)
- Error bars: 95% bootstrap confidence interval for the speed-up ratio: median(FP32 latency) / median(INT8 latency).
- Data files:
  - FP32: `benchmark/results/precision/fp32/end_to_end/day6_s1_fp32_end_to_end/20261201_152512_latency.csv`
  - INT8: `benchmark/results/precision/int8/end_to_end/day6_s1_int8_end_to_end/20261201_152610_latency.csv`
- Generating script: `benchmark/plot_speedup_ci.py` (planned)
- Method: Independently resample the FP32 and INT8 latency measurements and calculate the ratio of medians for each bootstrap iteration.
- Sample size: 200 measurements per configuration.
- Observed median speed-up: approximately 2.78×.
- Note: Matching iteration numbers do not establish paired measurements. Do not use a paired bootstrap without evidence of pairing.

## F3 — Stage Breakdown

**Purpose:** Show the contribution of individual pipeline stages to measured latency.

- X-axis: Mean time per video frame (ms)
- Y-axis: Pipeline stages (represented as segments in one horizontal stacked bar).
- Data file: `benchmark/results/stage_breakdown.csv`
- Generating script: `benchmark/plot_stage_breakdown.py` (existing)
- Existing output: `benchmark/figures/stage_breakdown.png`
- Measured stage means:
  - Decode: 0.7524 ms
  - Preprocessing: 1.0959 ms
  - Inference: 40.3622 ms
  - NMS: 0.3636 ms
  - ByteTrack: 0.3931 ms
  - Event creation: 0.0040 ms
- Note: This is the earlier stage-profile experiment. Do not mix its values with the separate Day 9 S3 py-spy run.

## F4 — Accuracy vs Latency

**Purpose:** Show the accuracy–latency trade-off across precision configurations.

- Intended X-axis: End-to-end latency (ms)
- Intended Y-axis: mAP@50 (%)
- Required configurations: Matched FP32 and INT8 evaluation results.
- Current accuracy reference: PyTorch validation baseline, mAP@50 = 0.7488 and mAP@50–95 = 0.3676.
- Latency source: `benchmark/results/precision_table.csv`
- Matched accuracy-and-latency data file: Not currently available.
- Generating script: Not yet applicable.
- Data gap: The existing accuracy baseline is from PyTorch validation at image size 416 on MPS. The FP32 and INT8 latency results are ONNX Runtime CPU measurements at image size 640. Equivalent FP32 and INT8 detection evaluations have not been established.
- Decision: Do not generate this figure or imply a direct accuracy-versus-latency comparison until matched accuracy evaluations are available.

## F5 — Thread Scaling

**Purpose:** Show how inference latency changes with ONNX Runtime intra-op thread count.

- X-axis: Intra-op CPU threads (threads)
- Y-axis: Inference latency (ms)
- Series: p50, p95, p99
- Data file: `benchmark/results/day8_s1/thread_sweep.csv`
- Generating script: `benchmark/plot_thread_scaling.py` (planned)
- Fixed configuration: inter-op threads = 1, FP32, input size 640, batch size 1, 20 warm-up iterations, 200 timed iterations.
- Tested intra-op thread counts: 1, 2, 4, 8.
- Observed p50 latencies:
  - 1 thread: 110.36 ms
  - 2 threads: 59.56 ms
  - 4 threads: 33.24 ms
  - 8 threads: 34.25 ms
- Note: Four threads produced the lowest observed p50 in this experiment; this is not a universal optimal-thread-count claim.

---

## S5 Scope

This document records figure planning only. Figure generation is not part of this session. F4 remains blocked until comparable accuracy and latency measurements are available.
