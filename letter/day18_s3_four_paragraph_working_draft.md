# ETH SSRF 2027 — Research Motivation Letter

*Day 18 — S3: Four-paragraph working version*

## Paragraph 1 — Question

While working on TransitNexus, I realised that achieving accurate predictions was only one part of building a reliable machine-learning system. I began examining how inference latency, execution conditions and performance variability affect system reliability. During benchmarking, I observed that a configuration producing promising results in one measurement might not deliver equally consistent performance across independent runs. This raised questions beyond implementation and motivated me to investigate why these variations occur. I want to understand how controlled experiments and statistical analysis can distinguish genuine performance improvements from measurement noise.

## Paragraph 2 — Evidence

I developed and evaluated a pothole-detection pipeline using YOLOv8, OpenCV and ByteTrack, and benchmarked it on an Apple M2 with an 8-core CPU and 8 GB unified memory. I compared PyTorch and ONNX Runtime across three input resolutions, measured latency distributions and investigated CPU-thread scaling and pipeline bottlenecks. ONNX Runtime FP32 at 320 × 320 recorded a model-only p50 latency of 9.717 ms. In a separate pipeline profile, inference accounted for 93.93% of mean measured latency. I also observed variation across independent process launches. The runtime comparison was not perfectly matched, and validation had potential source overlap.

## Paragraph 3 — Fit

These experiences have drawn me towards the intersection of machine learning and computer systems, particularly reliable inference performance. I was particularly interested in *Tuning Unstable and Noisy Cloud Applications* (TUNA, EuroSys 2025), which examines how measurement noise and performance variability can mislead software tuning and configuration selection. This paper connected my benchmarking observations with the problem of identifying unstable configurations and accounting for measurement noise. It reinforced my interest in evaluating inference configurations through both latency and performance stability rather than relying on a single promising measurement.

## Paragraph 4 — Learning goal

I want to learn to design controlled experiments, analyse performance distributions and evaluate inference configurations statistically. I am interested in investigating how inference configurations affect latency distributions and performance stability across independent executions while preserving model quality. I would like to understand within-run and between-run variation, interpret tail latency with limited measurements, and examine measurable system conditions associated with performance changes. My experience with Python-based benchmarking, inference profiling and model evaluation has given me a practical foundation for contributing to a research project while learning from the host research group. I am available full-time from 2 July to 27 August 2027.
