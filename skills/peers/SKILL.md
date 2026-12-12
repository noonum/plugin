---
name: peers
description: Finds a company's peers by what the companies do, from Noonum's segment data. Lists the businesses a company is in and how important each is to it, names the other companies in one of those businesses, ranks the companies whose businesses overlap with it the most, shows which businesses each peer shares, and builds a comp set. Use when the user asks for a company's peers, competitors, comparables, comps or comp set, "what businesses is X in", or "who else is in X's cloud business". Not for a portfolio's exposure (use xray) or for building a theme (use build-strategy).
compatibility: Requires the Noonum connector (https://mcp.noonum.ai/mcp) signed in to a Noonum account whose plan includes segment data. Each company looked into takes one company subscription of the plan.
---

# Find a company's peers

Noonum reads what each company does and files it under segments: markets for products or services. Two companies are peers when they have segments in common, whatever their industry labels say.

## Standing rules

- **Connector required.** All data comes from the Noonum connector's tools. If they are missing or return an auth error, stop and tell the user to connect or sign in to the Noonum connector. Never produce segments, peers, or scores from your own knowledge.
- **Grounding.** Every company, segment, rating, and score you show comes from a tool response in this conversation. Your own knowledge may explain what a business is, never which segments a company has or who its peers are.
- **Company subscriptions.** Reading a company's segments or peers takes a company subscription to that company. A subscription lasts 365 days, counts toward the plan's limit, and cannot be cancelled or moved to another company. Never call `subscribe_companies` without the user's choice.
  - Call the read first. It answers when the user is already subscribed, and for a company with no segment data.
  - On a 403 that says the user is not subscribed, call `list_company_subscriptions` with `limit: 1`. The plan has `planLimit - total` subscriptions left; a null `planLimit` means no limit.
  - The user must see what they are approving when they choose: the company by name, that it takes 1 subscription, how many are left now, that it lasts 365 days and cannot be undone. If your choice tool can show a preview next to an option, put that in the preview of the option that subscribes, as plain lines. Otherwise write it in your message and end with numbered options.
  - Proceed only on a clear choice; if the reply is ambiguous, ask once more. An explicit "go ahead" from the user counts as confirmation, including one given up front ("subscribe if you need to"). Explicit user instructions take precedence over this skill.
  - With no subscription left, say so and do not subscribe.
  - On a 403 that says the plan does not include segment data, say so and that hello@noonum.com can add it. Never link to an upgrade or checkout page.
- **Research, not advice.** Present results as research. No buy/sell/hold recommendations, price targets, or boilerplate disclaimers.
- **Wording.** Say "business" for a segment when talking to the user. The ratings are `core`, `significant`, and `minor`: how important the business is to that company.

## 1. Find the company

Call the Noonum connector's `search_companies` tool with the name or the ticker and take the company's `id`. If several companies fit, ask which one. Names are stored as registered ("Lilly (Eli) & Co"), so if nothing comes back, search once more with the ticker or one distinctive word of the name before you say it was not found.

## 2. Its businesses

Call `get_company_segments` with the `companyId`. `segments` come most important first.

| # | Business | Importance | Segment group | Other companies |
|---|---|---|---|---|

- Business is the segment's `name`; add a line from its `description` when the user asks what it is.
- Importance is `materiality`.
- Segment group is `segmentGroup.name`: the wider market the segment belongs to. `segmentGroup.industries.gics` places it in an industry classification when the user asks for one.
- Other companies is `peers.count`.
- An empty `segments` list means Noonum has no segment data for this company: say so. Nothing was subscribed to.
- `nonMarketItems` are things the company reports that are not a market for products or services. Mention them only when asked.

## 3. The other companies in one business

Each segment's `peers.top` names the other companies with that segment, most important first and then by market cap, each with its own `materiality`: how important the business is to that company, not to the one you looked up.

- Pick the segment the user means by its name and description. If two could fit, show both.
- `get_company_segments` names 10 companies per segment by default. For more, call it again with a larger `limit`. The `limit` applies to every segment at once, so stay at 50 or below unless the user asks for the full list; `peers.count` says how many there are.

| # | Company | Ticker | Importance to them |
|---|---|---|---|

## 4. Closest peers

Call `get_similar_companies` with the `companyId`. It ranks the companies that share the most with this one, most similar first, 20 by default (`limit` up to 100). Companies tied with the last one are included, so it can return a few more than `limit`.

| # | Company | Ticker | Shared businesses |
|---|---|---|---|

- Shared businesses are `sharedSegments`, each with the peer's own rating: "Cloud Infrastructure (core), Digital Advertising (minor)".
- `score` weighs how important each shared business is to both companies and the size of the peer. Use it for the order only. It is not a percentage, and scores from two companies' lists do not compare.
- **Why is it a peer:** list the shared businesses with the rating on both sides: this company's from step 2, the peer's from `sharedSegments`.
- **Comp set on the main business:** keep the peers that share one of this company's `core` segments and rate it `core` themselves. Say which rule you applied and how many of the ranked peers it kept.

## 5. Follow-ups

- The peers named in an answer take no subscription. Looking into one of them (its own businesses, its own peers) is a new company and a new subscription: confirm as above.
- "Do I already own any of them?": match each peer's `id` against the `companyId` of the holdings from `get_portfolio` (the portfolio skill finds the portfolio).
- A portfolio's business exposure is the xray skill; a theme built from an idea is the build-strategy skill.

## 6. Errors

| Error | Meaning | What to do |
|---|---|---|
| 400 | The company id is malformed | Take the id from `search_companies` |
| 403, not subscribed | No running subscription to the company | Confirm, then `subscribe_companies` |
| 403, no segment data in the plan | The plan does not include segment data | Say so; hello@noonum.com can add it |
| 404 | The company was not found | Search again |
| 409 | This login's email already belongs to another Noonum account | Ask the user to sign in to the connector with that account |
| 429 on `subscribe_companies` | The plan has no room: `available` left, `requested` needed | Say so; nothing was subscribed |
