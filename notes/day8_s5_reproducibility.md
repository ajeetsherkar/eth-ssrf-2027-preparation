# Day 8 S5 — Reproducibility Commit

## Objective
Verify that the Day 8 TransitNexus benchmark can be reproduced from a fresh Git clone and a clean Python environment.

## TransitNexus repository
- Repository: ajeetsherkar/transitnexus-sih
- Branch: main
- Commit: 85150abd981c8817893f41092112e80eebcea4b7
- Commit message: Add Day 8 benchmark reproducibility files
- Commit was pushed to origin/main; local and remote hashes matched.

## Reproducibility artifacts
- benchmark/requirements-day8.txt — pinned benchmark dependencies.
- benchmark/results/env.json — environment information captured by env_info().
- benchmark/results/COMMANDS.md — documented benchmark reproduction commands.

## Fresh-clone verification
- Cloned the pushed repository into /tmp/transitnexus-day8-fresh.
- Verified the clone was at commit 85150abd981c8817893f41092112e80eebcea4b7.
- Created a clean Python 3.11.13 virtual environment.
- Installed benchmark/requirements-day8.txt successfully.
- python -m pip check: No broken requirements found.

## Fresh-clone benchmark result
- Script: benchmark/onnx/run_day8_repeated_session.py launch_1
- ONNX Runtime: 1.30.0
- Execution provider: CPUExecutionProvider
- Precision: FP32
- Intra-op threads: 4; inter-op threads: 1
- Input: 640 x 640; batch size: 1
- Warm-up: 20 iterations; timed: 200 iterations
- p50: 33.085 ms
- p95: 33.463 ms
- p99: 33.697 ms
- FPS: 30.23
- Script result: DAY 8 LAUNCH_1: PASS

## Conclusion
The pushed TransitNexus revision was successfully cloned, its pinned benchmark dependencies were installed in a clean environment, and one benchmark configuration ran successfully. This verifies the Day 8 S5 fresh-clone reproducibility requirement.

The generated CSV and JSON outputs from the temporary clone were verification artifacts and were not added to the ETH preparation repository.
