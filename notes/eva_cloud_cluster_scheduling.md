# Day 15 S2 — Group Paper Note 3

**Paper:** Eva: Cost-Efficient Cloud-Based Cluster Scheduling

**Authors:** Tzu-Tao Chang and Shivaram Venkataraman

**Venue:** EuroSys 2025

**Research connection:** Cloud computing, cluster scheduling, resource allocation, and systems performance / Shivaram Venkataraman.

## Five-Line Research Summary

1. **Problem:** Cloud cluster schedulers can increase infrastructure costs because of inefficient task placement, interference between co-located tasks, and the overhead of provisioning or migrating instances.

2. **Method:** Eva jointly optimizes task scheduling and cloud-instance provisioning using reservation prices, throughput-aware task placement, and Full and Partial Reconfiguration.

3. **Result:** Eva reports cost reductions of up to 42% in simulations using an Alibaba production trace containing more than 6,200 jobs, while balancing resource allocation and job completion time.

4. **Weakness:** The physical implementation is evaluated on AWS EC2, while large-scale results rely on simulation; therefore, the results do not establish identical benefits across all cloud providers and workload environments.

5. **Relation to my work:** TransitNexus focuses on inference performance, whereas Eva focuses on cloud cluster scheduling. Both connect through the broader goal of measuring and optimizing computing-system performance.

**PDF:** `papers/Eva_Cost_Efficient_Cloud_Based_Cluster_Scheduling.pdf`

**Paper:** https://arxiv.org/abs/2503.07437
