# Exploratory Session 1: Search

**Date:** 30.11.2026 · **Duration:** ~35 min · **Tester:** Borys Sheika

## Charter
Explore product search with valid, empty, short, long and special-character queries to discover validation and feedback problems.

## Setup
Guest user, Chrome with DevTools open (Network and Console tabs).

## What I tested
| Input | Result |
|---|---|
| `hammer` | 200 OK, 6 products; every name contains "hammer"; `total` matches the number of items ✅ |
| `xyzxyz` (no matches) | 200 OK, empty list; page shows "There are no products found." ✅ |
| `<b>hello</b>` | Shown as plain text, not rendered as HTML ✅ |
| empty, `'`, `a`, `ab` | No request sent, no message ❌ |
| `abc` (3 characters) | Search works ✅ |
| 40 characters | Search works ✅ |
| 41 characters, ~300 characters | No request sent, no message ❌ |

## Findings
- 🐞 **TQ-1:** queries shorter than 3 or longer than 40 characters are silently ignored. The rule (3–40) was found with boundary value analysis: 2 / 3 / 40 / 41.

## Notes
- Console shows a 401 on `/users/me` for guests. That's expected (not logged in), not a bug.
- `ERR_BLOCKED_BY_CLIENT` in the Console came from my own browser extension blocking a statistics script; test in a clean profile or Incognito to avoid this.
- Minor API observation: an empty result returns `"last_page": 1` with `"total": 0`.

## Techniques used
Boundary value analysis, equivalence partitioning, error guessing (special characters, HTML tags), API response check in DevTools.
