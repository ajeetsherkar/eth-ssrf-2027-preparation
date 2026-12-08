# Day 19 S3 — Fundamentals: Interview-Style Preparation

## 1. Why is ONNX Runtime faster here?

In my 320 × 320 model-only benchmark, ONNX Runtime recorded a p50 latency of 9.717 ms, compared with 15.604 ms for PyTorch. ONNX Runtime can benefit from graph optimizations and efficient operator execution. However, I cannot attribute the entire difference to a specific optimization because I did not isolate the individual causes. Also, PyTorch used tensor inputs while ONNX Runtime used NumPy arrays, so the comparison was not perfectly matched.

## 2. What does p99 mean, and how many samples do you need?

p99 is the 99th percentile latency. It means approximately 99% of measured requests completed within that latency, while approximately 1% took longer. I collected 200 timed observations per configuration after 20 warm-up iterations. With only 200 observations, p99 is based on very few tail observations, so it is not very stable. I would collect thousands of observations across multiple independent runs for a more reliable estimate.

## 3. How did you control noise?

I used a consistent hardware and software environment, performed 20 warm-up iterations, and collected 200 timed observations per configuration. I also recorded latency distributions instead of relying only on averages. However, I did not establish that thermal conditions and background system load were fully controlled. I would improve this by monitoring system conditions and repeating each configuration across independent launches.

## 4. What limited your result?

There were several limitations. First, the PyTorch and ONNX Runtime comparison was not perfectly matched because they used different input representations. Second, some benchmark configurations had only one recorded run. Third, p99 estimates based on 200 observations are sensitive to a small number of tail measurements. Finally, the validation dataset had potential source overlap, so model-quality results need cautious interpretation.

## 5. What would you test next?

I would first perform a controlled, matched comparison between PyTorch and ONNX Runtime using equivalent inputs and preprocessing. Then I would repeat each configuration across independent process launches, collect more observations, and compare p50, p95 and p99 latency. I would also monitor system conditions and verify that model accuracy remains consistent. This would help distinguish genuine performance improvements from measurement variability.

## 6. Why this research area?

I am interested in the intersection of machine learning and computer systems. Building TransitNexus taught me that model accuracy alone does not describe the reliability of an inference system. Latency, variability and execution conditions also matter. I want to understand how to evaluate inference configurations reliably, particularly when performance changes across independent executions while model quality must be preserved.

## 7. What was your biggest surprise?

One surprising observation came from a separate ONNX Runtime experiment. The median latency across three independent process launches was 33.33 ms, 33.50 ms and 74.68 ms. The third run was substantially slower than the first two. I could not establish the cause, but it made me realise that a single benchmark run may not represent consistent system performance.

## 8. What did INT8 do?

In my 640 × 640 INT8 experiment, the validation failed and the reported metrics were zero. Therefore, I cannot claim that INT8 successfully improved performance while preserving accuracy. The exact root cause was not confirmed. I would investigate the quantization process, calibration data, model conversion and preprocessing before drawing conclusions.

## 9. How was accuracy affected?

The INT8 experiment did not produce valid accuracy results, so I cannot quantify a reliable accuracy change from it. In my successful resolution comparisons, PyTorch and ONNX Runtime reported identical validation metrics for the corresponding input resolutions. For example, at 320 × 320, both recorded mAP@50 of 0.759396 and mAP@50–95 of 0.374180. However, potential source overlap in the validation data means these results should be interpreted cautiously.

## 10. What would you do with a GPU?

I would benchmark the same model on a GPU using an appropriate execution provider, such as ONNX Runtime CUDA Execution Provider, if the environment supports it. I would use consistent inputs, warm-up iterations, synchronise GPU operations before measuring time, and collect latency distributions across repeated runs. I would compare CPU and GPU latency, throughput, memory usage and model quality. I would not assume GPU execution is automatically faster, especially for small models or small batch sizes.

---

## Key evidence reference

| Metric | Recorded result |
|---|---:|
| ONNX Runtime p50, 320 × 320 | 9.717 ms |
| PyTorch p50, 320 × 320 | 15.604 ms |
| ONNX Runtime p50, 480 × 480 | 19.968 ms |
| ONNX Runtime p50, 640 × 640 | 34.441 ms |
| Two-model pipeline inference share | 93.93% |
| Independent-launch medians | 33.33, 33.50, 74.68 ms |
| Timed observations per resolution configuration | 200 |
| Warm-up iterations | 20 |
| INT8 validation | Failed; metrics zero |

## Interview accuracy reminders

- Do not claim the exact cause of ONNX Runtime's speed advantage.
- Do not claim INT8 preserved accuracy.
- Do not attribute the independent-launch variation to thermal throttling.
- Keep the 93.93% pipeline result separate from model-only measurements.
- Describe potential source overlap as a limitation, not confirmed data leakage.
- Clearly distinguish completed experiments from proposed future work.
