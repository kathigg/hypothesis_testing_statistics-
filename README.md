# MATH 205 Lab 11: Hypothesis Testing (Python / Google Colab)

## Overview
The lab focuses on writing general-purpose hypothesis test functions, performing one-sample and two-sample tests, computing critical values, and automating the decision to reject or fail to reject the null hypothesis.

These scripts reproduce all examples from the lab handout and complete both exercises in full.

## Learning Objectives
This lab covers the following major statistical concepts:

### Hypothesis Testing Basics
- Formulating null (H0) and alternative (Ha) hypotheses
- Understanding test direction:
  - Two-sided (≠)
  - Left-tailed (<)
  - Right-tailed (>)
- Determining whether sample evidence contradicts H0

### Tests for a Population Mean

#### Z-test
Used when:
- Population standard deviation is known, or
- Sample size is large (n ≥ 40)

Includes:
- z-critical values (z_alpha, z_alpha/2)
- Confidence-style rejection regions

#### T-test
Used when:
- Population sigma is unknown
- Sample size is small

Includes:
- t-critical values (t_alpha, t_alpha/2, df = n − 1)

### Two-Sample Z-Test (Difference of Means)
- Used when both population standard deviations are known
- Test statistic based on:
  z = ((xbar - ybar) - delta0) / sqrt(sigma1^2 / m + sigma2^2 / n)

### Critical Regions and Decision Making
- Calculating standard error (SE)
- Computing lower and upper bounds of rejection regions
- Interpreting whether the test statistic falls inside the rejection region
- Producing a statistical conclusion ("Reject H0" or "Do Not Reject H0")

## Implemented Functions

### 1. Two-sided Z-test (Example 1)
def hyp_test_z(mu, s, n, alpha, xbar)

### 2. One-sided T-test, upper-tail (Example 2)
def hyp_test_t_upp(mu, s, n, alpha, xbar)

### 3. Two-sided T-test (Exercise 1)
def hyp_test_t_two_sided(mu0, s, n, alpha, xbar)

### 4. Two-sample Z-test (Exercise 2)
def hyp_test_two_pop_z(delta0, sigma1, sigma2, m, n, alpha, xbar, ybar)

## Repository Structure
```
README.md
lab11.ipynb
```

## How to Run (Google Colab)
1. Open the notebook in Google Colab.
2. Ensure NumPy and SciPy are available:
   import numpy as np
   import scipy.stats as st
3. Run each cell to see the hypothesis test results printed.

## Example Usage

### Example 1 — Z-test
hyp_test_z(10, 1, 100, 0.01, 8)

### Example 2 — One-sided T-test
hyp_test_t_upp(25, 1.5, 10, 0.05, 22)

### Exercise 1 — Two-sided T-test
hyp_test_t_two_sided(20, 2, 25, 0.01, 18)

### Exercise 2 — Two-sample Z-test
hyp_test_two_pop_z(100, 100, 30, 30, 35, 0.10, 350, 300)

## References
MATH 205: Lab 11 Instructions — Hypothesis Testing (included in repository)

## Notes
- All functions are general-purpose and reusable.
- Output includes clear interpretations of rejection boundaries and conclusions.