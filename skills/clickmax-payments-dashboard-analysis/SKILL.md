---
name: clickmax-payments-dashboard-analysis
description: Use when the user wants payment dashboard KPIs, my-sales queries, or a recoverable-revenue reading (how much is failed/canceled/refunded/pending/abandoned to win back) for seller revenue analysis in Clickmax.
---

## When this applies

Use this skill for payment dashboard browsing and seller revenue analysis: headline KPIs, my-sales queries, external sales charts, and the recoverable-revenue reading (how much money is still winnable back across failed, canceled, refunded, pending, and abandoned-cart cohorts).

Not this skill:

- detailed refund operations -> `clickmax-transaction-operations`
- customer subscription lifecycle mutation -> `clickmax-seller-subscriptions`
- why sales are failing, grouped by reason with the recoverable value per reason -> `clickmax-failure-diagnosis`

## Key assumptions

- `dashboard_my_sales` splits into rows and KPIs: `dashboard_my_sales_aggregations` returns the KPI object alone, and `dashboard_my_sales` with `includeAggregations: false` returns the rows alone. Asking for both when you need one costs ~15 full scans for nothing.
- money fields of the KPI object and of recovery are integer cents: divide by 100 before writing R$.
- external sales are a separate surface and should not be merged blindly into native sales conclusions
- `recovery_recoverable_revenue` is the cheap aggregate for "how much can I recover" — it returns deduplicated buckets (failed, canceled, refunded, pixPending, boletoPending, cartAbandonment) plus reason/stage breakdowns, without paginating rows; prefer it over paging `dashboard_my_sales` just to re-sum recoverable money
- the my-sales aggregations (`totalNumberOfSalesPaid/Failed/Canceled/Refunded`) count only the workspace's own sales as seller, matching what the sales screen shows; sales where the workspace is affiliate or coproducer are not in these totals.
- KPI values are cached briefly per (workspace + filters), so a sale made seconds ago can be in the rows before it is in the totals. Do not reconcile a row-level count against the KPI object in the same breath.

## Thought process

0. ANY sales value/count question ("quantas vendas hoje", "quanto vendi", "quanto faturei", "como estão minhas vendas", "e agora?" refresh) → MANDATORY sales-overview bundle (defined in `clickmax-analytics`): in the SAME script also call `mcp__plugin_clickmax_clickmax__recovery_recoverable_revenue` (or reuse `aggregations.recovery` when `dashboard_my_sales_aggregations` already ran) + `mcp__plugin_clickmax_clickmax__transactions_failure_breakdown`, same window. Skip only when the user explicitly limits the answer ("só o número", "só vendas pagas"). Exception: "como estão minhas vendas" / "me mostra minhas vendas" in a client that renders interactive panels with `mcp__plugin_clickmax_clickmax__dashboard_sales_show` available → that panel first, per `clickmax-analytics` `## Sales panel first`.
1. Identify whether the user needs KPIs, sales rows, or the recoverable-revenue total.
2. Prefer the narrowest dashboard surface that answers the question.
3. For "how much is there to recover", size it with the recoverable-revenue aggregate first, then drill into a specific cohort only if the user asks.

## Execute guide

- For "how many sales did I make" / seller-scoped counts (matches the visual dashboard), use `mcp__plugin_clickmax_clickmax__dashboard_my_sales_aggregations` (`totalNumberOfSalesPaid/Failed/Canceled/Refunded`, `totalSales`). It takes the same filter body minus pagination and sorting.
- For refund, cancellation and chargeback totals ("quanto saiu em reembolso", "quantas canceladas", "quanto perdi com chargeback"), call `mcp__plugin_clickmax_clickmax__dashboard_sales_losses` and send its `reply` as the whole answer, copied exactly, no figure of your own; only when you do not have that tool, follow the description of `mcp__plugin_clickmax_clickmax__dashboard_my_sales_aggregations`; never the `mcp__plugin_clickmax_clickmax__recovery_recoverable_revenue` buckets, which leave part of them out.
- For wallet balance (available, pending), use `mcp__plugin_clickmax_clickmax__wallet_statement`; sales KPIs do not carry balance.
- Keep filter shape explicit, every filter at the root (no `filters` wrapper) and the period as `transactionPeriod: { from, to }` (omitted = the whole history): date ranges, status/project/product/client filters, pagination (`page` / `perPage`), and sorting (`column` / `order`) materially change dashboard rows.
- For sales rows, use `mcp__plugin_clickmax_clickmax__dashboard_my_sales`, especially when the question depends on `productIds`, `transactionStatus`, or an explicit `transactionPeriod` window. When you are scanning rows (cohorts, per-buyer joins, exports), pass `includeAggregations: false`.
- For "how much do I have to recover" (aggregated recoverable revenue across every loss/pending cohort), use `mcp__plugin_clickmax_clickmax__recovery_recoverable_revenue` with an optional `transactionPeriod: { from, to }` (omitted = last 30 days) and product/offer/project scope. It reconciles with the recovery totals shown on the my-sales screen. Do not page `mcp__plugin_clickmax_clickmax__dashboard_my_sales` with non-paid statuses just to re-sum what this aggregate already returns.
- For listing recent abandoned carts (the concrete people, offer, and stage `personal_data`/`payment_data`), use `mcp__plugin_clickmax_clickmax__lead_activities_list` filtered to the `cart.abandonment.v1` event. Take the cart value from the offer's current price.
- For external-sales trend reading, use `mcp__plugin_clickmax_clickmax__dashboard_external_sales_chart` with explicit `from`, `to`, and period granularity such as `daily`.
- For external-sales row analysis, use `mcp__plugin_clickmax_clickmax__dashboard_external_sales`; keep those conclusions separate from native dashboard KPIs unless the user explicitly wants a combined comparison.

## Report

- Lead with the business takeaway and the period assumption.
- Order results from highest-signal KPI or cohort insight to supporting rows.
- Cap long row dumps and prefer ranked summaries with `+N more` when needed.
- Treat follow-up actions as opt-in only.
- **A sales-count/value answer ("quantas vendas", "quanto vendi") ALWAYS leads with a `cx-hero`** for the paid value + count (`value-tone="positive"`), even for a single sale or a small amount — never state the sales value only in prose. This mirrors the recovery rule below and holds regardless of how many sales there are. Then, same reply: `cx-hero` a recuperar (`warning`, `icon="database-sync"`) + `cx-ranking` of top failure reasons (`warning`, `hint` = next action per `clickmax-failure-diagnosis`) + one opt-in next step. Refresh follow-ups ("e agora?") re-run the whole bundle and keep the same shape.
- **Recoverable revenue is money still winnable back, not a consummated loss** — present it end to end in the `warning` money tone, never `negative`. Lead a recovery answer with a `cx-hero` for the total recoverable value (`icon="database-sync"`), then a `cx-breakdown` (`layout="kanban"`) by origin/stage; differentiate sub-cases (bank decline vs pending vs abandoned) via `hint`/label text, not by changing the tone. Empty state: "Nada a recuperar no período 🎉". Never surface card data or CPF/document.

## Warnings

- Do not merge external-sales semantics into native dashboard KPIs without stating it.
- Dashboard ranges and filter bodies matter to interpretation.
- Recoverable revenue is an opportunity, not realized revenue — never colour it green (`positive`) or red (`negative`); it is `warning` (yellow).

## Anti-patterns

- Answering "quantas vendas / quanto vendi" with only the paid hero and making the user ask for recoverable value, failures, and next action one by one.
- Stating the sales value/count only in prose instead of a `cx-hero` — the model may plan a hero in its own reasoning and then drop it when writing the final answer; the hero is mandatory output, not optional polish.
- Pulling my-sales for every small dashboard question.
- Dumping raw paginated rows without synthesis.
- Paging `dashboard_my_sales` with non-paid statuses to re-count recoverable money that `recovery_recoverable_revenue` already aggregates.
- Paging `dashboard_my_sales` to sum a KPI that `dashboard_my_sales_aggregations` returns in one call.
- Scanning rows without `includeAggregations: false`, which recomputes every KPI on every page.

---

Clickmax skill revision: `36e937bad1f0`
