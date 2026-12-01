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
