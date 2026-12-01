# Scaling Laws Meet Model Architecture: Toward Inference-Efficient LLMs

**Conference:** ICLR 2026

1. **Problem:** Existing scaling laws mainly focus on model size and training data, often overlooking inference cost and the trade-off between model accuracy and inference efficiency.

2. **Method:** The authors study hidden size, MLP-to-attention ratio, and Grouped-Query Attention (GQA), and propose a conditional scaling law that includes architectural factors.

3. **Result:** Their experiments show that optimized architectures can achieve up to 2.1% higher accuracy and 42% greater inference throughput than LLaMA-3.2 under the same training budget.

4. **Weakness:** The study fixes the number of layers and focuses on selected architectural factors, so it does not cover every possible model architecture.

5. **Relation to TransitNexus S1:** Our resolution sweep showed that higher input resolution increases inference latency. Similarly, this paper shows that model architecture and configuration affect inference efficiency. Both demonstrate the importance of choosing configurations carefully.

**Question for the authors:**

How would the proposed scaling law change if the number of model layers were also treated as a variable when optimizing accuracy and inference throughput?
