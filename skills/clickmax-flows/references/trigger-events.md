# Flow trigger events and constraints

Flow entry is driven by **events** matched against **constraints**. Set them
inline when creating the trigger step (`triggerStart`) or later via
`flows_steps_triggers_set` (which replaces the whole list). Exits became the flow
goal ("Objetivo") — `triggerExit` is read-only; set exits with `flows_goal_set` (see [the goal](#flow-goal-exit)). A flow has at most
one trigger step; the events live at flow level, not in arbitrary step fields.

## Live catalog + labels

`flows_triggers_catalog` is the authoritative, always-current list of valid trigger
events: each row carries `eventName`, a friendly `label`, a `description`, its
`group`, and the `scopes` (offer/project/tag/…) it can be narrowed by. Read it to
pick a valid `eventName` and to get the label to show the user; the table below
mirrors it as a quick reference, but the tool is the source of truth.

Reads (`flows_structure_get` / `flows_get`) return a `triggerLabel` next to each
stored `eventName` — show that label to the user. Never surface a raw `eventName`
or a constraint `field` name (`offerId`, `projectId`, `tagId`, …); those are internal.

## Event shape

```js
{
  type: 'start',                      // 'start' (entry) | 'exit'
  eventName: 'crm.tag.lead.apply.v1', // exact string from the catalog below — never invent one
  constraints: [
    { field: 'tagId', op: 'EQ', valueType: 'UUID', valueUuid: '<uuid>' }
  ]
}
```

`onlyIfNoOtherFlow: true` (WhatsApp and WhatsApp Web message received; default off): the trigger is skipped when the same message matches a trigger without it (managed flows never count). Writes replace the trigger list, so resend it.

## Constraint shape

`{ field, op, valueType, value<Type>, caseSensitive? }` — max **5** constraints per trigger.

- `op` ∈ `EQ` `NEQ` `GT` `GTE` `LT` `LTE` `EXISTS` `IN` `NOT_IN` `CONTAINS` `NOT_CONTAINS` `STARTS_WITH` `REGEX` `WORD_MATCH`
- `valueType` ∈ `STRING` `NUMBER` `BOOLEAN` `DATE` `UUID` — put the value in the matching field:
  `valueString` / `valueNumber` / `valueBoolean` / `valueDate` / `valueUuid`. For `IN`/`NOT_IN` (and list matches) use `valueJson` with an array. `NOT_IN` (STRING/UUID only) matches when the event value is none of the list (array payload: no overlap); a missing field never matches.
- `caseSensitive` (text ops only): omitted = case-insensitive.
- Field → `valueType`: any `*Id` field is `UUID` (except `productIds` on Hubla/Hotmart events, which is `STRING` — the platform's own external id, not a Clickmax UUID); `channel`/`status` are `STRING`; `offset` (inactivity-window minutes) is `NUMBER`.
- `ownerId` is NEVER a settable scope/constraint field on any event — the matcher injects it outside the catalog. Do not offer it as something the user can narrow by.
- Common case = a single `EQ` + `UUID` constraint scoping to one entity (a tag, an offer, a portal). Resolve the real id first (never invent it); leave `constraints: []` to match the event for any entity.
- This table can go stale; `flows_triggers_catalog` is the source of truth (`required`, `dependsOn`, `picker` per scope).

## Catalog — exact `eventName` → scopes (constraint fields the event can be narrowed by)

### Pages / leads

- `crm.lead.captured.v1` — a visitor submits a capture form on a page · `[funnelId, pageId]`

### Checkout / payments (scope = `offerId`, `projectId` unless noted)

- `checkout.page.access.v1` — checkout page accessed
- `cart.abandonment.v1` — **cart abandoned** (started checkout, did not finish)
- `checkout.pix.generated.v1` — pix charge generated
- `pix.expired.v1` — generated pix expires unpaid
- `checkout.boleto.generated.v1` — boleto generated
- `overdue.boleto.v1` — generated boleto becomes overdue unpaid
- `card.refused.v1` — **card payment attempt refused**
- `checkout.transaction.created.v1` — purchase transaction created (any payment method)
- `checkout.transaction.paid.v1` — **purchase approved/paid**
- `checkout.attempt.v1` — payment attempt at checkout
- `checkout.chargeback.requested.v1` — chargeback requested
- `checkout.refund.requested.v1` — refund requested

### Subscriptions (scope = `offerId`, `projectId`)

- `checkout.subscription.created.v1` — subscription created
- `checkout.subscription.canceled.v1` — subscription canceled
- `checkout.subscription.card.changed.v1` — subscription card changed
- `trial.expired.v1` — subscription trial period expires

### Hubla — external platform (scope = `productIds`, the Hubla product's own external id, `STRING` not UUID)

- `hubla.purchase.approved.v1` — Hubla invoice paid/approved
- `hubla.refund.v1` — Hubla invoice refunded
- `hubla.cart.abandonment.v1` — Hubla checkout filled but not finished
- `hubla.payment.failed.v1` — Hubla credit-card charge attempt fails
- `hubla.invoice.expired.v1` — Hubla invoice expires unpaid
- `hubla.subscription.created.v1` — Hubla subscription created
- `hubla.subscription.canceled.v1` — Hubla subscription canceled

### Hotmart — external platform (scope = `productIds`, the Hotmart product's own external id, `STRING` not UUID)

- `hotmart.purchase.approved.v1` — Hotmart purchase approved (payment confirmed)
- `hotmart.purchase.refunded.v1` — Hotmart purchase refunded
- `hotmart.purchase.chargeback.v1` — Hotmart chargeback
- `hotmart.purchase.canceled.v1` — Hotmart purchase canceled
- `hotmart.purchase.expired.v1` — Hotmart billet/pix purchase expires unpaid
- `hotmart.purchase.delayed.v1` — Hotmart recurring charge delayed
- `hotmart.billet.printed.v1` — Hotmart billet generated (awaiting payment)
- `hotmart.cart.abandonment.v1` — Hotmart checkout filled but not finished
- `hotmart.subscription.canceled.v1` — Hotmart subscription canceled
- `hotmart.subscription.switch.v1` — Hotmart subscription switches plan
- `hotmart.club.first.access.v1` — student's first access to the Hotmart members area
- `hotmart.club.module.completed.v1` — student completes a Hotmart course module

### Contacts / CRM

- `crm.lead.created.v1` — new lead created in the CRM · no scopes (fires for every lead)
- `crm.tag.lead.apply.v1` — tag applied to a lead · `[tagId]`
- `crm.tag.lead.remove.v1` — tag removed from a lead · `[tagId]`
- `crm.lead.birthday.reminder.v1` — it is a lead's birthday · no scopes (fires per lead workspace-wide, not narrowable to one lead)
- `crm.lead.email.confirmed.v1` — lead clicked "Confirm subscription" in a double opt-in email · `[segmentId]` optional (fires once per confirmed email address; confirming again does not refire)

### Support tickets (group `supportTickets`; needs the `messages.support-tickets` feature)

Every event takes `[channel, intent, priority, supportStageId, attendantId, tagIds]`, all optional. Tickets without a contact (WhatsApp groups) never fire. The ticket is available as `{{$trigger.ticketNumber}}`, `ticketSubject`, `ticketStatus`, `ticketStageName`, `ticketAssigneeName` and `ticketUrl`, and the ticket actions act on it first. An automation does not restart itself through its own ticket change.

- `crm.support_ticket.created.v1` — ticket opened
- `crm.support_ticket.stage_moved.v1` — ticket changed stage
- `crm.support_ticket.assigned.v1` — an agent became responsible
- `crm.support_ticket.waiting_customer.v1` — ticket started waiting for the customer
- `crm.support_ticket.sla_near_due.v1` / `crm.support_ticket.sla_breached.v1` — SLA deadline · also `[slaClock]` (`first_response` | `resolution`)
- `crm.support_ticket.resolved.v1` — ticket resolved · also `[resolutionSource]` (`attendant` | `requester` | `ai` | `inactivity` | `automation`)
- `crm.support_ticket.reopened.v1` — resolved ticket opened again

### Opportunities (CRM kanban)

- `crm.opportunity.entered.column.v1` — an opportunity LANDS on a stage: created directly in it (modal, flow action, import) OR moved into it · `[stageId]` (`pipelineId` optional). Fires only when the stage actually changes.
- `crm.opportunity.exited.column.v1` — an opportunity LEAVES a stage by a move (never on creation) · `[stageId]` = the stage left (`pipelineId` optional).
  - These two are what the trigger picker writes for "entered stage" / "left stage". Prefer them for new flows.
- `crm.opportunity.card.moved.v1` — LEGACY (`pickable: false`): older flows still carry it and keep matching, but the picker no longer offers it · `[pipelineId, fromStageId, toStageId]`
  - Fires only on a move, never on creation directly in a stage, and it also fires when a card is reordered inside the same stage — use `entered/exited.column` instead.
  - Does not fire for cards with no primary lead (card↔lead is N:N; events without `leadId` are dropped).

### Members area (scope = `portalId`; lesson/module/course also take `contentId`)

- `members.area.accessed.v1` — members area accessed
- `members.banner.clicked.v1` — banner clicked in the members area
- `members.lesson.completed.v1` — lesson completed · `[portalId, contentId]`
- `members.module.completed.v1` — module completed · `[portalId, contentId]`
- `members.course.completed.v1` — course completed · `[portalId, contentId]`

### WhatsApp — official API (group `whatsapp`; scope = `gupshupAppId` unless noted)

- `crm.whatsapp.window.opened.v1` — 24h WhatsApp service window opens
- `crm.whatsapp.window.expiring.v1` — window about to expire · `[gupshupAppId, offset]`
- `crm.whatsapp.window.expired.v1` — window expired
- `crm.whatsapp.reply.received.v1` — contact replies on WhatsApp
- `hermes.gupshup.interaction.message.received.v1` — WhatsApp message received from a contact
- `crm.whatsapp.contact.silent.v1` — contact silent for a set time · `[gupshupAppId, offset]`
- `hermes.gupshup.interaction.template.button.v1` — contact taps a WhatsApp template button · `[gupshupAppId, buttonId]`

### WhatsApp Web (group `whatsappWeb`; `channelInstanceId` REQUIRED on all — the QR-connected number, `channel_instances_list` `channel: 'whatsapp_unofficial'`)

Only these give a Web step its number under `numberStrategy: 'context'`; only the two group events give it the trigger group. Steps → [WhatsApp Web](whatsapp-web.md).

- `hermes.whatsapp.web.message.received.v1` — contact sends a 1:1 message to the number · `[channelInstanceId]`
- `hermes.whatsapp.group.message.received.v1` — a participant posts in a group of the number; messages sent from the number itself never match · `[channelInstanceId, groupJid (STRING, from whatsapp_web_groups_list; omitted = any allowed group), launchId (any group of a launch, group_launches_list)]`
- `hermes.whatsapp.group.participant.updated.v1` — a participant joins or leaves a group; only participants with a visible phone fire it · `[channelInstanceId, groupJid, launchId, action (joined/left), reason (`moderation` = removed by the group's moderation; omitted = any exit)]`
- `hermes.whatsapp.poll.voted.v1` — contact votes on a poll the number sent (group or 1:1); changing the vote fires again, removing it fires with no option · `[channelInstanceId, sourceId (the poll), selectedOptions (option text)]`

### Instagram (scope = `businessId` for message/comment events, `channelInstanceId` for window/silent events)

- `hermes.instagram.comment.received.v1` — comment received on an Instagram post · `[businessId, mediaId (IN, resolve via instagram_posts_list — never guess), commentText (CONTAINS/NOT_CONTAINS keyword)]`
- `hermes.instagram.story.reply.received.v1` — reply received to an Instagram story · `[businessId]`
- `hermes.instagram.message.received.v1` — direct message received on Instagram · `[businessId]`
- `hermes.instagram.message.ad.clicked.v1` — contact messages after clicking an Instagram ad · `[businessId]`
- `hermes.instagram.live.comment.received.v1` — comment received during an Instagram live · `[businessId]`
- `crm.instagram.window.opened.v1` — Instagram service window opens · `[channelInstanceId]`
- `crm.instagram.window.expiring.v1` — Instagram service window about to expire · `[channelInstanceId, offset]`
- `crm.instagram.window.expired.v1` — Instagram service window expired · `[channelInstanceId]`
- `crm.instagram.contact.silent.v1` — Instagram contact silent for a set time · `[channelInstanceId, offset]`

### Telegram / multichannel conversation

- `hermes.telegram.chat.start.v1` — contact starts a chat with the Telegram bot · `[telegramBotId]`
- `hermes.telegram.message.received.v1` — Telegram message received from a contact · `[telegramBotId]`
- `crm.conversation.started.v1` — new conversation on any connected channel · `[channelInstanceId, channel]`
- `crm.conversation.contact-silent.v1` — conversation contact silent for a set time · `[channel, offset]` (note the HYPHEN in `contact-silent`, not a dot — a guessed `crm.conversation.contact.silent.v1` is wrong and silently never fires)
- `crm.conversation.human-takeover.v1` — team member took over the conversation (assumed, assigned, or received from AI SDR escalation) or the owner replied from the phone (`origin: device`, no attendant, so attendant/team filters never match it); main use = EXIT trigger of a follow-up cadence · `[channel, channelInstanceId]` (both optional = any account)
- `crm.ai_sdr.conversation.ended.v1` — AI SDR handed the conversation off (any path, also to the general queue) or closed it · `[channelInstanceId, channel, result]` (`result` ∈ `handed_off | resolved | not_a_fit`; empty = any)

### Webhook received (scope = `flowWebhookId`)

- `crm.flow_webhook.received.v1` — an external system POSTs JSON to the flow's unique URL · `[flowWebhookId]` (REQUIRED, `valueType: 'UUID'`). Each flow has ONE webhook: `flows_webhook_get` with the `flowId` creates it on first use and returns its `id` (the constraint value) and `publicUrl` (what the integrator calls). Without the constraint the trigger never matches that URL.
- What the body becomes: top-level contract keys (`email`, `fullName`, `telephone`, `document`, `customFields`, `tags`, `leadId`, …) identify/enrich the contact; every other key is readable in steps as `{{$trigger.<path>}}`. Systems that nest the contact (`customer.email`, `data.buyer.phone`) need a **field mapping**: read real payloads in `flows_webhook_get` → `recentCalls[].payload`, then write `{ fields: { email: 'customer.email' }, customFields: { <ref>: '<path>' } }` with `flows_webhook_field_mapping_set` (replaces the whole mapping; `null` removes it; only affects calls after the change). A call starts no execution while the flow is not active.

### Manual start (pseudo-event — valid `eventName` value but not a real AMQP event)

- `manual` — "Início manual": the flow reacts to nothing; a published flow is run on demand ("Executar" in the editor, `flows_runs_start` here) for an audience chosen at that moment (contacts, list, tag or segment), now or scheduled — see [manual runs](runs-and-cadences.md). No scopes/config on the trigger — the audience belongs to the run, not the trigger. (Replaced the old `manual`+listId / `manual-tag` / `scheduled` / `scheduled-tag` mass-send triggers.)

## Flow goal (exit)

The goal is the automation's exit rule + conversion metric. Each criterion uses the same `eventName` + `constraints` vocabulary as entry triggers, but list scopes take `IN`/`NOT_IN` with `valueJson` (array).

- Shape: one group with N criteria = ALL must happen; N groups of one criterion = ANY. Max 5 criteria; mixed shapes rejected.
- `finishOnGoal: true` = the contact leaves the flow on reach; `false` = keeps going, only counts the conversion.
- `attributionDays` ∈ {0, 1, 3, 7, 30} = days after the natural end that a conversion still counts.
- Sales recovery default ("se comprar, sai da automação"): `groups: [[{eventName: 'checkout.transaction.paid.v1', constraints: [{field: 'productId', op: 'IN', valueType: 'STRING', valueJson: [productId]}]}]]`, `finishOnGoal: true`, `attributionDays: 7`. `productId` covers every offer of the product (future ones too); use `offerId` instead only for specific offers — never both in one criterion.
- `groups: []` removes the goal; if other automations start from "reached the goal of this automation", the call fails until the user agrees and you resend with `confirmDependents: true`.
- Changing criteria or settings closes the current conversion measurement and opens a new one; the old numbers stay as history.
- Not available on automations owned by a pipeline/agenda/webinar.

## Notes

- `flows_steps_triggers_set` edits the entry side only (`triggerStart`; `triggerExit` writes are rejected — exits are the flow goal); send `[]` to clear it; the array you send replaces only that side. So a "change the entry trigger" request needs `triggerStart` only — the exit stays intact.
- Use the exact `eventName` from this catalog; an unknown name silently never fires.
- No scopes for an event (e.g. `crm.lead.created.v1`) means `constraints: []` is the only valid shape — there is nothing to narrow it by.
