# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context
A digital subscription company ran an A/B experiment to evaluate a new onboarding and activation campaign. Users were randomly assigned to:
- **Control group** (n = 693): Existing onboarding experience
- **Treatment group** (n = 715): New campaign experience

The business question: **Should the treatment be launched to all users?**

---

## Dataset Description

| Field | Detail |
|-------|--------|
| File | `campaign_experiment_data.xlsx` |
| Raw rows | 1,408 (8 exact duplicates removed → 1,400 used) |
| Columns | 16 |
| Key fields | user_id, experiment_group, region, device_type, traffic_source, plan_type, visited_landing_page, started_trial, completed_onboarding, converted_to_paid, revenue_30d, support_tickets_30d, refund_requested, days_to_convert, engagement_score |

### Data Quality Checks Performed
| Check | Finding | Action |
|-------|---------|--------|
| Exact duplicate rows | 8 found | Removed (kept first occurrence) |
| Duplicate user_id | 8 (same as exact dups) | Resolved by dedup |
| Missing device_type | 18 rows | Retained; excluded from device segment |
| Missing traffic_source | 24 rows | Retained; excluded from traffic segment |
| Missing engagement_score | 14 rows | Excluded from engagement test only |
| Missing days_to_convert | 1,336 rows | Expected — only converters have values |
| Binary field validity | All binary cols [0,1] | No invalid values |
| Revenue outliers | Max ₹8,610.72 | Retained — valid high-value converters |
| Group balance | 693 vs 715 | Acceptable ~50/50 split |
| Segment distribution | Checked across all segments | No significant imbalance |

---

## North Star Metric Selected

**🎯 Paid Conversion Rate** = Users who converted to paid / Total users

### Why this metric?
- Directly measures the campaign's primary business goal: turning users into paying subscribers
- All funnel steps (visit → trial → onboarding) flow into this outcome
- Directly tied to revenue and business sustainability

### Why other metrics are supporting, not North Star
- **Landing page visit rate / Trial start rate:** Leading indicators — necessary but not sufficient
- **Onboarding completion rate:** Process quality, not business outcome
- **Engagement score:** Depth proxy; engaged ≠ paid
- **Revenue per user:** Depends on pricing mix, not campaign alone

### Risk if optimized blindly
Heavy discounts or aggressive pushes can inflate conversion while destroying per-user revenue — which is exactly what the guardrail analysis reveals in this dataset.

---

## KPI Tree Summary

```
                    🎯 NORTH STAR: Paid Conversion Rate
                               |
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
  Funnel Progression    Revenue Quality         User Engagement
  ├─ LP Visit Rate      ├─ ARPU (30d)           ├─ Engagement Score
  └─ Trial + Onboarding └─ Rev/Converter         └─ Days to Convert

  🛡️ GUARDRAILS:
     Support Ticket Rate | Refund Rate | Rev Per Converted User

  📊 ANALYSIS DIMENSIONS:
     Region | Device Type | Traffic Source | Plan Type
```

Full KPI tree image: `outputs/kpi_tree.png`

---

## Experiment Analysis Approach

### Files
- `analysis/experiment_analysis.xlsx` — 3 sheets: Data Quality Check, Group Summary (all metrics with statistical test results), Segment Analysis (by region, device, traffic source, plan type)
- `outputs/experiment_summary.xlsx` — 6 sheets: Executive Summary, full metric comparison, and 4 segment breakdowns

### Metrics Computed for Each Group
1. User count
2. Landing page visit rate
3. Trial start rate
4. Onboarding completion rate
5. Paid conversion rate
6. Avg revenue per user
7. Avg revenue per converted user
8. Refund rate
9. Support ticket rate
10. Avg engagement score
11. Avg days to convert

All metrics also analysed by: Region, Device Type, Traffic Source, Plan Type.

---

## Hypothesis Test Summary

### Primary Test — Paid Conversion Rate (North Star)
| Parameter | Value |
|-----------|-------|
| H₀ | Treatment conversion ≤ Control conversion |
| H₁ | Treatment conversion > Control conversion |
| Test | One-tailed Z-test for proportions |
| α | 0.05 |
| Control | 22/693 = 3.17% |
| Treatment | 50/715 = 6.99% |
| Absolute Lift | +3.82 percentage points |
| Relative Lift | +120.3% |
| Z-statistic | 3.2519 |
| P-value | 0.000573 |
| **Result** | **✅ REJECT H₀ — Significant** |

### Supporting Metric Tests
| Metric | Test | P-value | Result |
|--------|------|---------|--------|
| Onboarding Completion | Z-test | 0.003041 | ✅ Sig |
| Trial Start Rate | Z-test | ~0.030 | ✅ Sig |
| Landing Page Visit | Z-test | < 0.05 | ✅ Sig |
| Revenue Per User | Mann-Whitney U | 0.000695 | ✅ Sig |
| Engagement Score | Welch T-test | < 0.000001 | ✅ Sig |

### Guardrail Tests
| Metric | P-value | Direction | Risk |
|--------|---------|-----------|------|
| Support Ticket Rate | 0.0000012 | Treatment worse | ⚠️ HIGH |
| Revenue Per Converter | — | −52.7% drop | ⚠️ MEDIUM |
| Refund Rate | Not sig | +0.42pp | 🔶 Monitor |

---

## Guardrail Metrics Considered

### 1. Support Ticket Rate ⚠️ HIGH RISK
- Control: 14.72% | Treatment: 24.76% | Increase: +68.2% | p < 0.000002
- Treatment users raise significantly more support tickets — indicates friction or confusion in the new onboarding flow

### 2. Revenue Per Converted User ⚠️ MEDIUM RISK
- Control: ₹1,630 | Treatment: ₹770 | Drop: −52.7%
- More conversions but each converter is worth less — revenue quality concern

### 3. Refund Rate 🔶 MONITOR
- Control: 0.00% | Treatment: 0.42%
- Not statistically significant but Control had zero refunds; warrants post-launch monitoring

---

## Final Recommendation

**⚠️ CONDITIONAL LAUNCH**

Launch the campaign with mandatory pre-conditions:
1. Investigate and address the root causes of the support ticket surge before full rollout
2. Run 90-day LTV analysis to validate whether revenue quality holds beyond 30 days
3. Pause campaign for **Social traffic** (only segment where Treatment underperforms Control)
4. Develop a separate activation flow for **Basic plan users** (near-zero lift in this segment)
5. Set up live monitoring alerts for support ticket rate and refund rate

---

## Assumptions and Limitations

1. Experiment data covers only 30-day post-signup window — LTV beyond 30 days is unknown
2. Date-based selection effects (signup_date range) not fully controlled
3. Revenue-per-converter analysis based on small sub-samples (n=22 and n=50 converters)
4. Support ticket categories not available — cannot identify exact friction points
5. Novelty effect not controlled — Treatment performance may normalise over time
6. 8 duplicate rows removed; may slightly affect group balance (was 1,408 → 1,400)

---

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/summary_metrics.png` | Full Control vs Treatment metric comparison table |
| `screenshots/hypothesis_test_output.png` | Z-test results, funnel chart, guardrail analysis |
| `screenshots/kpi_tree_preview.png` | Full KPI tree with North Star, drivers, sub-drivers, guardrails |

---

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx   ← Original dataset
├── analysis/
│   ├── experiment_analysis.xlsx        ← Data quality + group summary + segments
│   └── hypothesis_test_notes.md        ← Full hypothesis framing + test results
├── outputs/
│   ├── kpi_tree.png                    ← KPI framework visual
│   ├── experiment_summary.xlsx         ← Executive summary + segment breakdowns
│   └── recommendation_memo.md          ← Full decision memo for leadership
├── screenshots/
│   ├── summary_metrics.png             ← Metric comparison table
│   ├── hypothesis_test_output.png      ← Test output + funnel + guardrail charts
│   └── kpi_tree_preview.png            ← KPI tree preview
└── README.md
```
