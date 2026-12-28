# Golden Car Hunter
### Evidence-based procurement decision support

**Stage:** Active pilot · Human purchase decision required

## The problem

A low asking price does not automatically make a used vehicle a good purchase. Mileage, ownership history, registration, maintenance, warranty, immediate costs and resale all affect value. Comparing listings manually is time-consuming, and incomplete evidence can make apparent bargains misleading.

## The workflow

```mermaid
flowchart TD
  A[Public listings and user-submitted links] --> B[Identity and hard-filter checks]
  B --> C{Eligible?}
  C -->|No| D[Reject with reason]
  C -->|Yes| E[Market comparisons and ownership cost]
  E --> F[Value and risk assessment]
  F --> G[Verified deal or further investigation]
  D --> H[Decision brief]
  G --> H
  H --> I[Human evaluation and negotiation]
```

## My contribution

- Translated purchase requirements into explicit eligibility gates, weighted evaluation criteria and rejection reasons.
- Designed the distinction between an evidenced recommendation and an attractive but unverified opportunity.
- Defined market comparison, ownership-cost estimation, inspection questions and negotiation support.
- Added scheduled search reports, an automated response channel for submitted listings and concise decision-oriented reporting.
- Established monitoring, deduplication, delivery verification and a pilot evaluation framework.

## Implementation and evidence

The pilot uses workflow automation and official/public vehicle data, where accessible, to support decisions. Submitted links receive an evidence-based assessment; scheduled reports summarize eligible opportunities. The system distinguishes incomplete data from confirmed findings and does not contact sellers or purchase vehicles.

| Validation area | Current evidence |
| --- | --- |
| Submitted-link workflow | End-to-end receipt and reply confirmed |
| Scheduled reporting | Successful delivery confirmed in the pilot |
| Duplicate handling | Repeated links suppressed in observed tests |
| Decision quality | Reasons and uncertainties shown; 14-day evaluation in progress |
| Coverage | Accessible sources only; no claim of exhaustive market coverage |

## Success measures

- Verified opportunities per search period and proportion of promising leads that pass inspection.
- Time spent screening listings before a human decision.
- Completeness and accuracy of source evidence.
- Price advantage after fees and immediate repairs, with estimated ownership cost.

The goal is better purchasing decisions, not simply more listings or faster automated recommendations.

[Applied AI portfolio](https://mj-applied-ai-portfolio.dapper-shrew-5449.chatgpt.site)
