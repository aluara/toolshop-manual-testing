# Exploratory Session 3: Cart and Checkout

**Date:** 15–16.12.2026 · **Duration:** ~1h30 · **Tester:** Borys Sheika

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
- All five payment methods: Bank Transfer, Cash on Delivery, Credit Card, Buy Now Pay Later, Gift Card
- Completing an order end to end (invoice INV-2026000023)
- Invoice in My account after an order as a registered customer (checked in the DevTools Network tab)

## Findings (bugs filed)
| ID | Finding |
|---|---|
| TQ-10 | Quantity 1.5: line total changes, cart total doesn't; the server keeps the old quantity |
| TQ-11 | Bank name rejects "Crédit Agricole" and "Приватбанк" (control: "Credit Agricole" accepted) |
| TQ-12 | No way back from the Payment step |
| TQ-13 | Account number must be numeric, so IBANs can't be entered |
| TQ-14 | Bank name rejects "N26" |
| TQ-15 | Session ends after 5 minutes without warning (token lifetime measured) |
| TQ-16 | "Payment was successful" is shown before the order is confirmed (all payment methods) |
| TQ-17 | Payment step shows no order total or installment amount |
| TQ-18 | Cart icon still shows the old item count on the order confirmation page |
| TQ-19 | Empty Card Holder Name shows "Unknown error" |
| TQ-20 | Digits in Card Holder Name show an empty error box; the old "Unknown error" stays |
| TQ-21 | Invoice missing in My account after a confirmed order; GET /invoices returns 200 with an empty list (2/2) |

## Works as intended
- Totals for whole quantities are correct (e.g., 13 × $12.58 = $163.54, cart total adds up).
- Quantity -1 reverts to 1 (an error message would be clearer).
- Bank name and account name reject special characters like "!".
- Buy Now Pay Later: "Check payment" stays disabled until the number of installments is chosen.
- Credit Card: an expiry date in the past is rejected; CVV accepts only 3 or 4 digits; a valid card holder name passes.
- Cash on Delivery and Gift Card (16-character number, 4-character code) pass the payment check.
- An order can be completed; the server charged for the saved quantity (2), not the 1.5 shown on screen (confirms TQ-10).

## Notes
The demo database resets regularly: old test accounts disappear and invoice numbers start over (INV-2026000023 one evening, INV-2026000013 later). Not a bug, but test data has to be recreated.

## Not covered yet
Everything in the charter was covered.

## Techniques used
Equivalence partitioning (whole vs fractional vs negative quantities), control tests, payments domain knowledge (IBAN format), measuring instead of guessing (token expiry), using the HTTP status code to tell a session problem (401) from a server problem (200 with empty data).
