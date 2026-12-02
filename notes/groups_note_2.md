# Day 10 S2 — Group Paper Note 2

**Paper:** PAL: A Variability-Aware Policy for Scheduling ML Workloads in GPU Clusters  
**Authors:** Rutwik Jain, Brandon Tran, Keting Chen, Matthew D. Sinclair, Shivaram Venkataraman  
**Venue:** SC 2024  
**Research connection:** Systems for Machine Learning / Shivaram Venkataraman Systems Group  
**Paper:** https://arxiv.org/abs/2408.11919

## Five-line research summary

1. GPU workloads can experience performance variability even when running on GPUs of the same type.
2. Traditional scheduling policies may overlook this variability when assigning jobs to GPUs.
3. PAL considers both GPU performance variability and network locality when scheduling ML workloads.
4. It uses K-Means clustering to group GPUs with similar variability characteristics.
5. The paper reports improvements in job completion time and makespan compared with baseline scheduling policies.

## Connection to my TransitNexus pipeline

PAL and TransitNexus both study ML-system performance and optimization. My TransitNexus work measures inference accuracy and latency across PyTorch and ONNX Runtime configurations on a single machine, while PAL studies workload scheduling and performance variability across a multi-GPU cluster. The shared research theme is improving ML-system performance through careful measurement and optimization.

## Main figures reviewed

- Figure 10: Physical-cluster and simulation results.
- Figure 11: Comparison of scheduling policies across workloads.
- Figure 12: Job waiting-time comparison.
- Figure 13: Locality penalty analysis.

**Detailed reading notes:** `notes/PAL.md`  
**Paper index:** `notes/PAPERS.md`
