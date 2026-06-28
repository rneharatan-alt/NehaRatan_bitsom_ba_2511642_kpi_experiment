# Hypothesis Test Notes — Onboarding & Activation Experiment

## 1. Business decision

Leadership must decide whether to launch the new onboarding and activation campaign to all eligible new users or retain/refine the existing experience.

The treatment should be rolled out only when it produces a **statistically reliable and practically meaningful improvement in early activation** without unacceptable deterioration in monetization, retention, customer experience, or technical-quality guardrails.

---

## 2. Primary metric being tested

### Metric: 7-Day Activation Rate

\[
\text{7-Day Activation Rate} = \frac{\text{eligible new users who complete the pre-defined activation event within 7 days}}{\text{eligible new users assigned to the experiment}}
\]

The activation event must be defined before evaluating treatment results. It should represent the first meaningful realization of product value—not a low-effort event such as a login, a screen view, or a campaign click. For this experiment, it should be operationalized from the product event data using the company-approved activation rule (for example, completed onboarding plus the core product action within seven days).

### Why this is the primary test metric

The campaign was designed to improve onboarding and early engagement. Seven-day activation directly measures whether more new users reach product value soon after signup, making it the most decision-relevant early indicator of future retention, paid conversion, and recurring revenue.

Other outcomes remain important but are supporting or guardrail metrics:

- **Landing page visit, trial start, and onboarding completion rates** diagnose where the journey changes, but do not prove that a user received core product value.
- **Paid conversion, revenue, and retention** validate downstream business value, but take longer to mature and can be affected by factors beyond onboarding.
- **Refunds, support tickets, cancellations, errors, and segment impacts** protect users and the business from harmful side effects; they are guardrails rather than the measure of campaign success.

---

## 3. Hypotheses

Let:

- \(p_C\) = 7-day activation rate for the **Control** group
- \(p_T\) = 7-day activation rate for the **Treatment** group

### Null hypothesis (H₀)

\[
H_0: p_T \leq p_C
\]

The new onboarding campaign does **not** improve 7-day activation relative to the existing onboarding experience.

### Alternative hypothesis (H₁)

\[
H_1: p_T > p_C
\]

The new onboarding campaign produces a higher 7-day activation rate than the existing experience.

---

## 4. Test design

| Item | Decision |
|---|---|
| **Test type** | One-tailed (right-tailed) two-proportion test |
| **Statistical method** | Two-proportion z-test comparing Control and Treatment activation rates |
| **Significance level** | \(\alpha = 0.05\) |
| **Primary direction** | Treatment activation rate is greater than Control activation rate |
| **Reporting standard** | Report the treatment-minus-control absolute lift, relative lift, one-sided p-value, and a 95% confidence interval for the difference |

### Why a one-tailed test is used

The experiment has a pre-specified directional business objective: determine whether the new campaign **improves** activation enough to justify rollout. The company would not launch the treatment because it performs worse, so evidence of negative lift is not evidence supporting the rollout decision.

This one-tailed approach is valid only because the direction and primary metric are defined before inspecting outcomes. The analysis should still report the size and confidence interval of the effect so leadership can assess downside risk and practical relevance.

---

## 5. Interpretation logic

### Statistical decision

- **Reject H₀** when the one-tailed p-value is less than 0.05 and the estimated activation lift is positive.
- **Fail to reject H₀** when the p-value is 0.05 or greater. This does not prove that treatment and control are equal; it means the experiment did not provide sufficient evidence that treatment improves activation at the chosen significance level.

### Business recommendation logic

A statistically significant result alone is not sufficient for a full launch. Recommend rollout only when all conditions below are met:

1. The treatment shows a positive and statistically significant lift in 7-day activation.
2. The lift is practically meaningful for the business; the pre-agreed minimum meaningful effect should be documented before final analysis (for example, an absolute lift of at least 2 percentage points).
3. Trial-to-paid conversion, revenue per eligible user, and early/longer-term retention are stable or improve.
4. Guardrail metrics remain within approved tolerance: refund rate, support-ticket rate, cancellation/churn, product errors, and key segment outcomes must not materially worsen.
5. Randomization and data-quality checks are valid, including near-balanced group counts and no material unexplained segment imbalance.

### Recommendation outcomes

| Result pattern | Business action |
|---|---|
| Significant, meaningful activation lift and healthy guardrails | Proceed with a phased rollout, then monitor post-launch performance. |
| Positive but statistically uncertain or too small to matter | Continue the experiment, increase sample size, or refine the treatment. |
| Activation does not improve | Retain or improve the existing onboarding experience; do not roll out treatment broadly. |
| Activation improves but guardrails deteriorate materially | Do not launch globally; investigate the trade-off and redesign the treatment. |

---

## 6. Analysis safeguards

- Use the cleaned, deduplicated user-level dataset and analyze users in their originally assigned group (**intent-to-treat**).
- Do not change the activation definition, test direction, or significance threshold after reviewing the results.
- Check segment-level results across at least region, device type, traffic source, and plan type to identify concentrated harm.
- Treat revenue outliers with sensitivity checks; do not let a small number of high-value conversions determine the activation decision.
- Evaluate guardrails separately. A successful primary-metric test does not override customer-experience, reliability, or long-term-value concerns.
