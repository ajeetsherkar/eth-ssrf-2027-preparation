# Day 8 S3 — CPU Threading and Performance Fundamentals

## 1. CPU Memory Hierarchy

The CPU uses different levels of memory to access data efficiently.

| Memory Level | Description | Typical Latency |
|---|---|---|
| L1 Cache | Smallest and fastest cache, close to the CPU core | ~1 ns |
| L2 Cache | Larger than L1, but slower | ~3–5 ns |
| L3 Cache | Larger cache, often shared between CPU cores | ~10–20 ns |
| Main Memory (RAM) | Stores active programs and data; slower than cache | ~50–100 ns |
### Important observations

- L1 is faster but has less storage capacity.
- L2 provides more capacity than L1, with slightly higher latency.
- L3 is larger and often shared among multiple CPU cores.
- RAM has much greater capacity but takes longer to access.
- CPU caches reduce the time required to access frequently used data.

### Why this matters for multithreading

When multiple threads execute simultaneously, they may compete for cache capacity and memory bandwidth. If data cannot be supplied to the CPU quickly enough, adding more threads may not improve performance.

**Key takeaway:** Faster memory access helps CPU performance, but memory hierarchy and bandwidth can limit thread scaling.

## 2. Why Threads Do Not Scale Linearly

Adding more CPU threads does not always produce proportional performance improvement.

1. **Serial portions:** Some operations must execute sequentially and cannot be parallelized.
2. **Memory bandwidth:** Multiple threads compete for limited memory bandwidth.
3. **Synchronization overhead:** Threads may wait for locks or shared resources.
4. **Hyper-threading:** Multiple logical threads share physical CPU resources, so they do not provide the same performance as separate physical cores.
5. **Thermal limits:** Heavy workloads can increase CPU temperature, causing the processor to reduce its clock speed.

**Key takeaway:** Thread scaling is limited by sequential work, shared resources, coordination overhead, and hardware constraints.

## 3. Python GIL vs Native ONNX Runtime

### Python-level pipeline stages

- Video pipeline orchestration involves Python-level control flow.
- ByteTrack contains Python-level tracking logic, although some numerical operations may execute in native libraries.
- The event engine primarily uses Python-level logic.

### Native execution

ONNX Runtime performs model inference mainly through its native C/C++ execution engine. Native libraries can perform parallel computation without being limited in the same way as Python bytecode by the GIL.

### Understanding the GIL

The Global Interpreter Lock (GIL) in standard CPython limits how multiple threads execute Python bytecode simultaneously within one process. Therefore, CPU-heavy Python-level logic may not scale well with Python threads.

### Understanding ONNX Runtime intra-op threads

The intra_op_num_threads setting controls the number of threads used to parallelize computation within an individual ONNX Runtime operator.

It helps the native inference portion of the pipeline. It does not directly parallelize the complete Python pipeline, ByteTrack logic, or event engine.

**Key takeaway:** Increasing ONNX Runtime intra-op threads can improve native inference performance, but it does not automatically accelerate Python-level tracking and event-processing logic.

## 4. Analysis of My Actual Thread-Scaling Curve

The Day 8 S1 benchmark was conducted on an Apple M2 using ONNX Runtime with CPUExecutionProvider, FP32 precision, 640x640 input, batch size 1, 20 warm-up iterations, and 200 timed iterations.

| Intra-op Threads | p50 Latency (ms) | Throughput (FPS) |
|---:|---:|---:|
| 1 | 110.357 | 9.06 |
| 2 | 59.561 | 16.79 |
| 4 | 33.244 | 30.08 |
| 8 | 34.253 | 29.19 |
### Four-sentence interpretation

Increasing threads from 1 to 2 reduced p50 latency from 110.357 ms to 59.561 ms. Increasing from 2 to 4 reduced latency further to 33.244 ms and improved throughput to 30.08 FPS. However, increasing threads from 4 to 8 slightly increased latency to 34.253 ms and reduced throughput to 29.19 FPS. Therefore, 4 intra-op threads provided the best measured performance, while additional threads did not help and may have introduced resource contention or parallelization overhead.

**Conclusion:** More threads do not always mean better performance. The optimal thread count must be identified through controlled benchmarking.
