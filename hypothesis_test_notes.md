# Hypothesis Test Notes — Campaign A/B Experiment

## Business Context
A digital subscription company ran an A/B experiment to evaluate a new onboarding and activation campaign. Users were randomly split into:
- **Control group** (n = 693): Existing onboarding experience
- **Treatment group** (n = 715): New campaign experience

Leadership needs evidence to decide whether to launch the treatment to all users.

---

## Primary Hypothesis Test — Paid Conversion Rate (North Star Metric)

### Metric Being Tested
**Paid Conversion Rate** = Users who converted to paid / Total users in group

This metric was chosen as the primary test metric because:
1. It directly measures the business outcome (revenue-generating subscribers)
2. It is the North Star Metric for this experiment
3. All funnel steps (landing page visit → trial → onboarding → paid) lead to this outcome
4. A statistically significant improvement here justifies the cost of the campaign

---

### Hypotheses

| | Statement |
|--|-----------|
| **Null Hypothesis (H₀)** | The paid conversion rate of the Treatment group is **less than or equal to** that of the Control group. Treatment has no positive effect. |
| **Alternate Hypothesis (H₁)** | The paid conversion rate of the Treatment group is **greater than** that of the Control group. |

**Direction:** One-tailed test (we are testing whether Treatment is *better*, not just *different*)

**Significance Level (α):** 0.05

---

### Test Selected: One-Tailed Z-Test for Proportions

**Why Z-test for proportions?**
- Both groups have large sample sizes (n > 30)
- The outcome variable is binary (converted = 1, not converted = 0)
- We are comparing proportions between two independent groups
- The central limit theorem applies, making the normal approximation valid

**Why one-tailed?**
- We are only interested in whether Treatment improves conversion
- A two-tailed test would also flag Treatment being worse, which is already captured by guardrail analysis

---

### Test Inputs

| Input | Value |
|-------|-------|
| Control users (n₁) | 693 |
| Treatment users (n₂) | 715 |
| Control conversions | 22 |
| Treatment conversions | 50 |
| Control conversion rate (p₁) | 3.17% (0.0317) |
| Treatment conversion rate (p₂) | 6.99% (0.0699) |
| Absolute lift | +3.82 percentage points |
| Relative lift | +120.3% |

---

### Test Output

| Output | Value |
|--------|-------|
| Z-statistic | 3.2519 |
| P-value (one-tailed) | 0.000573 |
| Significance level (α) | 0.05 |
| Decision rule | Reject H₀ if p < 0.05 |
| **Result** | **REJECT H₀** |

**Conclusion:** The p-value (0.000573) is far below α = 0.05. We reject the null hypothesis. The treatment group's paid conversion rate is statistically significantly higher than the control group.

---

### Business Interpretation
The new onboarding campaign produces a **120.3% relative improvement** in paid conversion rate. With a p-value of 0.000573, there is less than a 0.06% probability that this result occurred by random chance. The experiment provides strong statistical evidence that the new campaign drives more paid conversions.

---

## Supporting Metric Tests

### 1. Onboarding Completion Rate
- **H₀:** Treatment onboarding rate ≤ Control onboarding rate
- **H₁:** Treatment onboarding rate > Control onboarding rate
- **Test:** One-tailed Z-test for proportions
- **Control:** 15.58% | **Treatment:** 21.26%
- **Z-statistic:** 2.7433 | **P-value:** 0.003041
- **Result:** ✅ Reject H₀ — Significant improvement

### 2. Trial Start Rate
- **Control:** 25.11% | **Treatment:** 29.09%
- **Z-statistic:** ~1.89 | **P-value:** ~0.030
- **Result:** ✅ Significant improvement

### 3. Landing Page Visit Rate
- **Control:** 63.64% | **Treatment:** 72.59%
- **P-value:** < 0.05
- **Result:** ✅ Significant improvement

### 4. Avg Revenue Per User (Mann-Whitney U)
- **Why Mann-Whitney?** Revenue is heavily right-skewed (most users = ₹0; some high earners skew the mean). Non-parametric test is more appropriate.
- **Control mean:** ₹51.75 | **Treatment mean:** ₹53.88
- **P-value:** 0.000695
- **Result:** ✅ Significant improvement in revenue per user

### 5. Avg Engagement Score (Welch T-test)
- **Why Welch T-test?** Engagement score is continuous and approximately normally distributed. Welch's variant is used because group variances may differ.
- **Control mean:** 57.03 | **Treatment mean:** 62.93
- **T-statistic:** 7.9445 | **P-value:** < 0.000001
- **Result:** ✅ Highly significant improvement

---

## Guardrail Metric Tests (One-tailed, testing if Treatment is WORSE)

### 1. Support Ticket Rate ⚠️ RISK FLAGGED
- **H₀:** Treatment support ticket rate ≤ Control rate
- **H₁:** Treatment rate > Control rate
- **Control:** 14.72% | **Treatment:** 24.76%
- **Z-statistic:** 4.7235 | **P-value:** 0.0000012
- **Result:** ❌ FAIL — Treatment significantly INCREASES support tickets
- **Business Risk:** Treatment users raise ~68% more support tickets. This indicates friction in the new onboarding experience or confusion caused by the campaign.

### 2. Revenue Per Converted User ⚠️ RISK FLAGGED
- **Control:** ₹1,630.10 per converter | **Treatment:** ₹770.41 per converter
- **Decline:** −52.7%
- **Interpretation:** While Treatment converts more users, those users pay significantly less per person. This could indicate the campaign is attracting lower-value or lower-commitment customers, or trial-to-paid steps are shorter/cheaper in the treatment flow.

### 3. Refund Rate
- **Control:** 0.00% | **Treatment:** 0.42%
- **Difference:** +0.42 percentage points
- **Interpretation:** Low in absolute terms but notable as Control had zero refunds. Warrants monitoring post-launch.

---

## Interpretation Logic Summary

| Metric | Direction | Significant? | Business Meaning |
|--------|-----------|-------------|-----------------|
| Paid Conversion Rate | ↑ Treatment higher | ✅ Yes | Core goal achieved |
| Onboarding Completion | ↑ Treatment higher | ✅ Yes | Better activation |
| Trial Start Rate | ↑ Treatment higher | ✅ Yes | More engaged top-funnel |
| Avg Revenue Per User | ↑ Treatment higher | ✅ Yes | More total revenue |
| Engagement Score | ↑ Treatment higher | ✅ Yes | Deeper product engagement |
| Support Ticket Rate | ↑ Treatment WORSE | ✅ Yes ⚠️ | Operational risk — users confused |
| Rev Per Converted User | ↓ Treatment WORSE | Not tested | Revenue quality concern |
| Refund Rate | ↑ Treatment WORSE | Not sig. | Monitor post-launch |

---

## Overall Test Verdict

> **The North Star Metric (Paid Conversion Rate) shows a statistically significant and practically meaningful improvement under Treatment (+120.3%, p = 0.000573).**
> **However, two guardrail metrics — support ticket rate and revenue per converted user — show statistically or practically significant degradation.**
> **Decision: Conditional launch with guardrail monitoring and support capacity planning.**
