# Minos – Workload Characterization and Classification

**Paper:** Minos: Systematically Classifying Performance and Power Characteristics of GPU Workloads on HPC Clusters
**Conference:** SIGMETRICS 2026

## 1. What is Workload Characterization?

Workload characterization means studying how an application uses computing resources and how it behaves under different operating conditions.

It helps us understand:
- How much computing power an application needs.
- How much memory it uses.
- How its power consumption changes.
- How its performance changes when system settings are modified.

The goal is to group applications with similar behaviour and use that information to predict their performance and power requirements.

## 2. Minos: Two Classification Approaches

Minos studies GPU workloads using two different perspectives:

### A. Power-spike classification

Minos uses power-spike distribution patterns to group workloads into three categories:

- **Low-spike (Orange):** Workloads with generally fewer or smaller power spikes.
- **High-spike (Green):** Workloads that show higher power-spike behaviour.
- **Mixed (Red):** Workloads with a combination of different power-spike patterns.

Figure 3 shows a dendrogram, which is a tree-like diagram that groups workloads based on similarity.

The y-axis represents cosine distance:
- Distance 0 means the power-distribution patterns are perfectly aligned.
- A larger distance means the patterns are less similar.
- The authors use a threshold of 0.72 to obtain three groups.

### B. Resource-utilization classification

Minos also groups workloads according to their compute and memory utilization.

| Class | Meaning | Typical behaviour |
|---|---|---|
| C – Compute-intensive | Depends heavily on GPU computation | High SM throughput and generally low DRAM throughput |
| M – Memory-intensive | Depends more on memory activity | Lower SM throughput and greater DRAM-throughput variability |
| H – Hybrid | Uses both compute and memory resources | More balanced resource utilization |

SM refers to Streaming Multiprocessor, the GPU hardware responsible for executing parallel operations. DRAM refers to main memory used by the GPU.

**Important:** Power-spike groups and resource-utilization classes are two separate classifications. They describe different aspects of workload behaviour.

## 3. Frequency Capping and Frequency Pinning

**Frequency capping:** Limits the maximum GPU operating frequency. It can reduce power consumption, but may slow down compute-sensitive applications.

**Frequency pinning:** Forces the GPU to operate at a selected frequency. This can make the GPU operate at a frequency different from what it would naturally sustain.

Both techniques affect power and performance, but their effects depend on the workload.

## 4. Figure 7 – Performance Scaling

Figure 7 studies how execution time changes when GPU frequency is reduced from 2100 MHz to 1300 MHz.

The main observations are:

- Compute-intensive workloads are more sensitive to frequency reduction because they depend heavily on GPU computation.
- Memory-intensive workloads show little performance variation because their performance depends more on memory activity.
- Hybrid workloads show mixed behaviour because their operations may have different compute and memory requirements.

Examples reported by the paper:
- DeePMD: execution time increases by 34%.
- OpenFold: execution time increases by 20%.
- PageRank: execution time increases by 11%.

A higher execution time means slower performance.

## 5. Main Lessons from Minos

1. Different workloads do not behave in the same way.
2. Similar power-spike patterns can help group workloads.
3. Compute and memory utilization help explain why workloads behave differently.
4. Frequency changes can affect compute-intensive workloads more than memory-intensive workloads.
5. Workload classification can help predict power and performance behaviour.

## 6. What We Can Borrow for TransitNexus

We can apply the workload-characterization idea to our pipeline by studying each stage separately rather than treating the complete pipeline as one workload.

Possible stages to investigate:

- Video decoding: input and data-processing activity.
- YOLO inference: GPU-compute activity.
- ByteTrack: object tracking and association.
- Database operations: data-access and I/O activity.

These are initial hypotheses, not measured classifications. We should benchmark each stage and collect evidence before assigning its final category.

**Possible research direction:** Measure the latency and resource utilization of individual TransitNexus pipeline stages, then classify their behaviour to identify performance bottlenecks and optimization opportunities.

## 7. Required Five-Line Summary

1. Workload characterization studies how applications use resources and behave under different operating conditions.
2. Minos classifies GPU workloads using power-spike distributions and resource-utilization patterns.
3. Power-spike groups are Low-spike, High-spike and Mixed.
4. Resource-utilization classes are Compute-intensive, Memory-intensive and Hybrid.
5. Compute-intensive workloads are generally more sensitive to GPU frequency reduction than memory-intensive workloads.

**What we can borrow:** Classify TransitNexus pipeline stages according to their measured compute, memory, and I/O behaviour instead of treating the complete pipeline as a single workload.
