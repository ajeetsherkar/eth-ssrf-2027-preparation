# Decoding Speculative Decoding — S2 Paper Notes

**Paper:** Decoding Speculative Decoding
**Authors:** Minghao Yan, Saurabh Agarwal, Shivaram Venkataraman
**Venue:** NAACL 2025
**Official paper:** https://aclanthology.org/2025.naacl-long.328.pdf

## 1. Problem in my own words

Autoregressive LLM inference generates tokens sequentially, one at a time.
This leads to poor hardware utilization and low generation throughput.
Speculative decoding uses a smaller draft model to propose multiple tokens
and a larger target model to verify those tokens in parallel.
However, the draft model itself can become a latency bottleneck.
The research problem is how to design draft models that maximize throughput.

## 2. Explanation for a classmate

A large neural network normally predicts one token at a time, waiting for
each prediction before generating the next. This makes text generation
slow. Speculative decoding uses a smaller model to propose several tokens
in advance. The larger model checks these proposals together and accepts
the matching tokens. This can speed up generation while preserving output
quality, provided the smaller model is fast enough.

## 3. Five-line problem note

1. Autoregressive decoding generates one token at a time.
2. Sequential generation causes poor hardware utilization and low throughput.
3. Speculative decoding uses a smaller draft model to propose multiple tokens.
4. The target model verifies draft tokens in parallel.
5. Draft-model latency is a key bottleneck that must be reduced.

## 4. Two questions I still have

1. How does the target model verify multiple draft tokens in parallel while
   preserving the original model's output distribution?
2. Why can a wider and shallower draft model be faster than a deeper model
   with a similar number of parameters?

## 5. Key terms

- Autoregressive decoding: Generating tokens sequentially.
- Draft model: Smaller model that proposes candidate tokens.
- Target model: Main LLM that verifies proposed tokens.
- Throughput: Number of generated tokens per second.
- TAR: Tokens accepted per speculative decoding iteration.

## 6. Reading scope

This note covers the abstract and introduction only.
Detailed experimental findings and draft-model design are for later reading.

---

# Detailed Paper Study

## Section 1: Abstract — Easy Explanation

### 1. What is Speculative Decoding?

Speculative Decoding is a technique used to speed up inference
(generating predictions or responses) in Large Language Models (LLMs)
without sacrificing the target model's output quality.

Normally, autoregressive LLMs generate tokens one at a time.
Speculative decoding tries to make this process faster by using
a smaller draft model and a larger target model.

### 2. How does Speculative Decoding work?

Two models are involved:

- **Draft Model:** A smaller, faster model that proposes multiple
  speculative tokens.
- **Target Model:** The larger original LLM that verifies the
  proposed tokens.

Basic workflow:

1. The draft model generates several candidate tokens.
2. The target model verifies the proposed tokens together.
3. Matching tokens are accepted.
4. Incorrect proposals are rejected or corrected.
5. The process continues from the resulting sequence.

The target model remains responsible for maintaining its original
output distribution. Speculative decoding aims to accelerate
generation without changing the target model's output quality.

### 3. Why is the choice of Draft Model important?

The speedup provided by speculative decoding heavily depends on
the choice of the draft model.

A good draft model should:

- Generate speculative tokens quickly.
- Propose tokens that the target model is likely to accept.
- Avoid becoming a latency bottleneck.

Example:

- Draft Model A generates proposals in 5 ms.
- Draft Model B generates proposals in 30 ms.

Even if Model B has better language-modelling capability,
its higher latency may reduce the overall speedup.

The goal is to balance draft-model speed and useful predictions.

### 4. Experiments conducted by the researchers

The authors performed more than 350 experiments using:

- LLaMA-65B
- OPT-66B

Here, B means billion parameters.

The objective was to investigate the factors that affect the
performance gains of speculative decoding.

### 5. Main research findings

**Finding 1: Draft-model latency is important.**

The performance of speculative decoding depends heavily on
the latency of the draft model.

If the draft model takes too long to generate candidate tokens,
it can become a bottleneck and reduce the overall speedup.

**Finding 2: Language-modelling capability does not guarantee
better speculative-decoding performance.**

A draft model may perform well on normal language-modelling tasks,
but that does not necessarily mean it will perform well in
speculative decoding.

Other important factors include:

- Draft-model generation latency.
- Number of proposed tokens accepted by the target model.
- Overall verification and generation latency.

**Key distinction:**

Prediction quality is not the same as speculative-decoding performance.

A more accurate draft model is not automatically a faster draft model.

### 6. Proposed solution

The researchers explored a new design space for draft models
and designed hardware-efficient draft models specifically for
speculative decoding.

The focus is to design models that execute efficiently on hardware,
such as GPUs, while reducing draft-generation latency.

The important idea is to design a draft model for the actual
requirements of speculative decoding instead of selecting one
only because it performs well on normal language-modelling tasks.

### 7. Reported results

The authors report that their newly designed draft model provides
111% higher throughput than existing draft models.

**Throughput:** The number of tokens generated per unit of time.

Illustrative calculation:

If an existing approach generates 100 tokens per second,
a 111% increase would result in:

100 + (100 x 1.11) = 211 tokens per second.

This is an illustration of the percentage increase, not an
independently measured result from this paper.

The authors also report that their approach generalizes to:

- LLaMA 1
- LLaMA 2
- LLaMA 3.1
- Supervised fine-tuned (SFT) models

### 8. Abstract — Research Story

1. **Problem:** Autoregressive LLM generation is slow.
2. **Existing technique:** Speculative decoding uses a small draft
   model and a large target model.
3. **Research gap:** Choosing a suitable draft model is difficult.
   Better language-modelling capability does not guarantee better
   speculative-decoding performance.
4. **Research approach:** The authors performed more than 350
   experiments and investigated draft-model latency and performance.
5. **Proposed solution:** They designed hardware-efficient draft models.
6. **Result:** The abstract reports 111% higher throughput compared
   with existing draft models.

### 9. Important Technical Terms

| Term | Meaning |
|---|---|
| Inference | Using a trained model to generate predictions or responses |
| Autoregressive decoding | Generating tokens sequentially, one at a time |
| Draft model | Smaller model that proposes candidate tokens |
| Target model | Main LLM that verifies proposed tokens |
| Speculative tokens | Candidate tokens proposed by the draft model |
| Latency | Time required to perform an operation |
| Throughput | Number of tokens generated per unit of time |
| Hardware efficiency | How efficiently a model uses hardware resources |
| SFT | Supervised Fine-Tuning |

### 10. Abstract Knowledge Check

**Score: 5/5**

All five knowledge-check questions were answered correctly.

Key concepts understood:

- Purpose of speculative decoding.
- Responsibility of the draft model.
- Importance of draft-model latency.
- Meaning of throughput.
- Reported 111% throughput improvement.

### 11. Final Takeaway

The central message of this paper is that a good draft model
for speculative decoding should not be selected only by its
language-modelling accuracy.

Its latency, hardware efficiency, and ability to generate
acceptable speculative tokens are also important.

The authors use this insight to explore and design
hardware-efficient draft models that improve LLM inference throughput.

**Reading progress:** Abstract studied and understood.
**Next:** Study the Introduction paragraph by paragraph.


---

# Section 2: Introduction — Easy Explanation

## 1. Why is LLM inference slow?

Large Language Models (LLMs) use autoregressive decoding
to generate text.

- The model generates one token at a time.
- Each new token depends on the previously generated tokens.
- Generation continues until the response is complete.

**Problem:** Sequential token generation is hardware-inefficient.
It can lead to poor GPU resource utilization and low inference throughput.

## 2. How does Speculative Decoding help?

Speculative decoding uses two models:

- **Draft model:** A significantly smaller LLM that generates
  multiple candidate tokens.
- **Target model:** The larger original LLM that verifies
  the candidate tokens.

### Workflow

1. The prompt is processed by the target LLM (prefill).
2. The draft model generates multiple candidate tokens.
3. The target LLM verifies the proposed tokens together.
4. Matching tokens are accepted; incorrect proposals are rejected
   or corrected.
5. The process repeats until generation is complete.

This converts sequential generation on the target model into
a more hardware-friendly batched operation.

**Important:** Speculative decoding preserves the target model's
output distribution while aiming to increase throughput.

## 3. Experiments conducted

The researchers performed more than 350 experiments.
Their contribution statement specifies more than 352 experiments.

Models used:

**Target models:**
- LLaMA-65B
- OPT-66B
- Fine-tuned chat models such as Vicuna-33B

**Draft models:**
- Models from the LLaMA and OPT families.
- Draft models ranged from approximately 5x to 528x fewer
  parameters than their target models.

**Objective:** Identify the factors that determine the throughput
improvement provided by speculative decoding.

**Main finding:** Draft-model latency is a key bottleneck.

## 4. Two important research observations

### Observation 1: Model depth affects latency

The researchers observed that draft-model latency is affected
by model depth.

Even when two models have the same number of parameters,
a deeper model can have higher latency because more sequential
computation is required.

**Remember:** Greater model depth can increase draft-generation latency.

### Observation 2: Language-modelling accuracy does not guarantee
better speculative-decoding performance

A draft model with higher accuracy on normal language-modelling
tasks can achieve a similar Tokens Accepted per iteration (TAR)
to a model with lower language-modelling accuracy.

Therefore, selecting a draft model only by its language-modelling
accuracy can lead to suboptimal speculative-decoding performance.

**Key distinction:**

Language-modelling accuracy is not the same as
speculative-decoding performance.

## 5. Proposed solution: Trade depth for width

Based on these observations, the researchers propose redesigning
draft models by trading increased depth for width while retaining
approximately the same parameter count.

- Reduce model depth.
- Increase model width.
- Improve hardware efficiency.
- Reduce draft-model latency.
- Improve speculative-decoding throughput.

The paper reports that these redesigned draft models can improve
inference throughput by over 60% in the discussed experiments.

The researchers also explore pruning methods such as
Sheared-LLaMA to create smaller draft models with suitable
configurations across OPT, LLaMA and LLaMA-3.1 model families.

## 6. Main contributions of the paper

### Contribution 1: Comprehensive benchmarking

The authors report more than 352 experiments involving
LLAMA-65B and OPT-66B, studying the factors that matter when
selecting and designing draft models.

### Contribution 2: Systematic draft-model redesign

They demonstrate that selecting draft models using only
language-modelling accuracy can lead to suboptimal choices.

Their redesign improves speculative-decoding throughput
by up to 111%.

### Contribution 3: KV-cache reduction

Their design reduces KV-cache requirements by 37%.

This reduction can enable larger batch sizes and improve
serving efficiency.

They also report outperforming self-speculative decoding
in several experimental setups.

## 7. Figure 1: Normal LLM inference vs Speculative Decoding

**Normal LLM inference:**
- The prompt is processed first (prefill).
- The target LLM generates tokens sequentially:
  x1, x2, x3, x4.
- Each next token depends on the previous generation.

**Speculative decoding:**
- The prompt is processed first.
- The draft model proposes multiple tokens.
- The target LLM verifies the proposed tokens together.
- Some or all proposed tokens can be accepted.
- The next speculative iteration begins from the accepted sequence.

### Understanding TAR

TAR means Tokens Accepted per speculative decoding iteration.

The paper defines it as:

TAR = (sum of accepted tokens across all iterations) / (number of iterations)

Formula:

TAR = (k1 + k2 + ... + km) / m

Where:
- ki = Number of tokens accepted in iteration i.
- m = Total number of speculative decoding iterations.

**Example:**

Suppose three iterations accept 3, 4 and 2 tokens.

TAR = (3 + 4 + 2) / 3 = 3

Therefore, the average number of accepted tokens per iteration is 3.

## 8. Important technical terms

| Term | Meaning |
|---|---|
| Autoregressive decoding | Generating tokens sequentially |
| Prefill | Processing the input prompt and preparing KV-cache |
| Draft model | Smaller model that proposes candidate tokens |
| Target model | Main LLM that verifies candidate tokens |
| Latency | Time required to perform an operation |
| Throughput | Tokens generated per unit of time |
| Model depth | Number of sequential layers in a model |
| Model width | Size of the model's layers or hidden representations |
| TAR | Average tokens accepted per speculative iteration |
| KV-cache | Stores previously computed key and value information |
| Batch size | Number of inputs processed together |
| Pruning | Removing selected model parameters or structures |
| Self-speculative decoding | Speculative decoding using parts or versions of the same model |

## 9. Introduction — Research Story

1. **Problem:** Autoregressive decoding is sequential and
   hardware-inefficient.
2. **Existing solution:** Speculative decoding uses draft and
   target models to accelerate generation.
3. **Research gap:** Draft-model latency limits performance,
   and language-modelling accuracy alone is not a good selection criterion.
4. **Observations:** Model depth affects latency, and higher
   language-modelling accuracy does not guarantee better TAR.
5. **Proposed solution:** Design wider and shallower,
   hardware-efficient draft models.
6. **Results:** Up to 111% higher throughput and 37% lower
   KV-cache requirements, as reported by the authors.

## 10. Five key takeaways

1. Autoregressive decoding generates one token at a time.
2. Speculative decoding uses a draft model and a target model.
3. Draft-model latency is a major performance bottleneck.
4. Deeper draft models can have higher latency, even with
   similar parameter counts.
5. Wider and shallower draft models can improve hardware efficiency
   and speculative-decoding throughput.

**Reading progress:** Abstract and Introduction studied.

**Next:** Study Section 2 — Background and Motivation.


---

# Section 2: Background and Related Work

## 2.1 Background

### 1. How does an LLM generate text?

LLM inference has two main phases:

**Prefill**
- The model receives the complete input prompt.
- It processes the prompt tokens in parallel.
- It prepares the information needed for text generation.

**Autoregressive Decoding**
- The model generates one token at a time.
- Each new token depends on the previous tokens.
- This sequential process can be slow and is often memory-bandwidth-bound on modern GPUs.

### 2. What is Speculative Decoding?

Speculative decoding uses two models to speed up text generation:

- **Draft model:** A smaller, faster model that proposes multiple tokens.
- **Target model:** The larger model that verifies the proposed tokens together.

**Basic process:**
1. The draft model proposes multiple tokens.
2. The target model verifies those tokens in parallel.
3. Accepted tokens are kept.
4. If a token is rejected, the target model provides the correct continuation.

If more than one token is accepted on average, speculative decoding can potentially improve generation speed.

**Important:** The number of accepted tokens strongly affects the speed-up.

### 3. Main research objective

The authors aim to:
- Identify performance bottlenecks in speculative decoding.
- Understand how draft-model selection affects throughput.
- Design better draft models to maximize generation speed.

## 2.2 Related Work

Researchers have explored two main areas:

### A. LLM Inference Optimization

| Technique | Main idea |
|---|---|
| Orca | Better GPU utilization |
| PagedAttention | More efficient memory management |
| FlashDecoding | Faster LLM decoding |
| DeepSpeed Inference | Optimized model inference |

Other work explored model pruning and using shallower, wider neural networks.

### B. Improving Speculative Decoding

| Method | Simple explanation |
|---|---|
| Continuous draft training | Train the draft model using target-model outputs to improve token acceptance. |
| Predictive Pipeline Decoding (PPD) | Use early exits from the target model to generate draft tokens. |
| Draft & Verify | Combine early-exit predictions with verification. |
| Medusa | Add multiple generation heads to the target model. |
| Encoder-decoder draft model | Use a separate encoder-decoder model to generate draft tokens. |
| Draft model distillation | Train a smaller draft model using knowledge from a larger model. |

**Limitation of early-exit methods:** They still need to execute a significant portion of the target model, which limits their possible latency improvement.

### 3. Main Research Gap

Previous studies proposed many ways to improve speculative decoding.

However, this paper focuses on a specific question:

**How does the choice and architecture of the draft model affect overall speculative decoding throughput?**

The authors use benchmarking to understand this relationship and design draft models that maximize throughput.

## Quick Revision: Five Key Points

1. **Prefill:** Processes the complete input prompt in parallel.
2. **Autoregressive decoding:** Generates tokens one by one.
3. **Speculative decoding:** A small draft model proposes tokens; a large target model verifies them.
4. **Acceptance rate:** More accepted tokens can lead to better speed-up.
5. **Research objective:** Find draft-model designs that improve speculative decoding throughput.

**Reading progress:** Section 2 — Background and Related Work studied.

**Next:** Read the paper's method section and identify the variables that control speculative-decoding speed-up.

---

# Section 3: Understanding Speculative Decoding

This section explains why speculative decoding can become slow and how draft-model architecture affects its performance.

## 3. Experimental Setup

The authors tested speculative decoding using:

- **Target models:** OPT-66B and LLaMA-65B.
- **Draft models:** OPT-125M, 350M, 1.3B, 2.7B and 6.7B; LLaMA-7B and 13B.
- **Hardware:** 4 NVIDIA A100 GPUs (80 GB each).
- **Batch size:** 1.
- **Datasets:** MMLU, HellaSwag and Chatbot Arena.

### Important performance metrics

1. **Throughput:** Number of tokens generated per second.
2. **TAR (Tokens Accepted per Round):** Number of draft tokens accepted by the target model per verification round.

The main goal is to improve throughput.

## 3.1 Bottlenecks in Speculative Decoding

The draft model generates tokens sequentially, one at a time, while the target model verifies multiple proposed tokens together.

This makes draft-model generation a major performance bottleneck.

### Example from Figure 4

| Draft model | Draft generation latency |
|---|---:|
| OPT-125M | 6.23 ms |
| OPT-6.7B | 18.56 ms |

- Larger draft models generally take longer to generate tokens.
- Even small draft models need time because generation is sequential.
- The target model verifies the proposed tokens together in one operation.

**Key takeaway:** Draft-model latency is one of the biggest bottlenecks in speculative decoding.

## 3.2 Understanding Draft Model Latency

The authors noticed that **OPT-350M had almost the same draft latency as OPT-1.3B**, even though OPT-1.3B is almost four times larger.

This showed that model architecture matters, not just parameter count.

The authors performed three experiments:

### Experiment 1: Same parameter count, different depth and width

- Kept the model size around 350M parameters.
- Changed the number of layers and attention heads.
- Models with fewer layers had lower decoding latency.

**Conclusion:** A shallower model can generate tokens faster even with a similar parameter count.

### Experiment 2: Increased model depth

- Kept layer width fixed.
- Increased the number of layers from 4 to 24.
- Decoding latency increased as the number of layers increased.

**Conclusion:** More layers generally mean higher autoregressive decoding latency.

### Experiment 3: Increased model width

- Kept model depth fixed.
- Increased attention heads from 16 to 36.
- Latency remained almost constant, even though the model became larger.

**Conclusion:** Increasing model width can be more latency-efficient than increasing depth.

### Remember

- More depth = higher decoding latency.
- More width = latency can remain almost constant.
- Model architecture matters, not just model size.

## 3.3 Understanding Draft Model TAR

The authors investigated whether higher task accuracy also means higher TAR.

**Surprising observation:** Higher model accuracy does not necessarily mean higher TAR.

- Task accuracy measures how correctly a model performs a particular task.
- TAR measures how many draft tokens match and are accepted by the target model.
- A model can perform well on a task but still predict different tokens from the target model.

**Key takeaway:** Model accuracy alone is not enough to select a good draft model. We must also consider draft-model latency and TAR.

## Quick Revision: Seven Important Points

1. **Throughput:** Number of tokens generated per second.
2. **TAR:** Average number of draft tokens accepted per verification round.
3. **Main bottleneck:** Draft-model autoregressive generation latency.
4. **Model depth:** Increasing the number of layers increases decoding latency.
5. **Model width:** Increasing attention heads can increase model size without significantly increasing latency.
6. **Accuracy vs TAR:** Higher task accuracy does not guarantee higher TAR.
7. **Good draft model:** Should balance low generation latency and high token acceptance.

## Main Research Finding

Existing draft models are not necessarily designed to maximize speculative-decoding throughput.

The authors investigate designing **wider and shallower draft models** to improve hardware efficiency and generation speed.

**Reading progress:** Section 3 — Understanding Speculative Decoding studied.

**Next:** Study the paper's proposed draft-model design and understand how the authors improve throughput.


---

# Section 4: Draft Model Design for Speculative Decoding


## 1. Research Question

The authors investigate whether a draft model can provide a similar Token Acceptance Rate (TAR) with lower inference cost.

Main idea: Design a wider and shallower draft model to reduce latency and improve speculative decoding throughput.

- Draft model: Predicts upcoming tokens.
- Target model: Verifies the predicted tokens.
- TAR: Measures how many draft tokens are accepted by the target model.
- Throughput: Number of tokens generated per second.

## 2. Method and Model Design

The authors use structured pruning through Sheared-LLaMA to create smaller models from LLaMA-7B.

- They use 0.4B tokens from the RedPajama dataset for pruning.
- They skip the expensive fine-tuning stage using another 50B tokens. Hence, the name NoFT.
- Their goal is to reduce model depth while increasing width and keeping parameter count roughly similar.

Deep vs wide comparison:

| Model | Layers | Attention heads | Intermediate size | Model dimension |
|---|---:|---:|---:|---:|
| NoFT-1.3B | 24 | 16 | 5504 | 2048 |
| NoFT-Wide-1.3B | 12 | 20 | 9280 | 2560 |

The wide model has half the layers but larger internal dimensions.

## 3. Experimental Results

### A. Deep vs wide models

On MMLU:
- NoFT-1.3B had approximately 3% higher TAR.
- NoFT-Wide-1.3B reduced draft latency by 49%.
- Overall throughput improved by 41%.
- The paper reports up to 30% higher throughput in its wider-model comparisons using only 0.8% of the training tokens used for Sheared-LLaMA-1.3B.

### B. Draft model scaling

The authors tested three wider models:

| Model | Layers |
|---|---:|
| NoFT-Wide-796M | 5 |
| NoFT-Wide-543M | 3 |
| NoFT-Wide-290M | 1 |

Findings:
- Wide-796M achieved 20% more throughput than Wide-1.3B.
- It achieved up to 60% improvement over Sheared-LLaMA-1.3B.
- Wide-543M achieved up to 40% improvement over Sheared-LLaMA-1.3B.
- Reducing the model below 5 layers caused a significant drop in alignment capability and TAR.

### C. Temperature experiments

They tested temperature values of 0.5 and 1.0 on:
- MMLU
- HellaSwag
- Chatbot Arena

NoFT-Wide-796M achieved approximately 97% to 111% higher throughput than the existing fine-tuned model in the reported comparisons.

### D. Batch size and KV cache

- The wider 1.3B model reduced KV-cache memory by more than 37%.
- The authors tested batch sizes 1, 4, 16 and 32.
- Autoregressive decoding latency changed only slightly as batch size increased in this experiment.

### E. LLaMA 3.2 experiment

They tested Wide-829M with LLaMA-3.1-8B as the target model.

- 42.6% higher throughput than LLaMA-3.2-1B.
- 51.8% higher throughput than self-speculative decoding.
- They used 1 million tokens for distillation to recover TAR after pruning.

### F. Ablation studies

- **Different target models:** NoFT-Wide-796M achieved similar TAR with LLaMA-65B and LLaMA-2-70B target-model experiments.
- **Fine-tuned models:** It achieved up to 45% higher throughput than Tiny-LLaMA-1.1B in the reported comparison, despite having lower TAR on some datasets.
- **Self-speculative decoding:** It achieved up to 53% higher throughput in the reported comparison on CNNDM and XSum.

## 4. Experimental Variables

The authors varied:

- Model depth: 24, 12, 5, 3 and 1 layers in the reported configurations.
- Model width: Attention heads, intermediate size and model dimension.
- Draft model size: 1.3B, 796M, 543M and 290M configurations.
- Temperature: 0.5 and 1.0.
- Batch size: 1, 4, 16 and 32.
- Target model: LLaMA-65B, LLaMA-2-70B, LLaMA-3.1-8B and Vicuna 33B in different experiments.
- Dataset/task: MMLU, HellaSwag, Chatbot Arena, CNNDM and XSum.
- Comparison strategy: Existing draft models, fine-tuned models and self-speculative decoding.

They measured throughput, TAR, draft latency, autoregressive decoding latency and KV-cache memory.

## 5. Limitations: What the Evidence Does Not Show

- **Hardware:** The provided results do not establish that the same speed-ups will occur on every hardware platform or inference engine.
- **Tasks:** Results are based on selected datasets and prompts. They do not prove the same improvement for every language task.
- **Batch size:** The batch-size experiment covers 1, 4, 16 and 32; it does not establish performance for all batch sizes or workloads.
- **Model quality:** Higher throughput does not automatically mean better response quality or higher task accuracy.
- **Model depth:** Reducing layers too much can reduce TAR and alignment capability. The paper reports that target-model latency takes over 80% of decoding-cycle time in the five-layer setting.
- **Generalization:** Results on the tested LLaMA model families do not prove that the same architecture will work equally well for every model family.
- **Trade-off:** A faster draft model is useful only when its reduction in latency is not outweighed by a reduction in accepted tokens.

## 6. Personal Research Question

**One thing I would test myself:** I would compare deep and wide draft models across different batch sizes and hardware platforms while measuring draft latency, TAR, end-to-end throughput and KV-cache memory. This would help determine whether the wide-and-shallow design provides consistent benefits under different deployment conditions.

---

# Section 5: Conclusion

## 1. Main Findings

The authors conducted large-scale experiments to understand how to improve speculative decoding throughput.

Key findings:

- Draft-model language-model accuracy does not strongly correlate with speculative decoding performance.
- Model depth is a major bottleneck for draft-model latency.
- More layers generally increase decoding latency.
- Wider and shallower draft models can improve throughput.
- The proposed models achieved up to 111% higher throughput than existing models.
- The approach also worked with supervised fine-tuned target models and state-of-the-art models in the reported experiments.

## 2. Main Limitation

- The research focuses on lossless speculative decoding.
- Lossless means preserving the target LLM's original output distribution.
- The authors do not extensively study approximate efficient inference algorithms.
- Exploring these other approaches is left for future research.

## 3. Acknowledgements

The authors acknowledge:

- NSF Diamond Project for research support and funding.
- Kangwook Lee for helpful suggestions.
- NERSC for computing resources.
- NSF CloudLab for additional computational resources.

This section gives credit to the people and organizations that supported the research.

## 4. Final Takeaways

1. Higher draft-model accuracy does not guarantee better speculative decoding.
2. Model depth increases draft-model latency.
3. Wider and shallower models can improve throughput.
4. The proposed approach achieved up to 111% higher throughput.
5. The study focuses on lossless speculative decoding.

**One-line conclusion:** Designing wider and shallower draft models can reduce latency and improve speculative decoding throughput while preserving the target model's output distribution.


# Appendix A: More Experiment Results

## 1. Draft Model Latency (Table 11)

Latency is the time taken by a draft model to generate tokens.

| Model | Latency (ms) |
|---|---:|
| OPT-125M | 6.23 |
| OPT-350M | 11.74 |
| OPT-1.3B | 12.64 |
| OPT-2.7B | 16.35 |
| OPT-6.7B | 18.56 |

**Finding:** Larger models generally have higher generation latency. Smaller models generate tokens faster.

## 2. OPT Analysis (Section A.1)

- As model size increases, Token Acceptance Rate (TAR) generally increases.
- However, throughput generally decreases because larger models have higher inference latency.
- Higher TAR does not always mean higher throughput.
- Draft-model latency takes a significant amount of time during speculative decoding.

**Key point:** A good draft model should balance low latency and a good TAR.

## 3. Model Accuracy vs TAR (Figure 8)

- The researchers compared task accuracy with TAR on the MMLU benchmark.
- Higher TAR does not necessarily mean higher task accuracy.
- Accepting more draft tokens does not automatically make the model more accurate.

## 4. Draft and Target Latency (Figure 9)

- Target latency is the time taken to verify generated tokens.
- Draft latency is the time taken to generate candidate tokens.
- Draft generation consumes a significant amount of time.

**Finding:** Reducing draft-model latency can improve overall speculative decoding speed.

## 5. Choosing the Right Draft Model (Discussion)

There are two important trade-offs:

- **Larger draft model:** May provide a higher TAR but also increases latency.
- **Smaller draft model:** Generates tokens faster but may have a lower TAR.

The goal is to balance both latency and TAR.

## 6. Required TAR to Match Throughput (Figures 10 and 11)

- Larger draft models need a higher TAR to match the throughput of smaller models.
- Some large models require a TAR greater than the maximum lookahead length of 8.
- In such cases, matching the smaller model's throughput becomes impractical.

**Finding:** Simply increasing draft-model size does not guarantee better performance.

## 7. Future Draft Model Design (Section B.1)

The researchers explore changing two model properties:

- **Depth:** Number of layers in the model.
- **Width:** Size of each layer.

They experiment with different depth and width combinations while keeping the total parameter count nearly constant.

**Goal:** Design a draft model that generates tokens quickly without losing too much TAR.

## 8. Simplifying the Analytical Model (Section D)

The researchers developed a mathematical model to estimate speculative decoding throughput using:

- Draft-model latency.
- Target-model latency.
- TAR (average number of accepted tokens).

They compared predicted throughput with actual measured throughput.

**Result:** The maximum observed difference was only 3.5%, showing that the analytical model predicts throughput quite accurately in the reported experiments.

## 9. Final Takeaways

1. Larger draft models generally have higher latency.
2. Higher TAR does not always mean higher throughput.
3. Draft-model latency is an important factor in speculative decoding speed.
4. Higher TAR does not necessarily mean higher task accuracy.
5. A good draft model balances latency and TAR.
6. The analytical model had a maximum observed error of only 3.5%.

**One-line conclusion:** The best draft model is not necessarily the biggest one; it should generate tokens quickly while maintaining a good token acceptance rate.
