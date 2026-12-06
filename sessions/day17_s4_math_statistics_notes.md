# Day 17 — S4: Math and Statistics Practice Notes

**Topic:** Linear Algebra and Probability
**Planned duration:** 30 minutes
**Result:** 6/6 problems correct (100%)

## 1. Linear Algebra — 15 minutes

### Problem A: Matrix multiplication

Given:

A = [[1, 2], [3, 4]]
B = [[0, 1], [1, 0]]

Multiply each row of A by each column of B:

AB = [[1×0 + 2×1, 1×1 + 2×0], [3×0 + 4×1, 3×1 + 4×0]]

**Answer:** `[[2, 1], [4, 3]]`

**Key rule:** Each entry in the product is the dot product of a row from the first matrix and a column from the second matrix.

### Problem B: Eigenvalues

Given A = [[2, 1], [1, 2]], solve:

det(A − λI) = 0

(2 − λ)² − 1 = 0
(1 − λ)(3 − λ) = 0

**Answer:** Eigenvalues are 1 and 3.

**Key rule:** Eigenvalues are the roots of the characteristic equation det(A − λI) = 0.

### Problem C: Matrix rank

Given A = [[1, 2], [2, 4]].

The second row is twice the first row. There is only one linearly independent row.

**Answer:** rank(A) = 1.

**Key rule:** Rank is the number of linearly independent rows or columns.

## 2. Probability — 10 minutes

### Problem D: Two fair dice

Find the probability that the sum is 7.

There are 36 equally likely outcomes. The six favourable outcomes are:
(1,6), (2,5), (3,4), (4,3), (5,2), (6,1).

P(sum = 7) = 6/36 = **1/6**.

**Key rule:** For equally likely outcomes, probability = favourable outcomes / total outcomes.

### Problem E: Conditional probability

Given P(A ∩ B) = 0.12 and P(B) = 0.4:

P(A | B) = P(A ∩ B) / P(B)
= 0.12 / 0.4
= **0.3**

**Key rule:** Divide the joint probability by the probability of the given condition.

### Problem F: Expected value

| X | 0 | 1 | 2 |
|---|---:|---:|---:|
| P(X) | 0.5 | 0.3 | 0.2 |

E[X] = Σ xP(X=x)
= (0×0.5) + (1×0.3) + (2×0.2)
= 0 + 0.3 + 0.4
= **0.7**

**Key rule:** Expected value is the probability-weighted sum of possible values.

## 3. NumPy Verification

The three linear-algebra answers were independently verified using NumPy.

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[0, 1], [1, 0]])
print("Matrix product:\n", np.matmul(A, B))

C = np.array([[2, 1], [1, 2]])
print("Eigenvalues:", np.linalg.eigvals(C))

D = np.array([[1, 2], [2, 4]])
print("Rank:", np.linalg.matrix_rank(D))

assert np.array_equal(np.matmul(A, B), [[2, 1], [4, 3]])
assert np.allclose(np.sort(np.linalg.eigvals(C)), [1, 3])
assert np.linalg.matrix_rank(D) == 1

print("PASS: All three linear algebra answers verified.")
```

**Observed output:**
- Matrix product: `[[2, 1], [4, 3]]`
- Eigenvalues: `[3., 1.]`
- Rank: `1`
- All three NumPy assertions passed.

## 4. Session Review

| Area | Problems | Correct |
|---|---:|---:|
| Linear algebra | 3 | 3 |
| Probability | 3 | 3 |
| **Total** | **6** | **6** |

- Score: **6/6 (100%)**
- Wrong answers reported: None
- Forgotten rules reported: None
- Linear algebra independently verified with NumPy: Yes
- Probability answers cross-checked: Yes

## 5. Final Takeaways

1. Matrix multiplication uses row-by-column dot products.
2. Eigenvalues are found by solving the characteristic equation.
3. Matrix rank counts linearly independent rows or columns.
4. For equally likely outcomes, probability is favourable outcomes divided by total outcomes.
5. Conditional probability divides the joint probability by the probability of the condition.
6. Expected value is the probability-weighted sum of possible values.

**Session outcome:** All six practice problems were solved and confirmed correct. No incorrect answers or forgotten rules were reported during the review.
