# PMO Portfolio Dashboard (Power BI)

<img width="1502" height="767" alt="image" src="https://github.com/user-attachments/assets/e4088092-7d77-4cec-b426-a5cbdba36b0a" />


A three-page Power BI dashboard that gives leadership one view of portfolio health, capital planning and PR/PO spend control, built on a **fictional** PMO dataset. Built as a practice project for a Program Management Office role.

> All projects, people, vendors and amounts are made up. No real company data is used.

## Dashboard pages
| Page | Purpose |
|---|---|
| Portfolio Health | RAG status by portfolio, Red-project escalation list, open RAID items |
| Capital Planning | FY26 approved vs actual vs forecast, CapEx/OpEx split, FY27 plan approval status |
| PR/PO Tracking | PR-to-payment lifecycle, pending approvals, vendor and category spend |

## Data used
- 36 projects across 6 portfolios (Sales Operations, Supply Chain, Order Management, Finance Systems, Retail Operations, Service & Support Ops)
- 135 quarterly budget rows (FY26 actuals, FY27 capital plan)
- 126 purchase requisitions with PO, goods receipt, invoice and payment dates
- 180 milestones and 85 RAID items
- Reference date: 17 Nov 2026. Currency: USD.

**Tools:** Excel (source), Power Query (cleaning), Power BI (model, DAX, visuals).

## Model
Star schema: `Projects[ProjectID]` is the "one" side, linked one-to-many (single direction) to Budget, PR_PO, Milestones and RAID.

## Key definitions
- **Schedule Slip Days** = Forecast end date minus Planned end date.
- **RAG:** Red = more than 30 days late. Amber = 11 to 30 days. Green = 10 days or less. (Thresholds are my assumption.)
- **Forecast Variance %** = (Forecast FY26 - Approved FY26) / Approved FY26.
- **Open RAID items** = RAID items whose status is not Closed.

## Questions answered
1. **How healthy is the portfolio?** Of 36 projects, 10 are Red, 8 Amber and 18 Green. Finance Systems carries the most risk, with 5 of its 6 projects Red.
2. **Which projects need escalation first?** Spend Analytics Platform (162 days late) and Support Content Refresh (139 days) are the largest slips, followed by Carrier Integration Upgrade (72 days).
3. **Are we on budget for FY26?** Approved is $25.45M, actual to date is $22.75M and the forecast is $26.05M. That is $593.7K, or 2.3%, over approved.
4. **Where are the overruns?** Supply Chain (+6.0%) and Finance Systems (+4.8%) forecast the highest overruns. Sales Operations forecasts 5.1% under budget.
5. **What is the CapEx vs OpEx split?** About 50/50 for FY26 plan: $13.22M CapEx and $13.25M OpEx.
6. **How much of the FY27 capital plan is approved?** $2.18M of $6.13M (about 36%). $2.32M is under review and $1.64M has not been submitted.
7. **How many open risks and issues, and how many are escalated?** 29 open RAID items, 6 of them High severity, and 7 escalated. Finance Systems has the most open items (10).
8. **Where do purchases stall in the PR-to-payment cycle?** Of 126 PRs, 111 were approved, 109 became POs, 92 were received, 87 invoiced and 64 paid. 23 invoices are waiting on payment, 3 approved PRs have no PO yet, and 7 PRs ($490.8K) are pending approval.
9. **Where does spend go?** Consulting Services is the largest category ($2.63M). Helix Software is the largest vendor ($1.20M). Total PR value is $9.94M.

## Data quality log
Ten problems were planted in the source data. Each was found, handled and logged.

| # | Table | Issue | Action |
|---|---|---|---|
| 1 | Projects | Portfolio spelled "supply chain " (case and trailing space) | Trimmed and capitalised |
| 2 | Projects | Blank ProjectManager (PRJ-013) | Replaced with "Unassigned" so the project stays in counts |
| 3 | Projects | Forecast end before start (PRJ-008) | Left in place and flagged; it counts as Green (negative slip) |
| 4 | Budget | ProjectID PRJ-099 not in Projects | Excluded (orphan row) |
| 5 | Budget | Negative ActualSpend (PRJ-013, FY26 Q4) | Converted to positive; to be confirmed with Finance |
| 6 | Budget | FiscalYear read as a date | Changed to whole number |
| 7 | PR_PO | Duplicate PR_ID (PR-26-0031) | Removed duplicate |
| 8 | PR_PO | Pending PR already has a PO number (PR-26-0032) | Flagged, not changed |
| 9 | PR_PO | PO dated before its PR (PR-26-0041) | Flagged, not changed |
| 10 | Milestones / RAID | Completed milestone with a future date (MS-0031); escalated item with no owner (RD-0023) | Flagged, not changed |

Row counts after cleaning: Projects 36, Budget 135, PR_PO 126, Milestones 180, RAID 85.

**Principle:** blanks were only treated as errors where the process requires a value. Open projects legitimately have no actual end date, and PRs not yet at a stage legitimately have no PO or payment date.

## Limitations
- Fictional data; figures are illustrative.
- RAG thresholds are assumptions and would be agreed with stakeholders in a real PMO.
- Q4 FY26 actuals are still in progress, so actual is lower than forecast for that quarter.
- Items flagged in the log were not corrected because the correct value cannot be known without the data owner.

## Files
- `[PMO Dashboard.pbix](https://github.com/prasanna250163-tech/PMO-Portfolio-Dashboard/blob/main/PMO_PR_PO.pbix)`: the Power BI report
- `PMO Dashboard.pdf`: exported pages
- `PMO_Portfolio_Dataset.xlsx`: the fictional source data
