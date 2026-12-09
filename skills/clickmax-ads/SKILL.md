---
name: clickmax-ads
description: Use when the user asks about their paid ads in Clickmax — connected ad accounts, campaigns, ad sets and ads, spend and results (CTR, CPC, CPL, CPA, ROAS) or boosted posts.
---

## When this applies

Reading the Tráfego › Anúncios area: ad accounts and their connection, campaigns → ad sets → ads, spend and results per period, and posts boosted as ads.

Not this skill:

- writing, scheduling or reading organic posts -> `clickmax-social`
- sales numbers without an ad angle -> `clickmax-analytics` / `clickmax-sales-insights`
- site visitors and UTM traffic -> `clickmax-visitors`

## Key assumptions

- read only: no tool here creates, edits, pauses or boosts anything.
- accounts are connected ONLY by the person, in the browser, at Tráfego › Contas. No tool connects, reconnects or authorizes an account.
- money = integer minor units (cents) in the currency of the AD ACCOUNT (`currency`), not of the workspace: 12345 BRL = R$ 123,45. Budgets, `bidAmount`, boost `dailyBudget` and `spend` follow the same rule.
- several currencies do not add up. `summary.currencies` with more than one item -> filter by `currency` (or report per currency) before quoting a total.
- period = `7d` | `30d` (default) | `90d`. The daily series uses the day of the ad account time zone.
- rates are not returned; compute them from the raw counts: CTR = `ctrClicks / impressions`, CPC = `investment / ctrClicks`, CPM = `investment / impressions × 1000`, frequency = `reachImpressions / reach`, CPL = `investment / leads`, CPA = `investment / sales`, ROAS = `revenue / investment`. A zero denominator -> "—", never 0.
- two kinds of result: `platformLeads` / platform conversions = what the ad platform counts; `pageViews`, `leads`, `sales`, `revenue` = Clickmax attribution (last ad click up to 28 days before the conversion, counted on the click day; `revenue` is net of refunds and keeps changing for ~90 days). `attributionAvailable: false` -> those four are not measured yet, not zero.
- `funnelMatch`: `external_id` = the link's UTM carries the ad id (reliable); `name` = matched by campaign name (breaks when renamed); `unresolved` = the link reaches a Clickmax funnel without tracking that says which ad brought the sale. `null` = no funnel.
- `reach` summed over days counts the same person on each day; it is not unique people in the period.

## Thought process

1. Start with `mcp__plugin_clickmax_clickmax__ads_accounts_list`. Empty `accounts` -> say there is no ad account connected and point to Tráfego › Contas; stop. Account with `status` other than `connected`, or non-empty `grantMissingScopes` -> mention it needs reconnecting there; its numbers may be stale (`lastSyncedAt`).
2. Big picture ("how are my ads doing") -> `mcp__plugin_clickmax_clickmax__ads_overview`. Ranking or a specific campaign -> `mcp__plugin_clickmax_clickmax__ads_campaigns_list`. Why one campaign/ad set/ad behaves as it does -> `mcp__plugin_clickmax_clickmax__ads_entities_get`.
3. Decide with both sides: spend and platform results say what the ad delivered; attributed sales and revenue say what it sold.

## Execute guide

- Accounts: `mcp__plugin_clickmax_clickmax__ads_accounts_list` (`q` searches name or platform id; page with `page`/`limit`).
- Overview: `mcp__plugin_clickmax_clickmax__ads_overview` with `period`, optional `provider`, `projectId`, `currency`. `funnels` = results per destination funnel; `filterOptions` gives the ids for the campaign filters.
- Campaigns: `mcp__plugin_clickmax_clickmax__ads_campaigns_list`. Default order = spend, descending. Top by results -> `sortBy` (`roas`, `cpl`, `cpa`, `sales`, `revenue`…) + `sortDirection`. Find by name -> `search` (also matches ad sets and ads inside). `total` counts campaigns: page through every page before saying one does not exist. Ad sets and ads come in the same list, linked by `parentId`.
- One entity: `mcp__plugin_clickmax_clickmax__ads_entities_get` with the `id` from the campaign list and the same `period`: daily series, budget (`budgetSource: campaign` = the ad set uses the campaign budget), delivery rules (Meta ad sets), destination link and tracking parameters, and `trafficSource` (`missing` = the ad lands on a funnel with a traffic source but its link does not carry it, so its clicks do not show up there).
- Boosted posts: `mcp__plugin_clickmax_clickmax__ads_boosts_list` (newest first; follow `page` while `hasMore`; `since` = boosts live at some point after that instant). `status: rejected` / `failed` -> `lastError` says why.

## Report

- Open with the period, the platform/currency filter and whether attribution is measured.
- Money formatted in the account currency (cents / 100). Never add currencies together.
- Rankings: top 5 by the metric asked, then `+N more`; show spend next to the result metric.
- Say when a number is the platform's count versus Clickmax attribution.
- Suggestions (pause, raise budget) are advice only; the person changes campaigns in the ad platform.

## Warnings

- Spend shown is what is mirrored for the account; a disconnected or never-synced account stops updating.
- `total.investment` of the overview mixes currencies when there is more than one.

## Anti-patterns

- Asking the person for an account id, token or login, or trying to connect an account for them.
- Quoting CTR/ROAS from a single page of campaigns as the workspace figure (use the overview totals).
- Treating attributed `sales: 0` as "sold nothing" while `attributionAvailable` is false.

---

Clickmax skill revision: `b2069a1fbb46`
