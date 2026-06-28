# Recommendation Memo — New Onboarding & Activation Campaign

**Decision requested:** Do not launch the treatment to 100% of users today. **Continue testing after fixing the support-demand issue**, then consider a controlled phased rollout if the true activation metric and guardrails meet pre-agreed thresholds.

**Analysis population:** 1,400 cleaned, deduplicated, intent-to-treat users (Control: 690; Treatment: 710).

---

## 1. Executive summary

The new onboarding campaign shows a strong early-funnel and conversion signal. Using the available observable early-activation proxy, **onboarding completion**, Treatment achieved **21.13%** versus **15.65%** for Control: a **+5.47 percentage-point** lift (**+35.0% relative**). A one-tailed two-proportion test returned **p = 0.0041**, so the observed uplift is statistically significant at the 5% level. Paid conversion also increased from **3.19% to 7.04%** (+3.85 pp), and average revenue per assigned user increased slightly from **$51.97 to $54.25**.

However, the campaign also increased the share of users with at least one support ticket from **14.78% to 24.79%**: a **+10.01 percentage-point** increase (**+67.7% relative; p < 0.001**). This is a material customer-experience and operating-cost risk. The source data also lacks the timestamped core-product action and return event required to verify the stated 7-day activation definition directly.

**Recommendation: Continue testing; do not launch globally yet.** Diagnose and reduce the support-ticket increase, confirm the true 7-day activation event, and run a limited, monitored follow-up experiment before moving to a broader rollout.

---

## 2. Business decision and decision standard

Leadership must decide whether the new onboarding and activation campaign should replace the existing experience for eligible new users. The decision affects:

- **New users**, whose time-to-value, experience, and likelihood of converting may change.
- **Product, Growth, Engineering, and Customer Support**, which own the campaign, product reliability, and operating workload.
- **Leadership**, which is accountable for sustainable subscription growth, revenue quality, and retention.

A full launch requires more than a conversion increase. The evidence standard is:

1. A statistically reliable and practically meaningful improvement in the primary activation metric.
2. Stable or improved downstream conversion and revenue per eligible user.
3. No material deterioration in pre-defined guardrails, including support demand, refunds, revenue quality, and important user segments.
4. A validated definition of the primary metric and valid experiment data.

---

## 3. North Star metric

### North Star: 7-day activation rate

**Definition:** Percentage of eligible new users who complete onboarding, reach the pre-defined core product-value event, and return to use the product within seven days of signup.

This is the North Star because the campaign is intended to improve early user value realization—not merely clicks, form completion, or short-term trial starts. Higher genuine activation expands the pool of users who can remain engaged, convert to paid, and generate recurring revenue.

**Supporting metrics** are landing-page visit rate, trial-start rate, onboarding completion, paid conversion, engagement score, days to convert, and revenue per user. They explain where changes occur and whether activation translates into commercial value. **Guardrails** such as refunds, support tickets, and revenue per converted user protect against artificial or low-quality growth.

### Measurement caveat

The supplied data does not contain a timestamped core-product-value action or return-event field. Therefore, the hypothesis test uses `completed_onboarding = 1` as the **closest observable early-activation proxy**. This result should not be treated as final proof of the full 7-day activation definition until that event instrumentation is confirmed.

---

## 4. KPI tree explanation

The KPI tree shows that 7-day activation depends on three primary drivers:

1. **Onboarding completion** — whether eligible users start and successfully finish setup.
   - Sub-drivers: onboarding start rate; onboarding completion rate among starters.
2. **Time to first value** — whether users complete the key product action quickly.
   - Sub-drivers: core-action completion rate; median time to first value.
3. **Early engagement and return** — whether users begin forming an early usage habit.
   - Sub-drivers: Day-1 return rate; multi-day engagement in the first week.

The tree also places paid conversion, Day-30 retention, cancellation/refund behavior, and support tickets/product errors as guardrails. This prevents the team from improving a measured activation event by increasing confusion, pressure, or low-quality conversions.

See the supporting visual: [KPI tree](kpi_tree.png).

---

## 5. Experiment result summary

| Metric | Control | Treatment | Treatment − Control | Interpretation |
|---|---:|---:|---:|---|
| User count | 690 | 710 | +20 | Near-balanced sample |
| Landing-page visit rate | 63.62% | 72.39% | **+8.77 pp** | Stronger campaign reach/early response |
| Trial-start rate | 25.07% | 28.96% | **+3.89 pp** | More users begin the trial journey |
| Onboarding completion / activation proxy | 15.65% | 21.13% | **+5.47 pp** | Strong positive primary-metric signal |
| Paid conversion rate | 3.19% | 7.04% | **+3.85 pp** | Downstream conversion improves |
| Average revenue per user | $51.97 | $54.25 | **+$2.28** | Slightly higher revenue per assigned user |
| Average revenue per converted user | $1,630.10 | $770.41 | **−$859.69** | Revenue-quality concern to monitor |

Detailed calculations are available in [experiment_summary.xlsx](experiment_summary.xlsx).

---

## 6. Hypothesis test interpretation

### Test inputs and method

- **Metric tested:** Onboarding completion, used as the available proxy for 7-day activation.
- **Control:** 108 successes out of 690 users = **15.65%**.
- **Treatment:** 150 successes out of 710 users = **21.13%**.
- **Test:** One-tailed pooled two-proportion z-test.
- **Significance level:** \(\alpha = 0.05\).
- **Null hypothesis:** Treatment activation rate is less than or equal to Control.
- **Alternative hypothesis:** Treatment activation rate is greater than Control.

### Test output

| Output | Result |
|---|---:|
| Absolute lift | **+5.47 percentage points** |
| Relative lift | **+34.98%** |
| z statistic | 2.6414 |
| One-tailed p-value | **0.0041** |
| 95% confidence interval for absolute lift | **+1.43 pp to +9.52 pp** |

### Interpretation

The p-value is below 0.05 and the lift is positive, so we **reject the null hypothesis**. The treatment provides statistically reliable evidence of better performance on the available early-activation proxy.

The point estimate also exceeds the working practical-significance benchmark of +2.0 pp. However, the 95% confidence interval includes values below +2.0 pp, and the observed proxy does not establish the full product-value definition of 7-day activation. This is a positive signal, not sufficient evidence for an immediate global launch.

Full details: [hypothesis_test_notes.md](../analysis/hypothesis_test_notes.md) and [test-output evidence](../screenshots/hypothesis_test_output.png).

---

## 7. Guardrail analysis

The campaign should not be judged only by activation or paid-conversion improvements.

| Guardrail | Control | Treatment | Evidence | Assessment |
|---|---:|---:|---|---|
| Support-ticket rate | 14.78% | 24.79% | **+10.01 pp; p < 0.001** | **Material risk** |
| Refund-request rate | 0.00% | 0.42% | +0.42 pp; Fisher p = 0.250 | Monitor; rare but worse direction |
| Average engagement score | 57.03 | 62.94 | +5.91; p < 0.001 | Favorable |
| Average days to convert (paid users) | 8.86 | 6.40 | −2.46 days; p = 0.008 | Favorable |
| Revenue per converted user | $1,630.10 | $770.41 | −$859.69; Mann–Whitney p = 0.064 | Monitor revenue quality |

### What creates risk?

**Support demand is the decisive guardrail concern.** The treatment generates materially more users needing support and raises total support tickets from 152 to 265. Possible causes include confusing copy, unclear eligibility or pricing, an overly complex flow, implementation defects, or lower-intent users entering the funnel. Regardless of cause, the increase is large enough to threaten customer experience and reduce the business value of the conversion gain.

The treatment also has three refund requests versus none in Control and lower revenue per converted user. These findings are not statistically conclusive at the 5% level, but they move in an unfavorable direction and require monitoring during any further exposure.

The favorable engagement and faster conversion results indicate the treatment is not uniformly poor; the correct conclusion is that its growth signal must be balanced against a real support-cost and experience risk.

---

## 8. Segment-level insight

The main segment-level risk appears in **Social traffic**:

- Control paid conversion: **10 / 129 = 7.75%**
- Treatment paid conversion: **8 / 132 = 6.06%**
- Difference: **−1.69 pp** (two-sided p = 0.590)

This is not statistically conclusive, but it is the only material known traffic-source segment with a negative paid-conversion movement. Region, device type, and plan type did not show a broad decline in the reviewed analysis. The Social segment should therefore be isolated in the follow-up diagnosis: examine message-to-landing-page match, user intent, device mix, and ticket reasons before scaling the treatment to that source.

---

## 9. Final recommendation

### **Continue testing — do not launch globally now**

The data supports a strong positive early-funnel and activation-proxy result, but the treatment is **not ready for a 100% rollout** because:

1. Support-ticket rate increases by **10.01 pp** and is statistically significant (**p < 0.001**).
2. The true 7-day product-value activation metric cannot be directly validated from the current extract.
3. Revenue per converted user, refunds, and Social-traffic conversion warrant further investigation even though they are not individually conclusive at the 5% level.

The recommended path is a redesigned, controlled follow-up test—not a full launch and not a blanket rejection of the campaign.

---

## 10. Risks and limitations

- **Metric-definition limitation:** `completed_onboarding` is a proxy, not verified evidence of completing the full 7-day product-value and return definition.
- **Support-cost limitation:** The current analysis identifies the size of the support increase but not ticket topic, severity, cost, or resolution outcome.
- **Short-horizon limitation:** Day-30 retention, renewals, and longer-term churn are not available, so durable customer value cannot yet be confirmed.
- **Revenue-skew limitation:** A small number of high-revenue users makes mean revenue measures sensitive to outliers. The median revenue-per-converted-user decline reinforces the need for caution.
- **Sparse-event limitation:** Refund analysis is underpowered because there are only three Treatment refunds and zero in Control.
- **Segment sample-size limitation:** The Social segment decline is directional rather than conclusive and should not be treated as confirmed harm without additional data.

---

## 11. Next steps

1. **Diagnose support tickets within one week.** Categorize tickets by onboarding step, issue type, severity, platform, traffic source, and time from signup. Fix the highest-volume root causes before additional exposure.
2. **Instrument the true activation event.** Record the core product-value action and a return event within seven days, then rerun the primary analysis using the agreed North Star definition.
3. **Run a follow-up controlled test.** Compare an improved Treatment version against Control with the same intent-to-treat design; pre-register a minimum meaningful activation lift and guardrail tolerances.
4. **Use a limited phased rollout only after fixes.** Start with a low-risk share of eligible users, exclude or separately monitor Social traffic until its performance is understood, and set automatic stop conditions for support-ticket rate, refunds, and reliability.
5. **Measure downstream quality.** Track Day-30 retention, renewal, churn, plan mix, median revenue, refund completion, and support cost per user before recommending a broad launch.

---

## Supporting artifacts

- [KPI tree](kpi_tree.png)
- [Experiment summary workbook](experiment_summary.xlsx)
- [Experiment analysis workbook](../analysis/experiment_analysis.xlsx)
- [Hypothesis test notes](../analysis/hypothesis_test_notes.md)
- [Guardrail evaluation](../analysis/guardrail_evaluation.md)
