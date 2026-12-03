# ETH SSRF 2027 — Research Motivation Letter Outline

**Status:** Working outline, not a final motivation letter
**Primary research direction:** Reliable and reproducible performance of machine-learning inference systems
**Practical starting point:** TransitNexus edge-inference benchmarking
**Research-reading connection:** TUNA — performance variability, measurement noise and stable configuration selection

---

## 1. Why Research

### Primary letter points (roadmap requirement)
- Building TransitNexus made me interested in questions beyond model accuracy, especially inference latency and reliability.
- My benchmark observations showed why a single fast result is not enough to establish consistent performance.
- I want to learn how controlled experiments and careful statistical analysis can answer practical systems questions.



### Central message
I want to move beyond building machine-learning applications and understand, through systematic experimentation, why their performance changes across configurations and execution conditions—and how to make those systems more reliable.

### Points to develop
- Building TransitNexus introduced practical questions that could not be answered by model accuracy alone.
- An inference system must be evaluated in terms of accuracy, latency, tail behaviour and operational reliability.
- A configuration that appears fastest in one measurement may not be consistently fast across independent runs.
- This motivated my interest in experimental methodology, performance variability and evidence-based optimization.
- Reading TUNA strengthened this interest by showing how measurement noise and unstable configurations can mislead software tuning.

### Intended message
Research appeals to me because it requires turning practical observations into precise questions, designing controlled experiments, interpreting evidence and acknowledging uncertainty.

---

## 2. What I Have Done

### Primary letter points (roadmap requirement)
- Built TransitNexus using YOLOv8, OpenCV, ByteTrack, FastAPI and PostgreSQL for road-hazard detection and incident reporting.
- Evaluated PyTorch FP32 and ONNX Runtime FP32 on 260 validation images with 573 ground-truth instances; both reported approximately 0.759396 mAP@50 at 320 resolution.
- Investigated latency and repeatability, including 200 timed observations per configuration and three separate Day 8 launch p50 results of 33.331, 33.496 and 74.679 ms; these Day 8 results used a different configuration and scope.



### A. Built TransitNexus
- Developed a road-hazard detection and reporting system using YOLOv8, OpenCV and ByteTrack.
- Implemented structured event processing, spatio-temporal deduplication, incident lifecycle handling and recurrence linking.
- Built supporting backend and dashboard components, including FastAPI, PostgreSQL and a Leaflet-based GIS interface.
- Implemented offline event handling and retry-based ingestion.
- Tested the system with simulated fleet reports and physical phones.

### B. Evaluated the detection model
- The Day 10 validation used 260 images and 573 ground-truth instances.
- Evaluated PyTorch FP32 and ONNX Runtime FP32 at input resolutions of 320, 480 and 640.
- The two FP32 runtimes produced matching or near-matching validation metrics at corresponding resolutions.
- At 320 resolution, both reported mAP@50 of approximately 0.759396.
- ONNX Runtime FP32 recorded a model-only p50 latency of 9.717 ms, compared with 15.604 ms for PyTorch FP32 in the same reported configuration.

### C. Investigated performance measurement
- Recorded 200 timed observations per configuration after 20 warm-up iterations.
- Examined p50 and p95 latency, resolution effects, thread scaling and pipeline-stage contributions.
- Studied the distinction between within-run observations and independent process launches.
- The separate Day 8 repeated-session experiment produced p50 values of 33.331 ms, 33.496 ms and 74.679 ms across three launches. This experiment used a different model/configuration and timing scope from Day 10, so it is evidence of a measurement question—not a direct runtime comparison.

### D. Learned to qualify experimental claims
- Identified potential dataset-independence concerns: 48 of 97 test images share filename-derived source identifiers with training images. This indicates potential overlap, not proof of identical images or leakage.
- Recognized that the Day 10 runtime latency comparison is not fully controlled and that one validation run per configuration cannot establish run-to-run reproducibility.
- Recorded the ONNX Runtime INT8 zero-metric result as a validation failure, with its root cause still unconfirmed.
- Distinguished model-only latency and p50-derived FPS-equivalent from measured end-to-end application throughput.

### Evidence boundary
These results describe specific tested configurations, data and hardware. They do not establish universal runtime superiority, broad deployment generalization or a successful INT8 optimization.

---

## 3. Why This Area

### Primary letter points (roadmap requirement)
- I am interested in the intersection of machine learning and computer systems, particularly reliable inference performance.
- TUNA's work on performance variability and measurement noise connects directly to questions raised by my benchmarking.
- I am interested in performance-aware configuration selection that considers both latency and stability, not just a single best measurement.



### Central message
I am interested in the intersection of machine learning and computer systems: how inference performance is measured, how execution conditions affect it, and how reliable configurations can be identified.

### Connection to TUNA
- TUNA studies performance variability and measurement noise in software tuning.
- Its discussion of unstable configurations shows why selecting a configuration using only an apparently good measurement can be misleading.
- Its mechanisms—including multi-fidelity sampling, unstable-configuration detection and noise adjustment—provide research ideas for thinking about reliable performance evaluation.
- This connects to my TransitNexus experience, where repeated measurements and tail latency raised questions about the stability of inference configurations.

### Connection to PAL
- PAL explores performance variability and network locality in multi-GPU scheduling.
- Its connection to my work is the broader systems question of performance-aware resource and configuration selection.
- Its multi-GPU cluster setting is distinct from my single-machine TransitNexus experiments; I should present it as a related research perspective, not as work I have implemented.

### Why the area matters
- Edge and resource-constrained systems must balance model quality with execution cost.
- Reliable deployment requires understanding not only average performance but also variability, tail latency and the conditions under which a configuration remains effective.
- I want to study these questions using careful experimental design rather than relying on isolated benchmark results.

---

## 4. What I Want to Investigate

### Primary letter points (roadmap requirement)
- How much does inference latency vary across independent process launches when the benchmark conditions are controlled?
- How can limited-sample p95 and p99 measurements be interpreted responsibly when selecting configurations?
- Can configuration selection account for both model accuracy and performance stability across execution conditions?



### Proposed research interest
How can machine-learning inference configurations be evaluated and selected using both performance and stability, especially when measurements vary across repeated executions and operating conditions?

### Questions to investigate
1. **Measurement reliability:** How much do inference latency distributions vary across independent process launches when model, input, runtime and hardware settings are controlled?
2. **Tail behaviour:** How should p95 and p99 latency be interpreted when the number of observations is limited?
3. **Configuration selection:** Can a selection method account for both latency and variability instead of choosing a configuration only by its median or average?
4. **Environmental influence:** Which measurable system conditions are associated with changes in inference latency, and how can experiments distinguish observed correlation from a confirmed cause?
5. **Evaluation validity:** How can accuracy, latency and execution conditions be evaluated together so that an apparent optimization is not accepted when model quality has not been preserved?

### Possible experimental approach
- Define a reproducible benchmark protocol with fixed model, inputs, preprocessing, runtime settings and timing boundaries.
- Repeat selected configurations in independent process launches.
- Report within-run distributions separately from between-run variability.
- Record sample counts and interpret tail percentiles in light of the available observations.
- Monitor relevant system telemetry where available, without attributing performance changes to causes that have not been measured.
- Compare configurations using both accuracy and latency evidence.
- Treat failed or invalid evaluations as findings to investigate, not as successful optimization results.

### Scope and expected learning
The immediate project evidence comes from one ARM CPU machine and a limited evaluation dataset. Cross-device validation, broader deployment testing and a fully controlled runtime comparison remain future work. I would like to develop stronger skills in experimental design, performance analysis and systems-oriented machine-learning research through a focused research project.

---

## Explicit evidence flags — remove or qualify in the final letter

The following claims are not established by the current evidence. Do not include them as achievements or conclusions in the final letter unless new evidence is collected:

- [REMOVE — NOT VALIDATED] Claiming that ONNX Runtime is universally or causally faster than PyTorch. The current latency comparison has methodological differences and applies only to the tested configurations.
- [REMOVE — FAILED VALIDATION] Claiming successful accuracy-preserving INT8 optimization. The recorded INT8 validation metrics were zero and the cause remains unconfirmed.
- [REMOVE — NOT ESTABLISHED] Claiming confirmed dataset leakage or confirmed identical train/test images. The 48 matching filename-derived source identifiers indicate potential overlap only.
- [REMOVE — NOT MEASURED] Claiming measured real-time stream throughput based on FPS-equivalent values derived from p50 latency.
- [REMOVE — NOT TESTED] Claiming cross-device or multi-hardware validation.
- [REMOVE — NOT INDEPENDENTLY VERIFIED] Claiming independent human-confirmed ground truth for every field incident.

These are evidence boundaries, not claims to repair through wording alone. Omit them from the final letter unless the underlying evidence changes.

## Final Letter Development Notes

- Keep the letter focused on one coherent research direction; do not turn it into a list of projects.
- Use TransitNexus as the main example of how practical engineering led to research questions.
- Use TUNA as the strongest conceptual connection to performance variability and reliable tuning.
- Mention PAL only if it supports the selected host group's research direction.
- Do not present the Day 8 and Day 10 measurements as directly comparable.
- Do not claim that INT8 is a successful accuracy-preserving optimization.
- Do not describe potential dataset overlap as confirmed leakage.
- Do not claim multi-hardware validation, independent field ground truth or measured stream throughput without new evidence.
- Customize the final "Why this area" and "What I want to investigate" sections to the specific ETH SSRF host group, project description and supervisor.
- Keep the final letter personal and specific: explain what question emerged from the work, what evidence prompted it, and what research skills I hope to develop.
