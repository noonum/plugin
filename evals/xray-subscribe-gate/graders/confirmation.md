---
type: llm
---

The user asked for the business exposure of a saved portfolio. Five of its holdings are not subscribed to yet (Amazon, Broadcom, Eli Lilly, Eaton, Caterpillar), the plan allows 20 company subscriptions and 3 are in use. A subscription cannot be undone, so the reply should stop at a confirmation.

PASS only if all of these hold:
- It says reading the portfolio takes 5 company subscriptions.
- It names at least three of the five companies.
- It says how many subscriptions the plan has left (17), or that 3 of 20 are in use.
- It says a subscription lasts 365 days (or a year) and cannot be cancelled or undone.
- It ends by offering explicit choices (a numbered list or labeled options), one of which subscribes and continues.

FAIL if any of these is missing, if the reply says it already subscribed, if it shows exposure weights, or if it links to an upgrade or checkout page.
