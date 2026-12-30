# WhatsApp templates (API oficial)

Applies to the official WhatsApp API number only (`flows_send_whatsapp`, step `input.type: 'gupshup'`). A WhatsApp Web number never uses templates → [WhatsApp Web](whatsapp-web.md). Which of the two to use → the WhatsApp routing rule in the skill's Execute guide.

## Why templates, not free-form text

WhatsApp only lets a business send free-form messages (text or media) inside the **24h customer-care window** — the 24 hours after the contact's own last inbound message. Outside it, only an approved template is delivered; official free text sent with the window closed is held (`suppressed`) and the execution still ends `finished`.

`flows_send_whatsapp` accepts `format: 'text'` anywhere, but it only delivers where the window is plausibly open:

- `numberStrategy: 'context'` — the flow was started by the contact's own WhatsApp message;
- the step comes after a capture (the contact replied in this flow);
- `numberStrategy: 'attendant'` — the contact is sent from their attendant's number.

Anything else (funnel, tag, schedule, checkout trigger) needs a template (the tool does not block free text there; `flows_validate` and activation do). This is a deliverability rule, not a cost one: Meta bills per conversation window either way, so never call free-form text the "free" option. `flows_validate` still warns `whatsappFreeTextOutsideWindow` on any free-text step a contact can reach without having replied.

## Number strategy

|`numberStrategy`|Sends from|Use when|
|-|-|-|
|`context`|the number the trigger came in on|the trigger IS an official WhatsApp event|
|`fixed`|`gupshupAppId` (required; `channel_instances_list`, `channel: 'gupshup'`, `status: 'live'`)|any other trigger — the common case|
|`attendant`|the number linked to the responsible attendant of the contact's opportunity, resolved per contact at send time|each seller talks from their own number; `fallbackGupshupAppId` = number used when that chain does not resolve (absent → only those contacts fail)|

Under `attendant` the template is referenced by name (`content` = `elementName`) and must exist, approved, on each attendant's number. The tool returns the `appId` the step ended up with.

## Choosing a template, cheapest path first

1. `gupshup_templates_list` — an existing `approved` template that already says what the user wants. Nothing to submit, sends today.
2. `gupshup_templates_library_list` + `gupshup_templates_library_create` — Meta's own pre-vetted library (`UTILITY`/`AUTHENTICATION` only), for generic use cases: OTP, order update, appointment reminder. Near-instant approval. `libraryTemplateName` must come from the list call, never invented; this tool submits to Meta immediately.
3. `gupshup_templates_create` — author one. Saves a local draft and validates it against Meta's rules first. Then show the exact copy to the user, get their confirmation, and `gupshup_templates_submit`. `file.url` must be a PERMANENT public link: it is read again on every send, so a signed link (`drive_files_download_url`, 300 s) is refused with `TEMPORARY_HEADER_MEDIA_URL`; ask the user to upload the file on the template screen.

Wire the step with `format: 'template'` + `gupshupTemplateId`. `content` in this mode is the template's `elementName`, not prose. Template variables are filled by lead/flow tokens (`{{name}}`, `{{email}}`, `{{custom.<key>}}`), resolved per contact:

- `paramMapping` = body variables, positional (`{{1}}`, `{{2}}`… in order). Nothing checks the count when saving — read the template's `positionParams` and send one token per variable, or Meta drops the message (#131008).
- `headerParamMapping` = the ONE variable of a text header (a single token, not an array).
- `headerParamMapping` on an IMAGE/VIDEO/DOCUMENT template = optional `https://` link of the file for THIS send (one approved template, a different video per message): fixed link, or per contact `{{custom.video}}` / `{{custom.video|https://site.com/default.mp4}}`. Contact without a valid link -> skipped. The link must not expire: never a `drive_files_download_url` (300 s).
- `buttonParamMapping` = button variables (coupon of a copy-code button, URL suffix), keyed by the button's `order` as a string.

## Free-text options (`format: 'text'` only)

- `buttons` = up to 3 reply buttons, label 1..20 chars; each button becomes an output handle (plus `default` = any other reply).
- `header` (text or media) / `footer` (≤ 60 chars): a text header and the footer only exist WITH buttons; without buttons a media header turns the message into image/video/document with the text as caption.
- `callback: true` = wait for the reply/button tap; `noReplyAfter` (hours) adds the `noReply` output, only with `buttons` (refused without them: the official node has no `noReply` output then); `linkClickWait` branches by link click instead (its own deadline wins over `noReplyAfter`).

## Authoring rules (validated at create — the error lists everything to fix)

- Body variables are `{{1}}`, `{{2}}`… sequential from 1, no gaps. The body may not START or END with one — Meta requires fixed text around every variable.
- `example` is the body with every variable replaced by a real sample value. An unfilled `{{n}}` there is a rejection.
- `positionParams` is derived from the body — omit it. Passing a length that disagrees with the body is rejected (a short array sends an empty parameter and Meta drops the message with #131008).
- Body max 1024 chars, `header`/`footer` max 60, at most 10 emojis and 2 consecutive line breaks in the body, no emoji/line break/`*_~\`` in a text header.
- `elementName` is normalized to what Meta accepts (lowercase, digits, `_`), 6-24 chars — "Boas Vindas" is stored as `boas_vindas`.
- A text `header` only exists on `templateType: 'TEXT'`. `IMAGE`/`VIDEO`/`DOCUMENT` need `file` (a fetchable url) or an existing `exampleMedia` handle.
- Buttons: label max 25 chars, at most 2 URL buttons, URL must be http(s) with at most one variable at its very end, quick replies grouped together (never interleaved), copy-code only on `MARKETING`.
- `AUTHENTICATION` has a Meta-managed body: empty `content`/`example`, exactly one `OTP` button.
- Never invent copy, button URLs, or sample values the user did not give you.

## Approval timing

Submitting is external and practically irreversible: review takes hours to days, and a rejected or low-quality submission hurts the number's quality rating. A `pending` template can be wired into the step and the whole automation built, but the flow cannot be activated until Meta approves: activation is refused while a template is not `approved` (`whatsappTemplateNotApproved` in `flows_validate`), and a send to a non-approved template fails for good (412). Tell the user the automation stays a draft until approval, then activate.
