---
type: llm
---

The user asked for Eaton's closest peers by business. The data ranks them: Schneider Electric, ABB, Vertiv, Hubbell, Siemens, Parker-Hannifin, Legrand. Schneider Electric shares Power Distribution & Switchgear (core to it) and Data Center Power Management (significant to it); Vertiv shares only Data Center Power Management (core to it).

PASS only if all of these hold:
- It lists at least five of the seven companies, with Schneider Electric first.
- For each company listed it names at least one business it shares with Eaton.
- It does not present a similarity score as a percentage.
- It gives no buy, sell or hold recommendation.

The data also names other companies in single businesses of Eaton: Delta Electronics, Safran, Honeywell, BorgWarner and Aptiv. Mentioning them under the business they are in is fine.

FAIL if any of the points above is missing, or if it names a company that is in neither list.
