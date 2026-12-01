# Day 7 — S1: Resolution and Batch Sweeps

Date: 1 December 2026

## Project
TransitNexus — technical experiments conducted in the transitnexus-sih repository.

## Objective
Study the effect of input resolution and batch size on inference latency,
throughput, and memory consumption.

## Benchmark Configuration
- Runtime: ONNX Runtime 1.30.0
- Execution provider: CPUExecutionProvider
- Precision: FP32
- Warm-up iterations: 20
- Timed iterations: 200
- Resolution sweep: 320, 480, 640, 960
- Batch sweep: 1, 2, 4, 8 at resolution 640

## Key Findings
- Higher input resolution increased inference latency.
- Resolution 320 achieved approximately 100.20 FPS.
- Resolution 640 achieved approximately 29.48 FPS.
- Resolution 960 achieved approximately 12.92 FPS.
- Larger batch sizes did not improve throughput consistently on the tested CPU.
- Batch size 1 is a promising candidate for the real-time, one-camera-per-bus workload.

## Important Limitations
- Measurements represent inference-only timing, not complete application FPS.
- INT8 accuracy equivalence was not validated.
- FP16 conversion failed ONNX validation.
- RSS measurements represent Python process memory.

## Source Repository
https://github.com/ajeetsherkar/transitnexus-sih

Source commit:
e4b5c4905ea8175599cf3f8f577d8c84f3f50bdf

## Supporting Evidence
- sweep_res_batch.csv
- day7_s1_failure_notes.md
