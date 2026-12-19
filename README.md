# RegFlow: Month-End Regulatory Capital Reporting Demo

An end-to-end, single-page demo of a month-end regulatory capital reporting cycle: load 1,000,000 exposure records, reconcile them against the reporting layer, investigate four planted data issues, calculate RWA and capital ratios, produce a COREP-style summary with an RWA movement explanation, and sign off with an audit trail.

**Live demo:** https://urrai.github.io/regflow-capital-reporting-demo/ (enable GitHub Pages on the `main` branch, root folder)

> **Demo only.** All data is synthetic and generated in your browser. No bank data, employer data or real systems are used. Risk weights, credit conversion factors, buffers and report templates are simplified and illustrative. This is not a regulatory capital calculation.

![Reconciliation across 1,000,000 rows](docs/01-reconcile.png)

## The flow

| Step | What happens |
|---|---|
| 1. Onboard | Four source systems (core banking, trade finance, treasury, mortgage) feed 1,000,000 records into staging. |
| 2. Data model | Star schema (fact and dimension tables), lineage from source to report, and the reconciliation SQL. |
| 3. Reconcile | Every ledger row is compared with the reporting layer on amount, class and duplicates, with the runtime shown. |
| 4. Investigate | Four break groups to investigate, assign to an owner, fix and re-run. |
| 5. RWA | Exposure classes, credit conversion factors, collateral haircut, EAD, risk weights and RWA, with the gap against the ledger. |
| 6. Capital ratios | CET1, Tier 1 and total capital ratios against requirements including buffers, a what-if slider and the leverage ratio. |
| 7. Report | COREP-style summary and a credit RWA movement table that includes the effect of open breaks. |
| 8. Review and audit | Control checks, blocked sign-off until failures are resolved, and a time-stamped audit trail. |

![Break investigation](docs/02-investigate.png)

## The four planted issues

| Break | Source system | Likely root cause |
|---|---|---|
| Missing records | Trade finance | End-of-day extract cut off before all contracts loaded |
| Amount mismatch | Treasury | FX rate applied at the reporting date instead of the trade date |
| Class mapping error | Mortgage system | New product code missing from the mapping table |
| Duplicate records | Core banking | Load job re-run without a de-duplication control |

Class mapping errors leave the exposure total unchanged but move exposure between risk weights, so they change capital even when totals agree.

![Report and RWA movement](docs/03-report.png)

## How the calculation works

- **EAD** = on-balance amount, or notional × CCF (trade LC 20%, performance guarantee 50%, undrawn commitment 40%), less eligible collateral after an 8% haircut, floored at zero.
- **RWA** = EAD × risk weight, where the weight depends on exposure class and rating (or loan-to-value for residential mortgages).
- **Ratios** = own funds / total RWA, compared with Pillar 1 minimums plus the conservation and countercyclical buffers.
- **Movement** = opening RWA plus asset size, asset quality (rating migration) and closed positions, giving closing RWA, with open breaks shown separately.

![Review and sign-off](docs/04-review-signoff.png)

## What this demo does not cover

- Market risk, operational risk and CVA (shown as fixed placeholders).
- Pillar 2, IRB approaches and the output floor.
- Real COREP or FINREP templates and validation rules.
- A real warehouse, orchestration or persistence layer. Everything runs in memory and resets on reload.

## Run it locally

No build step. Open `index.html` in a modern browser. Generating and aggregating 1,000,000 records takes a fraction of a second on a laptop and may be slower on a phone.

## Tech

Vanilla JavaScript with typed arrays, HTML and CSS. No frameworks or external dependencies.

## Why I built it

To show the full month-end reporting cycle as a business analyst would handle it: requirements-to-data thinking, reconciliation at scale, break investigation and root-cause analysis, capital impact, and an auditable sign-off.

*Screenshots were rendered from the application's own logic. Timings vary by device.*

## Author

Surajkumar R Rai: [LinkedIn](https://www.linkedin.com/in/suraj-rai-051a70100) | [GitHub](https://github.com/Urrai)
