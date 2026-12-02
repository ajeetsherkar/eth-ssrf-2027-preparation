# Day 9 S1 — Stage-wise Profiling: Research Analysis

## 1. Objective

Identify the dominant performance bottleneck in the TransitNexus video-processing pipeline through per-stage timing and function-level profiling.

The experiment measures frame decoding, preprocessing, model inference, NMS, ByteTrack tracking, and event creation.

## 2. Experimental setup

- Input video: `mumbra_bhiwandi_01.mp4`
- Resolution: 1280x720
- Video frame rate: 30 FPS
- Detector image size: 480
- Warm-up frames: 20
- Timed frames: 200
- Models: Two YOLO models
- Measurement unit: milliseconds per video frame

The technical implementation and raw benchmark artifacts are maintained separately in `~/transitnexus-sih`.

## 3. Stage-wise profiling results

| Pipeline stage | Mean (ms/frame) | P95 (ms/frame) | Share |
|---|---:|---:|---:|
| Frame decode | 0.7524 | 1.4783 | 1.75% |
| Preprocessing | 1.0959 | 1.3298 | 2.55% |
| Inference | 40.3622 | 44.0886 | 93.93% |
| NMS | 0.3636 | 0.4766 | 0.85% |
| ByteTrack | 0.3931 | 0.5077 | 0.91% |
| Event creation | 0.0040 | 0.0060 | 0.01% |

Total measured stage mean: **42.9712 ms/frame**.

Each stage contains 200 timed samples.

## 4. Bottleneck interpretation

Model inference is the dominant measured bottleneck, accounting for approximately 93.93% of total stage time, with a mean of 40.3622 ms per frame.

The remaining stages collectively contribute only a small fraction of the measured time. Therefore, inference optimization is the primary candidate for further performance investigation.

Any optimization should also evaluate detection quality and accuracy-latency trade-offs.

## 5. cProfile cross-check

The pipeline was also executed under cProfile.

Key observations:

- Inference method calls: 440
- Cumulative inference time: 8.836 seconds
- Approximate cumulative time per model call: 20.08 ms
- Two model calls are made per video frame.

The function-level profile supports the stage-timer finding that model inference dominates execution time.

The cProfile run introduces instrumentation overhead. Therefore, its measurements are used as a function-level cross-check, not as the baseline latency result.

## 6. Comparison with Day 4

### Day 4 baseline

- Framework: PyTorch CPU FP32
- Input size: 640x640
- Batch size: 1
- Models: One pothole detection model
- Measurements: 200
- Mean latency: 47.044 ms
- Median latency: 46.693 ms
- P95 latency: 49.157 ms

Day 4 measured an already-decoded BGR frame through preprocessing, inference, and NMS. It excluded video decoding, model loading, and warm-up.

### Interpretation

Day 9 uses two YOLO models at image size 480 and includes video decoding and event creation in its per-frame measurements.

The model count, input size, and measurement scope differ between the two experiments. Consequently, their total latency values are not directly comparable.

No speedup or regression claim should be made from this comparison. The useful connection is that Day 9 provides a more detailed breakdown of where pipeline time is spent, while Day 4 provides an earlier single-model latency baseline.

## 7. Research figure plan

**Figure:** Stage-wise pipeline latency breakdown.

- Chart type: Horizontal stacked bar.
- Metric: Mean latency in milliseconds per frame.
- Segments: Decode, preprocessing, inference, NMS, ByteTrack, and event creation.
- Main visual message: Inference accounts for approximately 93.93% of measured stage time.
- Supporting evidence: P95 values and stage shares are available in the benchmark CSV.

The generated figure remains in the technical repository:

`~/transitnexus-sih/benchmark/figures/stage_breakdown.png`

The underlying measurements remain in:

`~/transitnexus-sih/benchmark/results/stage_breakdown.csv`

## 8. Conclusion

Day 9 S1 identifies model inference as the dominant TransitNexus pipeline bottleneck, contributing approximately 93.93% of the measured stage time at 40.3622 ms per frame. The cProfile cross-check supports this finding. Further work should prioritize inference optimization while preserving detection quality and evaluating accuracy-latency trade-offs.

---

**Repository separation**

- Technical implementation, profiling scripts, CSV results, and figures: `~/transitnexus-sih`
- Research interpretation, Day 4 comparison, and figure plan: `~/eth-ssrf-2027-preparation`
