# Day 7 — S4: Math and Statistics — Rate Calculations

## Task 1: Milliseconds and FPS

### Formulas

FPS = 1000 / latency_ms

Latency_ms = 1000 / FPS

Unit check:
- 1000 milliseconds = 1 second.
- FPS means frames per second.
- Latency means milliseconds per frame.
- These conversions assume one frame is processed per inference.

### A. Milliseconds to FPS

| Latency (ms/frame) | Calculation | FPS |
|---:|---:|---:|
| 10 | 1000 / 10 | 100 |
| 16.67 | 1000 / 16.67 | 59.99 |
| 20 | 1000 / 20 | 50 |
| 33.33 | 1000 / 33.33 | 30.00 |
| 50 | 1000 / 50 | 20 |

### B. FPS to milliseconds

| FPS (frames/second) | Calculation | Latency (ms/frame) |
|---:|---:|---:|
| 24 | 1000 / 24 | 41.67 |
| 25 | 1000 / 25 | 40 |
| 30 | 1000 / 30 | 33.33 |
| 60 | 1000 / 60 | 16.67 |
| 120 | 1000 / 120 | 8.33 |

### TransitNexus example

If inference latency is 33.33 ms/frame:

FPS = 1000 / 33.33 = approximately 30 FPS.

This is an inference-rate conversion, not necessarily end-to-end camera throughput.

## Task 2: Little's Law — Five Worked Problems

### Formula

L = lambda * W

- L = Average number of requests in the system (requests).
- lambda = Arrival rate (requests/second).
- W = Average time in the system (seconds).

Unit rule: Arrival rate in requests/second multiplied by time in seconds gives requests.

### Problem 1: Find average requests

Given:
- Arrival rate = 20 requests/second
- Average time = 0.15 seconds

L = 20 * 0.15 = 3 requests.

### Problem 2: Higher arrival rate

Given:
- Arrival rate = 50 requests/second
- Average time = 0.2 seconds

L = 50 * 0.2 = 10 requests.

### Problem 3: Convert milliseconds first

Given:
- Arrival rate = 40 requests/second
- Average time = 150 ms = 0.15 seconds

L = 40 * 0.15 = 6 requests.

### Problem 4: Find average time

Given:
- Average requests in system = 12
- Arrival rate = 30 requests/second

W = L / lambda
W = 12 / 30 = 0.4 seconds.

### Problem 5: Find arrival rate

Given:
- Average requests in system = 8
- Average time = 0.25 seconds

lambda = L / W
lambda = 8 / 0.25 = 32 requests/second.

### Summary

| Problem | Answer |
|---|---:|
| 1 | 3 requests |
| 2 | 10 requests |
| 3 | 6 requests |
| 4 | 0.4 seconds |
| 5 | 32 requests/second |

Little's Law applies to a stable system over time, where the average arrival and departure rates balance.

## Task 3: Formula Sheet — Little's Law and Utilisation

### Little's Law

L = lambda * W

- L = Average number of requests in the system.
- lambda = Arrival rate (requests/second).
- W = Average time in the system (seconds).

Unit check:
(requests/second) * seconds = requests.

Rearranged formulas:

W = L / lambda

lambda = L / W

### Utilisation

rho = lambda / mu

- rho = Server utilisation (dimensionless).
- lambda = Arrival rate (requests/second).
- mu = Service rate (requests/second).

Example:

Arrival rate = 40 requests/second.
Service rate = 50 requests/second.

rho = 40 / 50 = 0.8 = 80%.

Interpretation:
- rho < 1: Service capacity exceeds arrival rate.
- rho = 1: Arrival rate equals service capacity.
- rho > 1: Arrival rate exceeds service capacity; a queue can grow.

Both lambda and mu must use the same rate units.

### Important assumptions

Little's Law applies to a stable system over time.
For a single-server queue, rho = lambda / mu describes utilisation when the server is continuously available and the rates are defined consistently.
