---
name: portfolio
description: Saves and manages portfolios in Noonum. Takes the holdings a user pastes or uploads (names, tickers, ISINs or CUSIPs with weights), matches each line to a company, saves the portfolio under a name, lists saved portfolios, shows a portfolio's positions, and changes its holdings. Use when the user gives a portfolio or a holdings list to keep, asks "which portfolios do I have", or asks for the positions of a saved portfolio. For a portfolio's business exposure use xray; for what it moves with and where its risk comes from use risk.
compatibility: Requires the Noonum connector (https://mcp.noonum.ai/mcp) signed in to a Noonum account. Saving and reading a portfolio is free and takes no company subscription.
---

# Save and manage portfolios

A saved portfolio is a named list of holdings, each matched to a company in Noonum's data. Once it is saved, the xray and risk skills read it by name.

## Standing rules

- **Connector required.** All data comes from the Noonum connector's tools. If they are missing or return an auth error, stop and tell the user to connect or sign in to the Noonum connector.
- **Grounding.** The holdings are what the user gave. The company each one is matched to, its sector, and its market cap come from a tool response. Never add, drop, or reweight a holding on your own, and never look up prices to turn share counts into weights.
- **Confirm before replacing.** `update_portfolio` replaces every holding of a saved portfolio. Do it when the user asked for that change ("cut MSFT to 3% in Core Growth"); otherwise show what would change and end with numbered options first. A "what if" is not a change: leave the saved portfolio alone and let the xray or risk skill read the changed weights.
- **Ownership.** Only the owner can change a portfolio (`is_owner`). For someone else's public portfolio, offer to save the user's own copy under a new name.
- **Research, not advice.** No buy/sell/hold recommendations and no suggested weights.

## 1. Read the holdings

Take them from the message, a pasted table, or a file the environment can read. Each row needs a weight and at least one of: name, ticker, ISIN, CUSIP. An exchange or a country helps tell apart tickers that exist on several markets.

- **Weights** are fractions of the portfolio, 0 to 1: 8% is `0.08`.
- Market values instead of weights: divide each by the total. Share counts alone are not enough: ask for values or weights.
- No weights at all: ask whether to weight the holdings equally.
- Weights that do not sum to 100% are saved as given. Say what they sum to, and that exposure and risk are measured on the holdings relative to each other.
- Keep cash and anything that is not a company's stock as its own row if the user listed it. It is saved without a company.

## 2. Name it

Use the name the user gave; otherwise ask for one. Call the Noonum connector's `list_portfolios` tool (`scope: "user"`, `limit: 50`, raise `offset` until you have seen `total`) and check the name is free. If the user already has a portfolio with that name, ask: replace its holdings, or save under another name.

## 3. Save it

Call `create_portfolio` with the `name` and one `holdings` entry per row: `weight`, plus the `name`, `ticker`, `isin`, `cusip`, `exchange`, and `country` the user gave. Pass identifiers as given; do not fill in ones the user did not provide. When a company's id is already known in this conversation (from `search_companies`, a strategy's companies, or a peer list), pass it as `companyId` with the company's `name`, and that row is not matched again.

## 4. Report what was saved

- One line: the name, `total` holdings, `matched` of them matched to a company, and what the weights sum to.
- The holdings, largest weight first (the response carries the 50 largest):

| # | Company | Ticker | Weight | Sector |
|---|---|---|---|---|

- Where the matched company's name is clearly a different company from what the user wrote, point it out.
- **Unmatched rows** are in `unmatched`: saved, but in no exposure or risk analysis. For each, call `search_companies` with its name or ticker. One clear match: propose it. Several: ask the user to pick. None: say so. Then call `update_portfolio` with every row as before, adding the `companyId` to the rows now identified.
- Offer the next step: its business exposure (xray) or what it moves with (risk). Those read each holding's segment data, which takes one company subscription per holding; the skills ask before subscribing.

## 5. List and read

- **Which portfolios:** `list_portfolios` with `scope: "user"`, most recently updated first; `scope: "public"` for the public ones.

| Name | Updated | Yours |
|---|---|---|

- **A portfolio by name:** find its `id` in `list_portfolios`. If several match, ask which one.
- **Positions:** `get_portfolio` returns the holdings largest weight first, `limit` 50 a page; raise `offset` until you have seen `total`. Weight as a percentage, `marketCap` in USD in short form ($1.05T, $224B). A holding with no `companyId` is unmatched.

## 6. Change it

`update_portfolio` takes the portfolio's `name` and the full list of holdings.

1. Read every holding with `get_portfolio`, paging to `total`.
2. Apply the change the user asked for and nothing else.
3. Send every holding, each with its `companyId` (when it has one), `name`, and `weight`. A new holding without a known id goes in by name, ticker, or ISIN and is matched like the others.
4. Show the rows that changed, before and after, and what the weights now sum to.

A new `name` renames the portfolio. The connector cannot delete a portfolio; say so, and that it can be deleted in the Noonum dashboard.

## 7. Errors

| Error | Meaning | What to do |
|---|---|---|
| 400 | A weight is missing or outside 0 to 1, or an id is malformed | Fix the row and resend |
| 404 | No such portfolio, or it is private to someone else; on an update, the user is not the owner | Check the name in `list_portfolios` |
| 409 | The user already has a portfolio with this name | Ask: replace its holdings or use another name |
