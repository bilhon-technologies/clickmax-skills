---
name: clickmax-wallet-balance-statement
description: Use when the user asks to explain the wallet balance, why the extrato's last "Saldo" line does not match the balance cards, where money went, what "Em revisão" (held/under review) is, or asks for a balance reconciliation/demonstrativo de saldo of a wallet ("Carteira").
---

## When this applies

The user wants the wallet balance explained as an accounting statement: opening balance, movements, closing balance (the last line of the extrato) and how that total splits into available, "a receber" and "em revisão".

Not this skill:

- readiness, bank approval, plain balance lookup or withdrawal history -> `clickmax-wallet-receivables`
- sales/revenue KPIs -> `clickmax-payments-dashboard-analysis`

## Key assumptions

- the extrato "Saldo" column is the TOTAL balance: `Saldo total = Disponível + A receber + Em revisão`
- "Em revisão" (`composition.underReview`) is the seller's money held by the gateway for antichargeback/compliance review; it is part of the total but cannot be withdrawn until released
- a refund of a sale not yet released (`refundedUnreleased`) leaves "a receber", not the available balance
- every number comes from `mcp__plugin_clickmax_clickmax__wallet_balance_report`, in cents; the tool already did the math

## Execute guide

1. Get the wallet id (`gatewaySellerId`) from the user's message or page context; call `mcp__plugin_clickmax_clickmax__wallet_balance_report` with it and `from` if the user gave a period.
2. Build the answer in this order, converting cents to R$ with 2 decimals:
   - Saldo inicial (`openingBalance`, day before `period.from`)
   - (+) each credit in `movements` / (−) each debit, with `label` and `count`
   - `gatewayAdjustment` only if ≠ 0, as "Ajuste de saldo do gateway"
   - (=) Saldo total (`closingBalance`) — "o mesmo valor da última linha do extrato"
   - Composição: Disponível para saque, A receber, Em revisão
   - Diferença não explicada (`residual`): "conta fechada" when 0
3. Explain in plain words the 1–3 items that most likely caused the doubt: a non-zero `underReview`, `refundedUnreleased`, the next dates in `releaseSchedule`.
4. If the user's message has a report link, end with it as "Baixar demonstrativo em PDF".

## Report

- Short intro sentence, then the statement as a compact table, then at most 3 explanatory bullets.
- Use the user's language; amounts in the locale currency format.

## Warnings

- Never recompute, estimate or round differently from the tool; never invent a cause for a non-zero `residual` — say it is a difference to be checked with support.
- "Em revisão" is not lost money and not an error; never describe it as a debit.
- Never surface order/transaction hashes, ids, bank data or pix keys.

## Anti-patterns

- Adding "Disponível + A receber" and calling it the total balance.
- Treating a refund of an unreleased sale as money taken from the available balance.

---

Clickmax skill revision: `1ee113e66433`
