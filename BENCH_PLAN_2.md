# Study 2 — CPU-Only LLM Inference Benchmark Plan

## 1. Research Question

How do prompt length and model quantization affect CPU-only LLM inference latency, generation throughput, and memory consumption on an Apple M2 Mac with 8 GB unified memory?

## 2. Motivation

Study 1 examined inference performance for a computer-vision model. Study 2 extends the performance-evaluation work to small language models.

The experiment will investigate the distinction between prompt processing (prefill) and token generation (decode), while measuring the effects of prompt length and quantization under constrained hardware conditions.

This is a controlled, single-machine experiment. Results will not be presented as representative of all Apple Silicon systems or general LLM deployments.

## 3. Selected Approach

- Study option: Option A — small CPU-based LLM inference.
- Runtime: llama.cpp.
- Hardware: Apple M2 MacBook Air, 8 CPU cores, 8 GB unified memory.
- Execution: CPU-only; Metal/GPU offloading disabled.
- Model: one compatible 0.5B–1B parameter model, subject to availability and memory feasibility.
- Quantization: Q4 is required; Q8 is an optional extension using the same model, only if safely feasible.

The exact model name, GGUF files, quantization types, runtime version, and download source must be recorded before benchmarking. Do not assume that a model or quantization variant is compatible until verified.

## 4. Hardware and Feasibility Constraints

The machine has 8 GB unified memory. Operating-system and runtime memory use must be considered before loading a model.

Feasibility rules:

1. Begin with a small Q4 model.
2. Verify successful model loading and CPU-only execution.
3. Check process memory and system memory pressure.
4. Attempt Q8 only if sufficient memory headroom remains.
5. Stop a configuration if it causes sustained memory pressure, swapping, instability, or system responsiveness problems.
6. If Q8 is not feasible, document the limitation and revise the comparison to a Q4-only prompt-length study. Do not silently substitute a different model.

Record machine specifications and available memory at the start of each experiment session.

## 5. Experimental Variables

### Independent variables

- Prompt length: 32, 128, and 512 tokens.
- Quantization: Q4 required; Q8 optional, conditional on memory feasibility.

Prompt lengths refer to actual model-token counts, not character counts. Verify token counts using the selected model's tokenizer or the runtime's tokenization facility.

### Controlled variables

Keep the following consistent across configurations:

- Model family and architecture.
- Model version and tokenizer.
- Prompt content and token-count construction method.
- System prompt and generation settings.
- Maximum generated-token count.
- CPU-only execution.
- Runtime version and command configuration.
- Warm-up and timed-iteration procedure.
- Background workload as far as practical.

Record any unavoidable differences.

## 6. Metrics

Collect the following metrics where the runtime and measurement method permit:

1. Time to First Token (TTFT): time from request submission until the first generated token is received.
2. Decode latency: time per generated token after the first token.
3. Generation throughput: generated tokens per second.
4. Peak process memory: maximum resident set size (RSS) during the measured request.
5. Model file size and quantization configuration.
6. Prompt-token count and generated-token count.

Keep prefill and decode measurements distinct. Do not label total request latency as TTFT.

For streaming measurements, use a local llama.cpp server or a small client adapter that records request start and token-arrival timestamps. Validate the timing method before collecting benchmark data. If exact per-token timing cannot be captured reliably, report the metrics that can be measured and explicitly document the limitation.

## 7. Benchmark Design

Initial target:

| Dimension | Planned configurations |
|---|---|
| Prompt lengths | 32, 128, 512 tokens |
| Quantization | Q4 required; Q8 optional if feasible |
| Independent runs | 3 per configuration |
| Warm-up | 5 requests per run |
| Timed iterations | 15 requests per run |
| Runtime | llama.cpp, CPU-only |

The required Q4 baseline produces three configurations and 135 timed requests (3 prompt lengths × 3 independent runs × 15 requests). If Q8 is also feasible, the expanded design produces six configurations and 270 timed requests.

An independent run means a separately launched benchmark process/session. Preserve run identifiers so repeated requests within a run are not mistaken for independent runs.

Use the same prompt-generation procedure and fixed generation settings for every comparable configuration.

## 8. Harness Reuse and Implementation

The existing TransitNexus benchmark harness contains generic timing and result-saving functionality:

- `run(fn, inputs, warmup_iters, iters)` measures individual function-call latency.
- `save(latencies_ms, output_dir, metadata)` saves raw latency samples, summary statistics, and metadata.
- `env_info()` records environment information.

Reuse only the generic timing, saving, and environment-information components where appropriate. The existing YOLO/ONNX-specific CLI and runners are not directly reusable as an LLM benchmark.

Create an LLM-specific adapter in the TransitNexus repository. It should invoke the selected llama.cpp interface, capture request and token timing, collect memory measurements, and associate every observation with its configuration and run identifier.

Do not modify the original generic harness unless a specific change is justified and separately reviewed.

## 9. Data Collection and Provenance

Store Study 2 benchmark code, raw CSV results, metadata, and generated figures in:

`~/transitnexus-sih/research/benchmark/`

Use a dedicated Study 2 subdirectory to keep these outputs separate from Study 1.

Each run should record:

- Timestamp and run identifier.
- Model name, source, file size, and quantization.
- Model file checksum where practical.
- llama.cpp version and build/backend information.
- CPU-only configuration and GPU-offload setting.
- Prompt-token count and generated-token count.
- Warm-up and timed-iteration counts.
- Raw TTFT and decode measurements, where available.
- Throughput and peak RSS.
- Machine and software environment information.
- Any errors, interruptions, or deviations.

Do not discard failed or incomplete runs. Record their status and reason separately.

Research interpretation, paper connections, experiment decisions, and application-preparation notes belong in:

`~/eth-ssrf-2027-preparation/`

Maintain the existing separation between the two repositories.

## 10. Analysis Plan

For each configuration, report:

- Number of successful and failed requests.
- Mean and standard deviation where appropriate.
- Median, p50, p95, and p99 for latency measurements.
- Generation throughput.
- Peak process RSS.
- Variation across independent runs.

Compare prompt lengths within each quantization and compare quantizations only when model identity and other controlled settings match.

Show raw observations and per-run summaries where practical. Interpret differences cautiously, especially if independent-run variation is large.

Do not claim statistical significance from descriptive comparisons alone.

## 11. Expected Limitations

- Only one Apple M2 machine with 8 GB unified memory is tested.
- A small model does not represent larger production LLMs.
- CPU-only results do not describe GPU or Metal performance.
- Quantization may affect model behavior as well as resource use.
- Runtime overhead and background system activity can influence measurements.
- Memory measurements on macOS may not capture every aspect of unified-memory pressure.
- Limited independent runs restrict generalization.
- Q8 may not be feasible on the available hardware.

These limitations must be reflected in the final report.

## 12. Success Criteria

The experiment is considered successfully completed when:

1. At least one compatible small model runs reliably with CPU-only execution.
2. The exact model and runtime configuration are documented.
3. Prompt token counts are verified.
4. Raw measurements and environment metadata are saved.
5. At least three independent runs are completed for each retained configuration, where feasible.
6. The analysis distinguishes prefill/TTFT from decode behavior where measurement permits.
7. Memory feasibility and failed configurations are documented.
8. The experiment can be reproduced from the recorded instructions.

A Q4-only experiment can still be useful if Q8 is infeasible, provided the revised scope and limitation are stated clearly.

## 13. Execution Schedule — 2.5 Days

### Day 1 — Setup and pilot

- Install or build llama.cpp.
- Verify CPU-only execution.
- Select and verify the model.
- Record model provenance and checksums.
- Implement the LLM-specific benchmark adapter.
- Run a small pilot and validate timing and memory collection.

### Day 2 — Main benchmark

- Run the feasible prompt-length and quantization configurations.
- Complete independent repetitions.
- Save raw results and metadata after each run.
- Check for incomplete measurements, memory pressure, and configuration errors.

### Day 2.5 — Analysis and documentation

- Validate and aggregate raw results.
- Calculate descriptive statistics.
- Generate comparison figures.
- Document limitations and deviations.
- Prepare the Study 2 findings and paper connections in the ETH preparation repository.

## 14. Scope Control

The experiment is deliberately limited to one small model, CPU-only execution, three prompt lengths, and one required quantization level (Q4). Q8 is optional and must not compromise the required Q4 runs or the 2.5-day schedule.

Do not add multi-model comparisons, GPU benchmarking, distributed inference, fine-tuning, or broad serving-load experiments within this study.

If setup or memory constraints threaten the schedule, reduce the number of configurations transparently rather than weakening measurement quality or hiding failed runs.

## Day 14 — S1 Setup Outcome

- **Worked:** Installed llama.cpp 1.1.0, downloaded and loaded Qwen2.5-0.5B-Instruct in Q4_K_M and Q8_0, verified CPU-only generation, implemented streaming measurement and environment logging, and saved the first Q4 pilot measurement.
- **First Q4 pilot:** 32 prompt tokens, 32 generated tokens, client TTFT 164.613 ms, decode latency 8.204 ms/token, throughput 121.887 tokens/s; 4 CPU threads, context 512, GPU layers 0.
- **Limitations / pending:** Only one official Q4 measurement has been recorded; three independent runs, the 32/128/512 prompt-length benchmark, Q8 measurements, and peak-memory collection remain pending. The initial port 8080 was occupied, so the server was started on port 8081.

## Day 14 — S2 Literature Connection (45 min)

### Papers reviewed

1. **Decoding Speculative Decoding (NAACL 2025)**
   - Finding: Draft-model generation latency can become a bottleneck in speculative decoding.
   - The study shows that model depth and width influence decoding latency and that faster draft models can improve overall throughput.
   - Connection: This motivates measuring decode latency and throughput across different LLM configurations in Study 2.

2. **TUNA: Tuning Unstable and Noisy Cloud Applications (EuroSys 2025)**
   - Finding: Measurement noise can slow performance tuning and lead to unreliable configuration choices.
   - The paper proposes multi-fidelity sampling, unstable-configuration detection, and noise adjustment.
   - Connection: This motivates repeated independent benchmark runs, variability analysis, and reliable performance reporting in Study 2.

### Three-line literature connection

1. Speculative Decoding shows that generation latency is an important inference bottleneck, motivating my measurement of decode latency and throughput across Q4 and Q8 quantization levels.
2. TUNA demonstrates how measurement noise can mislead performance evaluation, motivating repeated independent runs and variability analysis rather than relying on a single measurement.
3. Together, these papers motivate evaluating both inference efficiency and measurement reliability when comparing quantization levels and prompt lengths on my Apple M2 system.

### Study 2 research question

How do prompt length and quantization level (Q4_K_M vs Q8_0) affect CPU-based LLM inference latency, throughput, and memory usage on an Apple M2 system with 8 GB unified memory?

### Scope and current status

- Model: Qwen2.5-0.5B-Instruct
- Runtime: llama.cpp, CPU-only
- Quantization: Q4_K_M and Q8_0
- Prompt lengths planned: 32, 128, and 512 tokens
- Metrics: Client-observed TTFT, server-reported decode latency, throughput, and memory usage
- Current evidence: One initial Q4 pilot measurement at 32 prompt tokens.
- Pending: Independent repetitions, remaining prompt lengths, Q8 measurements, and peak-memory collection.

**S2 output:** Two-paper literature connection note and a defined Study 2 research question.
**Detailed literature analysis:** `notes/study2_literature_connection.md`

## Day 14 — S3 Inference Fundamentals (60 min)

- **Selected option:** A — Memory-bound decoding, KV cache, and CPU threading.
- **Part 1:** Studied prefill versus decode, KV-cache reuse, memory-bound inference, and why additional CPU threads may benefit prefill more than decode.
- **Part 2:** Documented the autoregressive token-generation loop, including prefill, KV-cache initialization, sequential decoding, and stopping conditions.
- **Part 3 predictions:** Q4 at 512 prompt tokens — predicted TTFT 250 ms and decode latency 9.5 ms/token; Q8 at 32 prompt tokens — predicted decode latency 10 ms/token.
- **Prediction rationale:** Longer prompts increase prefill workload and KV-cache requirements; larger Q8 weights may increase memory traffic.
- **Part 4 memory audit:** Confirmed 8 GB physical memory, 53% system-wide free memory at measurement time, and 119.94 MB allocated swap out of 1,024 MB.
- **Inference server observed:** Q4 llama-server, PID 6457, port 8081, 4 CPU threads, context 512, GPU layers 0.
- **Memory-monitoring approach:** Compare memory pressure, swap usage, process RSS, latency, and request stability during Q4/Q8 inference.
- **Limitations:** Memory observations are system-level snapshots, not isolated peak-memory measurements. Predictions remain unvalidated until benchmark runs are completed.

**S3 output:** Inference fundamentals notes, token-generation-loop representation, numerical predictions, and a practical memory-monitoring plan.

**Detailed session notes:** `notes/study2_inference_fundamentals.md`

## Day 14 — S4 Math and Statistics: Queues and Saturation (30 min)

- **Part 1:** Defined utilisation as rho = lambda / mu and explained why waiting time increases sharply as utilisation approaches 1.
- **Part 2:** Completed the M/M/1 example using a fixed service rate of 10 requests/second:
  - 50% utilisation: arrival rate 5 requests/second; mean time in system 0.2 seconds.
  - 80% utilisation: arrival rate 8 requests/second; mean time in system 0.5 seconds.
  - 95% utilisation: arrival rate 9.5 requests/second; mean time in system 2 seconds.
- **Part 3:** Connected queue saturation to the Study 2 LLM load test: increasing request arrival rate towards service capacity may increase queueing delay and end-to-end latency.
- **Model limitation:** M/M/1 is a simplified theoretical model; actual LLM server behaviour must be measured experimentally.

**S4 output:** Worked M/M/1 example table and written connection to the planned load test.

**Detailed session notes:** `notes/study2_queueing_saturation.md`
