# Study 2 — Inference Fundamentals

**Session:** Day 14 — S3
**Duration:** 60 minutes
**Selected option:** A — Memory-bound decoding and KV cache

## 1. Session Overview

Study 2 investigates Qwen2.5-0.5B-Instruct inference using llama.cpp on an Apple M2 system with 8 GB unified memory.

The session covered:
1. Prefill, decode, KV cache and memory-bound inference.
2. Autoregressive token-generation loop.
3. Numerical performance predictions.
4. Memory-limit detection and macOS memory monitoring.

## 2. Part 1 — Decoding Fundamentals

### Prefill
- Processes the complete input prompt.
- Transformer operations can process prompt tokens in parallel.
- Performance depends on computation and memory bandwidth.
- Additional CPU threads may improve parallel processing.

### Decode
- Generates output autoregressively, generally one token per iteration.
- Each new token depends on previous context.
- Repeatedly accesses model weights and KV-cache information.
- Can become memory-bandwidth-bound.

### KV Cache
KV means Key and Value.

The KV cache stores previously calculated key and value representations for reuse during subsequent decoding iterations.

Benefits:
- Avoids repeatedly calculating previous key/value representations.
- Reduces repeated computation.

Limitation:
- KV-cache memory generally grows with sequence length.
- Its size depends on model architecture, context length and cache configuration.

### Why More Threads May Help Prefill More Than Decode

Prefill offers substantial parallel work across prompt tokens. Decode is sequential across generated tokens and can be limited by repeated weight and KV-cache memory access.

Additional threads may therefore benefit prefill more than decode. This is a general tendency, not a guarantee.

## 3. Part 2 — Autoregressive Token-Generation Loop

1. Tokenize the input prompt.
2. Run prefill on the prompt.
3. Initialize the KV cache.
4. Generate the next token.
5. Append the generated token and update the cache.
6. Reuse the KV cache for the next decode iteration.
7. Repeat until an end-of-sequence token or generation limit is reached.

Simplified representation:

Input prompt
    |
    v
Tokenize
    |
    v
Prefill
    |
    v
Initialize KV cache
    |
    v
Generate next token
    |
    v
Append token and update cache
    |
    v
Stop condition reached?
    |
  No / Yes
   |    |
   v    v
Repeat Finish
decoding

### Study 2 Metrics

- **TTFT:** Client-observed time until first streamed content, including prompt processing and other request overhead.
- **Decode latency:** Server-reported average milliseconds per generated token.
- **Throughput:** Generated tokens per second.

These are not pure server-side TTFT or individual token inter-arrival measurements.

## 4. Part 3 — Numerical Performance Predictions

### Initial Q4 Baseline

| Metric | Measurement |
|---|---:|
| Prompt tokens | 32 |
| Generated tokens | 32 |
| TTFT | 164.613 ms |
| Decode latency | 8.204 ms/token |
| Throughput | 121.887 tokens/s |
| CPU threads | 4 |
| Context size | 512 |
| GPU layers | 0 |

### Predictions

| Configuration | Predicted metric | Prediction |
|---|---|---:|
| Q4_K_M, 512 prompt tokens | TTFT | 250 ms |
| Q4_K_M, 512 prompt tokens | Decode latency | 9.5 ms/token |
| Q8_0, 32 prompt tokens | Decode latency | 10 ms/token |

### Reasoning

1. Longer prompts increase prefill workload and KV-cache requirements, potentially increasing TTFT.
2. Longer context may increase attention-related work during decoding.
3. Q8_0 has larger model weights than Q4_K_M, potentially increasing memory traffic and decode latency.

Approximate model file sizes:
- Q4_K_M: 469 MB
- Q8_0: 644 MB

These are pre-experiment predictions, not measured outcomes. They must be compared against actual benchmark results.

## 5. Part 4 — Memory-Limit Detection

### Actual Mac Memory Baseline

| Measurement | Observed value |
|---|---:|
| Physical memory | 8,589,934,592 bytes (8 GB) |
| Memory page size | 16 KB |
| System-wide free memory percentage | 53% |
| Free pages | Approximately 7,027 |
| Pages occupied by compressor | 152,959 |
| Cumulative swap-ins | 1,468 |
| Cumulative swap-outs | 8,700 |
| Cumulative page-outs | 44,955 |

These are system-level observations at measurement time, not inference-only measurements.

### Current Swap Usage

| Metric | Observed value |
|---|---:|
| Total configured swap | 1,024.00 MB |
| Swap used | 119.94 MB |
| Swap free | 904.06 MB |

Allocated swap does not by itself prove active swap thrashing.

### Inference Server State

| Parameter | Observed value |
|---|---|
| Process | llama-server |
| PID | 6457 |
| Model | Qwen2.5-0.5B-Instruct Q4_K_M |
| Host | 127.0.0.1 |
| Port | 8081 |
| CPU threads | 4 |
| Context | 512 |
| GPU layers | 0 |

### Other Memory-Consuming Processes

| Process | RSS reported by ps |
|---|---:|
| Chrome renderer | 798,272 KB |
| WhatsApp | 266,480 KB |
| Chrome helper | 238,384 KB |
| Chrome main process | 237,344 KB |
| Terminal | 112,832 KB |
| Preview | 93,344 KB |

RSS is resident process memory, not total unified-memory consumption. Shared pages mean RSS values should not simply be added together.

### Memory-Limit Detection Plan

During Q4 and Q8 experiments:

1. Record memory pressure before and during inference.
2. Record swap usage before and during inference.
3. Record process RSS and system memory statistics.
4. Compare memory observations with TTFT and decode latency.
5. Record failed requests, crashes and incomplete generations.
6. Keep background workload conditions as consistent as practical.

Potential warning signs include increasing memory pressure, rising swap activity, unstable latency and inference failures.

Memory-related causation should not be inferred from correlation alone. Background processes, CPU contention and thermal behaviour can also affect performance.

## 6. Experimental Work Still Pending

- Complete independent benchmark repetitions.
- Measure prompt lengths of 32, 128 and 512 tokens.
- Collect Q8_0 measurements if memory and schedule permit.
- Collect peak-memory measurements.
- Compare actual results with numerical predictions.
- Analyse variability and report limitations.

## 7. Session Output

Inference fundamentals notes, autoregressive generation-loop representation, numerical performance predictions and a practical memory-monitoring plan.

**Related files:**
- BENCH_PLAN_2.md
- notes/study2_literature_connection.md
- notes/DSD.md
- notes/TUNA.md
