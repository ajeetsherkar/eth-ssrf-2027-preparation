# Day 14 — S4: Math and Statistics — Queues and Saturation

## 1. Session Overview

- Duration: 30 minutes
- Topic: Queueing theory, utilisation, and saturation
- Objective: Understand how request arrival rate and service capacity affect queueing delay.
- Output: Worked M/M/1 example table and connection to the Study 2 load test.

## 2. Part 1 — Utilisation and Queue Saturation (10 min)

### Utilisation

Utilisation measures how much of a server's service capacity is being used.

Formula:

rho = lambda / mu

Where:
- rho: Server utilisation.
- lambda: Average request arrival rate (requests per second).
- mu: Average service rate (requests per second).

Example:

If lambda = 8 requests/second and mu = 10 requests/second:

rho = 8 / 10 = 0.8 = 80%

The server is operating at 80% utilisation.

### Why waiting time increases near saturation

As utilisation approaches 1:
- The server has less spare processing capacity.
- Incoming requests are more likely to encounter a busy server.
- Requests accumulate in the queue.
- Small increases in arrival rate can produce disproportionately large increases in waiting time.

At rho = 1, the basic M/M/1 model has no finite steady-state mean waiting time. For rho greater than 1, the queue is unstable.

## 3. Part 2 — M/M/1 Worked Example (15 min)

### Assumptions

For this example:
- One server processes requests.
- Requests arrive according to a Poisson process.
- Service times follow an exponential distribution.
- Requests are served first-come, first-served.
- The system is stable, with lambda less than mu.

Mean time in the system:

W = 1 / (mu - lambda)

This includes both queue waiting time and service time.

### Fixed service rate

Assume:

mu = 10 requests/second

### Case 1 — Utilisation = 0.5

lambda = rho * mu
lambda = 0.5 * 10 = 5 requests/second

W = 1 / (10 - 5)
W = 0.2 seconds

### Case 2 — Utilisation = 0.8

lambda = 0.8 * 10 = 8 requests/second

W = 1 / (10 - 8)
W = 0.5 seconds

### Case 3 — Utilisation = 0.95

lambda = 0.95 * 10 = 9.5 requests/second

W = 1 / (10 - 9.5)
W = 2 seconds

### Worked Example Table

| Utilisation (rho) | Arrival rate (lambda) | Service rate (mu) | Mean time in system (W) |
|---:|---:|---:|---:|
| 0.50 (50%) | 5 requests/s | 10 requests/s | 0.2 seconds |
| 0.80 (80%) | 8 requests/s | 10 requests/s | 0.5 seconds |
| 0.95 (95%) | 9.5 requests/s | 10 requests/s | 2.0 seconds |

### Observation

Increasing utilisation from 80% to 95% increases the mean time in the system from 0.5 seconds to 2 seconds, a fourfold increase.

This demonstrates why operating close to full capacity can cause a sharp increase in latency.

## 4. Part 3 — Connection to the Study 2 Load Test (5 min)

During the CPU-based LLM inference load test, increasing the request arrival rate can cause requests to wait when the model server is busy processing earlier requests.

As the arrival rate approaches the server's effective service capacity, queueing delay and end-to-end response time may increase.

A load test can help investigate:
- How latency changes as concurrent or incoming requests increase.
- Whether requests begin accumulating in a queue.
- Whether throughput stops increasing as load rises.
- Whether memory pressure or CPU contention affects request stability.

### Important distinction

The M/M/1 model is a simplified theoretical model. An actual llama.cpp inference server may have variable service times, request-dependent prompt lengths, concurrency limits, batching behaviour, and resource contention.

Therefore, the M/M/1 calculations illustrate queue saturation; they are not measured performance results or exact predictions for the LLM server.

## 5. Session Output

- Defined utilisation as rho = lambda / mu.
- Explained why queueing delay increases sharply near saturation.
- Completed three M/M/1 calculations at 50%, 80%, and 95% utilisation.
- Produced the worked example table.
- Connected queue saturation to the planned Study 2 LLM load test.

## 6. Experimental Work Still Pending

The actual load test must measure request latency and throughput under increasing load. The theoretical M/M/1 example does not replace experimental measurements.
