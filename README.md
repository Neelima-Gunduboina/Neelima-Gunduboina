# Hi, I'm Neelima Gunduboina 👋

QA Engineer with 4+ years of experience in Banking and Insurance domains, based in London, UK.

I specialise in manual testing, API testing, SQL validation, and end-to-end business workflow testing — and I'm actively building automation skills with Selenium and Playwright.

---

## 💻 Tech Stack

**Test Automation:**

![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33)
![TestNG](https://img.shields.io/badge/TestNG-D9541E)
![REST Assured](https://img.shields.io/badge/REST%20Assured-1E8C4E)
![Page Object Model](https://img.shields.io/badge/Page%20Object%20Model-5B4B8A)
![Accessibility (WCAG 2.1 AA)](https://img.shields.io/badge/Accessibility%20%28WCAG%202.1%20AA%29-005A9C)

**Testing:**

![Manual](https://img.shields.io/badge/Manual-0F766E)
![Functional](https://img.shields.io/badge/Functional-0F766E)
![Regression](https://img.shields.io/badge/Regression-0F766E)
![Smoke & Sanity](https://img.shields.io/badge/Smoke%20%26%20Sanity-0F766E)
![End-to-End](https://img.shields.io/badge/End--to--End-0F766E)
![API](https://img.shields.io/badge/API-0F766E)
![Data Migration](https://img.shields.io/badge/Data%20Migration-0F766E)
![Release Validation](https://img.shields.io/badge/Release%20Validation-0F766E)

**API, Test Management & Database:**

![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)
![Zephyr](https://img.shields.io/badge/Zephyr-1D7AFC)
![SQL](https://img.shields.io/badge/SQL-336791)
![Oracle](https://img.shields.io/badge/Oracle-C74634)

**Languages:**

![Java](https://img.shields.io/badge/Java-E76F00?logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

**CI/CD & DevOps:**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7)
![Jenkins (basic)](https://img.shields.io/badge/Jenkins%20%28basic%29-D24939?logo=jenkins&logoColor=white)

**AI in QA:**

![Claude API](https://img.shields.io/badge/Claude%20API-D97757?logo=claude&logoColor=white)
![Self-Healing Locators](https://img.shields.io/badge/Self--Healing%20Locators-6D28D9)
![AI Test Generation](https://img.shields.io/badge/AI%20Test%20Generation-6D28D9)
![AI Failure Triage](https://img.shields.io/badge/AI%20Failure%20Triage-6D28D9)
![Human-in-the-Loop](https://img.shields.io/badge/Human--in--the--Loop-2F7D6D)

**Domains:**

![Banking: Oracle FLEXCUBE • Citi](https://img.shields.io/badge/Banking%3A%20Oracle%20FLEXCUBE%20%E2%80%A2%20Citi-1E3A8A)
![Insurance: Royal London](https://img.shields.io/badge/Insurance%3A%20Royal%20London-4C1D95)

---

## Featured Projects

### [qa-portfolio-parabank](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank)
[![CI](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/actions/workflows/ci.yml/badge.svg)](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/actions/workflows/ci.yml)

Banking test framework covering the layers I test at work: **UI** (Selenium + TestNG + Page Object Model), **API** (Postman/Newman and REST Assured) and **SQL backend validation** (Oracle-mode schema checking balances, rollback and audit trail).
End-to-end fund transfer and bill payment flows with balance reconciliation.

**5 real defects found and documented** in the live demo bank, each with a full report and an automated test:
- [DEF-002](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/blob/main/docs/defects/DEF-002-login-accepts-unknown-credentials.md) (Critical): login with unknown credentials signed you in as another customer
- [DEF-001](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/blob/main/docs/defects/DEF-001-negative-transfer-amount.md) (High): the transfer API accepts negative amounts
- [DEF-003](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/blob/main/docs/defects/DEF-003-ui-bill-pay-does-not-debit.md) (High): UI bill pay confirmed payments that were never debited
- [DEF-004](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/blob/main/docs/defects/DEF-004-zero-and-same-account-transfer.md) (Medium): $0 and same-account transfers are accepted
- [DEF-005](https://github.com/Neelima-Gunduboina/qa-portfolio-parabank/blob/main/docs/defects/DEF-005-long-username-reported-as-duplicate.md) (Medium): new usernames over 20 characters are rejected as "already exists"

### [ai-banking-qa-portfolio](https://github.com/Neelima-Gunduboina/ai-banking-qa-portfolio)
[![CI](https://github.com/Neelima-Gunduboina/ai-banking-qa-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Neelima-Gunduboina/ai-banking-qa-portfolio/actions/workflows/ci.yml)

Playwright + TypeScript framework for the same banking app, covering UI, API, visual regression and accessibility (WCAG 2.1 AA) tests across Chromium, Firefox and WebKit. It also adds Claude-powered GenAI tooling with a human review step: self-healing locators, test generation from requirements, and AI triage of CI failures. Includes a [WCAG 2.1 AA accessibility audit](https://github.com/Neelima-Gunduboina/ai-banking-qa-portfolio/blob/main/docs/accessibility-findings.md) of the bank (7 issues).

---

## Currently Learning

I'm working toward a Quality Engineer / SDET role in financial services.

- **Now:** automation fundamentals from a blank file: Java, Selenium + POM, REST Assured, SQL and test design, then Docker, framework design, CI and Playwright
- **Next:** Python for testers and testing LLM applications: evaluation, agents and MCP

---

## How I Test

- **Check the data, not just the screen**: balances are read before and after every transaction and reconciled to the penny.
- **Test every layer**: the same flow is checked in the UI, the API and the database, which is how DEF-003 was traced to the UI path only.
- **Find the real cause**: boundary-value testing showed DEF-005 was about username length, not what it first looked like.
- **Report defects properly**: steps to reproduce, expected vs actual, severity, evidence and a retest plan.
- **Keep CI green honestly**: open defects are tracked in a separate test group, not deleted or skipped silently; fixed ones stay as regression guards.

---

## Certifications

- ISTQB Certified Tester – Foundation Level (CTFL)
- Agile Testing Certification

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Neelima%20Gunduboina-blue?logo=linkedin)](https://www.linkedin.com/in/neelimagunduboina/)
