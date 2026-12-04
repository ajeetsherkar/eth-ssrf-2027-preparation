# Study 2 — Literature Connection

**Session:** Day 14 — S2
**Duration:** 45 minutes
**Purpose:** Connect existing LLM inference research to the Study 2 experimental design.

---

## 1. Study 2 Context

Study 2 investigates CPU-based inference performance for
Qwen2.5-0.5B-Instruct on an Apple M2 system with 8 GB unified memory.

The experiment examines how prompt length and model quantization
affect inference latency, throughput, and memory usage.

The two papers reviewed provide complementary research motivation:

- Decoding Speculative Decoding motivates investigating generation
  latency and throughput.
- TUNA motivates reliable performance measurement and repeated
  independent observations.

## 2. Paper 1 — Decoding Speculative Decoding

**Authors:** Minghao Yan, Saurabh Agarwal, Shivaram Venkataraman
**Venue:** NAACL 2025
**Existing detailed notes:** `notes/DSD.md`

### Main problem

Autoregressive LLM inference generates tokens sequentially.
Speculative decoding uses a smaller draft model to propose candidate
tokens and a larger target model to verify them in parallel.

However, draft-model generation latency can become a bottleneck.

### Relevant findings from the existing paper notes

- Draft-model latency is important to overall speculative decoding
  performance.
- Model depth and width influence decoding latency.
- Faster draft-model generation can improve overall throughput.
- The paper investigates draft-model designs that maximise throughput.

### Connection to Study 2

This paper motivates measuring generation performance rather than
considering model size or inference configuration alone.

Study 2 therefore records client-observed time to first token (TTFT),
server-reported decode latency, and generation throughput.

**Scope limitation:** Study 2 does not implement speculative decoding,
draft-model verification, or draft-model architecture comparisons.
The paper provides motivation for the selected performance metrics,
not direct experimental validation of speculative decoding.

## 3. Paper 2 — TUNA: Tuning Unstable and Noisy Cloud Applications

**Venue:** EuroSys 2025
**Existing detailed notes:** `notes/TUNA.md`

### Main problem

Performance measurements can vary across repeated runs because of
resource sharing, background workloads, hardware behaviour, and
other sources of interference.

Noisy measurements can mislead performance tuning and cause an
apparently good configuration to perform poorly later.

### Relevant concepts from the existing paper notes

- **Multi-fidelity sampling:** Allocate different sampling budgets
  when evaluating configurations.
- **Unstable-configuration detection:** Identify configurations
  with inconsistent performance.
- **Noise adjustment:** Account for unwanted disturbances in
  performance measurements.
- **Sample aggregation:** Combine observations to obtain more
  reliable performance estimates.

### Connection to Study 2

The first Q4 pilot is only one observation. It cannot establish
run-to-run consistency or reliably characterise performance.

TUNA motivates collecting independent repetitions, examining
measurement variability, and reporting limitations transparently.

**Scope limitation:** TUNA focuses on noisy cloud application tuning.
Study 2 is a local CPU inference experiment. Its measurement
principles are relevant, but Study 2 does not implement TUNA's
autotuning system or noise-adjustment components.

## 4. Three-Line Literature Connection

1. **Decoding Speculative Decoding:** The paper identifies generation
   latency as an important inference bottleneck, motivating the
   measurement of decode latency and throughput across Q4 and Q8
   quantization levels.

2. **TUNA:** The paper demonstrates how measurement noise can mislead
   performance evaluation, motivating repeated independent runs and
   variability analysis rather than relying on a single measurement.

3. **Combined connection:** Together, these papers motivate evaluating
   both inference efficiency and measurement reliability when comparing
   quantization levels and prompt lengths on an Apple M2 system.

## 5. Study 2 Research Question

How do prompt length and quantization level (Q4_K_M versus Q8_0)
affect CPU-based LLM inference latency, throughput, and memory usage
on an Apple M2 system with 8 GB unified memory?

## 6. Experimental Design

| Element | Planned configuration |
|---|---|
| Model | Qwen2.5-0.5B-Instruct |
| Runtime | llama.cpp |
| Execution | CPU-only |
| Hardware | Apple M2, 8 GB unified memory |
| Quantization | Q4_K_M and Q8_0 |
| Prompt lengths | 32, 128, and 512 tokens |
| Metrics | Client-observed TTFT, server-reported decode latency, throughput, memory usage |
| Repetitions | Three independent runs |

## 7. Current Evidence and Limitations

The initial Q4 pilot used 32 prompt tokens and generated 32 tokens.

| Metric | Initial pilot |
|---|---:|
| Client-observed TTFT | 164.613 ms |
| Server-reported decode latency | 8.204 ms/token |
| Throughput | 121.887 tokens/s |
| CPU threads | 4 |
| Context size | 512 |
| GPU layers | 0 |

These values represent one initial pilot measurement, not a completed
benchmark or a reliable estimate of typical performance.

### Pending work

- Complete three independent runs.
- Measure the planned 32-, 128-, and 512-token prompt lengths.
- Collect Q8 measurements if memory and schedule permit.
- Collect peak-memory measurements.
- Analyse variability and report the measurement protocol.

### Measurement interpretation

TTFT is client-observed time to first streamed content. Decode latency
is the server-reported average milliseconds per token. Throughput is
the measured generation rate.

These metrics should not be described as pure server-side TTFT or
individual token inter-arrival times.

## 8. References and Related Notes

- `notes/DSD.md` — Decoding Speculative Decoding paper study.
- `notes/TUNA.md` — TUNA problem, motivation, and technical concepts.
- `BENCH_PLAN_2.md` — Study 2 experimental plan and daily progress.
