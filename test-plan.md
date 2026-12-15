# Test Plan: Toolshop (Practice Software Testing)

**Author:** Borys Sheika · **Date:** 15.12.2026 · **Version:** 1.0

---

## 1. Introduction

This plan describes how I test **Toolshop**, a practice e-commerce web application for tools, at https://practicesoftwaretesting.com (v5.0). The goal is to check the main user journeys, from finding a product to paying for it, find and report defects, and document the results.

## 2. Scope

### 2.1 In scope

| Feature | Reason |
|---|---|
| Registration, sign in, password recovery | Users can't buy anything without an account |
| Search, filters, sorting, pagination | The main way users find products |
| Product page (quantity, add to cart, favorites, compare) | The start of every purchase |
| Cart (quantities, totals, removing items) | Money logic: wrong totals mean wrong charges |
| Checkout: billing address | Required to place an order; many fields and auto-fill |
| Checkout: payment methods (Bank Transfer, Cash on Delivery, Credit Card, Buy Now Pay Later, Gift Card) | The highest-risk area: this is where money changes hands |
| Contact form | Users' way to reach the shop; good field-validation coverage |
| My account (profile, invoices, favorites) | What users see after a purchase |
| Language switch | Affects every page; untranslated or broken text is a common defect |

### 2.2 Out of scope

| Feature / type | Reason |
|---|---|
| Admin panel | A separate role and product area |
| Rentals | A separate flow with its own rules; possible later extension |
| Performance and load testing | Needs dedicated tools |
| Security testing | Needs specialized skills; not part of this manual testing project |
| Mobile devices | Planned as a separate, later part of this project |
| Browsers other than Chrome | One environment is enough for this project |

## 3. Approach

- **Test level:** system testing through the user interface (black-box).
- **Test types:** functional testing, input validation, UI/visual checks, basic usability observations. API responses are checked in Chrome DevTools (status codes, response data) to locate where a defect happens.
- **Techniques:**
  - Equivalence partitioning and boundary value analysis for input fields (e.g., search length, password length, quantities, postal codes)
  - Decision tables for checkout (payment method × required fields)
  - State transitions for the order flow (Cart → Sign in → Billing address → Payment → Confirmation)
  - Time-boxed exploratory sessions with written charters
  - Error guessing (empty input, special characters, very long input, HTML tags)
- **Prioritization:** risk-based (see section 4). High-risk areas are tested first and most deeply.

## 4. Risks and priorities

Risk = Likelihood (1–3) × Impact (1–3).

| Area | Likelihood | Impact | Risk | Priority |
|---|---|---|---|---|
| Checkout: payment methods | 3 | 3 | 9 | 🔴 High |
| Checkout: billing address | 3 | 3 | 9 | 🔴 High |
| Cart (quantities, totals) | 2 | 3 | 6 | 🔴 High |
| Registration | 3 | 2 | 6 | 🔴 High |
| Sign in / password recovery | 2 | 3 | 6 | 🔴 High |
| Product page | 2 | 2 | 4 | 🟡 Medium |
| Search, filters, sorting | 2 | 2 | 4 | 🟡 Medium |
| My account | 2 | 2 | 4 | 🟡 Medium |
| Contact form | 2 | 2 | 4 | 🟡 Medium |
| Language switch | 2 | 2 | 4 | 🟡 Medium |

- 🔴 **High (6–9):** tested first and deepest, with positive, negative and boundary cases.
- 🟡 **Medium (3–4):** main paths and key negative cases.
- 🟢 **Low (1–2):** quick check.

**Project risks:** the site is a shared public demo, so its data may be reset or changed by other users, and some defects may be intentional training bugs.

## 5. Test environment

| Item | Value |
|---|---|
| URL | https://practicesoftwaretesting.com |
| Browser | Chrome 158.0.8127.38 (arm64) |
| OS | macOS Golden Gate 27.2.1 |
| Accounts | Guest; demo accounts listed on the sign-in page; self-registered test accounts |
| Test data | Fake data only. No real personal or payment details. |
| Data lifetime | The demo database resets regularly: test accounts and orders are temporary, and invoice numbers start over. Bug reports describe how to create the data they need. |

## 6. Tools

| Purpose | Tool |
|---|---|
| Bug tracking | Jira (space "Toolshop QA", key TQ) |
| Test case management | Qase |
| Investigation | Chrome DevTools (Network, Console) |
| Evidence | macOS screenshots and screen recordings |

## 7. Entry and exit criteria

**Entry criteria (testing can start when):**
- The site is available.
- The test environment and tools are set up.
- This test plan is written.

**Exit criteria (testing is done when):**
- Every in-scope area has test cases, and all of them have been run.
- All 🔴 High-risk areas are covered with positive, negative and boundary cases.
- At least 60 test cases have been run.
- Every defect found is reported in Jira with evidence.
- 3 exploratory sessions are completed and written up.

## 8. Defect reporting

Each bug report contains: summary (what's wrong + where), steps to reproduce, expected result, actual result, severity, priority, environment, labels and evidence (screenshot or screen recording).

| Severity | Meaning |
|---|---|
| Critical | Blocks a main journey (e.g., can't pay), no workaround |
| Major | A main function works incorrectly; a workaround exists |
| Minor | Small functional issue or misleading text; little effect on users |
| Trivial | Purely visual or cosmetic |

Priority (High / Medium / Low) states how soon a bug should be fixed.

## 9. Deliverables

- This test plan, including the risk matrix
- 60+ test cases (Qase export)
- 15+ bug reports in Jira
- 3 exploratory session reports
- Checklists: payments and iGaming
- Summary of results in the repository README
