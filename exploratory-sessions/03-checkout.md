# Exploratory Session 3: Cart and Checkout

**Date:** 15.12.2026 · **Duration:** ~45 min · **Tester:** Borys Sheika

## Charter
Explore the checkout flow (cart → sign in → billing address → payment) with valid and invalid data to discover validation and calculation problems.

## Setup
Registered customer account; cart with Combination Pliers ($14.15), Bolt Cutters ($48.41) and Hammer ($12.58). DevTools open.

## What I tested
- Cart totals for whole quantities (checked by hand)
- Quantities -1, 1.5, 2, 13, followed by a page reload
- Navigation between checkout steps
- Bank Transfer fields with real-world bank names and account number formats, plus control tests
- Session lifetime after login

## Findings (bugs filed)
| ID | Finding |
|---|---|
| TQ-10 | Quantity 1.5: line total changes, cart total doesn't; the server keeps the old quantity |
| TQ-11 | Bank name rejects "Crédit Agricole" and "Приватбанк" (control: "Credit Agricole" accepted) |
| TQ-12 | No way back from the Payment step |
| TQ-13 | Account number must be numeric, so IBANs can't be entered |
| TQ-14 | Bank name rejects "N26" |
| TQ-15 | Session ends after 5 minutes without warning (token lifetime measured) |

## Works as intended
- Totals for whole quantities are correct (e.g., 13 × $12.58 = $163.54, cart total adds up).
- Quantity -1 reverts to 1 (an error message would be clearer).
- Bank name and account name reject special characters like "!".

## Not covered yet
Credit Card, Gift Card and Buy Now Pay Later fields; completing an order; invoice in My account.

## Techniques used
Equivalence partitioning (whole vs fractional vs negative quantities), control tests, payments domain knowledge (IBAN format), measuring instead of guessing (token expiry).
