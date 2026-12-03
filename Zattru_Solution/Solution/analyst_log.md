# ATR Risk Assessment — Analyst Log

## Scope

This log consolidates the findings from `q1.ipynb` and `q2.ipynb` for the Zattru loan portfolio.

- **Dataset cutoff:** 5 October 2026
- **Portfolio analyzed:** 20,255 unique loan records after duplicate loan IDs were resolved in Q1
- **Customer shortlist:** 40 accounts, exported to `action_list.csv`

## Q1 — Portfolio Deterioration

### Method

A loan was classified as bad if either:

- It was closed after its due date.
- It remained `ACTIVE` or `MARKED_FOR_CLOSURE` after the due date.

Loans whose due date had not passed by the reporting cutoff were excluded from mature-loan analysis.

### Key findings

The mature-loan bad-rate increased materially from January to September 2026:

| Disbursal month | Mature loans | Bad loans | Bad rate |
|---|---:|---:|---:|
| 2026-01 | 139 | 6 | 4.32% |
| 2026-02 | 503 | 20 | 3.98% |
| 2026-03 | 1,176 | 160 | 13.61% |
| 2026-04 | 1,824 | 162 | 8.88% |
| 2026-05 | 2,930 | 333 | 11.37% |
| 2026-06 | 3,574 | 470 | 13.15% |
| 2026-07 | 3,886 | 599 | 15.41% |
| 2026-08 | 3,411 | 641 | 18.79% |
| 2026-09 | 1,087 | 238 | 21.90% |

The strongest deterioration occurred in September, although August also showed a high unresolved-loan contribution.

### Alternative-definition check

When only late-closed loans were considered and unresolved overdue loans were excluded, the late-closed rate appeared lower. August and September fell to 2.98% and 0.93%, respectively.

This alternative is not used as the primary result because it is affected by selection bias: it excludes unresolved recent loans and is therefore not comparable to the portfolio-level bad-rate definition.

## Q2 — Coordinated Suspicious-Account Analysis

### Original six-customer cluster

The following six customers shared `DVC-df08bbe28a`:

- `CUST-004493`
- `CUST-004494`
- `CUST-004495`
- `CUST-004496`
- `CUST-004497`
- `CUST-004498`

They also used the same referral code and belonged to the same state.

### Borrowing evidence

The six-customer cluster had:

- 68 unique loans
- ₹971,000 in principal
- ₹290,000 in principal from 12 overdue active loans
- ₹290,000 of principal is not the same as contractual exposure, which includes the 1% per-tenure-day formula used in the notebook

This finding indicates substantial repeated borrowing and overdue exposure but does not by itself prove fraud.

### Payout evidence

The cluster's loan payouts were routed through two principal beneficiary identities:

- **Nirvada Gramin Bank — Garvit Iyengar**
- **Xavier Bank — Chetana Thakkar**

Shared beneficiary accounts across multiple customers are a stronger link than repeated loans alone. Payout-status and duplicate payout attempts require reconciliation before treating the amounts as loss.

### Repayment evidence

Two shared payer VPAs were observed:

- `5678137013@zbank` — Omkar Bhandari
- `omkar592@zbank` — Omkar Bhandari

Customers were split approximately three to a payer identity:

- `5678137013@zbank`: customers 493, 495 and 497
- `omkar592@zbank`: customers 494, 496 and 498

A separate failed VPA transaction for Aarvi Nadkarni on customer 496 was also identified.

Repayment validation showed matching loan and customer references for the cluster; therefore, mismatched tagging was not the cause of the shared-payer pattern.

### Additional connected customers

The shared-VPA investigation identified seven additional customers:

- `CUST-004499`
- `CUST-004500`
- `CUST-004501`
- `CUST-004502`
- `CUST-004503`
- `CUST-004504`
- `CUST-004505`

These customers used referral code `REF-M8P3XZ` and had different device references.

Their identified overdue active principal was approximately ₹294,000.

## Q3 — 40-Account Prioritisation

### Risk model

The shortlist is based on a transparent 100-point model:

- **50 points:** overdue principal and contractual exposure
- **30 points:** shared device, referral, payout account and payer VPA evidence
- **20 points:** failed repayment ratio and failed transaction count

This is a prioritisation model, not a final fraud decision. It should be calibrated against known confirmed fraud and false-positive outcomes.

### Top-priority accounts

The 40-account export begins with:

| Rank | Customer | Principal at risk | Principal evidence |
|---:|---|---:|---|
| 1 | `CUST-004493` | ₹51,000 | Shared device, referral, payout and payer VPA |
| 2 | `CUST-004496` | ₹51,000 | Shared device, referral, payout and payer VPA |
| 3 | `CUST-004497` | ₹51,500 | Shared device, referral, payout and payer VPA |
| 4 | `CUST-004494` | ₹52,000 | Shared device, referral, payout and payer VPA |
| 5 | `CUST-004503` | ₹51,500 | Shared referral, payout and payer VPA |
| 6 | `CUST-004498` | ₹42,500 | Shared device, referral, payout and payer VPA |
| 7 | `CUST-004505` | ₹52,500 | Shared referral, payout and payer VPA |
| 8 | `CUST-004495` | ₹42,000 | Shared device, referral, payout and payer VPA |
| 9 | `CUST-004499` | ₹51,000 | Shared referral, payout and payer VPA |
| 10 | `CUST-004500` | ₹48,000 | Shared referral, payout and payer VPA |

The latest generated file `action_list.csv` contains all 40 ranked accounts and their recommended actions.

## Proposed Control

### Shared-device rule

Recommended control: manually review or temporarily pause a new loan application when its device is associated with multiple customer accounts.

A hard block is not recommended as the first action because historical shared-device usage can be legitimate.

### Revenue impact estimate

Using the proposed rule across all shared devices:

- **6 good customers would be affected**
- **Estimated historical revenue at risk: ₹266,245**

Revenue was estimated as:

`principal × (15% processing fee + 1% × tenure days)`

The result highlights that manual review is preferable to automatic rejection if shared devices are caused partly by households, family members or refurbishment/reuse scenarios.

## Operational Action Plan

1. **Investigate first:** manually review the 13 Q2-related customers, especially the six-customer device cluster.
2. **Reconcile payouts:** confirm beneficiary ownership, payout status and duplicate payout attempts.
3. **Reconcile repayments:** verify payer identity, transaction ownership and failed-payment records.
4. **Pause further disbursal:** apply temporary manual review for accounts in the top-ranked shortlist until evidence is resolved.
5. **Preserve existing genuine cases:** require corroborating evidence before declaring fraud or denying applications.
6. **Monitor by month:** track bad-loan rates for March through September cohorts and split unresolved from truly late-closed loans.
7. **Calibrate the score:** compare rankings against confirmed fraud and approved/good outcomes before using the score for automatic decisions.

## Analytical Caveats

- Shared identifiers indicate a connection, not proof of fraud or money loss.
- Successful repayments represent cash received, not a complete assessment of contractual outstanding amounts.
- Payout amounts and loan principal are not assumed to be identical unless reconciled.
- The reporting cutoff may differ from the individual date the final loan record was reviewed.
- The 40-account risk shortlist should remain evidence-led and auditable.
