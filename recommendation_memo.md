# Customer Churn Prioritization – Recommendation Memo

## Decision question
Which customer groups should the fictional subscription team contact first to reduce avoidable churn?

## Recommendation
Contact **High-risk customers first**, then Medium-risk customers. Start with a short service-recovery outreach for customers who have both a Month-to-Month contract and at least four support tickets. Offer a support check-in and explain available contract options; do not assume that a discount is necessary.

## Evidence from this sample
- Dataset size: **15 synthetic customer records**.
- Observed churn: **7 of 15 (46.7%)**.
- High-risk segment: **4 customers**; observed churn among them: **4 (100.0%)**.
- Medium-risk segment: **3 customers**; observed churn among them: **3 (100.0%)**.
- Low-risk segment: **8 customers**; observed churn among them: **0 (0.0%)**.

## How the score works
A transparent rule-based score from 0 to 100 is calculated by adding:
- Month-to-Month contract: +30
- Tenure of 6 months or less: +25
- 4 or more support tickets: +25
- Basic subscription: +10
- Monthly charges of ₹100 or more: +10

Segments: **High = 60–100**, **Medium = 30–59**, **Low = 0–29**. The score is capped at 100. Each customer row includes the triggered reasons so the score can be audited.

## Suggested actions
- **High:** Personal service-recovery call; review unresolved support issues; explain suitable longer-term plans without pressure.
- **Medium:** Proactive check-in; monitor support-ticket trend; provide plan/payment guidance relevant to the customer.
- **Low:** Continue normal service; use periodic satisfaction checks rather than costly retention offers.

## Uncertainty and limitations
This is a tiny, synthetic sample of 15 records, not a representative customer population. The score is a prioritization heuristic, **not a trained or calibrated probability model**. The historical churn label is used only to describe what happened in this sample; it is not proof that any feature caused churn. Results should not be generalized or used for automated adverse decisions.

## Next measurement
Test the outreach on a larger real, consented customer cohort. Track contact rate, issue resolution, 30/60/90-day churn, retention uplift versus a comparable holdout group, and cost per retained customer. Revisit score weights only after enough outcome data is collected.
