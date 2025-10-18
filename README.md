
---

# 3 — Privacy-preserving Analytics Pipeline (dp_pipeline.py)

**File:** `src/dp_pipeline.py`
```python
#!/usr/bin/env python3
"""
Privacy-preserving Analytics Pipeline (Laplace DP)
- Demonstrates a safe DP aggregator with budget accounting.
Run: python3 src/dp_pipeline.py
"""
import math, random, json, time
from typing import List

class PrivacyAccountant:
    def __init__(self, epsilon_total: float):
        self.total = epsilon_total
        self.used = 0.0
    def allocate(self, eps: float):
        if self.used + eps > self.total:
            raise ValueError("Privacy budget exceeded")
        self.used += eps
        return True
    def remaining(self):
        return self.total - self.used

def laplace_noise(scale: float):
    u = random.random() - 0.5
    return -scale * math.copysign(1.0, u) * math.log(1 - 2 * abs(u))

class DPAggregator:
    def __init__(self, accountant: PrivacyAccountant, sensitivity=1.0):
        self.accountant = accountant
        self.sensitivity = sensitivity
    def dp_sum(self, values: List[float], eps: float):
        self.accountant.allocate(eps)
        true = sum(values)
        scale = self.sensitivity / eps
        return true + laplace_noise(scale)

def demo():
    acct = PrivacyAccountant(1.0)
    dp = DPAggregator(acct)
    data = [random.uniform(0,10) for _ in range(100)]
    print("True sum:", sum(data))
    print("DP sum (eps=0.5):", dp.dp_sum(data, 0.5))
    print("Remaining budget:", acct.remaining())

if __name__ == "__main__":
    demo()
