# PAL Paper — Simple Explanation and Research Notes

**Paper title:** PAL: A Variability-Aware Policy for Scheduling ML Workloads in GPU Clusters

**Authors:** Rutwik Jain, Brandon Tran, Keting Chen, Matthew D. Sinclair, and Shivaram Venkataraman

**Venue:** SC 2024

**Research area:** GPU scheduling, ML systems, performance variability, and cluster resource optimization.

**Paper:** https://arxiv.org/abs/2408.11919

---

## 1. What Problem Are the Researchers Solving?

Large AI models need powerful GPUs for training and execution. Companies and research centres often have many GPUs connected together in a cluster.

However, not every GPU performs at exactly the same speed, even when the GPUs are of the same type.

For example:

- GPU A completes a task in 10 seconds.
- GPU B completes the same task in 13 seconds.
- GPU C completes it in 11 seconds.

This difference is called **performance variability**.

If a scheduling system assigns jobs without considering these differences, some jobs may take longer than expected, GPUs may be underused, and the entire cluster can become less efficient.

The paper focuses on making GPU scheduling smarter.

## 2. What Is GPU Scheduling?

Imagine a college computer lab with 100 computers and 20 students who need to complete projects.

A scheduler decides:

- Which student gets which computer?
- Which task runs first?
- How should available computers be used efficiently?

GPU scheduling does the same thing, but for machine-learning workloads running across GPUs.

The goal is to finish jobs faster and use GPU resources efficiently.

## 3. What Are PM-First and PAL?

### PM-First (Performance Variability First)

- Measures how much GPU performance varies.
- Identifies applications that are sensitive to performance variation.
- Assigns applications to GPUs based on their performance-variability characteristics.

**Simple meaning:** Choose GPUs by considering how consistently they perform.

### PAL (Performance Variability and Locality)

PAL improves PM-First by considering two things together:

1. **Performance variability:** How much GPU performance changes.
2. **Locality:** How close GPUs are to each other in the cluster's network.

When multiple GPUs work together, they need to communicate. If they are far apart in the network, communication can take longer.

PAL tries to select GPUs that provide both stable performance and efficient communication.

### Difference Between PM-First and PAL

| PM-First | PAL |
|---|---|
| Focuses on performance variability. | Considers performance variability and locality. |
| Uses GPU performance-variability profiles. | Balances GPU variability with network communication costs. |
| Can overlook communication overhead. | Accounts for communication locality when scheduling. |

## 4. What Is K-Means Doing Here?

The researchers use K-Means clustering to group GPUs with similar performance-variability characteristics.

Imagine 100 GPUs:

- Group 1: GPUs with low performance variation.
- Group 2: GPUs with medium variation.
- Group 3: GPUs with high variation.

K-Means helps organize GPUs into such groups, making scheduling more efficient.

The paper also uses locality information to make GPU allocation decisions.

## 5. Main Results

### PAL Compared with Tiresias

The paper reports the following improvements:

| Metric | Reported improvement |
|---|---:|
| Geometric mean 99th-percentile job completion time | 41% |
| Average job completion time | 42% |
| Makespan | 47% |
| Average JCT on the physical 64-GPU cluster | 24% |

These are results reported by the paper, not results from TransitNexus.

### Important Terms

- **Job Completion Time (JCT):** Time taken to finish a job.
- **99th-percentile JCT:** A measure of completion time near the slowest end of the job distribution.
- **Makespan:** Total time required to finish all jobs in a workload.
- **Cluster utilization:** How effectively available GPUs are being used.
- **Locality:** How close GPUs are in the cluster network, affecting communication overhead.

---

## 6. Main Result Figures

### Figure 10 — Physical Cluster vs Simulation

**Most important figure**

The table compares two scheduling policies:

- **Tiresias:** Existing scheduling method.
- **PAL:** Proposed scheduling method.

| Measurement | Tiresias | PAL |
|---|---:|---:|
| Physical cluster average JCT | 1.76 hours | 1.35 hours |
| Simulation average JCT | 1.56 hours | 1.16 hours |

PAL reduces average job completion time by:

- 24% on the physical GPU cluster.
- 26% in simulation.

The boxplot shows the distribution of job completion times. PAL generally has lower completion times than Tiresias.

**Main takeaway:** PAL completes workloads faster than Tiresias.

**Important distinction:** Physical-cluster results and simulation results are separate experiments and should not be mixed.

### Figure 11 — Comparison Across 64-GPU Workloads

This graph compares six scheduling policies across eight workloads.

- X-axis: Different workloads.
- Y-axis: Average job completion time, normalized against Tiresias.
- Lower bars mean better performance.

PAL generally has lower bars, meaning it performs better than the other scheduling policies for these workloads.

The geometric mean also shows PAL performing better overall.

**Main takeaway:** PAL performs well across different types of ML workloads, not just one workload.

### Figure 12 — Job Waiting Time

This figure compares how long individual jobs wait before execution.

It compares:

- Tiresias
- PM-First
- PAL

The PAL points generally have lower waiting times than Tiresias, particularly in workload 5.

**Main takeaway:** PAL can reduce job waiting time and improve scheduling efficiency.

### Figure 13 — Effect of Locality Penalty

This figure studies how network communication costs affect scheduling.

- X-axis: Locality penalty.
- Y-axis: Average job completion time.
- Different bars represent scheduling policies.

As locality penalty increases, communication becomes more expensive.

PAL continues to perform better because it considers both GPU performance variability and locality.

**Main takeaway:** Considering network locality along with GPU variability helps improve scheduling.

### Summary of Figures

| Figure | Key finding |
|---|---|
| 10 | PAL reduces average JCT by 24% on the physical cluster. |
| 11 | PAL performs well across eight workloads. |
| 12 | PAL reduces job waiting time. |
| 13 | PAL handles changing locality penalties effectively. |

**Figure 10 is the primary result figure. Figure 11 supports performance across workloads, while Figures 12 and 13 help explain PAL's benefits.**

---

## 7. Connection to TransitNexus

TransitNexus evaluates different model configurations:

- PyTorch FP32
- ONNX Runtime FP32
- ONNX Runtime INT8

The project measures latency and accuracy to identify the best configuration.

PAL takes a related performance-optimization idea to the GPU-cluster level.

| TransitNexus | PAL |
|---|---|
| Compare model runtimes. | Compare GPU allocation policies. |
| Measure inference latency. | Measure job completion time. |
| Study latency variability. | Study GPU performance variability. |
| Select the best model configuration. | Select suitable GPUs for workloads. |

**Important distinction:** TransitNexus experiments run on a single MacBook environment, while PAL evaluates multi-GPU cluster scheduling. The connection is the shared interest in performance measurement and optimization, not the same implementation.

### Research Connection

PAL motivates further investigation into reliable performance benchmarking, measurement variability, and resource allocation.

For TransitNexus, this provides a useful research perspective when comparing runtime configurations and evaluating whether measured performance improvements are consistent.

---

## 8. Central Idea to Remember

**PAL = Performance Variability + Locality**

Instead of assigning ML workloads to GPUs randomly or only based on availability, PAL considers how consistently GPUs perform and how efficiently they communicate with one another.

Its goal is to improve scheduling and finish ML workloads faster.

### One-Line Summary

PAL is a GPU-cluster scheduling policy that considers both performance variability and network locality to improve ML workload completion time and resource utilization.

---

## 9. Day 10 S2 — Five-Line Research Summary

1. **Problem:** GPU clusters experience performance variability, which can cause inefficient ML workload scheduling and longer job completion times.
2. **Limitation:** Traditional scheduling policies may overlook GPU performance variability and communication locality.
3. **Method:** The authors propose PM-First and PAL, with PAL combining performance-variability awareness and network locality using GPU profiles and K-Means grouping.
4. **Results:** PAL improves average JCT by 42% and makespan by 47% over Tiresias in the reported evaluation; on the physical cluster, average JCT improves by 24%.
5. **Takeaway:** Considering both GPU performance variability and network locality can make ML workload scheduling more efficient.

### Connection to TransitNexus

PAL relates to TransitNexus through the shared goal of measuring and optimizing ML-system performance. TransitNexus compares inference runtimes and latency, whereas PAL optimizes workload placement across multi-GPU clusters.

---

## 10. Key Terms for Revision

| Term | Simple meaning |
|---|---|
| GPU Cluster | Multiple connected GPUs working together. |
| Scheduler | System that decides where and when jobs run. |
| Performance Variability | Differences in performance across GPUs or measurements. |
| Locality | How close GPUs are in the network. |
| PM-First | Scheduling that prioritizes performance variability. |
| PAL | Scheduling that considers variability and locality. |
| K-Means | Algorithm that groups similar data points. |
| JCT | Job Completion Time. |
| Makespan | Total time to finish all jobs. |
| Tiresias | Existing GPU scheduling baseline used in the evaluation. |

