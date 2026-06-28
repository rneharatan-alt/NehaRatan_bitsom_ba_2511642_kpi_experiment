# Onboarding & Activation Campaign Experiment

## Executive overview

A subscription-based digital product company tested a new onboarding and activation campaign against its existing experience. Eligible new users were randomly assigned to:

- **Control:** existing onboarding experience
- **Treatment:** new onboarding and activation campaign

The decision is whether to launch the treatment broadly, limit it to selected users, or continue testing. The analysis uses a cleaned, deduplicated intent-to-treat population of **1,400 users**: **690 Control** and **710 Treatment**.

**Current recommendation: Continue testing; do not launch globally yet.** The treatment improves the available early-activation proxy, but it also creates a large and statistically reliable support-demand increase. The complete product-value definition of 7-day activation is not instrumented in the supplied data.

Detailed leadership recommendation: [outputs/recommendation_memo.md](outputs/recommendation_memo.md)

---

## 1. Business context and problem statement

Leadership needs to decide whether the new onboarding campaign should replace the existing experience for all eligible new users. This decision affects:

- **New users**, whose ability to reach product value, convert, and remain engaged may change.
- **Product, Growth, Marketing, Engineering, and Support teams**, which own the flow, messaging, reliability, and service workload.
- **Business leadership and Finance**, because activation, conversion, revenue quality, retention, and operating costs determine whether the campaign creates sustainable growth.

The campaign should improve the percentage of new users who reach meaningful product value early in their lifecycle. However, the company must also monitor whether the campaign increases confusion, support contacts, refunds, low-quality conversions, technical problems, or negative outcomes for important user segments.

A rollout recommendation requires a valid experiment assignment, clean data, a statistically and practically meaningful primary-metric result, and guardrail outcomes that stay within acceptable tolerances.

---

## 2. Dataset description

### Source and analysis population

| Item | Description |
|---|---|
| Source file | `campaign_experiment_data.xlsx` |
| Raw records | 1,408 |
| Clean analysis records | 1,400 unique users |
| Control group | 690 users (49.3%) |
| Treatment group | 710 users (50.7%) |
| Unit of analysis | User; analyzed according to original experiment assignment (intent-to-treat) |
| Treatment | New onboarding and activation campaign |
| Control | Existing onboarding experience |

### Key data elements

The experiment file contains user-level group assignment, segment attributes, early funnel events, paid-conversion outcome, revenue, refunds, support activity, engagement, and conversion timing. Segment attributes include **region, device type, traffic source, and plan type**.

### Data preparation and quality checks

The cleaned data is available in [analysis/experiment_analysis.xlsx](analysis/experiment_analysis.xlsx), primarily in `Cleaned_Experiment_Data`. The workbook also retains source traceability and includes `Data_Quality_Audit`, `Segment_Balance`, `Duplicate_Log`, `Hypothesis_Test`, and `Guardrail_Evaluation` sheets.

| Required check | Result | Handling |
|---|---|---|
| Missing values | Missing device type (18), traffic source (24), engagement score (14), and days to convert for non-converters | Device type and traffic source were labeled `Unknown`; engagement blanks were retained and excluded only from engagement averages; non-converter days-to-convert blanks were retained as not applicable. |
| Group counts | Near-even allocation after cleaning | No rebalancing applied. |
| Duplicate user IDs | 8 exact duplicate records | First instance retained; repeated rows removed and documented in `Duplicate_Log`. |
| Invalid binary values | No invalid values in binary event fields | No correction required. |
| Revenue outliers | 4 high positive-revenue observations above the IQR upper fence | Retained because no evidence suggested data error; flagged for sensitivity interpretation. |
| Segment distribution | Region, device type, traffic source, and plan type reviewed by group | Reported in `Segment_Balance`; `Unknown` categories remain visible. |

No records were removed for missing values, binary validity, or revenue outliers. Only exact duplicate records were removed.

---

## 3. North Star metric

### Selected metric: 7-day activation rate

**Definition:** the percentage of eligible new users who complete onboarding, reach the pre-defined core product-value event, and return to use the product within seven days of signup.

\[
\text{7-Day Activation Rate} = \frac{\text{Eligible new users completing the full activation event within 7 days}}{\text{Eligible users assigned to the experiment}}
\]

### Why this is the North Star

The campaign is designed to help new users reach meaningful value early, not merely to generate clicks, screen views, or trial starts. Genuine activation is an early leading indicator in the subscription-growth journey:

**New signups → Activated users → Retained users → Paying subscribers → Recurring revenue**

A rise in activation should expand the pool of users likely to engage, convert, and remain customers, provided that revenue quality and customer experience remain healthy.

### Why other metrics are supporting metrics

- **Landing-page visits, trial starts, and onboarding completion** diagnose where the funnel changes, but they do not prove users reached product value.
- **Paid conversion, revenue per user, and revenue per converted user** show monetization impact, but are downstream and influenced by plan mix, pricing, and payment timing.
- **Engagement score and days to convert** indicate early quality and speed of value realization.
- **Refunds, support tickets, and segment-level outcomes** are guardrails that prevent an apparent activation gain from masking customer harm or low-quality growth.

### Metric limitation in this dataset

The supplied file does **not** include the timestamped core-product action and return-event data needed to measure the full 7-day activation definition. Therefore, the statistical test uses **onboarding completion** as the closest observable early-activation proxy. This is a useful signal, but not final proof of true 7-day activation.

---

## 4. KPI tree summary

The KPI tree connects the North Star to three primary drivers:

1. **Onboarding completion**
   - Onboarding start rate
   - Onboarding completion rate among starters
2. **Time to first value**
   - Core-action completion rate
   - Median time to first value
3. **Early engagement and return**
   - Day-1 return rate
   - Multi-day engagement rate during the first week

The KPI tree also highlights guardrails: paid conversion, Day-30 retention, cancellation/refund behavior, and support tickets/product errors. These ensure that an activation improvement is genuine, sustainable, and not created by confusing or overly aggressive onboarding.

- Full image: [outputs/kpi_tree.png](outputs/kpi_tree.png)
- Preview screenshot: [screenshots/kpi_tree_preview.png](screenshots/kpi_tree_preview.png)

![KPI tree preview](screenshots/kpi_tree_preview.png)

---

## 5. Experiment analysis approach

1. **Clean and validate data.** Deduplicate users, review missingness, validate binary fields, flag revenue outliers, and assess group/segment balance.
2. **Use intent-to-treat comparison.** Each user remains in the group to which they were assigned.
3. **Compare Control and Treatment.** Calculate user count, funnel rates, paid conversion, revenue, refunds, support-ticket rate, engagement score, and days to convert.
4. **Evaluate segments.** Compare at least three metrics by region, device type, traffic source, and plan type to identify concentrated risks.
5. **Test the primary proxy.** Apply a one-tailed pooled two-proportion z-test to onboarding completion, the available proxy for the intended activation metric.
6. **Evaluate guardrails separately.** Use two-sided tests for support rate and other harm-sensitive guardrails; use Fisher’s exact test for sparse refund data, Welch tests for means, and a Mann–Whitney test for skewed converted-user revenue.
7. **Apply a business decision standard.** A full launch requires a meaningful primary-metric improvement, acceptable guardrails, and verified instrumentation for true 7-day activation.

Supporting files:

- [Experiment analysis workbook](analysis/experiment_analysis.xlsx)
- [Experiment summary workbook](outputs/experiment_summary.xlsx)
- [Hypothesis test notes](analysis/hypothesis_test_notes.md)
- [Guardrail evaluation](analysis/guardrail_evaluation.md)

---

## 6. Experiment result summary

| Metric | Control | Treatment | Treatment − Control | Interpretation |
|---|---:|---:|---:|---|
| User count | 690 | 710 | +20 | Near-balanced analysis population |
| Landing-page visit rate | 63.62% | 72.39% | **+8.77 pp** | Stronger campaign reach / response |
| Trial-start rate | 25.07% | 28.96% | **+3.89 pp** | More users begin the trial journey |
| Onboarding completion / activation proxy | 15.65% | 21.13% | **+5.47 pp** | Strong positive early-activation signal |
| Paid conversion rate | 3.19% | 7.04% | **+3.85 pp** | Downstream conversion improves |
| Average revenue per user | $51.97 | $54.25 | **+$2.28** | Slight increase per assigned user |
| Average revenue per converted user | $1,630.10 | $770.41 | **−$859.69** | Revenue-quality metric requires monitoring |

The summary workbook provides the full calculation table and segment-level views: [outputs/experiment_summary.xlsx](outputs/experiment_summary.xlsx).

---

## 7. Hypothesis test summary

### Test setup

| Item | Choice |
|---|---|
| Metric tested | Onboarding completion, used as the available early-activation proxy |
| Null hypothesis | Treatment activation-proxy rate is less than or equal to Control |
| Alternative hypothesis | Treatment activation-proxy rate is greater than Control |
| Test type | One-tailed pooled two-proportion z-test |
| Significance level | \(\alpha = 0.05\) |
| Decision rule | Reject the null when the one-tailed p-value is below 0.05 and Treatment is higher than Control |

### Test result

| Input / output | Control | Treatment / Result |
|---|---:|---:|
| Users | 690 | 710 |
| Successes | 108 | 150 |
| Rate | 15.65% | 21.13% |
| Absolute lift | — | **+5.47 percentage points** |
| Relative lift | — | **+34.98%** |
| z statistic | — | 2.6414 |
| One-tailed p-value | — | **0.0041** |
| 95% CI for absolute lift | — | **+1.43 pp to +9.52 pp** |

**Interpretation:** Reject the null hypothesis. The treatment is statistically better than Control on the available activation proxy and exceeds the working point-estimate benchmark of +2 percentage points. However, the confidence interval includes values below +2 pp, and the tested proxy is not the complete 7-day activation event. The finding is positive but insufficient by itself to authorize a global launch.

- Detailed notes: [analysis/hypothesis_test_notes.md](analysis/hypothesis_test_notes.md)
- Test evidence: [screenshots/hypothesis_test_output.png](screenshots/hypothesis_test_output.png)

![Hypothesis test output](screenshots/hypothesis_test_output.png)

---

## 8. Guardrail metrics considered

The recommendation does not rely only on better onboarding completion or paid conversion.

| Guardrail | Control | Treatment | Evidence | Assessment |
|---|---:|---:|---|---|
| Support-ticket rate (users with ≥1 ticket) | 14.78% | 24.79% | **+10.01 pp; p < 0.001** | **Material risk** |
| Refund-request rate | 0.00% | 0.42% | +0.42 pp; Fisher p = 0.250 | Monitor; rare but worse direction |
| Average engagement score | 57.03 | 62.94 | +5.91; Welch p < 0.001 | Favorable |
| Average days to convert, paid users | 8.86 days | 6.40 days | −2.46 days; Welch p = 0.008 | Favorable |
| Revenue per converted user | $1,630.10 | $770.41 | −$859.69; Mann–Whitney p = 0.064 | Monitor revenue quality |

### Guardrail conclusion

The treatment increases engagement and helps paid users convert faster. It also slightly improves average revenue per assigned user. However, the **support-ticket rate rises by 67.7% relative**, from 14.78% to 24.79%, and this deterioration is statistically reliable. This is the main customer-experience and operating-cost risk that blocks a global launch.

Refunds and revenue per converted user also move in an unfavorable direction, although available evidence is not conclusive at the 5% threshold. These outcomes should remain monitored in any follow-up test.

---

## 9. Segment-level insight

The notable segment risk appears in **Social traffic**:

| Metric | Control | Treatment | Difference | Evidence |
|---|---:|---:|---:|---|
| Paid conversion rate, Social traffic | 10 / 129 = 7.75% | 8 / 132 = 6.06% | **−1.69 pp** | Two-sided p = 0.590; not conclusive |

This decline is not statistically conclusive, but it is the only material known traffic-source segment with a negative paid-conversion movement. The next test should diagnose message-to-landing-page alignment, user intent, device mix, and support-ticket reasons for Social traffic before expanding treatment exposure.

No broad decline was found across the reviewed region, device-type, or plan-type segments.

---

## 10. Final recommendation and next steps

### Recommendation: Continue testing — do not launch globally yet

The treatment has a meaningful positive signal on onboarding completion / activation proxy (**+5.47 pp; one-tailed p = 0.0041**) and paid conversion (**+3.85 pp**). It does not yet meet the standard for a 100% rollout because:

1. The support-ticket rate increases by **+10.01 pp** and is statistically significant (**p < 0.001**).
2. The true 7-day activation definition cannot be measured from the available data.
3. Revenue per converted user falls materially in direction, and refunds are worse in direction.
4. Social traffic shows a negative paid-conversion movement that warrants diagnosis.

### Recommended next steps

1. **Instrument the full North Star**: capture the core product-value event and return event within seven days.
2. **Diagnose support tickets**: categorize by reason, flow step, severity, platform, traffic source, and campaign message.
3. **Fix the underlying friction**: simplify unclear steps, correct defects, and improve eligibility/pricing/messaging clarity.
4. **Run a controlled follow-up**: use a limited phased exposure after fixes; retain a Control group.
5. **Set explicit guardrail thresholds before the next test**: especially support-ticket rate, refunds, revenue quality, and segment-level conversion.
6. **Monitor retention and renewal**: validate whether the incremental conversions become durable, higher-quality subscribers.

---

## 11. Assumptions and limitations

- **Proxy limitation:** `completed_onboarding` is assumed to be the closest available early-activation proxy, but it does not prove core-value realization and return usage within seven days.
- **No downstream retention event:** the supplied data does not permit direct Day-7 or Day-30 retention analysis.
- **Support-ticket quality unavailable:** ticket reason, severity, resolution time, and cost are not included, so the support increase cannot yet be root-caused.
- **Revenue is skewed:** a small number of high-revenue users affects means. Revenue outliers were retained because they did not appear erroneous, and median/non-parametric checks were used for converted-user revenue.
- **Refund sample is sparse:** only three treatment refund requests were observed, limiting statistical power.
- **Segment inference is limited:** subgroup sample sizes are smaller than the overall sample, so segment findings are directional unless statistically supported.
- **Assignment validity:** group allocation is near-even, but the analysis relies on the supplied group labels and assumes randomization was implemented correctly.
- **Causal interpretation:** results support a treatment-versus-control comparison under the random-assignment assumption; untracked external changes or incorrect instrumentation could weaken that interpretation.

---

## 12. Screenshots included

### KPI tree

![KPI tree preview](screenshots/kpi_tree_preview.png)

### Hypothesis test evidence

![Hypothesis test output](screenshots/hypothesis_test_output.png)

### Data-quality and analysis workbook preview

![Experiment analysis workbook preview](analysis/experiment_analysis_preview.png)

### Experiment summary workbook preview

![Experiment summary workbook preview](outputs/experiment_summary_preview.png)

---

## Repository artifacts

```text
README.md
campaign_experiment_data.xlsx
analysis/
  experiment_analysis.xlsx
  hypothesis_test_notes.md
  guardrail_evaluation.md
outputs/
  kpi_tree.png
  experiment_summary.xlsx
  recommendation_memo.md
screenshots/
  kpi_tree_preview.png
  hypothesis_test_output.png
```
