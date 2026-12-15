# Exploratory Session 2: Registration and Profile

**Dates:** 30.11.2026 and 15.12.2026 · **Duration:** ~1 h 15 min in total · **Tester:** Borys Sheika

## Charter
Explore customer registration and profile editing with empty, boundary and invalid values to discover validation problems and inconsistencies between pages.

## Setup
Guest user for registration; two self-registered test accounts for profile checks. DevTools open.

## What I tested
- Submitting the empty form to map required fields and error messages
- Password: lengths 5–8 (boundaries), character types, strength indicator behavior
- Phone, names and email with values a real user would never have ("1", "John321", "a@b")
- Date of birth outside realistic ranges
- Server-side check: registering with several invalid values in one submit, then viewing them in My account → Profile
- Updating the profile of an account created with such values

## Findings (bugs filed)
| ID | Finding |
|---|---|
| TQ-2 | Password error says "minimal 6" while the real minimum is 8 |
| TQ-3 | Strength indicator updates only after Backspace |
| TQ-4 | Error icon overlaps the user icon in the Email field |
| TQ-5 | Phone rejects "+", so no international format |
| TQ-6 | Phone "1" accepted by the page and the server |
| TQ-7 | Names with digits accepted |
| TQ-8 | Email "a@b" accepted |
| TQ-9 | Profile update fails for a phone that registration accepted; the two pages use different phone rules |

## Questions for the product owner (not filed as bugs)
- Registration requires an age between 18 and 75. Is the 75 upper limit intended? Is there a legal reason for 18 when buying tools?
- Afghanistan is missing from the country list (first entry is Albania), while uninhabited territories are included. Deliberate?

## Improvement ideas
- Date of birth has no date picker; it must be typed as YYYY-MM-DD.
- The 20-character last-name limit only appears after submitting.
- All fields are required, but only Date of birth and Country show a `*`.
- Error messages are inconsistent: only "Phone is required." ends with a period; the label says "Postal code" but the error says "Postcode".
- With all password rules mandatory, the strength bar can show "Moderate" for a password that will be rejected; a checklist alone would be clearer.

## Works as intended
- A password found in data leaks is rejected ("The given password has appeared in a data leak"), a good security practice.
- Validation happens when leaving a field (on blur), consistently.

## Techniques used
Boundary value analysis, equivalence partitioning, error guessing, combining invalid values in one submit to check server-side validation, cross-page consistency check.
