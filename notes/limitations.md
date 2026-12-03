# TransitNexus — Experimental Limitations

## Purpose

This note records limitations that affect the interpretation of the TransitNexus
benchmark and model-evaluation results. Findings are specific to the tested
model, dataset, software, hardware and experimental configurations. They should
not be presented as universal performance claims.

## 1. Dataset and Validation Limitations

### 1.1 Limited validation and test-set size

- The validation split contains 260 images and 573 ground-truth instances.
- The test split contains 97 images.
- Day 10 validation used one evaluation run per configuration.

**Interpretation boundary:** The reported metrics describe the tested validation
split. They do not establish performance across a larger or independently
collected deployment dataset.

### 1.2 Potential source overlap

The claims audit identified that 48 of the 97 test images share a
filename-derived source identifier with training images.

**Interpretation boundary:** This creates a dataset-independence concern.
Filename-derived matching is evidence of potential overlap, not proof that
the images are identical or that a particular amount of test leakage occurred.
The test results should retain this qualification until source independence
is established.

## 2. Latency Measurement Limitations

### 2.1 Within-launch observations versus independent launches

The latency figures use 200 timed observations per launch or setting.
Repeated observations within one launch characterize that measurement run;
they do not independently establish variability across separate launches.

F1 uses within-launch bootstrap intervals. These intervals represent
measurement-level uncertainty, not between-launch reproducibility.

### 2.2 PyTorch and ONNX Runtime comparison

The displayed PyTorch and ONNX Runtime baseline measurements were not collected
under fully matched conditions. Differences include input representation,
thread settings and code revisions.

**Interpretation boundary:** The observed latency ratios are descriptive
benchmark comparisons. They are not controlled causal estimates of the
performance improvement attributable solely to changing runtimes.

Launch counts are also unequal, including only one PyTorch end-to-end launch.

The end-to-end timing scopes also differ slightly. PyTorch end-to-end timing
includes preprocessing, inference and NMS. ONNX Runtime end-to-end timing
includes preprocessing, ONNX inference, NumPy-to-Torch conversion and shared
Ultralytics NMS. Neither measurement includes video decoding, model or session
loading, or warm-up.

**Interpretation boundary:** The end-to-end measurements are not perfectly
scope-matched; the additional ONNX output-conversion step should be considered
when interpreting runtime comparisons.


### 2.3 Hardware and environment scope

The reported experiments were conducted on one ARM CPU machine with 8 CPU
cores, 8 GB RAM and macOS 26.5.2.

**Interpretation boundary:** Results may differ on other processors, memory
configurations, operating systems, execution providers and software versions.
They should not be generalized to all CPU hardware.

### 2.4 Thread-scaling reproducibility

Each ONNX Runtime intra-op thread setting (1, 2, 4 and 8) has one measured run
containing 200 timed observations.

Four threads produced the best observed result in this experiment. Eight
threads did not provide a further measured benefit.

**Interpretation boundary:** This does not establish four threads as a
universal optimum. Independent repeated runs would be needed to assess
run-to-run variability.

The dotted Amdahl curve in F5 is a fitted illustration, not measured
performance data.

### 2.5 Controlled latency scope and FPS-equivalent

The Day 10 controlled latency measurements cover preprocessed input to raw
model predictions. Preprocessing is outside the timed region, so these
measurements represent model-only latency rather than end-to-end application
latency.

FPS-equivalent is calculated as 1000 divided by p50 latency. It is not
measured video-stream throughput.

**Interpretation boundary:** Do not present model-only latency or
FPS-equivalent as actual end-to-end application throughput.

## 3. Model Accuracy and Quantization Limitations

### 3.1 FP32 validation scope

PyTorch FP32 and ONNX Runtime FP32 produced matching or near-matching
validation metrics at the tested resolutions (320, 480 and 640).

The comparison uses one 260-image validation split and one validation run
per configuration.

**Interpretation boundary:** This supports consistency on the evaluated
split; it does not establish equivalence across other datasets or deployment
conditions.

### 3.2 INT8 validation failure

The ONNX Runtime INT8 640 configuration recorded zero precision, recall,
mAP@50 and mAP@50–95.

This is a validation failure. The zero metrics must not be interpreted as
evidence that the model's true detection accuracy is exactly zero.

Possible investigation areas include calibration, model conversion, output
handling, preprocessing compatibility and validation configuration.
These remain hypotheses; the root cause has not been confirmed.

**Interpretation boundary:** INT8 must not be presented as a successful
accuracy-preserving optimization based on its latency result alone.

### 3.3 Resolution comparison

The measured FP32 validation metrics decreased as input resolution increased
from 320 to 640 in this experiment.

**Interpretation boundary:** This is an observation for the tested model,
dataset and configurations. It does not establish that increasing resolution
generally reduces detection accuracy.

## 4. Pipeline Stage Breakdown Limitations

The stage breakdown represents a specific two-model pipeline using a
1280×720 source and detector size 480, with 200 observations per stage.

Inference contributed approximately 93.9% of the measured mean pipeline
latency in that experiment.

**Interpretation boundary:** This result describes that pipeline configuration.
It should not be directly compared with the Day 10 single-model inference
benchmark.

## 5. System-Level Evidence Limitations

The incident-consolidation results demonstrate system-level corroboration
and deduplication. They do not establish independent human-confirmed
ground truth for every incident.

Claims about incident accuracy or real-world detection effectiveness should
therefore retain this qualification.

## 6. Reporting Rules

When presenting these experiments:

1. State the hardware, model configuration, dataset split and sample count.
2. Distinguish repeated observations within a run from independent repeated runs.
3. Describe unmatched runtime comparisons as descriptive, not causal.
4. Do not treat failed INT8 validation metrics as valid accuracy measurements.
5. Label fitted or illustrative curves separately from measured results.
6. Keep two-model pipeline findings separate from single-model inference findings.
7. Avoid generalizing results beyond the tested hardware, software and dataset.
8. Preserve unresolved explanations as hypotheses until directly investigated.

## 7. Source Notes

- `notes/claims.md` — dataset-independence concern and system-level evidence caveats.
- `notes/day10_s1_configuration.md` — validation configuration, metrics,
  controlled latency and Day 10 limitations.
- `notes/day10_s4_precision_recall.md` — precision, recall, F1 and INT8
  validation-failure interpretation.
- `notes/figures_plan.md` — Day 11 figure interpretations and figure-specific
  interpretation boundaries.
- `notes/S3_fundamentals.md` — quantization, calibration and INT8 investigation
  background.

---

**Status:** Consolidated draft. Pending technical audit and Git review.
