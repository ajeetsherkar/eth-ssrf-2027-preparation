# Day 7 — S3: Batching, Throughput and Queues

## Task 1: Why Batching Affects Throughput and Latency

Batching means processing multiple inputs together instead of processing them individually.

Batching can increase throughput because it amortises repeated overhead, reduces repeated scheduling and preparation work, and can improve CPU/GPU hardware utilisation.

However, batching can increase per-request latency because the system may wait for enough inputs to form a batch before processing begins. Larger batches can also take longer to complete.

Throughput measures how many frames are processed per second, whereas latency measures how long an individual request takes.

Higher throughput does not necessarily mean lower latency. The best batch size depends on the workload, hardware, and real-time requirements.

## Task 2: Little's Law

Little's Law describes the relationship between the average number of items in a system, their arrival rate, and the time they spend in the system.

Formula:

L = λ × W

Where:
- L = Average number of items in the system.
- λ (Lambda) = Average arrival rate (items per second).
- W = Average time spent in the system (seconds).

TransitNexus example:
If a bus camera sends 10 frames per second and each frame spends 0.2 seconds in the system:

L = 10 × 0.2 = 2 frames.

Therefore, the system contains an average of 2 frames, including frames waiting and being processed.

Little's Law assumes a stable system over the measurement period.

## Task 3: Latency–Throughput Trade-off

TransitNexus S1 batch sweep results:
Resolution: 640x640
Runtime: ONNX Runtime FP32, CPUExecutionProvider

| Batch size | Batch p50 (ms) | Per-frame p50 (ms) | Throughput (FPS) |
|---:|---:|---:|---:|
| 1 | 33.08 | 33.08 | 30.23 |
| 2 | 119.31 | 59.65 | 16.76 |
| 4 | 137.92 | 34.48 | 29.00 |
| 8 | 290.11 | 36.26 | 27.58 |

Per-frame latency = batch p50 latency / batch size.

Throughput = batch size * 1000 / batch p50 latency.

### Recommended Operating Points

1. Real-time processing (one camera per bus): Batch size 1.
   It provides the lowest measured latency and highest throughput.

2. Offline processing (queued video frames): Batch size 1 for the current tested CPU configuration.
   Larger batches did not improve measured throughput. Further hardware and workload testing is needed before recommending a larger batch.

### Main Observation

Increasing batch size did not consistently improve throughput. Batch 2 performed particularly poorly, while batches 4 and 8 introduced higher latency without exceeding batch 1 throughput.

These measurements represent inference-only performance, not complete application FPS.

## Task 4: Why TransitNexus Uses Batch Size 1

TransitNexus uses one camera per bus, which continuously generates video frames that need to be analysed for road hazards. Batch size 1 allows each frame to be processed individually without waiting for additional frames to form a larger batch. This helps reduce processing delay and supports real-time hazard detection. Our S1 experiments on the tested CPU showed that batch size 1 achieved the highest measured throughput of 30.23 FPS and the lowest batch p50 latency of 33.08 ms. Larger batch sizes did not improve throughput and introduced higher latency. Therefore, batch size 1 is the most suitable operating point for the current one-camera-per-bus workload and tested configuration.
