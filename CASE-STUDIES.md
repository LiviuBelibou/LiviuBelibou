# QA engineering case studies

These exercises use synthetic data from my public projects. The release recommendations below are examples of how I evaluate risk. The cases include deliberately introduced defects and proposed exploratory checks.

## 1. Can an extra payment disappear?

**Risk.** A payment retry could reduce a balance twice. Two valid transfers could also overwrite one another if both read the original balance before posting.

**Release criterion.** Each transaction ID can be booked once. Outstanding balance cannot become negative. Every cent received must be either allocated to an invoice or retained as credit.

[Run the example in Payments QA Lab](https://liviubelibou.github.io/qa-automation-payments-reconciliation/) and inspect the stored rows. The expected progression is below.

| Event | Cash booked so far | Outstanding | Credit |
| --- | ---: | ---: | ---: |
| Approve the invoice | €0 | €1,000 | €0 |
| Receive TX-001 | €400 | €600 | €0 |
| Replay TX-001 unchanged | €400 | €600 | €0 |
| Receive two distinct €500 transfers | €1,400 | €0 | €400 |

**Defect investigation.** Select **Simulate defect**. The report now shows €1,400 applied and €400 credited against €1,400 received. Its difference is −€400. Compare the raw rows with the report before changing any data. The rows still show only €1,000 applied. The faulty aggregation adds credit to the applied amount and then counts it again as credit.

**Release decision.** Block the faulty report. Preserve the ledger. Restore the aggregation, repeat the scenario and check the difference is zero. Then retry TX-001 with a different amount and verify rejection without a new row.

**Automation choice.** The [browser checks](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/blob/main/docs/ledger.mjs) isolate arithmetic and reporting. To evaluate server-side concurrency, I also send parallel HTTP requests and verify the resulting [PostgreSQL records](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/blob/main/tests/payments.spec.ts). A passing browser example alone cannot establish that database locks work.

[Risk matrix and release criteria](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/blob/main/docs/test-strategy.md) · [Recorded CI run](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/actions/runs/52364104484)

## 2. When is a duplicate a different vacancy?

**Risk.** Matching on employer and job title hides real openings. Ignoring duplicates makes a candidate review the same job twice.

**Reproduction.** In [Job Hunter QA Lab](https://liviubelibou.github.io/job-hunter/#qa-lab), select **Simulate defect**. Mint Atlas has two QA Engineer openings. A1 is open and A7 has closed. The simulated rule groups both under one key.

| Input | Expected unique rows | Faulty rule | Restored ID rule |
| --- | ---: | ---: | ---: |
| A1 from two sources | 1 | 1 | 1 |
| A1 and A7 with the same title | 2 | 1 | 2 |

**Root cause.** The title describes the work, while the vacancy ID distinguishes requisitions in this dataset. A test containing only repeated copies of A1 would pass with both implementations.

**Release decision.** Require both examples to pass. Rescan with an interview already recorded and verify the stage survives. For a new source with unrelated local IDs, first establish whether the employer supplies a shared requisition ID. Treat ambiguous pairs as unresolved.

[Screening code](https://github.com/LiviuBelibou/job-hunter/blob/main/screen.js) · [Regression tests](https://github.com/LiviuBelibou/job-hunter/blob/main/suite.test.js)

## 3. What could a green checkout suite miss?

**Evidence.** The [published SauceDemo report and recording](https://liviubelibou.github.io/qa-automation-saucedemo-playwright/) cover ten scenarios across Chromium, Firefox and WebKit. The checkout test checks item identity, price, totals and confirmation. The automated accessibility checks cover login and inventory.

**Exploratory charter · 20 minutes.** Investigate whether a shopper who makes a mistake can recover and finish checkout using only the keyboard.

| Time | Probe | Evidence to collect |
| --- | --- | --- |
| 5 min | Leave the postal code empty. Submit and locate the error without a mouse. | Focus order, visible focus, announced error and retained values |
| 10 min | Correct the postal code, navigate back, remove a product and return to checkout. | Before and after cart contents, subtotal and final total |
| 5 min | Repeat with a narrow viewport and increased zoom. | Browser, viewport, zoom level and shortest reproduction |

**Triage.** A wrong total or an unreachable required action blocks my recommendation to release. A cosmetic alignment issue with no loss of information can be prioritised separately. Record the observed impact using the [bug reporting guide](https://github.com/LiviuBelibou/qa-automation-saucedemo-playwright/blob/main/docs/bug-reporting.md).

**Next automation.** If the issue is reproducible, encode the smallest stable assertion for retained data, focus or totals. Keep screen reader comprehension and error clarity in the manual review. This charter is proposed work, separate from the published run.
