# Recommendation Memo
**To:** Leadership / Product Decision Makers
**From:** Business Analyst
**Re:** Campaign A/B Experiment — Launch Decision
**Date:** June 2025
**Classification:** Internal — Decision Memo

---

## Executive Summary

The new onboarding and activation campaign (Treatment) produced a **statistically significant 120.3% improvement** in paid conversion rate versus the existing experience (Control). The primary experiment goal — improving user conversion — is decisively met.

However, two critical guardrail metrics raise concern:
1. **Support ticket rate increased by +68%** in Treatment (statistically significant, p < 0.000002)
2. **Revenue per converted user dropped by 52.7%** in Treatment (₹1,630 → ₹770 per converter)

**Final Recommendation: ⚠️ CONDITIONAL LAUNCH**

Launch the campaign to all users, but only after addressing the support ticket surge with improved in-product guidance and investigating the revenue-per-converter decline before scaling to high-value segments.

---

## 1. Business Problem Statement

### What decision needs to be made?
Whether to roll out the new onboarding and activation campaign to all users, replace it with the existing experience, or launch it conditionally to a subset of users.

### Who the decision impacts
- **Users:** Onboarding experience quality
- **Customer Support team:** Ticket volume and resolution load
- **Revenue / Finance:** Monthly recurring revenue composition
- **Product / Growth:** Conversion funnel design

### What metric should improve
The **Paid Conversion Rate** is the North Star Metric. The campaign must improve the percentage of users who convert from free/trial to paid subscribers within 30 days.

### What risks must be monitored
- Support ticket inflation (operational cost risk)
- Drop in revenue per converted user (revenue quality risk)
- Refund rate increase (customer satisfaction risk)
- Segment-level imbalance (fairness / performance risk by region or device)

### What evidence is required
- A statistically significant improvement in Paid Conversion Rate (p < 0.05)
- No statistically significant deterioration in guardrail metrics, OR a business case that the trade-off is acceptable
- Segment analysis confirming the improvement is consistent, not driven by one outlier group

---

## 2. North Star Metric

**North Star: Paid Conversion Rate**
= Users who converted to paid / Total users in group

### Why this is the North Star
- It directly measures the experiment's primary goal: turning free/trial users into paying subscribers
- It is downstream of all funnel steps — improvement here validates the entire campaign
- It ties directly to revenue and business sustainability
- All other positive metrics (trial start, onboarding completion, engagement) should ultimately flow into this

### Why other metrics are supporting, not North Star
- **Landing page visit rate** and **trial start rate** are leading indicators — necessary but not sufficient
- **Onboarding completion rate** measures process quality, not business outcome
- **Engagement score** measures product depth but a user can be highly engaged without converting
- **Revenue per user** is important but depends on pricing and plan mix, not just campaign effectiveness

### What could go wrong if optimized blindly
- Pushing for conversions through heavy discounts or short trials could inflate conversion rate while destroying per-user revenue (exactly what we see in this data: −52.7% revenue per converter)
- Aggressive push notifications or confusing onboarding that triggers support tickets
- Attracting low-intent users who churn quickly, harming LTV

---

## 3. KPI Tree Summary

```
                    🎯 NORTH STAR: Paid Conversion Rate
                               |
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
  Funnel Progression    Revenue Quality         User Engagement
  ├─ LP Visit Rate      ├─ ARPU (30d)           ├─ Engagement Score
  └─ Trial + Onboard    └─ Rev/Converter         └─ Days to Convert

  🛡️ GUARDRAILS: Support Ticket Rate | Refund Rate | Rev Per Converter
  📊 DIMENSIONS: Region | Device Type | Traffic Source | Plan Type
```

The KPI tree maps the path from user acquisition through engagement to paid conversion, with guardrail metrics ensuring the quality of that conversion is not sacrificed for quantity.

---

## 4. Experiment Result Summary

| Metric | Control | Treatment | Lift | Significant? |
|--------|---------|-----------|------|-------------|
| User Count | 693 | 715 | — | — |
| Landing Page Visit Rate | 63.64% | 72.59% | +8.95pp | ✅ Yes |
| Trial Start Rate | 25.11% | 29.09% | +3.98pp | ✅ Yes |
| Onboarding Completion Rate | 15.58% | 21.26% | +5.68pp | ✅ Yes |
| **Paid Conversion Rate ⭐** | **3.17%** | **6.99%** | **+3.82pp (+120%)** | **✅ Yes** |
| Avg Revenue Per User | ₹51.75 | ₹53.88 | +₹2.13 | ✅ Yes |
| Avg Revenue Per Converted User | ₹1,630 | ₹770 | **−₹860 (−52.7%)** | ⚠️ Risk |
| Refund Rate | 0.00% | 0.42% | +0.42pp | Monitor |
| **Support Ticket Rate** | **14.72%** | **24.76%** | **+10.04pp (+68%)** | **⚠️ Risk** |
| Avg Engagement Score | 57.03 | 62.93 | +5.90 | ✅ Yes |
| Avg Days to Convert | 8.86 | 6.40 | −2.46 days | ✅ Positive |

---

## 5. Hypothesis Test Interpretation

**Primary Test:** One-tailed Z-test for proportions on Paid Conversion Rate
- **H₀:** Treatment conversion rate ≤ Control conversion rate
- **H₁:** Treatment conversion rate > Control conversion rate
- **Z-statistic:** 3.2519
- **P-value:** 0.000573
- **Decision:** Reject H₀ at α = 0.05

**Conclusion:** The probability of observing this magnitude of improvement by chance is 0.057%. The conversion improvement is genuine and statistically robust.

**Supporting tests:** All funnel metrics (landing page, trial start, onboarding), revenue per user, and engagement score showed significant improvements under Treatment.

---

## 6. Guardrail Analysis

### 🛡️ Guardrail 1: Support Ticket Rate — ⚠️ FAIL

| | Control | Treatment |
|--|---------|-----------|
| Support Ticket Rate | 14.72% | 24.76% |
| Absolute Increase | — | +10.04 percentage points |
| Relative Increase | — | +68.2% |
| P-Value | — | 0.0000012 |

**Assessment:** This is the most significant guardrail failure. Treatment users are raising support tickets at nearly 1.7× the rate of Control users. This may indicate:
- The new onboarding experience introduces confusion or unclear steps
- The campaign creates expectations that the product cannot immediately meet
- Technical issues specific to the new flow

**Business Impact:** At Treatment scale (715 users → projected full rollout), this represents thousands of additional support tickets per month, increasing operational cost and risk of churn if issues go unresolved.

**Mitigation required before launch:** Investigate root causes of tickets (ticket categorisation analysis), add in-product tooltips or FAQ access during onboarding, and ensure support team capacity is scaled.

---

### 🛡️ Guardrail 2: Revenue Per Converted User — ⚠️ RISK

| | Control | Treatment |
|--|---------|-----------|
| Revenue Per Converter | ₹1,630.10 | ₹770.41 |
| Drop | — | −52.7% |

**Assessment:** While Treatment converts more users (3.17% → 6.99%), the average revenue generated per converter dropped by more than half. Possible explanations:
- The campaign disproportionately attracts users on lower-priced plans (Basic or Free plan users converting at higher rates)
- Shorter trial periods or promotional pricing in the treatment flow
- Lower-intent users being pushed into conversion by the campaign, who then churn quickly

**Business Impact:** Net revenue impact requires LTV analysis beyond 30 days. The conversion volume increase (+120.3%) must outweigh the per-user revenue decline (−52.7%) for the campaign to be net positive.

**Back-of-envelope check:**
- Control: 22 converters × ₹1,630 = ₹35,860 total revenue
- Treatment: 50 converters × ₹770 = ₹38,521 total revenue
- Net: Treatment generates ~₹2,661 more total revenue in the experiment

So total revenue is modestly higher, but per-user quality is lower. If high-value converters churn faster in Treatment, this advantage disappears post-30-days.

---

### 🛡️ Guardrail 3: Refund Rate — Monitor

| | Control | Treatment |
|--|---------|-----------|
| Refund Rate | 0.00% | 0.42% |

**Assessment:** Not statistically significant at current sample sizes, but the direction is negative — Control had zero refunds. This warrants post-launch monitoring over 60–90 days.

---

## 7. Segment-Level Insights

### By Region
| Region | Control Conv | Treatment Conv | Lift |
|--------|------------|----------------|------|
| North | 3.45% | 8.89% | +5.44pp ✅ |
| South | 3.26% | 7.61% | +4.35pp ✅ |
| East | 2.53% | 6.40% | +3.87pp ✅ |
| West | 3.38% | 5.03% | +1.65pp 🔶 |

**Insight:** North region shows the strongest lift. West shows the smallest lift — investigate whether the campaign creative resonates less with Western users.

### By Device Type
| Device | Control Conv | Treatment Conv | Lift |
|--------|------------|----------------|------|
| Mobile | 2.57% | 7.34% | +4.77pp ✅ |
| Tablet | 1.79% | 7.14% | +5.35pp ✅ |
| Desktop | 4.50% | 6.54% | +2.04pp 🔶 |

**Insight:** Mobile and Tablet users benefit far more from the treatment. Desktop users show the smallest lift. The new onboarding may be optimised for touch interfaces.

### By Traffic Source
| Source | Control | Treatment | Lift |
|--------|---------|-----------|------|
| Referral | 2.47% | 10.99% | +8.52pp ✅ |
| Email | 2.70% | 7.14% | +4.44pp ✅ |
| Organic | 2.03% | 6.22% | +4.19pp ✅ |
| Paid Search | 1.28% | 6.25% | +4.97pp ✅ |
| Social | 7.69% | 6.02% | −1.67pp ⚠️ |

**Insight:** Referral users show the highest absolute lift. Social traffic actually performs *worse* under Treatment — the campaign may conflict with the expectation set by social creatives.

### By Plan Type
| Plan | Control | Treatment | Lift |
|------|---------|-----------|------|
| Free | 3.05% | 9.24% | +6.19pp ✅ |
| Basic | 3.59% | 3.83% | +0.24pp 🔶 |
| Premium | 2.75% | 6.25% | +3.50pp ✅ |

**Insight:** Free plan users respond most strongly to the campaign. Basic plan users show almost no lift — the campaign may not address their specific activation barriers.

---

## 8. Final Recommendation

### ⚠️ CONDITIONAL LAUNCH

**Launch the campaign**, but with the following conditions:

| Condition | Action Required |
|-----------|----------------|
| Support ticket surge | Investigate ticket categories; add in-product FAQ/guidance; scale support team before full rollout |
| Revenue per converter drop | Run 90-day LTV analysis on experiment cohort before declaring full success; investigate plan mix of converters |
| Social traffic underperformance | Pause campaign for Social traffic source; A/B test different creative for social channel |
| Basic plan users | Develop a separate activation flow for Basic plan users; current campaign does not move them |
| Refund rate monitoring | Set up 60-day refund rate alert; if Treatment cohort exceeds 1.5%, investigate and pause |

### Confidence in launch
- **Primary metric:** High confidence — large effect size, p < 0.001
- **Revenue uplift:** Moderate confidence — positive in 30d window but LTV unknown
- **Operational risk:** Significant — support ticket load must be managed

---

## 9. Risks and Limitations

1. **LTV not measured:** The experiment only captures 30-day revenue. If Treatment attracts lower-commitment users who churn at Month 2, the revenue advantage disappears.
2. **Small converter sample for guardrail tests:** Revenue-per-converter comparison is based on 22 (Control) and 50 (Treatment) converters — small for drawing strong conclusions.
3. **Novelty effect:** Treatment performance may decline once the "new experience" becomes routine.
4. **Support ticket cause unknown:** We do not have ticket category data to know whether tickets are about the campaign flow itself or pre-existing product issues surfaced by more engaged users.
5. **External factors:** Experiment ran across different signup dates — seasonality effects not controlled for.

---

## 10. Next Steps

1. **Week 1–2:** Categorise support tickets raised by Treatment users; identify top 3 pain points
2. **Week 2:** Fix identified UX issues in the onboarding flow; re-run a variant
3. **Month 1:** Launch to all segments *except* Social traffic (A/B test new creative for Social)
4. **Month 2:** Pull 60-day LTV data on experiment cohort to validate revenue quality
5. **Month 3:** Full retrospective — compare support ticket rates, refund rates, and LTV across cohorts
6. **Ongoing:** Set up live monitoring dashboard for conversion rate, support ticket rate, and refund rate segmented by traffic source and device type
