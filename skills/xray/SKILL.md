---
name: xray
description: Shows the business exposure of a saved portfolio, or of a single company, from Noonum's segment data. Gives the portfolio's weight in each Noonum theme and megatrend through its holdings' own businesses, the businesses behind each weight, the holdings that put it there, direct versus enabler exposure, where the exposure is concentrated, the same picture weighted by revenue, and a before-and-after for a what-if. Use when the user asks for a portfolio's or a company's business exposure or thematic exposure, "what is this portfolio really in", "which holdings expose it to X", or an X-ray. For how its return moves with a theme or where its risk comes from use risk; to save a portfolio first use portfolio.
compatibility: Requires the Noonum connector (https://mcp.noonum.ai/mcp) signed in to a Noonum account whose plan includes segment data. Each holding with segment data takes one company subscription of the plan.
---

# X-ray a portfolio's business exposure

Noonum splits each holding across its themes through the holding's own businesses, its products and services, and adds the splits up by holding weight. The result is what the portfolio is in, underneath the sector labels.

## Standing rules

- **Connector required.** All data comes from the Noonum connector's tools. If they are missing or return an auth error, stop and tell the user to connect or sign in to the Noonum connector. Never produce exposures, themes, or weights from your own knowledge.
- **Grounding.** Every theme, business, weight, and share you show comes from a tool response in this conversation. Your own knowledge may explain what a business is, never how much of a portfolio is in it.
- **Company subscriptions.** The exposure tools read each holding's segment data, which takes a company subscription to that holding. A subscription lasts 365 days, counts toward the plan's limit, and cannot be cancelled or moved to another company. Never call `subscribe_companies` without the user's choice.
  - Call the read first. It answers when every holding is already subscribed to; a holding with no segment data needs no subscription.
  - A 403 names the holdings still to subscribe to and how many there are. Then call `list_company_subscriptions` with `limit: 1`: the plan has `planLimit - total` subscriptions left; a null `planLimit` means no limit.
  - The user must see what they are approving when they choose: how many subscriptions it takes, the companies by name (the first ones and "and N more" for a long list), how many the plan has left now, that each lasts 365 days and cannot be undone. If your choice tool can show a preview next to an option, put that in the preview of the option that subscribes, as plain lines. Otherwise write it in your message and end with numbered options.
  - Proceed only on a clear choice; if the reply is ambiguous, ask once more. An explicit "go ahead" from the user counts as confirmation, including one given up front ("subscribe to whatever it needs"). Explicit user instructions take precedence over this skill.
  - On approval, call `subscribe_companies` with the `portfolioId` (or the `companyIds` for companies that are not in a saved portfolio), then repeat the read.
  - When it takes more than the plan has left, say so and do not subscribe: the request is all or nothing.
  - On a 403 that says the plan does not include segment data, say so and that hello@noonum.com can add it. Never link to an upgrade or checkout page.
- **Research, not advice.** Present results as research. No buy/sell/hold recommendations, no target weights, no boilerplate disclaimers.
- **Wording.** A `weight` is a share of the whole portfolio; show it as a percentage with one decimal. Say "business exposure", and "business" for a segment group. Exposure is what the portfolio holds, not how it moves: for beta, sensitivity, and risk use the risk skill.

## 1. Find the portfolio

- By name: page through the Noonum connector's `list_portfolios` tool and take the `id`. If several match, ask which one.
- Holdings pasted in the message and not saved yet: save them with the portfolio skill first, so later questions can refer to the portfolio by name.
- A single company: go to section 5.

## 2. The exposure

Call `get_portfolio_exposure` with the `portfolioId`.

- `megatrends`: the portfolio's weight in each megatrend, largest first. A megatrend sums its themes.
- `themes`: one page of the themes, largest weight first, each with its megatrend; `total` counts them all. Raise `offset` for more.
- `unthemed`: the `weight` in businesses no Noonum theme covers, with the largest of them.

Present:

1. One line: the portfolio, how many holdings it has, and how many are matched to a company (from `get_portfolio` if you do not have it).
2. Megatrends: `Megatrend | Weight`.
3. Themes, the top 10 unless asked for more: `# | Theme | Megatrend | Weight`, and "top 10 of `total`".
4. One line for `unthemed`: its weight and its two or three largest businesses.

- Each holding is split, not counted in full under every theme, so theme weights add up rather than overlap. Themes and `unthemed` together come to at most 100%; the rest is holdings in no theme and with no segment data.
- A saved portfolio's unmatched holdings are left out, and the others are measured relative to each other.
- A theme's `id` is a public Noonum strategy: `https://dashboard.noonum.com/strategy/{id}`. "Which leaders of this theme do I not own?" is `get_strategy_companies` with that id (the strategy skill), compared with the holdings by company id.

## 3. Behind a weight

- **The businesses behind a theme:** `get_portfolio_exposure` with `strategyIds` (up to 10 theme ids) returns those themes with their `segmentGroups`: `Business | Sector | Weight`. They can sum to less than the theme's weight; the rest comes from holdings with no segment data.
- **The holdings behind a megatrend, a theme, or a business:** `get_portfolio_exposure_holdings` with `megatrendIds`, `strategyIds`, or `segmentGroupIds`. Each result has the `weight`, the number of holdings in it (`total`), and the largest of them:

| Holding | Weight in portfolio | Share going there | Contribution |
|---|---|---|---|

  `contribution` is weight times share, and the contributions sum to the result's `weight`.
- **Direct or enabler:** `get_company_exposure` for the holdings in question (up to 10 `companyIds` a call). Under each of a company's `segmentGroups`, `themes` lists the themes that business goes to with a `role`: `direct` when the theme covers that business directly, `enabler` when it covers it as an enabler of the theme. A holding is in a theme directly when at least one of its businesses is `direct` to it.
- **Under the sector labels:** set each large holding's `sector` (from `get_portfolio`) beside the businesses and themes its weight goes to. Say where one sector label hides several different businesses.
- **Concentration:** the share of the portfolio in its top three megatrends and top five themes; for the largest themes, how many holdings are in them (`total`) and how much the top two contribute; and businesses that several holdings share (`get_portfolio_exposure_holdings` with the `segmentGroupIds` of the largest businesses).

## 4. By revenue

`weighting: "revenue"` weights each company's businesses by their share of its revenue where Noonum has revenue by segment, and by importance otherwise. The default, `materiality`, weights them by importance to the company. To compare, read both and show the megatrends and top themes side by side with the difference in percentage points; name the ones that move most.

## 5. One company

Find it with `search_companies`, then call `get_company_exposure` with its id.

- `themes`: the themes the company's businesses are in, with the `share` of the company that goes to each.
- `segmentGroups`: its businesses, each with its `materiality`, its `share`, and the themes that share goes to with their `role`. `revenuePct` is set only under `weighting: "revenue"`, and only where Noonum has revenue by segment.
- Each list keeps its largest 10 (`limit`); `totalThemes` and `totalSegmentGroups` count them all.
- Inside a portfolio ("which themes does Amazon expose Core Growth to, and through which business?"): the company's contribution to a theme is its weight times its share, which `get_portfolio_exposure_holdings` gives for the theme; its `segmentGroups` show which business carries it.
- A company with nothing to list is left out of the results: Noonum has no theme or segment data for it.

## 6. What if

A what-if is read, never saved.

1. Read every holding of the saved portfolio with `get_portfolio`, paging to `total`, and build a map of `companyId` to weight, leaving out holdings with no `companyId`.
2. Apply the change: new weights, a holding removed, or a company added (its id from `search_companies`).
3. Call `get_portfolio_exposure` with that map as `companiesWeight`, without a `portfolioId`.
4. Show before and after side by side: megatrends, and the themes that change, with the difference in percentage points.

A company that is not held yet needs its own subscription: the 403 lists its id. Confirm as above, with `companyIds`.

## 7. Errors

| Error | Meaning | What to do |
|---|---|---|
| 400 | A malformed id, weights that sum to zero, or a portfolio with no matched holding | Fix the input; match the holdings with the portfolio skill |
| 403, not subscribed | Holdings still to subscribe to, named in the message | Confirm, then `subscribe_companies` |
| 403, no segment data in the plan | The plan does not include segment data | Say so; hello@noonum.com can add it |
| 404 | No such portfolio, or it is private to someone else | Check the name in `list_portfolios` |
| 409 | This login's email already belongs to another Noonum account | Ask the user to sign in to the connector with that account |
| 429 on `subscribe_companies` | The plan has no room: `available` left, `requested` needed | Say so; nothing was subscribed |
