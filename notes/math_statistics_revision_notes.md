# Math and Statistics Revision Notes

## 1. Day 16 Quick Quiz — Answer Key Review

### Q1. Bayes' Theorem

Given:
- Disease prevalence = 1% = 0.01
- Sensitivity = 90% = 0.90
- False-positive rate = 5% = 0.05

\[
P(D|+) = \frac{P(+|D)P(D)}
{P(+|D)P(D)+P(+|\neg D)P(\neg D)}
\]

\[
= \frac{0.90 \times 0.01}
{(0.90 \times 0.01)+(0.05 \times 0.99)}
\]

\[
= \frac{0.009}{0.0585}
= 0.1538
\]

Answer: approximately **0.154 (15.38%)**.

### Q2. Expected Value and Variance of a Fair Die

For a fair six-sided die:

\[
E[X] = \frac{1+2+3+4+5+6}{6}=3.5
\]

\[
Var(X)=\frac{35}{12}\approx 2.9167
\]

Answers:
- Expected value = **3.5**
- Variance = **35/12 ≈ 2.92**

### Q3. Matrix Shape

Given \(A\) has shape \(5 \times 3\).

Its transpose \(A^T\) has shape \(3 \times 5\).

Therefore:

\[
A^T A = (3 \times 5)(5 \times 3)
\]

Answer: **3 × 3**.

### Q4. Gradient Descent Update

Given:
- Current weight = 2
- Gradient = 0.5
- Learning rate = 0.1

\[
w_{\text{new}}=w_{\text{old}}-\eta \frac{\partial J}{\partial w}
\]

\[
=2-(0.1 \times 0.5)=1.95
\]

Answer: **1.95**.

### Q5. Precision and Recall

Given:
- TP = 8
- FP = 2
- FN = 4

\[
Precision=\frac{TP}{TP+FP}
=\frac{8}{8+2}=0.8
\]

\[
Recall=\frac{TP}{TP+FN}
=\frac{8}{8+4}=0.6667
\]

Answers:
- Precision = **0.8 (80%)**
- Recall = **0.667 (66.67%)**

### Q6. 90th Percentile

For values 1 through 10, NumPy's default linear percentile method gives:

\[
P_{90}=9.1
\]

Answer: **9.1**.

### Q7. Standard Error of the Mean

Given:
- Sample size \(n=100\)
- Population standard deviation \(\sigma=5\)

\[
SE=\frac{\sigma}{\sqrt{n}}
=\frac{5}{\sqrt{100}}
=\frac{5}{10}=0.5
\]

Answer: **0.5**.

### Q8. Little's Law

Given:
- Arrival rate = 30 requests/second
- Average time in system = 0.2 seconds

\[
L=\lambda W
\]

\[
L=30 \times 0.2=6
\]

Answer: **6 requests on average**.

### Q9. Speed-up and Percentage Reduction

Given:
- Original latency = 70 ms
- New latency = 50 ms

\[
Speedup=\frac{70}{50}=1.4
\]

\[
Reduction=\frac{70-50}{70}\times100
=28.57\%
\]

Answers:
- Speed-up = **1.4×**
- Latency reduction = **28.6%**.

### Q10. Amdahl's Law

Given:
- Parallel fraction \(P=0.8\)
- Number of threads \(N=4\)

\[
Speedup=\frac{1}{(1-P)+\frac{P}{N}}
\]

\[
=\frac{1}{0.2+\frac{0.8}{4}}
=\frac{1}{0.4}=2.5
\]

Answer: **2.5×**.

Note: The Day 16 answer key was reviewed. No independently recorded response sheet or score is included in this revision record.

---

## 2. Precision and Recall — Practice Revision

Given:
- True Positives (TP) = 8
- False Positives (FP) = 2
- False Negatives (FN) = 4

### Precision

\[
Precision=\frac{TP}{TP+FP}
=\frac{8}{10}=0.8=80\%
\]

Precision measures how many predicted positive cases were actually positive.

### Recall

\[
Recall=\frac{TP}{TP+FN}
=\frac{8}{12}\approx0.667=66.67\%
\]

Recall measures how many actual positive cases were correctly identified.

**Verification:** Both calculations and interpretations were confirmed correct.

---

## 3. Gradient Descent — Linear Regression

Gradient descent updates model parameters to reduce the loss function.

### Update Rule

\[
w_{\text{new}}=w_{\text{old}}-\eta\frac{\partial J}{\partial w}
\]

Where:
- \(w_{\text{old}}\): current weight
- \(\eta\): learning rate
- \(\frac{\partial J}{\partial w}\): gradient of the loss with respect to the weight
- \(w_{\text{new}}\): updated weight

### Main Exercise

Given:
- Current weight = 2
- Gradient = 0.5
- Learning rate = 0.1

\[
w_{\text{new}}=2-(0.1\times0.5)
\]

\[
\boxed{w_{\text{new}}=1.95}
\]

### Practice Exercise 1

Given:
- Current weight = 5
- Gradient = 0.8
- Learning rate = 0.2

\[
w_{\text{new}}=5-(0.2\times0.8)
\]

\[
\boxed{w_{\text{new}}=4.84}
\]

### Practice Exercise 2

Given:
- Current weight = 3
- Gradient = -0.4
- Learning rate = 0.5

\[
w_{\text{new}}=3-(0.5\times-0.4)
\]

\[
\boxed{w_{\text{new}}=3.20}
\]

### Why Is the Gradient Subtracted?

The gradient indicates the direction in which the loss increases. Subtracting the gradient moves the parameter in the opposite direction, towards lower loss, when the learning rate is positive.

- Positive gradient: the weight decreases.
- Negative gradient: the weight increases.
- Zero gradient: no update occurs for that parameter.

### Effect of an Extremely Large Learning Rate

An excessively large learning rate can:
- Overshoot the minimum.
- Cause loss to oscillate.
- Make training unstable or cause divergence.

**Verification:** Both practice calculations and the explanation of learning-rate behaviour were confirmed correct.

---

## 4. S4 Completion Record

| Activity | Status |
|---|---|
| Day 16 quiz answer-key review | Completed |
| Precision and recall exercise | Completed and verified |
| Gradient descent derivation | Completed and verified |
| Gradient descent practice | Completed and verified |
| Revision notes | Prepared |

**Revision outcome:** All precision–recall and gradient-descent practice answers were confirmed correct.
