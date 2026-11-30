# Memo to the AFC committee

Dec 01, 2026 - Thiago Sequeira

To the AFC committee. My recommendation: approve only the own-account exclusion of Proposal A, don't lower the TM-07 threshold to €10k, and approve risk model v4 only with a plan for the extra EDD workload.

## Part 1: Recommendation

**A1. Proposal A cuts TM-07 from 104 to 35 alerts a month but loses 42% of the true positives. Approve only the own-account exclusion.**

| Option (Oct-2025 to Sep-2026) | Alerts a month | True positives | Lost vs today |
|---|---|---|---|
| Today (€15k) | 104 | 66 | 0 |
| Proposal A (€25k + own accounts out) | 35 | 38 | 28 |
| €25k only | 45 | 39 | 27 |
| Own accounts out only | 73 | 66 | 0 |

The €25k threshold causes the loss: the true-positive rate is about the same between €15k and €35k, and other rules catch only 1 of the 28 lost customers. Excluding own-account transfers alone **removes 30% of alerts and keeps every true positive**.

**A2. €10k adds 309 alerts a year (+25%) for roughly 10 more true positives, about 30 reviews per extra case. Don't lower it.**

The €10-15k alerts were never reviewed, so the 10 is an estimate from the €15-20k band (3.3%, based on 12 cases).

**B1. Under v4, 188 customers move up a band and 35 become newly HIGH (298 to 333, or 37 if only known destinations count). EDD can't absorb them.**

With about 10 spare reviews a month, only 20 fit inside the 60-day deadline: about 15 would be late, and clearing all 35 takes 3.5 months. The larger HIGH group (+12%) also adds periodic reviews. Approve v4 only with a capacity plan: temporary help for about 15 reviews, or delay the go-live until that capacity is in place.

## Part 2: Data issues

Ranked by impact on the two decisions. All are handled in the analysis, but each would change the numbers if missed.

| # | Issue | Changes the answer? | Before the committee | Fix before next time |
|---|---|---|---|---|
| 1 | The F09 country only comes from the counterparty's bank: no BIC on 8% of the money, 35% goes to e-money institutions, and the payment's country field is filled on 0.3% of rows. | Slightly: 35 newly HIGH, or 37 if only known destinations count. | Present B1 as 35 to 37. Ask Payments if e-money payments carry the beneficiary country. | Make beneficiary country a required field. |
| 2 | 400 TM-07 alerts in Feb-2026 with a status missing from the status list (`CLOSED_TECHNICALLY_INCORRECT`). | Yes if counted: 138 alerts a month instead of 104. Left out. | Confirm with Operations that they were a system error. | Map the status and find why the run created them. |
| 3 | The 30-Sep risk scores were loaded twice (identical copies). | Yes if summed: every score doubles. One copy kept. | Confirm the official load with Data Engineering. | Unique key on customer, date and factor. |
| 4 | 7.4% of transaction rows are duplicate re-loads. | Yes if kept: 52 extra alerts and 9 missed. Removed. | Flag it to Data Engineering. Production TM-07 is not affected: it matches the cleaned data. | Remove duplicates at load. |
| 5 | The alert table holds every status change, not one row per alert. | Yes if rows are counted: 4,553 rows vs 1,651 alerts. | Make sure the committee figures count alerts (1,651), not rows (4,553). | Fix the data dictionary and add a latest-status view. |

## Part 3: Making this repeatable

I would turn the notebook into a quarterly template with four steps: check data quality, rebuild the current rule or model and match production, test the change, and report to the committee. Scenarios would be stored as parameters in version-controlled code (for TM-07, the threshold and whether own-account transfers are excluded), with automated checks for duplicates, missing fields and unknown statuses. A peer review and a regular sample review of alerts below the threshold would make future decisions more reliable.

## Files

- `AFC_Case_Study_ThiagoSequeira.ipynb` - all the code. The answers to A1, A2 and B1 are in section 3, at the end.
- `AFC_Committee_Memo_ThiagoSequeira.pdf` - this memo as a PDF.

To run the notebook, put `case.sqlite` in the same folder and run all cells from top to bottom (Python 3 and pandas).
