# Day 19 — S3 Session Record

## Fundamentals: Interview-Style Preparation

**Duration:** 60 minutes
**Status:** Completed
**Output:** 10 prepared interview answers

## Activity 1 — Prepare written answers (30 minutes)

Prepared answers to all 10 roadmap questions:

1. Why is ONNX Runtime faster here?
2. What does p99 mean, and how many samples do you need?
3. How did you control noise?
4. What limited your result?
5. What would you test next?
6. Why this research area?
7. What was your biggest surprise?
8. What did INT8 do?
9. How was accuracy affected?
10. What would you do with a GPU?

The answers use the TransitNexus benchmarking evidence and explicitly distinguish observed results from possible explanations and proposed experiments.

## Activity 2 — Oral practice (15 minutes)

The user confirmed completion of oral practice for all 10 answers, with the target of answering each in under 90 seconds.

## Activity 3 — Evidence review and corrections (15 minutes)

Reviewed all 10 answers and identified wording requiring evidence discipline.

Corrections and safeguards:
- ONNX Runtime's measured speed advantage is reported without claiming a proven cause.
- p99 interpretation acknowledges the limited number of tail observations in a 200-sample run.
- Thermal and background-load control are not claimed as established.
- The unmatched PyTorch tensor and ONNX Runtime NumPy inputs are disclosed.
- Potential validation source overlap is not described as confirmed leakage.
- Independent-launch variation is reported without claiming its cause or statistical significance.
- INT8 validation failure and zero metrics are stated without claiming successful quantization.
- GPU work is described as a proposed experiment, not a completed benchmark.
- The separate two-model pipeline profile is not conflated with model-only measurements.

## Final verification checklist

- [x] Ten written interview answers prepared.
- [x] Oral practice reported complete for all ten answers.
- [x] Evidence limitations reviewed and wording corrected.
- [x] Prepared answers saved in the notes directory.
- [x] Session record saved in the sessions directory.

## Outcome

**S3 completed: 60/60 minutes, 3/3 activities.**

The required output, ten prepared interview answers, is saved separately from this session record.
