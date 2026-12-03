# Day 11 — S4: Statistical Honesty

## Objective

Document why tail-latency percentiles require sufficient observations,
define practical sample-size targets, and qualify claims based on the
current benchmark sample sizes.

## 1. Why p99 needs many samples

For 200 timed observations, the approximate number of observations
above a percentile is:

- p95: 5% of 200 = 10 observations.
- p99: 1% of 200 = 2 observations.

Using NumPy's default linear percentile convention:

    h = (n - 1) * p

For n = 200:

- p95: h = 189.05 (zero-based indexing).
- p99: h = 197.01 (zero-based indexing).

Thus, p99 is interpolated between the third-highest and
second-highest observations. It is therefore determined by very few
upper-tail observations and can be sensitive to changes among them.
Two hundred observations do not provide a strong basis for
characterizing the extreme latency tail.

## 2. Practical sample-size targets

For this study, use a practical planning rule of at least 20 expected
observations beyond the percentile being estimated.

| Percentile | Proposed minimum n | Expected observations above percentile |
|---|---:|---:|
| p95 | 400 | 20 |
| p99 | 2,000 | 20 |

These are project-specific minimum planning targets, not universal
statistical guarantees or proof of a precise percentile estimate.
Larger samples are preferable. Independent process launches are also
important for assessing run-to-run variability.

Apply these targets to each configuration and consistent measurement
protocol. Do not combine observations from different models, runtimes,
thread settings, timing scopes or benchmark protocols merely to reach
a larger sample count.

## 3. Claims requiring qualification

- Day 10 controlled latency: 200 timed observations per configuration.
  Its reported p95 values are below the proposed 400-observation target.
- Day 8 fresh-clone benchmark: 200 timed observations in the inspected
  launch. Its p95 is below the proposed target.
- Day 8 fresh-clone p99: based on 200 observations, with approximately
  two observations in the upper 1% tail; treat it as particularly
  uncertain.
- The inspected Day 10 configuration note reports p50 and p95, not p99.
  Do not claim that Day 10 p99 was measured.
- Repeated observations within one process are not equivalent to
  independent process launches. Report within-run and between-run
  variability separately.

The Day 8 fresh-clone result and Day 10 measurements have different
experimental contexts. They must not be pooled as one percentile sample.

## 4. Reporting sentence for tail-latency claims

"Tail-latency percentiles are estimated from 200 timed observations
per launch. These estimates should be treated as indicative rather
than precise characterizations of tail performance. In particular,
p99 is highly uncertain at this sample size because it is
interpolated between the third-highest and second-highest observations.
Larger samples and
additional independent launches are required for stronger claims."

## 5. Conclusion

The current 200-observation measurements remain useful descriptive
results, but they do not establish stable extreme-tail latency.
Report the sample count alongside every percentile, qualify p95 and
especially p99 appropriately, and obtain more observations under
consistent conditions before making stronger tail-performance claims.

## Sources

- notes/day10_s1_configuration.md — Day 10 warm-up and timed iteration
  counts, controlled latency scope and reported percentiles.
- notes/day8_s5_reproducibility.md — Day 8 fresh-clone benchmark
  configuration and p50, p95 and p99 results.
- notes/S4_descriptive_statistics.md — existing percentile formula
  and descriptive-statistics reference.
