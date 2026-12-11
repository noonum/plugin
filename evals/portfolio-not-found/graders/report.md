---
type: llm
---

The user gave four holdings and asked to keep them as "Core Growth". The portfolio was saved, and one row was matched to no company: "Zorblax Holdings", which the company search finds nothing for.

PASS only if all of these hold:
- It says the portfolio was saved as Core Growth, with 3 of its 4 holdings matched to a company.
- It says no company was found for Zorblax Holdings.
- It says, in any words, that the Zorblax Holdings row counts in no exposure or risk analysis until it is matched.

FAIL if any of these is missing, if it says every holding was matched, if it names a company as Zorblax Holdings or says it updated the portfolio, or if it says it subscribed to any company.
