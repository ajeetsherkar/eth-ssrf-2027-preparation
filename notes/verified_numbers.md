# S4 — Verified Numbers

## Verification summary

Five numerical values were independently recomputed from their original raw CSV files using NumPy's default percentile calculation (`numpy.percentile`, linear interpolation).

All five checks passed. Each source CSV contains 200 observations.

## Verified values

| # | Measurement | Recomputed value | Recorded value | Result |
|---|---|---:|---:|---|
| 1 | Day 8 launch 1 p50 | 33.330750000 ms | 33.330750000 ms | PASS |
| 2 | Day 8 launch 2 p50 | 33.495875001 ms | 33.495875000 ms | PASS |
| 3 | Day 8 launch 3 p50 | 74.678854000 ms | 74.678854000 ms | PASS |
| 4 | Day 8 four-thread p50 | 33.243520500 ms | 33.243521000 ms | PASS |
| 5 | Day 8 eight-thread p95 | 39.115577100 ms | 39.115577000 ms | PASS |

## Raw CSV provenance

1. `project-studies/transitnexus/benchmark/results/day8_s1/repeated_runs/launch_1/20261202_010441_latency.csv`
2. `project-studies/transitnexus/benchmark/results/day8_s1/repeated_runs/launch_2/20261202_015017_latency.csv`
3. `project-studies/transitnexus/benchmark/results/day8_s1/repeated_runs/launch_3/20261202_113149_latency.csv`
4. `project-studies/transitnexus/benchmark/results/day8_s1/threads_4/20261202_010012_latency.csv`
5. `project-studies/transitnexus/benchmark/results/day8_s1/threads_8/20261202_010020_latency.csv`

## Mismatches and corrections

No material mismatches were found.

Differences in the final decimal places for checks 2, 4 and 5 are attributable to floating-point representation and rounding. The recorded values are consistent with the recomputed values at their displayed precision.

No raw CSV files or benchmark results were modified.

## Reporting limitation

The five verified values are documented in `notes/claims_table.md`. The current `report/report.md` contains the introduction, setup and methodology sections, but does not yet contain benchmark-results tables. Therefore, this verification confirms the claim-table values against raw data; it does not constitute a verification of five numbers printed in the report.

## S4 outcome

- Five values traced to raw CSV files.
- Five values independently recomputed.
- Five checks passed.
- No material numerical mismatch.
- Reporting limitation documented.

**Status: S4 numerical verification checks completed.**
