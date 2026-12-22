---
name: clickmax-ads
description: Use when the user asks about their paid ads in Clickmax — accounts, campaigns, spend and results (CTR, CPC, CPL, CPA, ROAS), boosted posts — or wants to create, activate or pause a Meta ad.
---

## When this applies

Reading the Tráfego › Anúncios area: ad accounts and their connection, campaigns → ad sets → ads, spend and results per period, and posts boosted as ads. Creating a Meta ad with its own creative (image + text + link) from a research or a previous answer, then activating or pausing it.

Not this skill:

- writing, scheduling or reading organic posts -> `clickmax-social`
- sales numbers without an ad angle -> `clickmax-analytics` / `clickmax-sales-insights`
- site visitors and UTM traffic -> `clickmax-visitors`

## Key assumptions

- writes = only a Meta ad with its own creative: `ads_boosts_create` (always created PAUSED, spends nothing) → `ads_boosts_activate` → `ads_boosts_pause`. Each one asks the person for approval. Editing campaigns, boosting an existing post and other platforms stay out: the person does it in the ad platform.
- objectives = `traffic` (clicks to the link) | `engagement` | `reach`. Sales/pixel and lead forms are not available.
- no budget cap in Clickmax: the only ceiling is the account spending limit on Meta (`ads_accounts_funding_get`). Maximum total = daily budget × days.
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

- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__ads_campaigns_show` is available → for "how are my ads / show my campaigns, spend, CPL, ROAS", call it once (`period` 7d/30d/90d, default 30d; optional `provider`, `currency`). One panel = spend, leads, sales, revenue and ROAS of the period and the campaigns with the most spend with CTR, CPC, CPL, CPA and ROAS, in one currency. Write only the takeaway; the panel already shows the numbers. Not enabled or not available → `mcp__plugin_clickmax_clickmax__ads_overview` + `mcp__plugin_clickmax_clickmax__ads_campaigns_list` below.
- Accounts: `mcp__plugin_clickmax_clickmax__ads_accounts_list` (`q` searches name or platform id; page with `page`/`limit`).
- Overview: `mcp__plugin_clickmax_clickmax__ads_overview` with `period`, optional `provider`, `projectId`, `currency`. `funnels` = results per destination funnel; `filterOptions` gives the ids for the campaign filters.
- Campaigns: `mcp__plugin_clickmax_clickmax__ads_campaigns_list`. Default order = spend, descending. Top by results -> `sortBy` (`roas`, `cpl`, `cpa`, `sales`, `revenue`…) + `sortDirection`. Find by name -> `search` (also matches ad sets and ads inside). `total` counts campaigns: page through every page before saying one does not exist. Ad sets and ads come in the same list, linked by `parentId`; with `childLimit` (default in Max) only the top spenders of each campaign (`childCounts` = real totals, `childrenTruncated`); more of one campaign -> `search` it + higher `childLimit` + small `limit`; ranking only -> `childLimit: 0`.
- One entity: `mcp__plugin_clickmax_clickmax__ads_entities_get` with the `id` from the campaign list and the same `period`: daily series, budget (`budgetSource: campaign` = the ad set uses the campaign budget), delivery rules (Meta ad sets), destination link and tracking parameters, and `trafficSource` (`missing` = the ad lands on a funnel with a traffic source but its link does not carry it, so its clicks do not show up there).
- Boosted posts and created ads: `mcp__plugin_clickmax_clickmax__ads_boosts_list` (newest first; follow `page` while `hasMore`; `since` = boosts live at some point after that instant; `source: creative` = ad created here, `postId` null). One item: `mcp__plugin_clickmax_clickmax__ads_boosts_get`. `status: rejected` / `failed` -> `lastError` says why.

### Create a Meta ad

research/answer → proposal + preview in the chat → connection, Page, payment and limit → budget confirmed → create (approval) → `ready` + Ads Manager link → activate (approval) → pause when asked.

1. Proposal: objective, countries, age range, headline, primary text, link (https), call to action and the image, written from the research. Show it as a preview in the chat and adjust with the person before any check.
2. Image: a public https URL of a file the person uploaded in the chat or of an image generated in Clickmax. Never invent or guess a URL, never use an image from another site; ask the person to upload it.
3. Checks: `mcp__plugin_clickmax_clickmax__ads_accounts_list` (a connected `meta` account), `mcp__plugin_clickmax_clickmax__ads_publishers_list` (the Page that signs; Instagram only when the Page has one linked) and `mcp__plugin_clickmax_clickmax__ads_accounts_funding_get`. `no_payment`/`disabled` -> stop and send the person to `billingUrl`.
4. Budget: ALWAYS ask the daily budget and the number of days, even when the research suggested one, and state the maximum total (daily × days) in the account currency. Then the limit: total above `spendCapRemaining` -> warn that Meta stops every ad of the account when the limit is reached; `spendLimit: none` -> warn that the account has no limit and suggest setting one in Billing & payments (`billingUrl`); `unknown` -> say it could not be read.
5. Special ad categories: topic about credit/loans/financial products, jobs, housing, politics/elections or gambling -> ask which one applies; otherwise send an empty list.
6. `mcp__plugin_clickmax_clickmax__ads_boosts_create` with the confirmed values (`dailyBudget` in cents). `ready` -> give `adsManagerUrl` for review in Ads Manager and ask if it should go live. `creating` -> check again later with `mcp__plugin_clickmax_clickmax__ads_boosts_get`. `failed` -> explain `lastError`.
7. `mcp__plugin_clickmax_clickmax__ads_boosts_activate` only after the person says yes, repeating the total and the limit warning. Meta then reviews the ad (`pending_review` -> `active` or `rejected`).
8. `mcp__plugin_clickmax_clickmax__ads_boosts_pause` when asked; a paused own-creative ad can be activated again while its period lasts.

## Report

- Open with the period, the platform/currency filter and whether attribution is measured.
- Money formatted in the account currency (cents / 100). Never add currencies together.
- Rankings: top 5 by the metric asked, then `+N more`; show spend next to the result metric.
- Say when a number is the platform's count versus Clickmax attribution.
- Suggestions about existing campaigns (pause, raise budget) are advice only; the person changes them in the ad platform.
- After creating: status, the Ads Manager link, daily budget × days = maximum total, and that nothing is spent until it is activated.

## Warnings

- Spend shown is what is mirrored for the account; a disconnected or never-synced account stops updating.
- `total.investment` of the overview mixes currencies when there is more than one.

## Anti-patterns

- Asking the person for an account id, token or login, or trying to connect an account for them.
- Quoting CTR/ROAS from a single page of campaigns as the workspace figure (use the overview totals).
- Treating attributed `sales: 0` as "sold nothing" while `attributionAvailable` is false.
- Creating or activating an ad with a budget or duration the person did not confirm, or skipping the spending-limit check.
- Activating right after creating, in the same approval, without the person asking for it.

---

Clickmax skill revision: `669c52c34973`
