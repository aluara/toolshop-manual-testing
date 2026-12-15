# Toolshop: Manual Testing of Registration, Cart and Checkout

Manual QA project on **Toolshop** (https://practicesoftwaretesting.com), a practice e-commerce web app. I planned the testing by risk, explored the riskiest user journeys and reported **21 defects** in Jira, including 4 Major ones in the cart, payment and order flow. All five payment methods were tested and an order was completed end to end.

## Why these areas
Registration, cart and checkout are where a shop loses customers or money: a user who can't register or pay is a lost sale, and a wrong cart total is a wrong charge. The [test plan](test-plan.md) ranks every area with a risk matrix (likelihood × impact); checkout and payment scored highest.

## What's in this repository
| File | Contents |
|---|---|
| [test-plan.md](test-plan.md) | Scope (in / out), approach, risk matrix, environment, entry/exit criteria, severity definitions |
| [bug-reports.md](bug-reports.md) | All 21 bug reports with steps, expected/actual results, severity and priority |
| [exploratory-sessions/](exploratory-sessions/) | Session reports: [search](exploratory-sessions/01-search.md), [registration & profile](exploratory-sessions/02-registration.md), [cart & checkout](exploratory-sessions/03-checkout.md) |

## Results
- **21 bugs reported:** 4 Major · 15 Minor · 2 Trivial
- **By area:** checkout, payment & orders 10 · registration & profile 8 · cart 1 · search 1 · session 1
- **3 exploratory sessions** with charters, findings and questions for the product owner

### Notable bugs
- **Cart total ignores a fractional quantity (TQ-10, Major):** the page showed a price for 1.5 items that the server never saved, so the amounts on screen didn't add up.
- **Bank transfer rejects IBANs (TQ-13, Major):** the account number must be digits only, but every European account number (IBAN) contains letters, so customers from Europe, including Ukraine, can't pay by bank transfer.
- **Registration and profile disagree (TQ-9):** registration accepts a phone number that the profile page then rejects, so the user can't save any profile change.
- **Session ends after 5 minutes (TQ-15, Major):** instead of reporting "it logs me out randomly", I measured the login token's lifetime: exactly 5 minutes.
- **Invoice missing after a confirmed order (TQ-21, Major):** the order is confirmed with an invoice number, but My account → Invoices stays empty. DevTools showed the API answering 200 with an empty list, which ruled out an expired session and pointed to the server. Reproduced 2/2.
- **"Payment was successful" before the order exists (TQ-16):** the success message appears before the user clicks Confirm, so a customer may leave without placing the order.

## Techniques
Risk-based test planning · boundary value analysis · equivalence partitioning · error guessing · time-boxed exploratory testing · control tests · checking server responses and errors in Chrome DevTools (Network, Console, localStorage)

## Tools
Jira (bug tracking) · Chrome DevTools

## Environment
Chrome 158 (arm64) on macOS · Toolshop v5.0 · guest and registered customer accounts · fake test data only · the demo database resets regularly, so test accounts and orders are temporary

## What I'd do next
- Write the full test case suite in Qase and run it as a regression
- Automate the API checks I did manually in DevTools (Python + pytest)
