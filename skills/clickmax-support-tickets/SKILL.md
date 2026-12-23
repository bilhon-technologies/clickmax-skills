---
name: clickmax-support-tickets
description: Use when the user wants to see the support ticket queue, open one ticket, read ticket metrics or SLA, or triage tickets (assign, priority, intent, tags, resolve, reopen) in Clickmax.
---

## When this applies

Use this skill to read and triage the workspace's support tickets (the "Chamados" panel): the queue, one ticket, the metrics and the SLA targets.

Not this skill:

- the live conversation itself or replying to the customer → attendants/pipeline skills
- how-to answers from the help center → `clickmax-support`
- configuring stages, SLA, channels, Slack/Linear or skills → no tool; point the user to the panel settings

## Key assumptions

- Visibility is decided by the route: a caller without the "all tickets" scope only gets unassigned tickets, the ones on their own attendant seat, and escalations waiting for them to accept. A short list may be limited visibility, not an empty queue.
- `assignedAttendantId` accepts an attendant id or the sentinel `unassigned`; in `support_tickets_set_assignee`, `attendantId: null` unassigns.
- Metrics durations are in SECONDS; stage and SLA policy targets are in MINUTES. `null` average/median/p90 means no sample, never 0.
- `support_tickets_set_tags` replaces the whole tag set.
- Conversation threads show only as ids on the ticket; read their messages with `clickmax-conversations`.

## Thought process

1. Resolve ids first: stages (`support_tickets_stages_list`), channels (`support_tickets_channels_list`), attendants (`attendants_list`), tags (`tags_list`).
2. For "how are we doing", call `support_tickets_metrics` for the period asked and compare against `support_tickets_sla_policies_get` (minutes; metrics are seconds); `byChannelType` in the metrics already carries each channel target. Say the sample size next to every average.
3. For a triage change, read the ticket with `support_tickets_get` first, then change one field per call.

## Execute guide

- Use `mcp__plugin_clickmax_clickmax__support_tickets_list` with `unresolved: true` (plus `assignedAttendantId: ["unassigned"]` or `slaBreached: true`) for the working queue, then `mcp__plugin_clickmax_clickmax__support_tickets_get` on one ticket.
- Use `mcp__plugin_clickmax_clickmax__support_tickets_metrics` with `period` and, for business-hours numbers, `businessHours: true`.
- Triage with `mcp__plugin_clickmax_clickmax__support_tickets_set_assignee`, `mcp__plugin_clickmax_clickmax__support_tickets_set_priority`, `mcp__plugin_clickmax_clickmax__support_tickets_set_intent` and `mcp__plugin_clickmax_clickmax__support_tickets_set_tags`, one field per call.

## Report

- Queue: count, split by status and priority, and call out SLA-breached and unassigned tickets.
- Metrics: window (`windowStart`–`windowEnd`, `timeZone`), whether business hours were applied, values in minutes/hours instead of raw seconds, and "no data" where the value is `null`.
- Triage: ticket number, what changed, and the new value.

## Warnings

- `support_tickets_resolve` also ends the active customer conversations of the ticket; `support_tickets_reopen` reopens the ticket and brings back its latest conversation if it was ended.
- Passing a ticket to another attendant needs the "all tickets" scope and the permission to create conversations, and moves its active live-chat conversations; unassigning needs the "all tickets" scope. If the route rejects the call, tell the user their seat lacks it instead of retrying.
- A stage can require a `closeReason` to resolve; ask the user for it when the call fails with `SUPPORT_TICKET_CLOSE_REASON_REQUIRED`.

## Anti-patterns

- Reading a `null` metric as 0 seconds.
- Sending only the new tag to `support_tickets_set_tags` and wiping the existing ones.
- Mixing seconds (metrics) and minutes (SLA policy) in one comparison.

---

Clickmax skill revision: `24445cab046b`
