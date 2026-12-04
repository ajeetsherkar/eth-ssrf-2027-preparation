# LLM Inference Basics

## 1. Prefill vs Decode

- **Prefill:** Processes all input prompt tokens in parallel and creates the initial KV cache. It is generally compute-intensive.
- **Decode:** Generates output tokens one at a time using previously cached information. It is often memory-bandwidth-bound, particularly at low batch sizes.

## 2. KV Cache

- KV stands for Key-Value Cache.
- It stores previously computed attention keys and values.
- It avoids recomputing information for earlier tokens during generation.
- Its memory consumption grows as the input and generated sequence becomes longer.
- Grouped-Query Attention (GQA) can reduce KV-cache requirements and memory I/O.

## 3. Important Metrics

- **Time to First Token (TTFT):** Time from submitting a prompt until the first output token appears.
- **Per-token decode latency:** Time required to generate each subsequent token.
- **Tokens per second (TPS):** Number of tokens generated per second. It can represent per-request speed or aggregate serving throughput.

## 4. Speculative Decoding

Speculative decoding reduces sequential generation overhead by using a smaller draft model to propose multiple tokens, which the larger target model verifies in parallel.

## Key Takeaway

LLM inference efficiency depends on prompt processing, sequential token generation, memory usage and hardware utilization. Prefill affects the initial response delay, while decode strongly influences the speed of continued generation.
