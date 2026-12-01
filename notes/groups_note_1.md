# Group Note #1 — Systems for Machine Learning

**Researcher:** Shivaram Venkataraman
**Paper:** Scaling Laws Meet Model Architecture: Toward Inference-Efficient LLMs
**Authors:** Song Bian, Tao Yu, Shivaram Venkataraman, Youngsuk Park
**Venue:** ICLR 2026

1. **Problem:** Increasing LLM size can improve performance, but it also makes inference more expensive, creating a trade-off between accuracy and inference efficiency.

2. **Method:** The researchers develop an architecture-aware scaling law and study hidden size, MLP-to-attention ratio, and Grouped-Query Attention (GQA) to identify efficient model architectures.

3. **Result:** Their optimized architectures achieve up to 2.1% higher accuracy and 42% greater inference throughput than LLaMA-3.2 under the same training budget.

4. **Weakness:** The experiments fix the number of layers while studying other architectural factors, so they do not establish the best layer-depth configuration.

5. **Relation to my work:** My TransitNexus project compares FP32 and INT8 inference, latency, throughput, and model size. This paper motivates me to investigate how architectural choices and inference optimization can improve efficiency while maintaining model accuracy.

---

## Additional Paper Studied — Paper #2

**Paper:** TUNA: Tuning Unstable and Noisy Cloud Applications

**Authors:** Johannes Freischuetz, Konstantinos Kanellis, Brian Kroth, Shivaram Venkataraman

**Venue:** EuroSys 2025

1. **Problem:** Performance noise in cloud environments can mislead autotuners, causing slow convergence and configurations that perform inconsistently after deployment.

2. **Method:** TUNA combines multi-fidelity sampling, unstable-configuration detection, machine-learning-based noise modeling, and sample aggregation to identify reliable configurations.

3. **Result:** The paper reports that 5% measurement noise can cause a 2.5x slowdown in autotuning convergence. For a PostgreSQL workload, TUNA achieved 1.88x lower runtime and 2.58x lower standard deviation than traditional sampling.

4. **Weakness:** The approach still has limitations, including no explicit guardrails for noise adjustments and limited support for burstable and serverless environments.

5. **Relation to my work:** My TransitNexus benchmark compares PyTorch and ONNX Runtime inference. TUNA motivates me to measure performance variability through repeated runs, standard deviation, P95 and P99 latency, rather than choosing a runtime based only on average speed.
