# Claimdata Analysis

## 1. Financial Performance & Gaps

- Significant Payment Gap: On average, there is a $96.44 difference between the amount billed ($297.19) and the amount actually paid ($200.75). This suggests that roughly 32.5% of billed revenue is lost due to insurance adjustments, denials, or partial payments.

- Predictable Billing Patterns: The mean and median billed amounts are almost identical ($297.19 vs $297.00). This indicates a highly stable billing process with very few extreme outliers, making it easier to build accurate regression models for future claim predictions.

 ## 2. Operational Efficiency & Denials

- High Revenue Leakage: Only 35.7% of claims are paid in full. With 33.1% being denied and 31.2% partially paid, nearly 64% of all claims require some form of manual intervention or follow-up.

- Administrative Bottlenecks: The most frequent reasons for claim issues are "Authorization not obtained" (15.4% of cases) and "Incorrect billing information" (14.2% of cases). Since these are administrative errors rather than clinical ones, they represent the highest potential for improvement through AI-driven automated checks before submission.

 ## 3. Insurance Provider Insights

- High-Value Payers: Commercial Insurance yields the highest average billed amount ($303.17), followed closely by Medicaid ($301.52).

- Lower Reimbursement Tiers: Medicare claims are consistently billed at the lowest average rate ($283.48), which may reflect stricter standardized pricing or specific procedure caps within that insurance segment.

## 4. Risk & Compliance Patterns

- Eligibility & Documentation Issues: Together, "Patient eligibility issues" and "Missing documentation" account for over 25% of problematic claims. This highlights a need for better front-end patient verification and document-matching systems within the automation workflow.

- Predictive Indicators: The combination of Insurance Type and Reason Code appears to be the strongest predictor for the Outcome of a claim. This provides a clear roadmap for the classification model to identify "High-Risk" claims before they are even sent to the payer.
