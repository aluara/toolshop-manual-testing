# Bug Reports: Toolshop

21 defects found and reported in Jira (space "Toolshop QA", key TQ). The Jira space is private, so the reports are copied here.

**Environment (all bugs):** https://practicesoftwaretesting.com (v5.0) · Chrome 158.0.8127.38 (arm64) · macOS Golden Gate 27.2.1

## Summary

| ID | Summary | Area | Severity | Priority |
|---|---|---|---|---|
| TQ-1 | Search gives no feedback when the query is shorter than 3 or longer than 40 characters | Search | Minor | Medium |
| TQ-2 | Password error says "minimal 6 characters" while the hint and the actual rule require 8 | Registration | Minor | Medium |
| TQ-3 | Password strength indicator doesn't update while typing; it updates only after pressing Backspace | Registration | Minor | Medium |
| TQ-4 | Error icon overlaps the user icon in the Email field on the registration page | Registration | Trivial | Low |
| TQ-5 | Phone field on the registration page doesn't allow "+", so international numbers can't be entered | Registration | Minor | Medium |
| TQ-6 | Phone field on the registration page accepts a 1-digit number | Registration | Minor | Medium |
| TQ-7 | First name and last name fields on the registration page accept digits | Registration | Minor | Low |
| TQ-8 | Email field on the registration page accepts an address without a dot in the domain (e.g., "a@b") | Registration | Minor | Low |
| TQ-9 | Profile can't be updated when the phone number was accepted at registration; registration and profile use different phone rules | Profile | Minor | Medium |
| TQ-10 | Cart shows a line total for a fractional quantity (1.5) but doesn't update the cart total; the quantity silently reverts after reload | Cart | **Major** | **High** |
| TQ-11 | Bank name field in checkout (Bank Transfer) rejects letters with accents and non-Latin letters | Payment | Minor | Medium |
| TQ-12 | No way to go back from the Payment step of checkout | Checkout | Minor | Medium |
| TQ-13 | Account number field (Bank Transfer) accepts digits only, so IBANs can't be entered | Payment | **Major** | **High** |
| TQ-14 | Bank name field (Bank Transfer) rejects digits, so real bank names like "N26" can't be entered | Payment | Minor | Low |
| TQ-15 | Customer session expires after 5 minutes without warning, which interrupts checkout | Login / session | **Major** | Medium |
| TQ-16 | "Payment was successful" is shown before the order is confirmed | Payment | Minor | Medium |
| TQ-17 | Payment step shows no order total or installment amount | Payment | Minor | Medium |
| TQ-18 | Cart icon still shows the old item count on the order confirmation page | Checkout | Trivial | Low |
| TQ-19 | Empty Card Holder Name shows "Unknown error" instead of a clear message | Payment | Minor | Medium |
| TQ-20 | Digits in Card Holder Name show an empty error box, and the old "Unknown error" stays on screen | Payment | Minor | Medium |
| TQ-21 | Invoice is not shown in My account after a confirmed order; the invoices API returns an empty list | Orders / account | **Major** | **High** |

- **By severity:** 4 Major · 15 Minor · 2 Trivial
- **By area:** Checkout, payment & orders 10 · Registration & profile 8 · Cart 1 · Search 1 · Session 1

---

## Highlights

- **TQ-10 (cart total):** the page showed a price for a quantity the server never saved, so the amounts on screen didn't add up. Found with an equivalence class (non-integer quantities), confirmed by reloading.
- **TQ-13 (IBAN):** the bank transfer form only accepts numeric account numbers. Every European customer, including Ukraine, uses an IBAN with letters, so bank transfer is impossible for them. A requirements defect found with payments domain knowledge.
- **TQ-9 (inconsistent rules):** registration accepted a phone number that the profile page later rejects, so the user can't save any profile change. Found by connecting two parts of the product.
- **TQ-15 (session):** observed being logged out after a few minutes; measured the login token's lifetime (5 minutes) instead of reporting "it happens randomly".
- **TQ-21 (missing invoice):** the Network tab showed GET /invoices returning 200 with an empty list. A 200 (not 401) ruled out an expired session, so the problem is on the server. Reproduced twice before reporting.

---

## Full reports

### TQ-1: Search gives no feedback when the query is shorter than 3 or longer than 40 characters
- **Steps:** 1) Open the home page. 2) Type "ab" in the Search field. 3) Click Search.
- **Expected:** A message explains the rule, e.g. "Please enter 3–40 characters."
- **Actual:** Nothing happens. No message is shown and no request is sent (checked in the DevTools Network tab). The same happens with an empty query and with 41+ characters. Queries of 3–40 characters work normally.
- **Technique:** boundary value analysis (2 / 3 / 40 / 41 characters).
- **Severity:** Minor · **Priority:** Medium

### TQ-2: Password error says "minimal 6 characters" while the hint and the actual rule require 8
- **Steps:** 1) Open /auth/register. 2) Type "abcdef" (6 characters) in Password. 3) Click outside the field.
- **Expected:** The error matches the hint above the field: at least 8 characters.
- **Actual:** The error says "Password must be minimal 6 characters long." although the password already has 6 characters. The same happens with 7; the error disappears only at 8.
- **Severity:** Minor · **Priority:** Medium

### TQ-3: Password strength indicator doesn't update while typing
- **Steps:** 1) Open /auth/register. 2) Type "abcdef1!s" one character at a time. 3) Watch the indicator. 4) Press Backspace once.
- **Expected:** The indicator updates after every character typed.
- **Actual:** It doesn't change while typing or after clicking outside the field. It updates only after Backspace (then shows "Very strong"). Same with "abcdefghij" ("Moderate" after one Backspace).
- **Evidence:** screen recording.
- **Severity:** Minor · **Priority:** Medium

### TQ-4: Error icon overlaps the user icon in the Email field
- **Steps:** 1) Open /auth/register. 2) Leave all fields empty and click Register. 3) Look at the Email field.
- **Expected:** The error icon is shown without covering the user icon, as in other fields.
- **Actual:** The red "!" icon covers the user icon. Only the Email field is affected.
- **Severity:** Trivial · **Priority:** Low

### TQ-5: Phone field doesn't allow "+"
- **Steps:** 1) Open /auth/register. 2) Type "+380501234567" in Phone.
- **Expected:** The number is accepted in international format; the form offers every country.
- **Actual:** "+" can be typed, but the field shows "Only numbers are allowed." and the form can't be submitted.
- **Severity:** Minor · **Priority:** Medium

### TQ-6: Phone field accepts a 1-digit number
- **Steps:** 1) Open /auth/register. 2) Fill in all required fields with valid data. 3) Enter "1" in Phone. 4) Click Register.
- **Expected:** A validation error; the account isn't created.
- **Actual:** The account is created with phone "1". The page has no minimum length rule and the server accepts it. The Profile page later marks the same value as invalid (see TQ-9).
- **Severity:** Minor · **Priority:** Medium

### TQ-7: Name fields accept digits
- **Steps:** 1) Open /auth/register. 2) Enter "John321" as First name and "1" as Last name. 3) Fill in the rest with valid data. 4) Click Register.
- **Expected:** A validation error (names may contain letters, spaces, hyphens, apostrophes).
- **Actual:** The account is created with these names; both the page and the server accept digits.
- **Severity:** Minor · **Priority:** Low

### TQ-8: Email accepts an address without a dot in the domain
- **Steps:** 1) Open /auth/register. 2) Fill in valid data with an unused email like "test123@b". 3) Click Register.
- **Expected:** A validation error; the account isn't created.
- **Actual:** The account is created (confirmed with "a@b").
- **Note:** The email standard technically allows such addresses, but public providers don't use them, so the user can't receive order or password emails.
- **Severity:** Minor · **Priority:** Low

### TQ-9: Profile can't be updated when the phone was accepted at registration
- **Preconditions:** an account registered with phone "1" (see TQ-6).
- **Steps:** 1) Sign in. 2) Open My account → Profile. 3) Change any field, e.g. Street. 4) Click Update Profile.
- **Expected:** The profile is updated; registration and profile use the same phone rules.
- **Actual:** The update fails with "Please enter a valid phone number (digits, spaces and ( ) + - only)." The user must change the phone before any other change can be saved.
- **Notes:** the profile allows "+", spaces, brackets and hyphens, while registration allows digits only (TQ-5). The message is misleading: "1" contains only digits.
- **Severity:** Minor · **Priority:** Medium

### TQ-10: Cart total ignores a fractional quantity
- **Steps:** 1) Add Combination Pliers ($14.15), Bolt Cutters ($48.41) and Hammer ($12.58) to the cart. 2) Open the cart. 3) Set Hammer quantity to 2 (totals correct: $25.16, $87.72). 4) Change it to 1.5 and click outside. 5) Reload.
- **Expected:** A fractional quantity is rejected with a clear message; line totals and the cart total always match the saved cart.
- **Actual:** The Hammer line total shows $18.87 (1.5 × $12.58), but the cart total stays $87.72. No error. After reload the quantity is 2 again: the server didn't save 1.5, but the page showed a price for it.
- **Severity:** Major · **Priority:** High

### TQ-11: Bank name rejects accented and non-Latin letters
- **Steps:** 1) Go through checkout to Payment. 2) Select Bank Transfer. 3) Enter "Crédit Agricole" as Bank name. 4) Repeat with "Приватбанк" and "Credit Agricole".
- **Expected:** All three are accepted; accented and non-Latin characters are letters, as the rule allows.
- **Actual:** "Crédit Agricole" and "Приватбанк" get "Bank name can only contain letters and spaces." "Credit Agricole" (control test, no accent) is accepted, so the accent is the only cause.
- **Severity:** Minor · **Priority:** Medium

### TQ-12: No way back from the Payment step
- **Steps:** 1) Go through checkout to Payment. 2) Try to return to Cart or Billing address: click the progress-bar steps, look for a Back button, click the header cart icon.
- **Expected:** The user can return to a previous step.
- **Actual:** The steps aren't clickable, there's no Back button, and the cart icon doesn't change the page. The only way back is reloading, which restarts checkout and discards entered payment details.
- **Severity:** Minor · **Priority:** Medium

### TQ-13: Account number accepts digits only, so IBANs can't be entered
- **Steps:** 1) Go through checkout to Payment. 2) Select Bank Transfer. 3) Enter an account number containing letters, as IBANs do (e.g., "AB123241").
- **Expected:** IBANs are accepted (two-letter country code, may contain letters, e.g. "UA…", "NL…"); the shop sells to every country in its list.
- **Actual:** "Account number must be numeric." The hint calls it "a unique series of numbers". Customers with IBANs (all of Europe, including Ukraine) can't pay by bank transfer.
- **Note:** a requirements defect: the field works as its rule says, but the rule doesn't match real account numbers.
- **Severity:** Major · **Priority:** High

### TQ-14: Bank name rejects digits ("N26")
- **Steps:** 1) Go through checkout to Payment. 2) Select Bank Transfer. 3) Enter "N26" as Bank name.
- **Expected:** Real bank names with digits are accepted (N26 is a real European bank).
- **Actual:** "Bank name can only contain letters and spaces."
- **Note:** a requirements defect. Related: TQ-11.
- **Severity:** Minor · **Priority:** Low

### TQ-15: Session expires after 5 minutes without warning
- **Steps:** 1) Sign in and note the time. 2) Add a product and start checkout. 3) After more than 5 minutes, click any link or continue checkout.
- **Expected:** The session lasts long enough to finish a purchase or is renewed while the user is active; a warning before logout.
- **Actual:** The user is logged out without warning; the header shows "Sign in" and checkout asks to log in again. Observed: signed in 22:28, logged out by 22:36.
- **Evidence:** the login token in localStorage ("auth-token") is valid for exactly 5 minutes (its iat and exp fields are 5 minutes apart).
- **Note:** may be deliberate on this demo site, but it makes checkout hard to finish in a real shop.
- **Severity:** Major · **Priority:** Medium

### TQ-16: "Payment was successful" is shown before the order is confirmed
- **Steps:** 1) Go through checkout to Payment. 2) Select any payment method (e.g., Buy Now Pay Later with 3 installments, Cash on Delivery or Gift Card) and fill in valid data. 3) Click "Check payment".
- **Expected:** A neutral message such as "Payment details are valid"; the order is described as paid only after the user clicks "Confirm".
- **Actual:** A green "Payment was successful" message appears while the order isn't placed yet; "Confirm" still has to be clicked. A user may think the purchase is complete and leave without an order.
- **Note:** seen with Buy Now Pay Later, Cash on Delivery, Gift Card and Credit Card.
- **Severity:** Minor · **Priority:** Medium

### TQ-17: Payment step shows no order total or installment amount
- **Steps:** 1) Go through checkout to Payment. 2) Select "Buy Now Pay Later". 3) Open the "Monthly Installments" list.
- **Expected:** The Payment step shows the order total and, for Buy Now Pay Later, the amount per installment (e.g., "3 × $8.39").
- **Actual:** No order total and no installment amounts. The user chooses how to pay, and how many installments, without seeing the amount.
- **Severity:** Minor · **Priority:** Medium

### TQ-18: Cart icon keeps the old item count on the confirmation page
- **Steps:** 1) Add a product with quantity 2. 2) Complete checkout and click "Confirm". 3) Look at the cart icon on the "Thanks for your order!" page.
- **Expected:** The cart icon is empty after the order.
- **Actual:** The cart icon still shows "2" (order INV-2026000023); it clears only after opening another page.
- **Severity:** Trivial · **Priority:** Low

### TQ-19: Empty Card Holder Name shows "Unknown error"
- **Steps:** 1) Go through checkout to Payment. 2) Select "Credit Card". 3) Fill in a test card number (4111-1111-1111-1110), expiry 01/2027 and CVV 1232. 4) Leave Card Holder Name empty. 5) Click "Check payment".
- **Expected:** A message under the field says what's wrong, e.g., "Card holder name is required."
- **Actual:** A generic "Unknown error" that doesn't say which field is wrong or how to fix it.
- **Severity:** Minor · **Priority:** Medium

### TQ-20: Digits in Card Holder Name show an empty error box
- **Steps:** 1) Repeat TQ-19 steps 1–5 ("Unknown error" appears). 2) Type "111" in Card Holder Name.
- **Expected:** One error under the field explains the problem (e.g., "Card holder name can only contain letters and spaces"), and the old "Unknown error" disappears.
- **Actual:** An empty red error box with no text appears, and "Unknown error" stays until "Check payment" is clicked again: two error boxes, neither explains the problem.
- **Note:** control test: a valid name ("ABCD ABCD ABCD ABCD") passes the payment check.
- **Severity:** Minor · **Priority:** Medium

### TQ-21: Invoice is not shown in My account after a confirmed order
- **Preconditions:** a registered customer account (newly created, because the demo database resets regularly).
- **Steps:** 1) Sign in. 2) Add any product and go through checkout; the Sign in step confirms the user is logged in. 3) Select Cash on Delivery, click "Check payment", then "Confirm". 4) Note the invoice number. 5) Open My account → Invoices and reload.
- **Expected:** The new invoice is listed with its number, billing address, date and total.
- **Actual:** The Invoices page is empty, although the order was confirmed ("Your invoice number is INV-2026000016") and the header shows the logged-in user. GET /invoices returns 200 with "data": [] and "total": 0.
- **Reproducibility:** 2/2 (INV-2026000013 and INV-2026000016).
- **Note:** a 200 status rules out an expired session (that would be 401, see TQ-15), so the server knows the user but returns no invoices.
- **Severity:** Major · **Priority:** High
