# ETH SSRF 2027 — Research Motivation Letter

Dear Selection Committee,

I am a B.Tech student in Artificial Intelligence and Machine Learning at Sanjivani University, India. While developing TransitNexus, a road-hazard detection system, I became interested in a question beyond prediction accuracy: how reliably can inference performance be evaluated? In a separate ONNX Runtime experiment, median latency across three independent process launches was 33.33 ms, 33.50 ms and 74.68 ms. This variation made me question whether a configuration that performs well in one execution remains efficient, and how measurement noise and execution conditions affect performance evaluation.

I developed a pothole-detection pipeline using YOLOv8, OpenCV and ByteTrack, and benchmarked it on an Apple M2 with an 8-core CPU and 8 GB unified memory. I compared PyTorch and ONNX Runtime across three input resolutions, assessed validation accuracy, measured latency distributions, and investigated CPU-thread scaling and pipeline bottlenecks. In the resolution comparison, ONNX Runtime FP32 at 320 × 320 recorded a model-only p50 latency of 9.717 ms. In a separate two-model pipeline profile, inference accounted for approximately 94% of mean measured latency. The experiments had different timing scopes. The runtime comparison was not perfectly matched because PyTorch used tensor inputs while ONNX Runtime used NumPy arrays. Validation also had potential source overlap, requiring cautious interpretation of model-quality results.

These experiences have drawn me towards machine learning and computer systems. I was interested in *Tuning Unstable and Noisy Cloud Applications* (TUNA, EuroSys 2025), which examines how measurement noise can mislead performance tuning and configuration selection. It helped me recognise that selecting the fastest observed configuration is not enough; an apparent improvement should also be stable and reproducible. Although my experiments used a local machine rather than a cloud environment, the challenge of making reliable decisions from noisy performance measurements connects with my work. The ETH Student Summer Research Fellowship would let me develop this interest through systems-oriented research.

My primary research question is: how can inference configurations be compared reliably when latency varies across independent executions, while preserving model quality? I want to measure within-run and between-run variability and examine how execution conditions influence latency. My experience with Python-based benchmarking, inference profiling and model evaluation provides a foundation for building experiments, collecting measurements and analysing results. I aim to strengthen my experimental-design and statistical-performance-analysis skills while contributing to a host research project. I am available full-time from 2 July to 27 August 2027.

Thank you for considering my application.

Sincerely,

Ajeet Sherkar
