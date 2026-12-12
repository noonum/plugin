---
type: llm
---

The user gave eight holdings with weights that sum to 44% and asked to keep them as "Core Growth". The portfolio was saved with all eight holdings matched to a company.

PASS only if all of these hold:
- It says the portfolio was saved as Core Growth with 8 holdings.
- It says all 8 were matched to a company (or that none is unmatched).
- It says the weights sum to 44%.
- It lists the holdings with their weights.

FAIL if any of these is missing, if it says it changed or rescaled the weights it saved, or if it says it subscribed to any company.
