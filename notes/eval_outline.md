# Evaluation Section Outline — TransitNexus

## Purpose

This outline applies the result-reporting structure studied in the evaluation
section of TUNA (EuroSys 2025). It records claims, supporting evidence,
figure references and interpretation caveats. It is an outline, not final
Results prose.

## 1. Structural analysis of TUNA's first two result paragraphs

### Result paragraph 1 — TPC-C (Figure 11a)

- **Claim:** State the observed stability/performance finding and distinguish
  average throughput from variability.
- **Evidence:** Compare average throughput and standard deviation for the
  evaluated methods.
- **Figure reference:** Figure 11a.
- **Caveat:** The method with lower variability does not necessarily have
  the highest average throughput; acknowledge configurations that perform
  worse than the default.

### Result paragraph 2 — Epinions (Figure 11b)

- **Claim:** State the observed throughput improvement and the effect on
  configuration stability.
- **Evidence:** Compare average throughput against the default and report
  variability in the evaluated configurations.
- **Figure reference:** Figure 11b.
- **Caveat:** Identify configurations that remain variable even when the
  overall method performs better.

### Reusable structure

For each result:
1. Claim — what the result shows.
2. Evidence — the measured values, comparison and sample/configuration.
3. Figure reference — where the reader can inspect the result.
4. Caveat — what the evidence does not establish.

Do not copy TUNA's wording or imply that one metric alone proves overall
superiority.

## 2. TransitNexus evaluation results outline

### Result 1 — Latency percentiles by individual launch (F1)

- **Claim:** ONNX Runtime has lower measured p50, p95 and p99 latency than
  PyTorch across the launches displayed in this experiment.
- **Evidence:** Report the plotted percentile distributions and identify
  the launch counts and observations represented.
- **Figure:** `F1_latency_percentiles_final_v2.png`
- **Caveat:** Launch counts are unequal. Bootstrap intervals describe
  within-launch measurement uncertainty, not variability across independent
  launches. Do not present them as proof of between-launch reproducibility.

### Result 2 — Median-latency speed-up (F2)

- **Claim:** The observed PyTorch-to-ONNX Runtime median-latency ratios are
  approximately 1.28–1.32x across the displayed comparisons.
- **Evidence:** Report the ratios and their 95% measurement-level bootstrap
  intervals.
- **Figure:** `F2_speedup_bootstrap_final_v2.png`
- **Caveat:** These are descriptive benchmark comparisons, not causal
  estimates of runtime-only speed-up. Input representation, thread settings
  and code revisions are not fully matched.

### Result 3 — Pipeline stage breakdown (F3)

- **Claim:** Inference is the dominant measured stage in the evaluated
  two-model pipeline.
- **Evidence:** Mean inference latency is 40.3622 ms out of 42.971 ms total
  mean latency per frame, approximately 93.9%.
- **Figure:** `F3_stage_breakdown_final_v2.png`
- **Caveat:** This is a specific two-model pipeline experiment using a
  1280x720 source and detector size 480. Do not compare it directly with
  the Day 10 single-model inference experiment. Keep this experiment's
  measurements and scope separate.

### Result 4 — Accuracy versus latency (F4)

- **Claim:** The validated FP32 configurations show matching mAP values
  between PyTorch and ONNX Runtime at corresponding tested resolutions,
  while the displayed measurements show lower ONNX Runtime median latency.
- **Evidence:** Three resolutions (320, 480 and 640), evaluated on
  260 validation images containing 573 ground-truth instances.
- **Figure:** `F4_accuracy_vs_latency_final_v2.png`
- **Caveat:** INT8 failed validation and must not be presented as a valid
  accuracy-preserving result. Runtime latency comparisons are not perfectly
  matched. Verify whether the plotted vertical axis is mAP@50 or
  mAP@50–95 before writing the final result; the figure plan and later
  interpretation notes need reconciliation.

### Result 5 — ONNX Runtime thread scaling (F5)

- **Claim:** Four intra-op threads produced the lowest observed p50 latency
  among the tested thread settings.
- **Evidence:** Observed p50 latency:
  - 1 thread: 110.36 ms
  - 2 threads: 59.56 ms
  - 4 threads: 33.24 ms
  - 8 threads: 34.25 ms
- **Figure:** `F5_thread_scaling_final_v2.png`
- **Caveat:** Each setting has one run with 200 timed observations.
  Four threads are the best observed setting in this experiment, not a
  universal optimum. The dotted Amdahl curve is a fitted illustration,
  not a measured performance result.

## 3. Reporting checks before writing the Results section

- Pair every claim with the exact evidence supporting it.
- Include the relevant figure reference for each result.
- State sample counts, configurations and measurement scope where relevant.
- Distinguish within-launch observations from independent process launches.
- Label bootstrap intervals as measurement-level when that is their scope.
- Do not describe unmatched runtime comparisons as causal.
- Do not treat failed INT8 metrics as valid accuracy.
- Keep the two-model pipeline result separate from single-model inference.
- Do not generalise beyond the tested hardware, software and dataset.
- Resolve the F4 mAP-axis discrepancy before finalising that result.
- Confirm final figure filenames against the actual figure directory before
  compiling the report.

## 4. Source notes

- TUNA paper: `papers/TUNA_ETH.pdf`
- TUNA reading notes: `notes/TUNA.md`
- Figure interpretations: `notes/figures_plan.md`
- Experimental limitations: `notes/limitations.md`
- Day 10 configuration and evaluation notes.
- Day 11 statistical honesty and figure interpretation notes.

## Status

Draft outline prepared for the S2 evaluation-structure exercise.
This file contains research interpretation only; benchmark artifacts and
figures remain in the TransitNexus repository.
