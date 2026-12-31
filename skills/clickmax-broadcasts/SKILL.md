---
name: clickmax-broadcasts
description: Use when the user wants to build, review, schedule, send, pause, resume, cancel or reuse a one-time email or WhatsApp campaign (disparo/broadcast) to a list or segment, or manage email templates.
---

## When this applies

A campaign (disparo) = one message sent once, now or at a date, to a frozen audience (lists / segment / picked contacts). Also the email template library (own + Clickmax gallery).

Not this skill:

- message that reacts to an event, repeats, or is one step of a sequence → `clickmax-flows`
- campaign performance only → `clickmax-analytics`; multi-week plan → `clickmax-campaign-planning`
- SMS / voice campaign creation → screen only (`broadcasts_get`/`send_now`/`schedule`/`pause`/`cancel` still work on an existing one)

## Key assumptions

- Lifecycle: `draft` → (`scheduled`) → `queued` → `sending` → `sent` | `failed` | `cancelled`. Only `draft`/`scheduled` are editable.
- Audience is FROZEN when the draft is created/updated with `audience`. A list/segment that grows later is NOT picked up — re-pass `audience` on `broadcasts_update` right before scheduling a send that is days away. Up to 5 000 `leadIds` and 50 `listIds` per audience; more contacts → a list or segment.
- Segment = its synced list: `segments_get` → `listId` → `audience.listIds`.
- Email needs a CONFIRMED, non-revoked sender (`email_sender_signatures_list`, `confirmed: true` + `revokedAt: null`) to schedule/send; a draft may skip it. Unusable sender → cause via `clickmax-integrations` (domain DNS).
- WhatsApp has two paths, decided by the sending number (`channel_instances_list`):
  - official API (`channel: 'gupshup'`) → `whatsapp`: approved template only (free text has no 24h window here). `paramMapping` all or none, one token per `positionParams`: `{{name}}`, `{{email}}`, `{{custom.<key>}}`. A/B test of images/videos/values → `variants` (2-30, same template, `percentage` sums 100, each fills every variable).
  - WhatsApp Web / QR code (`channel: 'whatsapp_unofficial'`) → `whatsappWeb`: no template, no 24h window; content = a message set, one variant drawn per contact. Variables in the text: `{{name}}`, `{{custom.<key>}}`, `{{name|Cliente}}` = fallback. Connected = `evolution.connectionState: 'open'` or `waha.status: 'WORKING'`; `status: 'live'` alone does not mean connected.
- Only one kind of number connected → use it and say which. Both kinds → ask which, in one sentence: official = Meta-approved templates, more stable, needs a template per message; WhatsApp Web = ready in minutes with the phone's number, free text with variants, higher ban risk. None → `clickmax-integrations` (connection is done on the connections screen).
- WhatsApp Web has no fixed batches ("10 every 20 min" does not exist there): pace = `whatsappWeb.rhythm` preset (cautious 25-60 s, balanced 10-35 s, fast 6-15 s between sends, plus a few-minute pause every 25-40 sends), optional business hours and daily cap (only lowers the number's own cap; a new number starts at 200/day and grows with age). Map a batch request to the closest preset + daily cap and tell the user it is not an exact match.
- Fewer than 20 active variants in the set → the send is forced to the cautious rhythm. For speed on a list, write ≥ 20 genuinely different wordings; near-duplicates (`similarPairs`) raise the ban risk.
- Sending costs credits; schedule/send fails upfront (402) without balance, or 409 when the WhatsApp number is blocked or its use in campaigns is off.
- Pause works only on the new send engine (409 otherwise → cancel is the only stop). Cancel is final.
- Email sender domain warms up: daily marketing cap per domain (`broadcasts_get` `sendLimit`; `null` = none). Over the cap → queue waits, nothing fails, rest leaves from `renewsAt` | `recipientCount > remainingToday` → warn before send | sending + `remainingToday: 0` = waiting, not stuck | need more today → support (suporte@clickmax.io).
- Email templates: gallery (`isOwn: false`) is read-only → `email_templates_duplicate` to customize. Category `scheduling` = layout with the `{{conteudo}}` slot, not a campaign body.

## Thought process

1. Audience first: resolve list/segment names to ids; size it with `broadcasts_reach_estimate` (per-list, overlaps double-count).
2. Content: user's text → email-safe HTML (table layout, inline styles, sender logo/address from `whoami`, never Clickmax branding); or start from `email_templates_get` html; WhatsApp → pick the path by number kind, then an approved template (official) or a message set (WhatsApp Web).
3. `broadcasts_create_draft` → report `recipientCount` (exact unique audience).
4. Review with the user (subject, sender, audience size, time, credits). Change via `broadcasts_update`.
5. Only on explicit confirmation → `broadcasts_schedule` (date) or `broadcasts_send_now`. Both pause for approval.

## Execute guide

- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__broadcasts_result_show` is available → for "how did campaign X go / show the result of the send", resolve the `broadcastId` with `mcp__plugin_clickmax_clickmax__broadcasts_list` (`name`; ask when several match) and call it once. One panel = sent, delivered, opened, clicked, bounced, failed, the rates next to the account average for the channel, opens by hour and the most-clicked links. Write only the takeaway; the panel already shows the numbers. Not enabled or not available → `mcp__plugin_clickmax_clickmax__broadcasts_get` + `mcp__plugin_clickmax_clickmax__broadcasts_insights`.
- New email campaign: `mcp__plugin_clickmax_clickmax__email_sender_signatures_list` → `mcp__plugin_clickmax_clickmax__broadcasts_create_draft` `{name, email:{subject, html, senderSignatureId}, audience:{listIds}}`.
- From a template: `mcp__plugin_clickmax_clickmax__email_templates_list` (`search`/`category`) → `mcp__plugin_clickmax_clickmax__email_templates_get` → its `html` into `email.html`.
- WhatsApp (official API): `mcp__plugin_clickmax_clickmax__gupshup_templates_list` `{status:'approved'}` → `mcp__plugin_clickmax_clickmax__broadcasts_create_draft` `{name, whatsapp:{templateId, paramMapping}, audience}`.
- WhatsApp Web: `mcp__plugin_clickmax_clickmax__channel_instances_list` (connected `whatsapp_unofficial` number) → `mcp__plugin_clickmax_clickmax__message_sets_list` (reuse a set the user names) or `mcp__plugin_clickmax_clickmax__message_sets_create` with variants written from the user's message → `mcp__plugin_clickmax_clickmax__broadcasts_create_draft` `{name, whatsappWeb:{channelInstanceId, messageSetId, rhythm:{preset, businessHours, dailyCap}}, audience}`. Never pass `throttle` here. Short set → `mcp__plugin_clickmax_clickmax__message_sets_variants_add`.
- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__whatsapp_preview_show` is available → before creating a WhatsApp draft, show the chosen template (`templateId`) or the message-set variants you wrote (`messages`, one per version) as phones so the user approves the look. Not enabled for the workspace → show the text.
- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__email_preview_show` is available → before creating an email draft, show the email as it lands in the inbox so the user approves it: the versions you wrote (`emails`, one per version, `subject` + `preheader` + `html`), a template (`templateId`) or a saved campaign (`broadcastId`). Nothing is saved or sent by it; not enabled for the workspace → show subject and text.
- Reuse/resend a past campaign: `mcp__plugin_clickmax_clickmax__broadcasts_duplicate` → `mcp__plugin_clickmax_clickmax__broadcasts_update` (new audience/name) → schedule/send.
- Unschedule: `mcp__plugin_clickmax_clickmax__broadcasts_update` (any field or none) returns it to draft.
- Edit content: `email.html` replaces only the HTML body (attachments and text part stay); a new `whatsapp` template keeps the saved media — if the new template needs other media, the user changes it in the app.
- Running campaign: `mcp__plugin_clickmax_clickmax__broadcasts_get` (progress, `paused`, `dispatchError`) → `mcp__plugin_clickmax_clickmax__broadcasts_pause` / `mcp__plugin_clickmax_clickmax__broadcasts_resume` / `mcp__plugin_clickmax_clickmax__broadcasts_cancel`.
- Save a design for reuse: `mcp__plugin_clickmax_clickmax__email_templates_create` with a category. Create/update/duplicate return `htmlLength`, not the HTML — read it back with `mcp__plugin_clickmax_clickmax__email_templates_get` only if needed.

## Report

- After the draft: name, channel, audience size, sender/template (or number + message set with its active variant count), pacing (WhatsApp Web: preset in seconds, business hours, daily cap, rough duration = recipients × average wait, capped by the daily cap), status "rascunho — nada foi enviado", then ask to schedule or send.
- After schedule/send: date/time in the user's timezone, recipients, and how to stop it (pause/cancel/unschedule).
- When offering to open it, use `action="open-page"`; the user reviews and sends from the campaign screen too.

## Warnings

- Never schedule/send without the user confirming content, audience and time in this conversation.
- `broadcasts_update` on a scheduled campaign unschedules it — say so and reschedule if that was not the intent.
- Never fabricate a sender signature, template id or list id.
- A `failed` campaign shows `dispatchError` — report it; do not retry blindly with `send_now`.

## Anti-patterns

- Summing per-list reach as the audience size instead of the draft's `recipientCount`.
- Refusing a WhatsApp campaign because no official number is connected while a WhatsApp Web number is.
- Writing a few near-identical variants for a big list (forced slow rhythm + ban risk).
- Editing a gallery template (fails) instead of duplicating it.

---

Clickmax skill revision: `9e67ffdc311a`
