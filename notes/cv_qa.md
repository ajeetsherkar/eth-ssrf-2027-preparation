# Day 17 — S3: CV Q&A Sheet

**Purpose:** Prepare to defend every bullet in the ETH SSRF 2027 CV during a reviewer or supervisor discussion.

**Coverage:** 26 CV bullets · 52 reviewer questions and answers

**Important:** These are concise preparation answers, not scripts to memorize. Explain the work in your own words and use exact implementation details and measured results from your project records when asked.

---

## Experience — Ethara AI

### Bullet 1 — LLM and multimodal output evaluation

**CV claim:** Evaluated LLM and multimodal AI outputs, analysing response quality, reasoning consistency, visual quality, hallucinations, and recurring failure patterns.

**Q1. What aspects of model output did you evaluate?**

I reviewed generated responses and multimodal outputs for quality, consistency, instruction-following, visual quality, and hallucinations. I also noted recurring failure patterns.

**Q2. Was this a formal quantitative benchmark?**

The evaluation was primarily qualitative and preference-based. I compared outputs against evaluation criteria rather than claiming a formal numerical benchmark.

### Bullet 2 — Structured comparison of generated outputs

**CV claim:** Compared generated text and visual outputs using structured evaluation criteria to assess quality, consistency, and preference.

**Q1. How did you compare two generated outputs?**

I used structured criteria to examine their quality, consistency, and how well they followed the given instruction. I then assessed which output was preferable based on those criteria.

**Q2. Why use structured criteria instead of choosing whichever output looked better?**

Structured criteria make comparisons more consistent and help explain the reason for a preference, rather than relying only on an unstructured impression.

### Bullet 3 — Image-generation prompt refinement

**CV claim:** Designed and refined image-generation prompts to improve instruction adherence, output accuracy, and visual alignment.

**Q1. What does prompt refinement mean in your work?**

I adjusted prompt wording and details to make the requested subject, attributes, and visual requirements clearer to the image-generation model.

**Q2. How did you judge whether a refined prompt was better?**

I reviewed whether the generated image followed the instruction more closely and whether the important requested visual details were represented accurately.

### Bullet 4 — Video descriptions and dataset curation

**CV claim:** Created detailed video descriptions and curated datasets for LLM post-training and alignment, using qualitative and quantitative analysis to identify recurring model weaknesses.

**Q1. Why are detailed video descriptions useful for model training?**

They provide textual descriptions of video content that can support training and evaluation tasks involving visual understanding and alignment.

**Q2. How did you identify recurring model weaknesses?**

I examined examples and evaluation outcomes, looking for patterns in errors or inconsistencies. My work included qualitative review as well as the quantitative analysis used in the assigned tasks.

---

## Experience — Agratas Edutech

### Bullet 5 — Exploratory data analysis and preprocessing

**CV claim:** Performed EDA and preprocessing on real-world datasets using Python and Pandas.

**Q1. What is exploratory data analysis?**

EDA is the process of examining a dataset to understand its structure, distributions, missing values, and relationships before modelling.

**Q2. What preprocessing did you perform in the Laptop Price Prediction project?**

The project workflow included data cleaning and feature engineering before model training. I used Python and Pandas as part of the data preparation workflow.

### Bullet 6 — Machine-learning model implementation

**CV claim:** Implemented machine-learning models using Scikit-learn and evaluated their performance using standard evaluation metrics.

**Q1. Why did you use Scikit-learn?**

Scikit-learn provides tools for preparing data, training machine-learning models, and evaluating model performance in a consistent Python workflow.

**Q2. Which evaluation metrics did you use, and what result did you obtain?**

I should state the exact metrics and results from my project records. The project README describes model evaluation as part of the workflow but does not itself specify the metric values.

### Bullet 7 — End-to-end machine-learning workflow

**CV claim:** Gained practical experience in end-to-end machine-learning workflows, including data preparation, model training, and evaluation.

**Q1. What made the Laptop Price Prediction project end-to-end?**

The workflow covered data analysis and preprocessing, model training and evaluation, model serialization, and serving predictions through a FastAPI application.

**Q2. What deployment and automation tools did you use?**

I packaged the application with Docker, configured a GitHub Actions workflow for basic CI checks, and prepared Kubernetes Deployment and Service manifests for deployment.

---

## Project — TransitNexus

### Bullet 8 — Road-hazard detection pipeline

**CV claim:** Developed a road-hazard detection pipeline using YOLOv8, OpenCV and ByteTrack, with FastAPI backend and PostgreSQL integration.

**Q1. What problem does TransitNexus solve?**

TransitNexus is a road-hazard detection system designed to identify hazards, particularly potholes, and support their reporting.

**Q2. Why did you use YOLOv8, OpenCV and ByteTrack?**

YOLOv8 performs object detection, OpenCV supports image and video processing, and ByteTrack supports tracking detected objects across video frames.

### Bullet 9 — PyTorch and ONNX Runtime benchmarking

**CV claim:** Conducted a systems-benchmarking study on an Apple M2 (8-core CPU, 8 GB unified memory), comparing PyTorch and ONNX Runtime FP32 inference across multiple input resolutions.

**Q1. What was the objective of your benchmarking study?**

I wanted to understand how inference runtime and input resolution affect model latency and performance. I compared PyTorch and ONNX Runtime under the documented experimental configurations.

**Q2. Why compare PyTorch with ONNX Runtime?**

PyTorch was the original model execution framework, while ONNX Runtime allowed me to evaluate the exported model using a separate inference runtime.

### Bullet 10 — Model-only p50 latency

**CV claim:** Recorded 9.717 ms model-only p50 latency for ONNX Runtime FP32 at 320 × 320 and evaluated validation performance alongside latency distributions.

**Q1. What does p50 latency mean?**

P50 is the median latency. Half of the measured inference observations were at or below that value, and half were at or above it.

**Q2. What does the 9.717 ms result represent?**

It is the model-only p50 inference latency measured for ONNX Runtime FP32 at a 320 × 320 input resolution on the Apple M2 system. It is not the total application response time.

### Bullet 11 — Two-model pipeline profiling

**CV claim:** Profiled a separate two-model pipeline, finding inference accounted for 93.93% of mean measured latency; documented experimental limitations and reproducibility considerations.

**Q1. What did you discover through pipeline profiling?**

Inference accounted for 93.93% of the mean measured latency in the separately profiled two-model pipeline. This indicated that inference was the dominant measured stage in that profile.

**Q2. Why document experimental limitations and reproducibility considerations?**

Benchmark results depend on the setup and measurement conditions. Documenting limitations helps prevent overgeneralization and allows readers to understand the conditions under which the results were obtained.

---

## Project — EdgePulse

### Bullet 12 — Predictive-maintenance classification

**CV claim:** Built an end-to-end predictive-maintenance system using the NASA IMS Bearing Dataset to classify machine health across four stages: Healthy, Early Degradation, Critical, and Imminent Failure.

**Q1. What is predictive maintenance?**

Predictive maintenance uses equipment data to identify signs of degradation or possible failure so that maintenance can be planned before a breakdown.

**Q2. Why use the NASA IMS Bearing Dataset?**

It provides bearing-condition data that can be used to study degradation patterns and develop predictive-maintenance models.

### Bullet 13 — Vibration features and XGBoost

**CV claim:** Engineered vibration-based statistical features and trained an XGBoost classifier with confidence scoring and maintenance recommendation logic.

**Q1. What is feature engineering in this project?**

It involves extracting statistical characteristics from vibration data and using them as input features for the machine-learning model.

**Q2. Why use XGBoost?**

XGBoost is a gradient-boosted decision-tree algorithm that builds an ensemble of trees. I used it for bearing-health classification.

### Bullet 14 — FastAPI, ONNX Runtime and Streamlit

**CV claim:** Developed a FastAPI inference service using ONNX Runtime and integrated it with a Streamlit dashboard for prediction monitoring.

**Q1. Why use FastAPI?**

FastAPI exposes the trained model through API endpoints, allowing another application to submit input data and receive predictions.

**Q2. What roles do ONNX Runtime and Streamlit play?**

ONNX Runtime executes the exported model for inference. Streamlit provides an interactive dashboard for using the system and viewing predictions.

### Bullet 15 — Monitoring, explainability and reporting features

**CV claim:** Implemented prediction history, batch CSV inference, SHAP-based feature importance, error analysis, and automated PDF reporting.

**Q1. What is SHAP, and why use it?**

SHAP is an explainability method that estimates how individual features contribute to a model prediction. It helps inspect which vibration features influence classifier outputs.

**Q2. Why are prediction history and error analysis useful?**

Prediction history makes previous outputs available for review. Error analysis helps identify incorrect predictions and understand where the model may need improvement.

---

## Project — LedgerPilot

### Bullet 16 — Financial reconciliation

**CV claim:** Built an end-to-end financial reconciliation system to match orders, payments, settlements, and bank transactions using deterministic rules and explainable similarity scoring.

**Q1. What problem does LedgerPilot solve?**

LedgerPilot automates financial reconciliation by matching related records across orders, payment records, settlements, and bank transactions.

**Q2. What is the difference between deterministic rules and similarity scoring?**

Deterministic rules use predefined conditions to identify matches. Similarity scoring measures how closely two records correspond when exact matching is insufficient.

### Bullet 17 — Confidence-gated decisions and human review

**CV claim:** Designed a confidence-gated decision engine routing ambiguous, low-confidence matches for human review instead of unsupported decisions.

**Q1. What is confidence-gated decision-making?**

The system automatically resolves a match only when its confidence meets a defined threshold. Uncertain cases are routed for human review.

**Q2. Why is human review important in financial reconciliation?**

Incorrect matches can create financial discrepancies. Human review provides an additional safeguard for ambiguous cases instead of forcing an uncertain automated decision.

### Bullet 18 — Held-out evaluation results

**CV claim:** Achieved 94.20% precision and 86.67% recall overall, with 100% precision among automatically resolved cases, on a frozen 150-record held-out evaluation set.

**Q1. What do precision and recall mean in this project?**

Precision measures how many predicted matches were correct. Recall measures how many actual matches the system successfully identified.

**Q2. Why was precision 100% among automatically resolved cases?**

The decision engine routed uncertain cases for human review based on confidence thresholds. On the held-out evaluation set, the automatically resolved subset had 100% precision.

### Bullet 19 — Tied candidate-score ambiguity bug

**CV claim:** Identified and fixed an ambiguity bug involving tied candidate match scores while preserving the held-out evaluation set.

**Q1. What was the ambiguity bug?**

Two candidate records could receive the same similarity score, leaving the system unable to distinguish between them reliably.

**Q2. Why preserve the held-out evaluation set?**

Keeping the evaluation set unchanged helps prevent test-data contamination and preserves an independent basis for checking the reported evaluation results.

### Bullet 20 — FastAPI, Docker and PostgreSQL

**CV claim:** Developed and deployed a FastAPI service using Docker and PostgreSQL.

**Q1. Why use FastAPI?**

FastAPI exposes reconciliation functionality through API endpoints so that other applications can interact with the system.

**Q2. Why use Docker and PostgreSQL?**

Docker packages the application and its dependencies into a consistent environment. PostgreSQL stores structured reconciliation data and related records.

### Bullet 21 — Automated testing

**CV claim:** Implemented 308 automated pytest tests covering the reconciliation pipeline.

**Q1. What is pytest?**

Pytest is a Python testing framework used to write and execute automated tests.

**Q2. What is the value of having 308 automated tests?**

They help verify expected behaviour across different parts of the reconciliation pipeline and detect regressions when code changes.

---

## Project — Experimental Analysis of Neural Network Optimizers

### Bullet 22 — Optimizer comparison on MNIST

**CV claim:** Conducted a comparative experimental study of SGD, Adam, and RMSprop using the MNIST handwritten-digit classification dataset.

**Q1. What was the objective of this experiment?**

The objective was to compare how different optimization algorithms affect neural-network training and classification performance on the MNIST dataset.

**Q2. What is the MNIST dataset?**

MNIST is a dataset of handwritten digit images representing digits from 0 to 9. It is commonly used for image-classification experiments.

### Bullet 23 — Neural-network architecture

**CV claim:** Designed and trained a neural-network architecture with Dense 128, Dense 64, and Softmax layers.

**Q1. Explain your neural-network architecture.**

The architecture contains two fully connected hidden layers with 128 and 64 units, followed by an output layer using Softmax to produce class probabilities.

**Q2. Why use Softmax?**

Softmax converts output scores into a probability distribution across the ten digit classes, making it suitable for multiclass classification.

### Bullet 24 — Convergence, stability and generalization

**CV claim:** Investigated the effects of optimization algorithms on convergence, training stability, and generalization.

**Q1. What is convergence in neural-network training?**

Convergence describes the training process in which the loss generally decreases and the model parameters approach a solution that performs well on the training objective.

**Q2. What is the difference between training stability and generalization?**

Training stability concerns how consistently the model learns during training. Generalization concerns how well it performs on unseen data.

### Bullet 25 — Validation accuracy and loss curves

**CV claim:** Evaluated optimizer performance using validation accuracy and loss curves across training epochs.

**Q1. Why use validation accuracy and loss?**

They help assess classification performance and how prediction errors change on data that is not used to update the model weights.

**Q2. What can a validation-loss curve reveal?**

It can help show whether the model is improving on unseen data or whether validation performance begins to worsen as training continues.

### Bullet 26 — Experimental result visualizations

**CV claim:** Visualized and compared experimental results through accuracy and loss graphs.

**Q1. Why plot accuracy and loss graphs?**

Graphs make it easier to compare training behaviour across optimizers, including how quickly performance improves and whether validation performance becomes unstable.

**Q2. What would you examine when comparing the three optimizers?**

I would compare validation accuracy, loss reduction, convergence behaviour, and consistency across epochs rather than selecting an optimizer based only on training accuracy.

---

## Final preparation checklist

- [ ] Verify every answer against the actual project implementation and records.
- [ ] Be ready to explain technical terms in your own words.
- [ ] Use exact algorithms, preprocessing steps, metrics, and results from the project records; do not guess.
- [ ] Distinguish qualitative evaluation from formal quantitative benchmarking.
- [ ] Distinguish model-only latency from end-to-end application latency.
- [ ] Explain the limitations and conditions behind reported measurements.
- [ ] Do not claim production scale, deployment conditions, or results that were not actually achieved.

**Preparation note:** The answers above are concise starting points. Where an answer says to consult project records for exact metrics or implementation details, fill those details in from the original evidence before an interview. A defensible answer is more valuable than a more impressive but unsupported one.
