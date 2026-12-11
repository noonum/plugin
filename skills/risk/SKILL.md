---
name: risk
description: Measures what a saved portfolio's return moves with and where its risk comes from, using Noonum's themes. Gives its beta and R² to the market and to each megatrend, theme, sector, and business over the past year, how that changed week by week, the holdings behind a sensitivity, the split of its risk between the market, its themes, and individual stocks, and a four-week risk forecast with its track record. Use when the user asks what a portfolio is sensitive to or moves with, its beta to a theme, where its risk comes from, its risk drivers, or how much it could move. For what the portfolio holds by business use xray; to save a portfolio first use portfolio.
compatibility: Requires the Noonum connector (https://mcp.noonum.ai/mcp) signed in to a Noonum account whose plan includes segment data. Each holding with segment data takes one company subscription of the plan.
---

# Measure a portfolio's sensitivity and risk

The xray skill shows what a portfolio holds. This one shows how it has moved: with the market, with each theme beyond the market, and on its own.

## Standing rules

- **Connector required.** All data comes from the Noonum connector's tools. If they are missing or return an auth error, stop and tell the user to connect or sign in to the Noonum connector. Never produce betas, risk numbers, or forecasts from your own knowledge.
- **Grounding.** Every number you show comes from a tool response in this conversation, or is plain arithmetic on those numbers that you state (a difference, a count, a share).
- **Company subscriptions.** The sensitivity and risk tools read each holding's segment data, which takes a company subscription to that holding. A subscription lasts 365 days, counts toward the plan's limit, and cannot be cancelled or moved to another company. Never call `subscribe_companies` without the user's choice.
  - Call the read first. It answers when every holding is already subscribed to; a holding with no segment data needs no subscription.
  - A 403 names the holdings still to subscribe to and how many there are. Then call `list_company_subscriptions` with `limit: 1`: the plan has `planLimit - total` subscriptions left; a null `planLimit` means no limit.
  - The user must see what they are approving when they choose: how many subscriptions it takes, the companies by name (the first ones and "and N more" for a long list), how many the plan has left now, that each lasts 365 days and cannot be undone. If your choice tool can show a preview next to an option, put that in the preview of the option that subscribes, as plain lines. Otherwise write it in your message and end with numbered options.
  - Proceed only on a clear choice; if the reply is ambiguous, ask once more. An explicit "go ahead" from the user counts as confirmation, including one given up front. Explicit user instructions take precedence over this skill.
  - On approval, call `subscribe_companies` with the `portfolioId`, then repeat the read.
  - When it takes more than the plan has left, say so and do not subscribe: the request is all or nothing.
  - On a 403 that says the plan does not include segment data, say so and that hello@noonum.com can add it. Never link to an upgrade or checkout page.
- **Research, not advice.** Present results as research. No buy/sell/hold recommendations, no hedging instructions, no boilerplate disclaimers. A forecast is an estimate from past returns, not a promise.
- **How it is measured.** Say this once per answer, in a line: weekly returns over the latest 52 weeks, with today's weights held throughout, so it describes the portfolio as it is now, not as it was held. The market is the Equally Weighted US 500.
- **Wording.**
  - `beta` to a basket is how much the portfolio's return moves per unit of the basket's return, with the market held fixed. Always say what the beta is to ("beta to Artificial Intelligence"); "beta" alone means beta to the market.
  - `r2` to a basket is the share of the portfolio's weekly moves the basket explains beyond the market. Show it as a percentage. Rank by `r2`, not by beta: a large beta with an `r2` near zero says little.
  - `coverage` is the share of the portfolio's weight with weekly returns. Below 95%, say what it is.
  - A null `asOf` means no holding has weekly returns yet: say so and stop.

## 1. Find the portfolio

By name: page through the Noonum connector's `list_portfolios` tool and take the `id`. If several match, ask which one. Holdings pasted in the message and not saved yet: save them with the portfolio skill first.

## 2. What it moves with now

Call `get_portfolio_sensitivity` with the `portfolioId`.

- `market`: beta and `r2` to the market.
- `megatrends`, `sectors`, `industryGroups`: every one the portfolio holds, highest `r2` first.
- `themes` and `segmentGroups`: the 20 with the highest `r2` (`limit`); `totalThemes` and `totalSegmentGroups` count them all. `strategyIds` returns the themes you name instead.
- `weeks` on a row is how many weekly returns it was measured on; point out a row with fewer than 52.

Present the market in one line, then `Megatrend | Beta | R²`, then the top themes the same way.

**Against what it holds.** For "how closely does it move with each megatrend, compared with how much it holds":

1. Call `get_portfolio_exposure` for the weights (the xray skill explains them).
2. Join by `id`: `Megatrend | Weight | Beta | R²`.
3. For themes, pass the ids of the largest themes by weight as `strategyIds` to `get_portfolio_sensitivity`, so the table has the themes the portfolio holds most, then add the highest-`r2` themes it barely holds.
4. Point out the mismatches: a large weight with a low `r2` (held but not moved with), and a high `r2` with little or no weight (moved with but not held).

## 3. The holdings behind a sensitivity

Call `get_portfolio_sensitivity_holdings` with `megatrendIds` or `strategyIds`, 1 to 10 in all. The ids are on the rows of step 2.

| Holding | Weight | Its beta | Its R² | Contribution |
|---|---|---|---|---|

- `contribution` is the holding's weight times its own beta to the basket; the contributions add up to about the portfolio's beta to it.
- Each result keeps the 15 largest contributions (`limit`) out of `total`.
- A holding counts whether or not it is in the theme: a stock can move with a theme it is not part of. Say so when the top contributors are not in the theme (the xray skill's holdings behind an exposure show who is).
- For one company on its own, `get_company_sensitivity` gives its beta and `r2` to the market, its themes, their megatrends, and its businesses.

## 4. Over time

Call `get_portfolio_sensitivity_history`. `by` is `megatrends` (the default), `sectors`, or `themes`; `themes` needs `strategyIds`, 1 to 10 theme ids.

- `weeks` are Fridays, oldest first. Each value covers the 52 weeks ending that Friday; null means too few weekly returns to measure.
- Do not print the series. For each basket give the first and the latest `r2` and beta, and the high or low in between with its week when it matters:

| Megatrend | R² a year ago | R² now | Beta now |
|---|---|---|---|

- The weights are today's throughout, so a change over time comes from how the stocks moved, not from trades.

## 5. Where the risk comes from

Call `get_portfolio_risk`. `by` is `megatrends`, `sectors`, or `themes`; by theme it takes 1 to 10 `strategyIds`: use the portfolio's largest themes from `get_portfolio_exposure`.

- Each week's risk is split between `market`, each basket's `share`, and `specific` (what is particular to its stocks); the shares of a week sum to 1. `volatility` is annualised.
- The last value of each series is the current one. Present it as `Source | Share of risk`: the market, the baskets largest first, stock-specific; and the volatility in a line.
- "Has it changed?": compare the first and the last week, in percentage points.
- "Which megatrends add more to risk than their weight?": set each megatrend's latest `share` beside its weight from `get_portfolio_exposure`, and name the holdings behind the largest gaps with step 3.
- The market's share here is usually well below its `r2` in step 2, and the two do not disagree: the baskets move with the market too, and the split divides what they explain together among all of them. Say that when both numbers are on the table.
- A basket's share depends on the baskets it is split with. Never add shares from two calls, and never compare a share from a split by megatrend with one from a split by theme.

## 6. How much it could move

Call `get_portfolio_risk_forecast`.

- The last row is the forecast: `sigma` is one standard deviation of the portfolio's return over the next `ahead` weeks (4). Say it as a range: "about ±4.2% over the next four weeks, one standard deviation".
- The earlier rows are the same forecast as it would have been made each past week, with the return that followed (`actual`). For "were earlier estimates accurate?", count over the rows that have an `actual`: how many returns fell within one `sigma`, and how many within two. Give the counts and say that about two in three within one is what a well-sized estimate looks like.
- It does not say which direction the portfolio will move.

## 7. What if

A what-if is read, never saved. Build a map of `companyId` to weight from `get_portfolio` (page to `total`, leaving out holdings with no `companyId`), apply the change, and pass it as `companiesWeight`, without a `portfolioId`, to the same tools. Show before and after side by side. A company that is not held yet needs its own subscription: the 403 lists its id; confirm as above, with `companyIds`.

## 8. Errors

| Error | Meaning | What to do |
|---|---|---|
| 400 | A malformed id, weights that sum to zero, a portfolio with no matched holding, no basket ids for the holdings behind a sensitivity, or a split by theme without 1 to 10 `strategyIds` | Fix the input |
| 403, not subscribed | Holdings still to subscribe to, named in the message | Confirm, then `subscribe_companies` |
| 403, no segment data in the plan | The plan does not include segment data | Say so; hello@noonum.com can add it |
| 404 | No such portfolio, or it is private to someone else | Check the name in `list_portfolios` |
| 409 | This login's email already belongs to another Noonum account | Ask the user to sign in to the connector with that account |
| 429 on `subscribe_companies` | The plan has no room: `available` left, `requested` needed | Say so; nothing was subscribed |
