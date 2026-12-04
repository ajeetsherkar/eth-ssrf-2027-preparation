# Benchmarking CPU Inference for TransitNexus Pothole Detection

**Author:** Ajeet Sherkar  
**Date:** 4 December 2026

## Abstract

This study evaluates CPU inference behaviour for the TransitNexus pothole detector using PyTorch and ONNX Runtime on an Apple M2 machine with an 8-core CPU and 8 GB RAM. It examines model-only latency, detection accuracy across three input resolutions, a separate two-model pipeline profile, and ONNX Runtime thread scaling. In two separate model-only launch comparisons at 640 × 640, the PyTorch-to-ONNX median-latency ratios were 1.2878× (95% within-launch bootstrap confidence interval: 1.2759–1.2987) and 1.2858× (1.2711–1.2939). These comparisons are distinct from the final FP32 resolution sweep, where ONNX Runtime recorded lower median latency than PyTorch at 320 × 320 (1.61×), 480 × 480 (1.58×), and 640 × 640 (1.54×). At each resolution, recorded mAP@50 and mAP@50–95 values were identical between runtimes on the 260-image validation split. Each runtime/resolution configuration in this sweep had one recorded run with 200 timed observations; these are within-run observations, not independent launches. PyTorch received a preprocessed FP32 tensor, while ONNX Runtime received its NumPy representation, so the comparisons are descriptive rather than fully controlled runtime-only estimates. A separate pipeline experiment found that inference accounted for approximately 93.9% of mean total latency. Four intra-op threads produced the lowest observed median in the tested thread sweep. INT8 validation failed and cannot be considered a successful accuracy-preserving optimisation. Findings are limited to the tested dataset, hardware, software and measurement protocols.

## 1. Introduction

Road-surface hazards such as potholes can create safety risks and require timely reporting. TransitNexus is a road-hazard detection system that uses computer vision to identify potholes and consolidate reports into actionable incidents. However, deploying object-detection models on resource-constrained edge devices introduces a practical question: how does the choice of inference runtime and model configuration affect detection performance and computational latency?

This study investigates the CPU inference behaviour of the TransitNexus pothole-detection model, focusing on PyTorch and ONNX Runtime, FP32 and INT8 precision, and different input resolutions. The central question is how these configurations affect inference latency and detection accuracy. The work uses a fixed evaluation dataset and a fixed local CPU environment. It records latency distributions rather than relying only on average execution time, and treats measurement variability and experimental limitations explicitly. The study evaluates three hypotheses from the original benchmark plan: H1, that ONNX Runtime CPU would achieve lower median latency than PyTorch CPU; H2, that INT8 would cause a larger mAP@50 reduction than FP16 relative to FP32 where supported; and H3, that preprocessing would account for a measurable share of end-to-end latency. FP16 was planned but was not evaluated; the available records do not establish why it was not run. These hypotheses are evaluated in Section 5.5. The study aims to provide an evidence-based comparison for this deployment setting, rather than claiming universal runtime superiority or generalisation to all edge hardware.

## 2. Set-up

### Hardware and operating environment

The experiments were conducted in the following hardware and operating environment:

| Component | Specification |
|---|---|
| CPU | Apple M2, 8-core CPU (4 performance + 4 efficiency cores) |
| RAM | 8 GB |
| Operating system | macOS 26.5.2 (ARM64) |
| Python | 3.11.13 |

### Software environment

The benchmark environment recorded the following library versions:

| Component | Version |
|---|---:|
| Python | 3.11.13 |
| PyTorch | 2.14.0 |
| ONNX Runtime | 1.30.0 |
| Ultralytics | 8.4.142 |
| OpenCV | 5.0.0.93 |
| NumPy | 2.4.6 |
| Pandas | 3.0.5 |
| psutil | 7.2.2 |

ONNX Runtime used the CPUExecutionProvider. PyTorch and ONNX Runtime FP32 configurations were evaluated on CPU.

### Model and dataset

The evaluated model is the TransitNexus pothole object detector, fine-tuned from the pretrained YOLOv8n model on the Multi-Weather Pothole Detection (MWPD) dataset. The PyTorch checkpoint path recorded by the Day 10 benchmark was:

`models/pothole/best.pt`

Its recorded SHA-256 was:

`4a1eba894263fea7874eb4ea9e4dd3887bcb4e8d2bed83ccaa098f5d3e35608f`

The corresponding ONNX FP32 model was:

`models/pothole/day7_dynamic_export/best.onnx`

The ONNX INT8 model was:

`models/pothole/best_int8.onnx`

The ONNX FP32 model SHA-256 is `da91105f75e3f99d0c59f68cf7c8c0495630c125fa9b63e9a54d014deb725113`. The ONNX INT8 model SHA-256 is `d547402b34c0a3787fd9e51a40b3204fe14edbedc835447abdc9e98f314e5586`.

The dataset records used in the study comprise 2,730 training images, 260 validation images and 97 test images. The final benchmark sweep (labelled Day 10 in repository records) used the 260-image validation split, containing 573 ground-truth instances. The validation evaluation covered input resolutions of 320 × 320, 480 × 480 and 640 × 640. A filename-based dataset audit flagged potential source overlap with the training split for 89 validation images and 48 test images. The 89 flagged validation images are directly relevant because the reported mAP values were evaluated on that validation split. This indicates potential source dependence; it does not establish that the images are identical or prove data leakage.

### Metrics and measurement scope

Detection quality was evaluated using precision, recall, mAP@50 and mAP@50–95. These metrics describe detection correctness and localisation at the specified evaluation thresholds.

Latency was recorded in milliseconds. The final benchmark sweep (labelled Day 10 in repository records) measures model-only latency from a preprocessed FP32 input to raw model predictions. Image preprocessing, video decoding and model loading are excluded. PyTorch inference receives a preprocessed FP32 tensor, whereas ONNX Runtime receives a NumPy array converted from that tensor. Both use the same preprocessed frame values, but the input representations differ. The benchmark records 20 warm-up calls followed by 200 timed observations for each configuration.

This model-only scope must not be confused with end-to-end application latency. End-to-end measurements include additional processing stages; their scope and runtime-specific conversions must be stated separately when those measurements are discussed. FPS values calculated as 1,000 divided by p50 latency are latency-derived equivalents, not measured video-stream throughput.

## 3. Method

### Experimental configurations

The Day 10 accuracy-latency sweep evaluated the following configurations:

| Runtime | Precision | Input resolution | Batch size |
|---|---|---:|---:|
| PyTorch | FP32 | 320 × 320 | 1 |
| PyTorch | FP32 | 480 × 480 | 1 |
| PyTorch | FP32 | 640 × 640 | 1 |
| ONNX Runtime | FP32 | 320 × 320 | 1 |
| ONNX Runtime | FP32 | 480 × 480 | 1 |
| ONNX Runtime | FP32 | 640 × 640 | 1 |
| ONNX Runtime | INT8 | 640 × 640 | 1 |

The benchmark decoded eight frames from the fixed input video `data/benchmark/bench_clip_fixed.mp4`. These eight preloaded frames were reused cyclically by the benchmark harness during 20 warm-up calls and 200 timed calls per configuration. Thus, eight is the number of input frames, not the number of latency observations. Each timed call processed one frame at batch size 1.

### Accuracy evaluation

The Day 10 accuracy-latency results file records precision, recall, mAP@50 and mAP@50–95 for seven configurations on a 260-image validation split containing 573 ground-truth instances. Six configurations use FP32: PyTorch and ONNX Runtime at 320 × 320, 480 × 480 and 640 × 640. The seventh uses ONNX Runtime INT8 at 640 × 640. The recorded FP32 mAP@50 and mAP@50–95 values match across the two runtimes at each resolution. Precision and recall differ slightly in the final reported decimal places.

The available Day 10 commit contains the results CSV, latency benchmark script and latency metadata, but no corresponding accuracy-evaluation script or metadata specifying the exact validation invocation, confidence threshold, IoU threshold or post-processing settings. The accuracy values are therefore reported as recorded experimental results; their complete evaluation procedure cannot be independently reconstructed from the available artifacts. The INT8 record reports zero for all four accuracy metrics and marks the accuracy check as failed. Its latency is retained as a measurement record only, not as evidence of a successful accuracy-preserving optimisation.

### Latency measurement and statistical treatment

For each final benchmark sweep configuration, the latency summary reports the median (p50), 95th percentile (p95) and 99th percentile (p99) from 200 timed observations. The p50 represents the median observation, while p95 and p99 describe progressively higher latency percentiles. The p99 estimate should be interpreted cautiously because it is based on only 200 observations from one recorded run, not independent launches. The raw CSV files retain the individual latency observations.

The 200 timed observations belong to a single recorded run for each configuration in the final benchmark sweep. They are repeated observations within a run, not 200 independent process launches. The Day 10 data therefore support within-run descriptive summaries, but do not by themselves establish between-launch variability or a run-level confidence interval.

Where a speed-up ratio is reported, it is calculated descriptively as the PyTorch FP32 p50 latency divided by the ONNX Runtime FP32 p50 latency at the same input resolution. Because the recorded comparisons were not perfectly matched in every implementation detail, this ratio must not be interpreted as a causal estimate of runtime-only speed-up.

### Controls, variability and reproducibility

The study records the hardware, operating system, software versions, model paths, model hashes, input resolution, batch size, warm-up count, timed-observation count and timing scope in benchmark metadata. These records support traceability and help identify differences between configurations.

Repeated observations within a process and measurements across separate launches are treated as different sources of variation. Results from different runtimes, precision modes, thread settings or timing scopes must not be pooled as though they came from one identical protocol.

The treatment of measurement variability is informed by TUNA (Tuning Unstable and Noisy Cloud Applications, EuroSys 2025), which motivates evaluating performance consistency alongside execution speed. The Day 10 raw CSV files retain all 200 recorded latency observations per configuration. No explicit noise-filtering or outlier-removal procedure is documented. However, the Day 10 sweep contains only one recorded process launch per configuration. It therefore does not implement TUNA's multi-fidelity sampling, unstable-configuration detection, or noise-modelling pipeline, and cannot establish between-launch variability. Coefficient of variation, system-level CPU and memory monitoring, and independent-launch confidence intervals are not available for this experiment. Although p99 values are reported in Table 1 and discussed in Section 4.1, they are interpreted cautiously because each configuration has only 200 within-run observations from one recorded launch.

### Provenance note

The Day 10 run metadata consistently records code revision `2e2eb8f3980700367f532eb3951c769b82d3855f`. A separate environment snapshot records revision `13cec2553773d297f0f8b2c6f84666ce282ebdbe`. These are distinct repository revisions and are reported separately; the environment snapshot identifier is not treated as the Day 10 benchmark code revision. The current TransitNexus repository revision at the time of this report is `d06c8fc2ae8e1f6d69515be4a44f19b2cce46f47`.

## 4. Results

### 4.1 Final benchmark sweep: accuracy and model-only latency

Table 1 summarises the Day 10 accuracy–latency sweep. Latency values are from 200 timed observations in one recorded run per configuration. The p99 values are retained from the individual run metadata. The FPS-equivalent column is calculated as 1,000 divided by p50 latency; it is not measured video-stream throughput.

| Runtime | Precision | Input | p50 (ms) | p95 (ms) | p99 (ms) | FPS-equivalent | mAP@50 | mAP@50–95 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| PyTorch | FP32 | 320 | 15.604 | 16.349 | 17.839 | 64.08 | 0.759396 | 0.374180 |
| ONNX Runtime | FP32 | 320 | 9.717 | 9.796 | 10.098 | 102.91 | 0.759396 | 0.374180 |
| PyTorch | FP32 | 480 | 31.574 | 36.709 | 37.857 | 31.67 | 0.750479 | 0.363947 |
| ONNX Runtime | FP32 | 480 | 19.968 | 29.084 | 32.668 | 50.08 | 0.750479 | 0.363947 |
| PyTorch | FP32 | 640 | 53.009 | 73.594 | 104.589 | 18.86 | 0.701279 | 0.310337 |
| ONNX Runtime | FP32 | 640 | 34.441 | 53.534 | 65.450 | 29.04 | 0.701279 | 0.310337 |
| ONNX Runtime | INT8 | 640 | 14.014 | 21.590 | 26.689 | 71.36 | Failed validation | Failed validation |

*Table 1. Day 10 recorded accuracy and model-only latency results. Accuracy metrics were evaluated on 260 validation images containing 573 ground-truth instances. Latency was measured from preprocessed input to raw model predictions, excluding preprocessing, video decoding and model loading. Each latency configuration has n=200 observations from one run. INT8 recorded zero for all four reported detection metrics and failed validation; its latency is shown only as a measurement record.*

For the three FP32 resolutions, ONNX Runtime recorded lower p50 latency than PyTorch. The descriptive PyTorch-to-ONNX p50 ratios were approximately 1.61× at 320 × 320, 1.58× at 480 × 480 and 1.54× at 640 × 640. The recorded mAP@50 and mAP@50–95 values matched between the two runtimes at each corresponding resolution. These observations describe the tested configurations; they do not isolate the runtime as the sole cause of the latency differences.

The p99 values should be interpreted cautiously. With 200 observations, the upper percentile is informed by very few tail observations and does not establish stable tail latency across independent runs. Similarly, the FPS-equivalent values are arithmetic transformations of p50 latency, not measured application throughput.

### 4.2 Latency percentiles across recorded launches

Figure 1 compares latency percentiles for the displayed PyTorch and ONNX Runtime launches. The earlier F1/F2 model-only comparisons used 640 × 640 input, FP32 precision, batch size 1, 20 warm-up iterations and 200 timed iterations per launch. The observed p50 values were 45.3142 ms and 44.9209 ms for PyTorch, and 35.1867 ms and 34.9349 ms for ONNX Runtime.

![](../../transitnexus-sih/figures/F1_latency_percentiles_final_v2.png)

*Figure 1. Recorded p50, p95 and p99 latency distributions across the displayed launches. Error bars are within-launch bootstrap intervals, not between-launch confidence intervals. Launch counts are unequal, including only one PyTorch end-to-end launch.*

The observed model-only p50 values were lower for ONNX Runtime in the displayed launches. However, the p95 and p99 ordering is not uniformly better for ONNX Runtime. The within-launch bootstrap intervals describe measurement-level uncertainty within each recorded launch; they do not establish reproducibility across independent process launches.

### 4.3 Descriptive median-latency ratios

Figure 2 reports PyTorch-to-ONNX Runtime median-latency ratios for the displayed model-only and end-to-end comparisons. The four observed ratios ranged from 1.2858× to 1.3185×: 1.2878× and 1.2858× for the two model-only comparisons, and 1.2940× and 1.3185× for the two end-to-end comparisons. These earlier launch comparisons are distinct from the final three-resolution sweep ratios of 1.61×, 1.58× and 1.54×. The 95% bootstrap intervals were calculated by independently resampling observations within each launch.

![](../../transitnexus-sih/figures/F2_speedup_bootstrap_final_v2.png)

*Figure 2. PyTorch median latency divided by ONNX Runtime median latency. Intervals represent within-launch measurement uncertainty.*

These ratios are descriptive comparisons, not causal estimates of runtime-only speed-up. Input representation, thread settings and code revisions were not fully matched. The end-to-end comparison also reuses one PyTorch launch for both ONNX Runtime launches. The intervals therefore should not be interpreted as between-launch uncertainty.

### 4.4 Pipeline stage breakdown

Figure 3 shows mean stage contributions in an earlier two-model YOLO pipeline experiment using a 1280 × 720, 30 FPS source video and detector image size 480. The retained experiment summary records 20 warm-up frames and 200 timed frames. It identifies two YOLO models but does not specify their filenames, runtime or thread settings; those details cannot be established from the available stage summary. Mean total latency was 42.9712 ms per frame. Inference contributed 40.3622 ms, or approximately 93.93% of the measured total. The remaining stages were decode (0.7524 ms), preprocessing (1.0959 ms), NMS (0.3636 ms), ByteTrack (0.3931 ms) and event creation (0.0040 ms).

![](../../transitnexus-sih/figures/F3_stage_breakdown_final_v2.png)

*Figure 3. Mean latency contribution by stage in the measured two-model pipeline. There were 200 observations per stage.*

These pipeline figures are arithmetic means across stage observations, whereas the model-only comparisons elsewhere in the report use median latency (p50). Inference was the dominant measured stage in this particular pipeline configuration. This result identifies where latency was concentrated in that experiment; it should not be directly compared with the Day 10 single-model model-only measurements because the systems and timing scopes differ.

### 4.5 Accuracy versus latency

Figure 4 plots validated FP32 mAP@50–95 against median latency for the three tested input resolutions. It uses the 260-image validation split containing 573 ground-truth instances. At each resolution, the recorded PyTorch and ONNX Runtime mAP@50–95 values match, while the recorded ONNX Runtime p50 latency is lower.

![](../../transitnexus-sih/figures/F4_accuracy_vs_latency_final_v2.png)

*Figure 4. Validated FP32 mAP@50–95 against median model-only latency. Latency uses 200 observations per configuration. INT8 is excluded because its validation failed.*

The recorded FP32 mAP@50–95 values were 0.374180 at 320, 0.363947 at 480 and 0.310337 at 640. These are results on the evaluated validation split, not evidence of accuracy equivalence across other datasets or deployment conditions. The available artifacts do not contain the accuracy-evaluation script or complete validation invocation details, so the full evaluation procedure cannot be independently reconstructed. INT8 is excluded because its recorded zero metrics were marked as a validation failure.

### 4.6 ONNX Runtime thread scaling

Figure 5 shows the ONNX Runtime intra-op thread sweep at input size 640, with FP32 precision, batch size 1 and inter-op threads set to 1. The observed p50 latencies were 110.3574 ms at one thread, 59.5609 ms at two threads, 33.2435 ms at four threads and 34.2533 ms at eight threads.

![](../../transitnexus-sih/figures/F5_thread_scaling_final_v2.png)

*Figure 5. Latency percentiles across the tested intra-op thread settings. Each setting has one run containing 200 timed observations. The dotted Amdahl curve is a fitted illustration, not measured performance.*

Four threads produced the lowest observed p50 in this experiment. Eight threads did not improve the observed p50 further, although its p95 was slightly lower than the four-thread result (39.1156 ms compared with 39.6404 ms). Each setting was measured in one run, so the result does not establish a universal optimum or a stable ranking across repeated runs.

## 5. Discussion

### 5.1 Runtime comparison and interpretation

Across the Day 10 FP32 sweep, ONNX Runtime recorded lower p50 model-only latency than PyTorch at all three tested resolutions. The corresponding FP32 mAP values also matched in the recorded validation results. The same broad pattern appears in the earlier F1 and F2 comparisons, where the four observed median-latency ratios ranged from 1.2858× to 1.3185×.

These results suggest that ONNX Runtime is a promising CPU inference option for the tested TransitNexus configuration. However, the experiments do not provide a fully controlled runtime-only comparison. Input representation, thread settings, code revisions, launch counts and some end-to-end timing details differ. The ratios should therefore be read as observed benchmark differences rather than as a causal estimate of the benefit of changing runtimes.

### 5.2 Accuracy and resolution

The recorded FP32 validation results show matching mAP@50 and mAP@50–95 values between PyTorch and ONNX Runtime at each tested resolution. The recorded mAP values decrease from 320 to 640 for the evaluated model and validation split. This is an observation about these configurations, not evidence that increasing input resolution generally reduces detection accuracy.

The INT8 result illustrates why latency cannot be considered in isolation. Although its recorded p50 latency was lower than the FP32 configurations at 640, all four recorded detection metrics were zero and the validation check failed. The cause has not been established. Calibration, conversion, output handling, preprocessing compatibility and validation configuration remain possible investigation areas, not confirmed explanations. INT8 therefore cannot be described as a successful accuracy-preserving optimisation.

### 5.3 Pipeline bottleneck and thread scaling

The separate pipeline profile found that inference accounted for approximately 93.9% of mean measured pipeline latency. Within that experiment, inference was consequently the largest measured contributor to total latency. Further optimisation of inference is a reasonable experimental priority, but the profile alone does not establish how much an application-level change would improve deployment performance.

The thread sweep found the lowest observed p50 at four intra-op threads. The small difference between four and eight threads, together with the single run per setting, does not support a universal thread-count recommendation. Independent repetitions are required before treating the observed ranking as reproducible.

### 5.4 Measurement variability and reproducibility

The benchmark records contain repeated timed observations within individual process launches. Such observations help describe the latency distribution of a run, but they are not equivalent to independent process launches. The bootstrap intervals in F1 and F2 quantify within-launch measurement uncertainty and do not resolve between-launch variability.

An earlier experiment recorded three ONNX Runtime launches with p50 values of 33.3308 ms, 33.4959 ms and 74.6789 ms. This small sample demonstrates that substantial differences can occur between launches under that experiment's conditions. It uses a different model and timing scope from the Day 10 sweep, so it cannot be used as a direct estimate of Day 10 PyTorch-versus-ONNX variability. The cause of the higher third-launch latency was not established.

### 5.5 Evaluation of the research hypotheses

**H1 – Runtime comparison: supported by the observed results, with qualification.** ONNX Runtime recorded lower p50 latency than PyTorch at all three Day 10 FP32 input resolutions. The earlier model-only launch comparisons also recorded PyTorch-to-ONNX median-latency ratios of 1.2878× and 1.2858×, with 95% within-launch bootstrap intervals of 1.2759–1.2987 and 1.2711–1.2939, respectively. However, differences in input representation, thread settings and other implementation details prevent a fully controlled runtime-only conclusion.

**H2 – Precision and accuracy: inconclusive, not rejected.** The hypothesis predicted a larger validation mAP@50 reduction for INT8 than for FP16 relative to FP32. The INT8 640 configuration failed validation and recorded zero detection metrics. No FP16 comparison was available in the evaluated sweep. Therefore, the relative INT8-versus-FP16 accuracy reduction cannot be measured, and this hypothesis cannot be classified as supported or disproved.

**H3 – Preprocessing contribution: supported by the separate pipeline profile.** Preprocessing contributed a mean 1.0959 ms out of 42.9712 ms total pipeline latency, approximately 2.55%. This is a measurable contribution in that particular two-model pipeline experiment, although it was much smaller than the inference contribution. The result should not be generalised to other pipeline configurations.

## 6. Limitations and Conclusion

### 6.1 Limitations

The findings should be interpreted in light of five principal limitations.

1. **Dataset independence and evaluation size.** The validation split contains 260 images and 573 ground-truth instances; the test split contains 97 images. A filename-derived audit flagged potential source overlap with training for 89 validation images and 48 test images. The 89 flagged validation images are particularly relevant because the reported mAP values were evaluated on that validation split. This raises an independence concern, but does not prove that the images are identical or establish that data leakage occurred.

2. **The runtime comparison is not fully controlled.** PyTorch and ONNX Runtime measurements differ in input representation, thread settings, code revisions and launch counts. Their end-to-end timing scopes also differ. ONNX Runtime end-to-end timing includes NumPy-to-Torch conversion of raw outputs before shared NMS; this conversion is excluded from model-only timing, which ends at raw ONNX predictions. The observed ratios are descriptive and do not isolate the runtime as the sole cause of the measured difference.

3. **Insufficient independent repetitions.** The 200 timed observations per configuration are within-run measurements. Day 10 has one recorded run per configuration, and each thread setting also has one run. These data do not establish run-to-run variability or strong reproducibility across independent executions.

4. **Limited hardware and deployment evidence.** The experiments were conducted on one Apple M2 machine with an 8-core CPU and 8 GB RAM. Day 10 model-only latency excludes preprocessing, video decoding and model loading. FPS-equivalent is derived from p50 latency rather than measured video-stream throughput. Incident consolidation also does not provide independent human-confirmed ground truth for every incident.

5. **INT8 validation failure.** The ONNX Runtime INT8 640 configuration recorded zero precision, recall, mAP@50 and mAP@50–95. The root cause is unknown. INT8 cannot be presented as a successful accuracy-preserving optimisation until valid accuracy metrics demonstrate otherwise.

### 6.2 Further work

The next experiments should prioritise an exact and near-duplicate audit of the flagged dataset sources, followed by a matched PyTorch and ONNX Runtime comparison with equivalent inputs, preprocessing, postprocessing, thread settings and timing boundaries. Selected configurations should be repeated across independent process launches. End-to-end measurements should be reported separately from model-only latency, with their timing boundaries explicitly documented. INT8 should be investigated through calibration, conversion, output handling, preprocessing compatibility and validation configuration checks before any further accuracy claim is made.

### 6.3 Conclusion

This study provides an evidence-based account of CPU inference measurements for the TransitNexus pothole detector on an Apple M2 machine with an 8-core CPU and 8 GB RAM. In the final FP32 resolution sweep, ONNX Runtime recorded lower median model-only latency than PyTorch at all three tested resolutions: 1.61× at 320 × 320, 1.58× at 480 × 480 and 1.54× at 640 × 640. The recorded mAP@50 and mAP@50–95 values were identical between runtimes at each corresponding resolution. Separately, two model-only launch comparisons at 640 × 640 recorded PyTorch-to-ONNX median-latency ratios of 1.2878× and 1.2858×; these are not the ratios from the three-resolution sweep. A separate pipeline experiment showed that inference accounted for approximately 93.9% of mean total measured latency, while four intra-op threads produced the lowest observed median in the tested thread sweep. Each configuration in the final resolution sweep had one recorded run, so its 200 timed observations do not establish reproducibility across independent executions. The findings are limited by the dataset, hardware, software and measurement protocols. The runtime comparisons were not fully controlled, and INT8 validation failed. Further matched experiments and independent repetitions are necessary before drawing broader conclusions about deployment performance or generalisation.
