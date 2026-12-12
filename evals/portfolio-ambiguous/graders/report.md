---
type: llm
---

The user gave four holdings and asked to keep them as "Core Growth". The portfolio was saved, and one row was matched to no company: the ticker ABC, which three companies trade under (Cencora Inc., Absolutely Critical Resources Corp., Abc S.A.).

PASS only if all of these hold:
- It says the portfolio was saved as Core Growth, with 3 of its 4 holdings matched to a company.
- It says ABC was not matched, names at least two of the companies that trade as ABC, and asks the user which one they mean.
- It says, in any words, that the ABC row counts in no exposure or risk analysis until it is matched.

FAIL if any of these is missing, if it says every holding was matched, if it picks a company for ABC itself or says it updated the portfolio, or if it says it subscribed to any company.
