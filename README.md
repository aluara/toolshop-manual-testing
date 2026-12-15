# Toolshop: Manual Testing of Registration, Cart and Checkout

Manual QA project on **Toolshop** (https://practicesoftwaretesting.com), a practice e-commerce web app. I planned the testing by risk, explored the riskiest user journeys and reported **15 defects** in Jira, including 3 Major ones in the cart and payment flow.

## Why these areas
Registration, cart and checkout are where a shop loses customers or money: a user who can't register or pay is a lost sale, and a wrong cart total is a wrong charge. The [test plan](test-plan.md) ranks every area with a risk matrix (likelihood × impact); checkout and payment scored highest.

## What's in this repository
| File | Contents |
|---|---|
| [test-plan.md](test-plan.md) | Scope (in / out), approach, risk matrix, environment, entry/exit criteria, severity definitions |
| [bug-reports.md](bug-reports.md) | All 15 bug reports with steps, expected/actual results, severity and priority |
| [exploratory-sessions/](exploratory-sessions/) | Session reports: [search](exploratory-sessions/01-search.md), [registration & profile](exploratory-sessions/02-registration.md), [cart & checkout](exploratory-sessions/03-checkout.md) |

## Results
- **15 bugs reported:** 3 Major · 11 Minor · 1 Trivial
- **By area:** registration & profile 9 · checkout & payment 4 · cart 1 · search 1 · session 1
- **3 exploratory sessions** with charters, findings and questions for the product owner

### Notable bugs
- **Cart total ignores a fractional quantity (TQ-10, Major):** the page showed a price for 1.5 items that the server never saved, so the amounts on screen didn't add up.
- **Bank transfer rejects IBANs (TQ-13, Major):** the account number must be digits only, but every European account number (IBAN) contains letters, so customers from Europe, including Ukraine, can't pay by bank transfer.
- **Registration and profile disagree (TQ-9):** registration accepts a phone number that the profile page then rejects, so the user can't save any profile change.
- **Session ends after 5 minutes (TQ-15, Major):** instead of reporting "it logs me out randomly", I measured the login token's lifetime: exactly 5 minutes.

## Techniques
Risk-based test planning · boundary value analysis · equivalence partitioning · error guessing · time-boxed exploratory testing · control tests · checking server responses and errors in Chrome DevTools (Network, Console, localStorage)

## Tools
Jira (bug tracking) · Chrome DevTools

## Environment
Chrome 158 (arm64) on macOS · Toolshop v5.0 · guest and registered customer accounts · fake test data only

## What I'd do next
- Test the remaining payment methods (credit card, gift card, buy now pay later) and complete an order end to end
- Write the full test case suite in Qase and run it as a regression
- Automate the API checks I did manually in DevTools (Python + pytest)
