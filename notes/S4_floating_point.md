# Day 6 S4: Floating-Point Formats

## 1. FP32 and FP16 Bit Layout

Floating-point numbers use three components:

- Sign: represents positive or negative values.
- Exponent: controls the range or magnitude of the number.
- Mantissa (fraction): controls the precision of the number.

| Component | FP32 | FP16 |
|---|---:|---:|
| Total bits | 32 | 16 |
| Sign bits | 1 | 1 |
| Exponent bits | 8 | 5 |
| Mantissa bits | 23 | 10 |
| Exponent bias | 127 | 15 |

## 2. Range and Precision

| Property | FP32 | FP16 |
|---|---:|---:|
| Largest finite value | Approximately 3.4 × 10^38 | 65,504 |
| Smallest positive normal value | Approximately 1.175 × 10^-38 | Approximately 6.104 × 10^-5 |
| Approximate decimal precision | 7 digits | 3–4 digits |

## 3. Key Differences

- FP32 provides higher precision because it has 23 mantissa bits.
- FP16 has only 10 mantissa bits, so it represents values less precisely.
- FP32 supports a much wider numerical range than FP16.
- FP16 uses 16 bits, half the storage of FP32.
- FP16 can overflow when a value exceeds its largest finite value of 65,504.

### Example

A value such as 70,000 can be represented by FP32, but it exceeds the largest finite FP16 value. Therefore, converting it to FP16 results in infinity.

### Easy Way to Remember

FP32 = higher precision + wider range + more memory.

FP16 = lower precision + smaller range + less memory.
## 4. NumPy Demonstrations of Precision Loss

NumPy version used: 2.4.6

### Example 1: Floating-Point Rounding

NumPy demonstration: `np.float32(0.1) + np.float32(0.2)`. Compare this with the Python expression `0.1 + 0.2`.

Observed results:
- Python float: 0.30000000000000004
- FP32: 0.3

Explanation: Some decimal fractions cannot be represented exactly in binary floating-point format. Small rounding differences can occur.

### Example 2: FP16 Overflow

Observed result: `inf`

Explanation: The largest finite FP16 value is 65,504. Since 70,000 exceeds this limit, conversion produces infinity.

### Example 3: Adding a Small Number to a Large Number

Observed results:
- FP32: 100000000.0
- FP16: approximately 1000.5

Explanation:
- In FP32, adding 1 to 100 million does not change the stored result because the increment is too small at that magnitude.
- In FP16, adding 0.3 to 1000 is rounded to the nearest representable FP16 value, approximately 1000.5.

### Key Takeaways

1. Floating-point arithmetic can introduce rounding errors.
2. FP16 can overflow when values exceed its limited numerical range.
3. Small changes may disappear or be rounded when added to large values.
4. Lower precision saves memory but can affect numerical accuracy.

## 5. Why Small Precision Changes Can Alter Detection Scores

Consider a pothole detection model with a confidence threshold of 0.50.

| Detection | FP32 Confidence | FP16 Confidence |
|---|---:|---:|
| Pothole A | 0.5012 | 0.4998 |
| Pothole B | 0.8500 | 0.8496 |

### Explanation

- In FP32, Pothole A passes because its score is above 0.50.
- In FP16, Pothole A fails because its score is below 0.50.
- Pothole B passes in both formats.

FP16 has fewer mantissa bits than FP32. Small rounding differences can change confidence scores during model inference.

When a confidence score is close to the detection threshold, a small numerical change can alter whether the detection is accepted or rejected.

### Possible Effects

- Number of detected potholes may change.
- Precision and recall may change.
- False positives and false negatives may change.
- Final detections after Non-Maximum Suppression (NMS) may differ.

### Key Takeaway

A small numerical difference can cause a different detection decision when the confidence score is close to the threshold. Therefore, lower-precision models must be evaluated for detection quality, not just inference speed.
