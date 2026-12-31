# Small-Business Case Studies: Financial Modeling and Strategic Analysis in an Emerging Market

Two independent, field-based case studies of owner-operated small businesses in a Central Asian capital city. One is a financial-modeling study of a corporate hotel; the other is a strategic and unit-economics study of an independent electronics retailer.

## Project Overview and Objective

Both studies use owner interviews to examine how fixed costs shape business decisions. The hotel case tests how changes in rent, pricing and occupancy affect profit. The retail case estimates how much of the annual rent and payroll laptop sales can cover and examines how the shop can attract first-time customers.

| | Case 1 | Case 2 |
|---|---|---|
| Business | 8-room corporate hotel | Independent electronics retailer (15-year history) |
| Sector | Hospitality | Retail |
| Emphasis | Financial modeling and quantitative analysis | Strategy, unit economics and behavioral economics |
| Data source | 32-question structured owner interview and follow-up figures | Owner interviews, direct observation and rounded operating estimates from the owners |
| Deliverables | Case study, Excel model, Python model | Case study |

## Executive Summary

### Case 1 — Profitability and Lease-Risk Analysis of a Corporate Hotel

**Problem.** An 8-room corporate hotel reports 94% occupancy and a healthy margin, but it is unclear how resilient that profit is, which growth levers remain, and how exposed the business is to its lease. **Methodology.** The case reconstructs the economics bottom-up through unit economics, break-even analysis, a price-and-occupancy sensitivity map, stress tests and a scenario-based profit bridge, in an Excel model replicated in Python. **Findings.** The hotel earns about 192.5k som a month (24.1% margin), roughly 4.2× its ≈0.55M som of invested capital each year, but rent equals 43.8% of revenue and 1.8× profit, and a 15% fall in revenue would cut profit by 55%. **Impact.** A prioritized programme that starts with lease protection and pricing on non-contract nights lifts owner profit by about 7% (base) to 15% (upside) for a one-off cost of ≈180k som, with payback in roughly 13 and 6 months.

### Case 2 — Unit Economics and Brand Positioning of an Electronics Retailer

**Business question.** How can a Bishkek electronics shop make its 15-year reputation visible to first-time visitors and cover rent and payroll during slow months? Students and parents often rely on a technically knowledgeable friend or relative when choosing a laptop. That person may already trust the shop, while new visitors may notice a nearby competitor first.

**Gross profit by category.** Laptops account for about 30% of revenue. At roughly 7,000 KGS in gross profit per laptop, the gross margin ranges from 5% to 20% depending on the selling price. Accessories, custom PC builds and repairs account for the remaining 70% of revenue. Their reported 30% markup on cost translates to about a 23% gross margin on sales. Together, these figures suggest that those categories generate **73–92% of total gross profit**, depending on the mix of laptop prices.

**Seasonality and break-even.** August through October accounts for an estimated **53% of annual laptop sales**. Sales fall close to zero in January–February and June–July, while rent and payroll remain around 340,000–350,000 KGS per month. Using the owners’ upper winter sales estimate, laptop gross profit covers about **88% of annual rent and payroll**. Other categories would need to contribute roughly 500,000 KGS in gross profit to close the gap, before defects, commissions and owner withdrawals.

**Recommendations.** Begin with signage, an online catalogue and outreach to nearby offices. During slower months, promote repairs and upgrades, expand the printer range and test faster installment financing. Longer-term priorities include seasonal reorder points, alternative suppliers and an allowance for defects in pricing. The study does not estimate the financial return on these proposals.

## Repository Structure

```text
.
├── README.md                      # Project overview (this file)
├── case-1/                        # Corporate hotel: profitability and lease risk
│   ├── README.md                  # Case summary, findings, recommendations
│   ├── Hotel_Profitability_Case_Study.docx   # Full case study (English and Russian)
│   ├── Hotel_Model.xlsx           # Formula-driven Excel model (7 sheets)
│   ├── hotel_model.py             # Python replication with automated reconciliation
│   └── interview_qa_anonymized.docx          # Anonymized owner interview (Q&A)
└── case-2/                        # Electronics retailer: unit economics and positioning
    ├── README.md                  # Case summary, findings, recommendations
    └── Electronics_Retail_Case_Study_anonymized.docx    # Full case study (English and Russian)
```

## Skills & Methodology

**Financial modeling**

- Conversion of markup on cost to gross margin on sales and estimation of gross profit by category
- Seasonal sales estimates and a laptop-only break-even check against rent and payroll
- Unit economics per sold night, per room and per 100 currency units of revenue
- Contribution margin, fixed/variable cost structure and operating leverage
- Break-even analysis and two-way sensitivity maps
- Scenario analysis, profit bridges, payback and multi-year net-effect estimates
- Return-on-capital comparison between landlord and operator

**Quantitative analysis**

- Stress testing of revenue, rent, electricity and staffing shocks
- Data reconciliation and calibration when reported figures do not tie
- Marginal analysis (value of 1% of price versus 1 point of occupancy)
- Excel (formula-driven, with colour-coded inputs, assumptions and formulas) and Python (pandas, NumPy, Matplotlib)

**Process and operations audit**

- Pricing practice, channel management and revenue-management gaps
- Inventory, sourcing, defect-cost and installment-financing process friction
- Seasonality mapped against fixed-cost commitments

**Strategy frameworks**

- Business Model Canvas
- Porter-style competitive and brand positioning
- Behavioral economics (information asymmetry, trust as a switching cost, expert-assisted purchasing)
- Tiered roadmaps and 30 / 60 / 90-day implementation plans

**Research practice**

- Owner interviews, including a 32-question written interview for Case 1, and direct observation for Case 2
- Explicit assumption logging; ranges and caveats where data was unclear
- Bilingual (English and Russian) case write-ups

AI tools were used to help structure and refine the analysis in Case 1, as disclosed in that case study.

## Data Integrity & Verification

The owners supplied the operating figures. These inputs are unaudited. The case studies distinguish reported figures from calculations and document the assumptions used to derive estimates.

- **Case 1.** The Python model includes 68 reconciliation checks against the case study. The Excel model includes a reconciliation sheet.
- **Case 2.** The analysis uses rounded owner estimates for 2025–2026. No independent interviews or transaction records were available to verify them. The annual estimate assumes sales on every calendar day and uses the upper winter rate of one laptop per day. Without monthly sales records by category, the study cannot establish whether the shop covered its costs in each slow month.
- **Privacy.** The studies omit direct contact details and the names of businesses, owners, landlords, competitors, suppliers and corporate clients.
- Both case studies were reviewed by Mr. Erman Dela Rosa Villanueva, Head of Social Sciences and Economics teacher at Chyngyz Aitmatov School.

## Reproducing the Case 1 Model

```bash
pip install pandas numpy matplotlib
cd case-1
python hotel_model.py --out results
```

See [`case-1/README.md`](case-1/README.md) and [`case-2/README.md`](case-2/README.md) for the full summaries of each case.
