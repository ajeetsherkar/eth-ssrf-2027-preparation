# ETH SSRF 2027 — Supervisor Discussion Questions

## Research direction

Reliable and efficient machine-learning inference: understanding how model/runtime configurations affect latency, performance variability, and model quality.

## 1. Five candidate questions

### Q1. Distinguishing noise from genuine instability

How can we distinguish temporary system-level noise from persistent configuration instability when evaluating machine-learning inference performance across independent runs?

### Q2. Joint optimization of efficiency and reliability

How can inference configurations be selected by jointly considering model quality, latency distributions, and run-to-run variability, rather than optimizing only for average latency?

### Q3. Extending variability-aware scheduling ideas

Which ideas from variability-aware GPU scheduling, such as PAL, could be adapted to improve inference reliability on a single device, and what additional measurements would be needed?

### Q4. Statistical reliability of benchmark results

When benchmark measurements are limited, how should researchers determine whether there is enough evidence to compare P95 or P99 latency and make reliable configuration-selection decisions?

### Q5. Connecting architecture with system-level performance

How can researchers evaluate whether an inference-efficient model architecture remains beneficial when runtime overhead, hardware constraints, and performance variability are considered together?

## 2. Ranking and assessment

| Rank | Question | Assessment |
|---|---|---|
| 1 | Q1 — Noise versus genuine instability | Strong understanding of TUNA and direct connection to independent-launch observations |
| 2 | Q2 — Efficiency versus reliability | Strong connection between model quality and systems performance |
| 3 | Q3 — Scheduling and single-device inference | Strong research curiosity; connects PAL with a different experimental setting |
| 4 | Q4 — Statistical reliability of tail latency | Technically useful; overlaps partly with Q1 and Q2 |
| 5 | Q5 — Architecture and system-level performance | Interesting but broader and less focused |

None of the questions is inherently too basic. Q5 is less specific, while Q4 is useful but partially overlaps with the stronger questions.

## 3. Final three questions to retain

### Priority 1 — Distinguishing noise from instability

**Question:** How can we distinguish temporary system-level noise from persistent configuration instability when evaluating machine-learning inference performance across independent runs?

**Context:** TUNA motivates this question, while my independent-launch benchmark observations provide a practical reason to investigate it.

### Priority 2 — Joint optimization of efficiency and reliability

**Question:** How can inference configurations be selected by jointly considering model quality, latency distributions, and run-to-run variability, rather than optimizing only for average latency?

**Context:** This connects architecture-aware inference efficiency with variability-aware performance evaluation.

### Priority 3 — Extending variability-aware scheduling ideas

**Question:** Which ideas from variability-aware GPU scheduling, such as PAL, could be adapted to improve inference reliability on a single device, and what additional measurements would be needed?

**Context:** PAL studies multi-GPU scheduling, whereas my work investigates inference performance on a single Apple M2.

## Research discussion focus

The three retained questions focus on measurement reliability, multi-objective inference configuration selection, and the possible extension of variability-aware systems ideas to single-device inference.

They are intended as discussion questions, not claims that the methods or results of the cited papers directly generalize to my experiments.
