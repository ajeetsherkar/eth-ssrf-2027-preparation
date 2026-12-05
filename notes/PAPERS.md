# ETH SSRF — Research Paper Index

This index tracks research papers studied during ETH SSRF preparation.

| No. | Paper | Venue / Year | Research area | PDF | Study notes |
|---|---|---|---|---|---|
| 1 | Decoding Speculative Decoding | NAACL 2025 | LLM inference and speculative decoding | `papers/decoding-speculative-decoding-naacl-2025.pdf` | Mapping to be verified |
| 2 | Minos | SIGMETRICS 2026 | Systems and performance evaluation | `papers/Minos_SIGMETRICS_2026.pdf` | `notes/minos.md` |
| 3 | Scaling Laws Meet Model Architecture: Toward Inference-Efficient LLMs | ICLR 2026 | Model architecture and inference efficiency | `papers/scaling_laws_meet_model_architecture_iclr2026.pdf` | `notes/scaling_laws.md` |
| 4 | TUNA: Tuning Unstable and Noisy Cloud Applications | EuroSys 2025 | Systems performance and autotuning | `papers/TUNA_ETH.pdf` | `notes/TUNA.md` |
| 5 | PAL: A Variability-Aware Policy for Scheduling ML Workloads in GPU Clusters | SC 2024 | GPU scheduling and ML systems | `papers/PAL.pdf` | `notes/PAL.md` |
| 6 | Eva: Cost-Efficient Cloud-Based Cluster Scheduling | EuroSys 2025 | Cloud cluster scheduling and resource allocation | `papers/Eva_Cost_Efficient_Cloud_Based_Cluster_Scheduling.pdf` | `notes/eva_cloud_cluster_scheduling.md` |

## Day 10 S2 — PAL

**Selected researcher:** Shivaram Venkataraman

**Research connection:** Systems for Machine Learning; GPU scheduling, performance variability, and locality-aware resource allocation.

**Reading status:** Paper studied; main result figures 10–13 reviewed; five-line research summary documented in `notes/PAL.md`.

---

# Day 11 S2 — Consolidated Paper and Research-Group Notes

These seven entries follow Appendix I, Section 1.6. The first four are individual papers. Entries 5–7 preserve the three group/research-direction notes from the roadmap.

## 1. TUNA: Tuning Unstable and Noisy Cloud Applications (EuroSys 2025)

**Problem:** Performance noise in cloud environments can mislead autotuners, slow convergence, and cause configurations that perform inconsistently after deployment.

**Method:** TUNA combines multi-fidelity sampling, unstable-configuration detection, machine-learning-based noise modelling, and sample aggregation to identify reliable configurations.

**Evidence:** The paper reports that 5% measurement noise can cause a 2.5x slowdown in autotuning convergence. For a PostgreSQL workload, TUNA achieved 1.88x lower runtime and 2.58x lower standard deviation than traditional sampling. Its evaluation covers six workloads, three systems, two deployment regions, and two hardware setups.

**Weakness:** The notes identify limitations including unbounded noise adjustments without explicit guardrails, limited support for burstable and serverless environments, no cross-run learning, and threshold-based outlier penalties.

**Link to my work:** My TransitNexus benchmark compares PyTorch CPU and ONNX Runtime CPU. TUNA motivates me to report variability and tail latency, preserve unusual measurements, and avoid selecting a runtime based only on average latency. It also reinforces the need to document hardware, software, warm-up, and input conditions.

**One experiment I would run:** Repeat the same TransitNexus inference benchmark across independent launches under controlled conditions. Compare runtime configurations using median, standard deviation, P95, P99, and between-launch variability while recording the environment and preserving outliers.

**One question for the authors:** How could TUNA incorporate information from previous benchmark runs while distinguishing persistent configuration instability from temporary platform-level resource limitations?

**Detailed notes:** `notes/TUNA.md`
**PDF:** `papers/TUNA_ETH.pdf`

## 2. Decoding Speculative Decoding (NAACL 2025)

**Problem:** Autoregressive LLM inference generates tokens sequentially, resulting in low throughput and inefficient hardware utilization. In speculative decoding, the draft model itself can become a latency bottleneck.

**Method:** The researchers investigate draft-model design for speculative decoding. They study the effect of model depth and propose wider, shallower draft models to reduce draft-generation latency while the target model verifies proposed tokens in parallel.

**Evidence:** The notes report more than 350 experiments, including experiments with LLaMA-65B and OPT-66B target models. The paper reports up to 111% higher throughput and a 37% reduction in KV-cache requirements for its proposed designs.

**Weakness:** The reported results are based on selected models, tasks, and batch sizes, so they do not establish the same improvements for every model family or hardware platform. The study focuses on lossless speculative decoding and does not extensively investigate approximate efficient inference methods.

**Link to my work:** TransitNexus investigates inference latency, throughput, model configurations, and runtime efficiency. Although it is an object-detection pipeline rather than an LLM-serving system, the shared question is how model and execution choices affect inference performance.

**One experiment I would run:** Compare deep and wide draft-model configurations across batch sizes and hardware platforms. Measure draft latency, token acceptance rate, end-to-end throughput, and KV-cache memory to determine when a wider, shallower design is beneficial.

**One question for the authors:** How does the best depth-to-width ratio change across hardware platforms and batch sizes when both draft latency and token acceptance rate are considered?

**Authors:** Minghao Yan, Saurabh Agarwal, Shivaram Venkataraman
**Detailed notes:** `notes/DSD.md`
**PDF:** `papers/decoding-speculative-decoding-naacl-2025.pdf`
**Official paper:** https://aclanthology.org/2025.naacl-long.328.pdf

## 3. Scaling Laws Meet Model Architecture: Toward Inference-Efficient LLMs (ICLR 2026)

**Problem:** Existing scaling laws often focus on model size and training data while overlooking inference cost and the trade-off between model accuracy and inference efficiency.

**Method:** The authors propose a conditional, architecture-aware scaling law and study hidden size, MLP-to-attention ratio, and Grouped-Query Attention (GQA) to identify efficient model architectures.

**Evidence:** The notes report that optimized architectures achieve up to 2.1% higher accuracy and 42% greater inference throughput than LLaMA-3.2 under the same training budget.

**Weakness:** The study fixes the number of layers while investigating other architectural factors. Therefore, it does not establish the best layer-depth configuration or cover every possible architecture.

**Link to my work:** My TransitNexus resolution sweep showed that higher input resolution increases inference latency. My runtime and precision comparisons also examine efficiency under different configurations. This paper motivates me to study how model architecture and configuration choices affect the balance between accuracy and inference cost.

**One experiment I would run:** Extend the TransitNexus configuration study by comparing model variants or supported architectural configurations at matched accuracy targets, measuring latency, throughput, and model size.

**One question for the authors:** How would the proposed scaling law change if the number of model layers were also treated as a variable when optimizing accuracy and inference throughput?

**Authors:** Song Bian, Tao Yu, Shivaram Venkataraman, Youngsuk Park
**Detailed notes:** `notes/scaling_laws.md`
**PDF:** `papers/scaling_laws_meet_model_architecture_iclr2026.pdf`

## 4. Minos: Systematically Classifying Performance and Power Characteristics of GPU Workloads on HPC Clusters (SIGMETRICS 2026)

**Problem:** Diverse GPU workloads have different performance and power behaviours. Profiling every new workload extensively is costly, making it difficult to optimize power and performance together.

**Method:** Minos uses low-cost profiling and workload classification. It groups workloads using power-spike distributions and resource-utilization patterns, including compute-intensive, memory-intensive, and hybrid classes.

**Evidence:** Across 18 graph analytics, HPC, HPC+ML, and ML workloads, the paper reports mean prediction errors of 4% for power and 3% for performance. For predicting frequency-capping behaviour on a previously unseen application, it reduces profiling time by 89%. The notes also describe different sensitivity to GPU frequency reduction across workload classes.

**Weakness:** The results concern GPU workloads in HPC-cluster settings. They do not establish that the same classifications or prediction accuracy will transfer directly to TransitNexus or to a CPU-only environment.

**Link to my work:** My TransitNexus stage-breakdown experiment measures decoding, preprocessing, inference, NMS, ByteTrack, and event creation separately. Minos motivates me to characterize individual stages by measured resource use instead of assuming their compute, memory, or I/O behaviour.

**One experiment I would run:** Profile each TransitNexus pipeline stage separately while collecting latency and available CPU, memory, and I/O utilization measurements. Use the observations to form evidence-based stage categories and identify bottlenecks. Any GPU-specific classification would require a separate GPU experiment.

**One question for the authors:** How could Minos extend its classification approach to mixed CPU-GPU pipelines in which different stages have different resource demands?

**Authors:** Rutwik Jain, Yiwei Jiang, Matthew D. Sinclair, Shivaram Venkataraman
**Detailed notes:** `notes/minos.md`
**PDF:** `papers/Minos_SIGMETRICS_2026.pdf`
**DOI:** https://doi.org/10.1145/3805644

## 5. Group Note 1 — Systems for Machine Learning (Shivaram Venkataraman)

**Type:** Research-group synthesis, not a separate paper. The existing group note connects the work on Scaling Laws Meet Model Architecture and TUNA.

**Problem:** ML systems face connected challenges: improving inference efficiency while balancing accuracy and managing performance variability during system tuning.

**Method:** The two studied papers approach these challenges from different directions. Scaling Laws Meet Model Architecture studies architecture-aware scaling and inference efficiency. TUNA studies multi-fidelity sampling, unstable-configuration detection, noise modelling, and sample aggregation.

**Evidence:** The associated papers report up to 42% greater inference throughput for optimized architectures in the scaling-law study, and lower runtime and variability for the evaluated TUNA PostgreSQL workload. These are results from the individual papers, not results from a single group experiment.

**Weakness:** This synthesis combines two different research problems and experimental settings. It should not be treated as one unified method or as evidence that either paper's results generalize to every ML system.

**Link to my work:** TransitNexus connects to both themes through inference optimization and performance measurement. My work compares runtime configurations and studies latency, throughput, accuracy, and measurement variability.

**One experiment I would run:** Build a controlled TransitNexus configuration study that records both inference efficiency and run-to-run variability. Compare configurations using accuracy, latency percentiles, throughput, and repeated-launch measurements.

**One question for the authors:** How can architecture-aware inference optimization account for run-to-run performance variability when selecting configurations for reliable deployment?

**One question for the group:** How can performance variability be incorporated into architecture and inference-configuration optimization so that the selected configuration is both efficient and reliable?

**Researcher:** Shivaram Venkataraman
**Existing group note:** `notes/groups_note_1.md`
**Related papers:** `notes/scaling_laws.md` and `notes/TUNA.md`

## 6. Group Note 2 — PAL: A Variability-Aware Policy for Scheduling ML Workloads in GPU Clusters (SC 2024)

**Type:** Group Note 2, based on the PAL paper.

**Problem:** GPU workloads can experience performance variability even on GPUs of the same type. Traditional scheduling policies may overlook this variability when assigning jobs to GPUs.

**Method:** PAL considers both GPU performance variability and network locality when scheduling ML workloads. The group note describes K-Means clustering to group GPUs with similar variability characteristics.

**Evidence:** The paper reports improvements in job completion time and makespan compared with baseline scheduling policies. The existing reading notes review Figures 10–13, covering physical-cluster and simulation results, scheduling-policy comparisons, job waiting time, and locality penalty. Exact numerical improvements are not reproduced in the group note and are therefore not stated here.

**Weakness:** The work studies multi-GPU cluster scheduling, whereas my current TransitNexus benchmark evaluates inference on a single CPU machine. Its scheduling results cannot be directly generalized to my current measurements.

**Link to my work:** Both PAL and TransitNexus study ML-system performance and optimization. PAL broadens my understanding from single-machine inference benchmarking to workload scheduling, performance variability, and locality in multi-GPU systems.

**One experiment I would run:** As a future extension, evaluate TransitNexus under concurrent workloads and compare isolated versus shared-resource execution. Measure latency variability and throughput under controlled load. This would be a single-machine study, not a reproduction of PAL's cluster scheduler.

**One question for the authors:** How does the scheduling policy balance performance variability and network locality when those two objectives favour different GPU assignments?

**Authors:** Rutwik Jain, Brandon Tran, Keting Chen, Matthew D. Sinclair, Shivaram Venkataraman
**Research connection:** Systems for Machine Learning / Shivaram Venkataraman Systems Group
**Detailed notes:** `notes/PAL.md` and `notes/groups_note_2.md`
**PDF:** `papers/PAL.pdf`
**Paper:** https://arxiv.org/abs/2408.11919


## 7. Group Note 3 — Eva: Cost-Efficient Cloud-Based Cluster Scheduling

**Type:** Research-group paper note.

**Research connection:** Cloud computing, cluster scheduling, resource allocation, and systems performance / Shivaram Venkataraman.

**Five-line research summary:** `notes/eva_cloud_cluster_scheduling.md`

**PDF:** `papers/Eva_Cost_Efficient_Cloud_Based_Cluster_Scheduling.pdf`

**Paper:** https://arxiv.org/abs/2503.07437


**One experiment I would run:** As a future extension, evaluate inference workloads under different cloud-instance configurations and task-placement policies. Compare throughput-aware placement with a baseline using job completion time, resource utilization, interference, and infrastructure cost. Use controlled workload traces and repeated trials.

---

## Two papers selected for the application letter

1. **TUNA (EuroSys 2025):** Selected for its direct connection to benchmark reliability, performance variability, and careful experimental methodology.
2. **Decoding Speculative Decoding (NAACL 2025):** Selected for its connection to LLM inference optimization, draft-model design, latency, and throughput.

These selections reflect the papers whose methods and results are most directly connected to the research themes developed in my preparation. The other papers and group notes provide supporting context for systems performance, workload characterization, and inference efficiency.


---

## Day 16 S2 — Final Research Question

**Research question:** How do hardware and quantization choices affect inference accuracy, latency, and throughput, and how reliably can these trade-offs be measured across repeated runs?
