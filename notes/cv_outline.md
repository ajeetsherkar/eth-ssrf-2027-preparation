# S5 — ETH SSRF CV Structure Decision

## 1. Selected project order

The CV will prioritize research relevance, ML systems engineering,
experimental evaluation and reproducibility.

### Project 1 — TransitNexus: Road Hazard Detection and CPU Inference Benchmarking

**Priority:** Highest

- Developed and evaluated a custom YOLOv8n pothole-detection model,
  with reported precision of 78.2% and mAP@50 of 74.3% on 97 test
  images containing 292 ground-truth objects.
- Built a reproducible PyTorch CPU benchmarking workflow at 640x640,
  measuring 47.04 ms mean latency and 49.16 ms P95 across 200
  end-to-end iterations in one benchmark launch.
- Profiled the model architecture, verifying 3.01M parameters and
  approximately 8.2 GFLOPs.

**Evidence limitations:**
- Detection metrics are reported evaluation results, not independently
  repeated in this benchmark study.
- Dataset source-image overlap exists: 48 test images and 89
  validation images share source identifiers with training.
- Latency figures represent one benchmark launch.
- Do not claim leakage-free generalization or unverified ONNX speedups.
- Present the benchmark study within TransitNexus, not as a separate
  unrelated project.

### Project 2 — LedgerPilot: Backend and Reliability Engineering

**Priority:** Second

- Describe the Python, FastAPI and PostgreSQL application.
- Highlight 308 automated tests as evidence of testing and
  software reliability.
- Explain engineering contributions without presenting test count
  as a measure of model accuracy.

### Project 3 — EdgePulse: Predictive Maintenance System

**Priority:** Third

- Describe the predictive-maintenance application using the
  NASA IMS Bearing Dataset.
- Highlight XGBoost-based prediction and deployment using
  ONNX Runtime, FastAPI and Streamlit.
- Include performance or accuracy figures only when supported
  by verified project results.

## 2. MNIST optimizer comparison

**Decision: RETAIN AS A ONE-LINE PROJECT ENTRY.**

Suggested format:

Optimizer Comparison on MNIST — Implemented and compared
deep-learning optimizers on the MNIST dataset, analyzing training
behaviour, validation performance and convergence.

Keep this below the three main projects. Do not allocate a
multi-bullet project section to it.

## 3. Technical skills

Retain skills directly relevant to ML systems, experimentation,
deployment and evaluation.

### Programming and data
- Python
- SQL
- NumPy
- Pandas

### Machine learning and computer vision
- PyTorch
- YOLOv8 / Ultralytics
- OpenCV
- XGBoost

### Inference and deployment
- ONNX Runtime
- FastAPI
- Streamlit
- Docker

### Evaluation and research methods
- Model evaluation
- Precision, recall and mAP
- Latency and throughput benchmarking
- Percentile analysis (p50, p95, p99)
- Statistical analysis and confidence intervals
- Model and inference profiling
- Reproducible experimentation

### Software engineering
- Git and GitHub
- Automated testing
- CI/CD

Only retain skills supported by actual implementation or practical
experience. Avoid unrelated tools that do not strengthen the
ML systems and evaluation profile.

## 4. Recommended CV section order

1. Education
2. Research interests / technical profile
3. Selected projects
   - TransitNexus
   - LedgerPilot
   - EdgePulse
   - MNIST optimizer comparison (one line)
4. Research and internship experience
5. Technical skills
6. Certifications and relevant achievements

## 5. Writing and evidence rules

- Use action + technical contribution + verifiable result.
- Include hardware, dataset size, measurement scope and sample count
  where relevant.
- Distinguish reported evaluation from independently reproduced results.
- Disclose dataset source overlap when discussing generalization.
- Do not present preliminary measurements as definitive.
- Do not invent EdgePulse or LedgerPilot performance metrics.
- Keep benchmark methodology and limitations available for
  research-interview discussion.

## 6. Final decisions

| Roadmap item | Decision |
|---|---|
| Project order | TransitNexus → LedgerPilot → EdgePulse |
| TransitNexus benchmark | Include within TransitNexus |
| MNIST optimizer project | Retain as one line |
| Skills section | Focus on ML systems, deployment, evaluation and reproducibility |
| Actual resume editing | Not included in this task |

**S5 outcome:** CV structure decisions documented in
`notes/cv_outline.md`.
