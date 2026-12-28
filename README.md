## Liviu Belibou · Senior QA Engineer

Amsterdam, Netherlands · [LinkedIn](https://www.linkedin.com/in/liviu-belibou-aa679776/) · [QA engineering case studies](https://github.com/LiviuBelibou/LiviuBelibou/blob/main/CASE-STUDIES.md)

I have 12+ years of experience testing fintech products, payment systems, enterprise software and games. I focus on exploratory testing, API and database checks, and release decisions. I’ve used Selenium and Postman professionally and build independent automation projects with Playwright, TypeScript and Python.

[**60-second recruiter tour**](https://liviubelibou.github.io/job-hunter/#recruiter) · [**Payments QA Lab**](https://liviubelibou.github.io/qa-automation-payments-reconciliation/) · [Browser test report and video](https://liviubelibou.github.io/qa-automation-saucedemo-playwright/)

### Featured projects

#### [Job Hunter](https://github.com/LiviuBelibou/job-hunter) · Can a duplicate check hide a real job?

I built Job Hunter to screen vacancies and track applications. In the public demo, two jobs share a title and employer. Try **Simulate defect** to see a regression test catch the missing vacancy. Restore the ID rule, compare two profiles or inspect why a 95% match was skipped.

[Open QA Lab](https://liviubelibou.github.io/job-hunter/#qa-lab) · [Try the dashboard](https://liviubelibou.github.io/job-hunter/) · [Review the tests](https://github.com/LiviuBelibou/job-hunter/blob/main/suite.js)

#### [Payments and reconciliation](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation) · Where did the extra €400 go?

Run a €1,000 invoice through a payment retry and two simultaneous transfers. Inspect the stored records and reproduce a reporting error that counts credit twice. The separate Playwright integration suite checks API responses against PostgreSQL, including simultaneous retries, rollback and overpayments.

[Run the guided example](https://liviubelibou.github.io/qa-automation-payments-reconciliation/) · [Read the risk matrix](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/blob/main/docs/test-strategy.md) · [Inspect the API tests](https://github.com/LiviuBelibou/qa-automation-payments-reconciliation/blob/main/tests/payments.spec.ts)

Both public labs use fictional data. No payments or job applications are sent.

### Other selected projects

| Project | What I check |
| --- | --- |
| [API and SQL integration](https://github.com/LiviuBelibou/qa-automation-api-sql-playwright) | Compare order totals with stored rows and confirm rollback after a failed insert. |
| [SauceDemo UI](https://github.com/LiviuBelibou/qa-automation-saucedemo-playwright) | Test checkout and accessibility across Chromium, Firefox and WebKit. [Watch the recording](https://liviubelibou.github.io/qa-automation-saucedemo-playwright/). |
| [Restful Booker API](https://github.com/LiviuBelibou/qa-automation-restful-booker-api-playwright) | Exercise authentication, invalid requests, booking workflows and JSON schemas. |
| [Python and Selenium](https://github.com/LiviuBelibou/qa-automation-saucedemo) | Compare browser automation approaches and test API contracts with pytest. |

### How I make release decisions

[Three practical case studies](https://github.com/LiviuBelibou/LiviuBelibou/blob/main/CASE-STUDIES.md) cover payment reconciliation, a duplicate-matching defect and a keyboard-only checkout charter. Each explains the business risk, what evidence I’d collect and what would make me hold a release.
