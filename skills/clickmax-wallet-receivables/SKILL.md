---
name: clickmax-wallet-receivables
description: Use when the user asks if they are ready to sell/receive, about the Clickmax wallet ("Carteira"), bank/receiving account approval, balances, "a receber", receivables, statement/extrato, or withdrawals (saques).
---

## When this applies

Use this skill for seller financial readiness and wallet questions: whether the seller can sell and receive, bank/receiving-account approval, available/pending/"a receber"/anticipatable balances, the wallet statement (extrato), and withdrawal (saque) history.

Not this skill:

- sales/subscription KPIs and revenue analysis -> `clickmax-payments-dashboard-analysis`
- refund/transaction mutations -> `clickmax-transaction-operations`
- explaining/reconciling the balance, or "o saldo não bate com o extrato" -> `clickmax-wallet-balance-statement`

## Key assumptions

- Clickmax processes payments natively; there is NO external gateway (Stripe, PayPal, Mercado Pago, etc.) to configure to receive sales — never suggest one
- "ready to sell" = `sellerStatus: enabled`; "ready to withdraw" also needs `bankAccountStatus: approved` (bank account is a withdraw-only requirement; sales made before it stay in the wallet)
- `bankAccountStatus` = best of the pix/bank accounts (`approved` if either was accepted); `bankAccountReason` + `bankAccountReasonReceiverType` name the rejected one even when the status is `approved`
- balances and "a receber" come from the wallet statement, not the sales dashboard
- raw bank account numbers, pix keys, ids, and transaction hashes are never surfaced to the user

## Thought process

1. If the user asks whether they can start selling/receiving, read seller status first.
2. If they ask about money in the wallet (saldo, a receber, antecipável, extrato), read the statement.
3. If they ask about cashouts, read withdrawals.

## Execute guide

- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__wallet_overview_show` is available → for "show me my wallet / balance / a receber / withdrawals", call it once (no input = the active wallet). One read-only panel = available, "a receber", "em revisão" and anticipatable balances, next release dates and latest withdrawals. Write only the takeaway; the panel already shows the numbers and never offers a withdrawal. Not enabled for the workspace or not available → `mcp__plugin_clickmax_clickmax__wallet_statement` + `mcp__plugin_clickmax_clickmax__wallet_withdraws` below.
- For "am I ready to sell/receive" or "are my bank details approved", use `mcp__plugin_clickmax_clickmax__sellers_status` and interpret:
  - `sellerStatus: enabled` -> ready to sell; + `bankAccountStatus: approved` -> also ready to withdraw
  - `pending` / `pending_correction` -> still under review; explain the `reason` and point to completing or correcting data in the wallet ("Carteira")
  - `reproved` / `blocked` / `disabled` -> blocked; explain the `reason` and the wallet correction step
- For balances and movement history (saldo disponível, a receber, em análise, antecipável, extrato), use `mcp__plugin_clickmax_clickmax__wallet_statement`; use `page`/`perPage` to browse.
- For withdrawal/cashout history (saques), use `mcp__plugin_clickmax_clickmax__wallet_withdraws`.

## Report

- Lead with the direct answer: ready or not, and the single blocker if any.
- Present money as amounts only; never expose bank account numbers, pix keys, ids, or hashes.
- For balances, separate available vs pending ("a receber") vs under review ("em revisão") vs anticipatable; the total balance (last extrato line) is available + a receber + em revisão.

## Warnings

- Never recommend or imply an external payment gateway/checkout to receive sales; Clickmax handles checkout and payment natively.
- A pending/reproved status is resolved in the Clickmax wallet/account setup, never by integrating a third party.

## Anti-patterns

- Suggesting Stripe or any external integrator for receiving sales.
- Reading the sales dashboard to answer wallet balance / "a receber" questions.
- Surfacing raw bank account, pix, ids, or transaction hashes.

---

Clickmax skill revision: `1acc3ed0d44e`
