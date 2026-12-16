# WhatsApp Web

A WhatsApp Web number is the user's own WhatsApp connected by QR code (`channel_instances_list` row with `channel: 'whatsapp_unofficial'`). It sends message-set text to anyone, at any time, with no Meta template and no 24h window, and it can work with groups and polls. The trade-off: it runs on a personal session, so mass or repetitive sending can get the number banned, and it stops when the session drops. Which of the two WhatsApp paths to use → the WhatsApp routing rule in the skill's Execute guide. Official API rules → [WhatsApp templates](whatsapp-templates.md); none of them apply here.

## Never on WhatsApp Web

- No template, `format`, `paramMapping` or `gupshupAppId`; never call `gupshup_templates_*` for a Web step.
- No `attendant` number strategy: sending from the attendant's own number exists only on the official API.
- Never connect, reconnect or show a QR/pairing code through these tools. Connection is on the Clickmax screen → `clickmax-integrations`.

## Number

Every Web step (send, group action, number check, group-member condition) takes `numberStrategy`:

|`numberStrategy`|Sends from|Use when|
|-|-|-|
|`context` (default)|the number of the WhatsApp Web trigger that started the flow|the trigger is one of the WhatsApp Web events below|
|`fixed` + `channelInstanceId`|that number|any other trigger (form, tag, checkout, schedule...); without the id every run fails|

Usable number = `channel_instances_list` row with `status: 'live'` AND a connected session (`waha.status: 'WORKING'` or `evolution.connectionState: 'open'`). `live` alone does not mean connected. A draft can be built on a disconnected number (`flows_validate` only warns `senderNumberUnavailable`), but activation is refused until it reconnects; say so.

## Sending (`flows_send_whatsapp_web`)

Content, one of:

- an existing message set from `message_sets_list` (`messageSetId`; the tool has no free-text field: a new text set → `message_sets_create`; media variants, incl. audio sent as a voice note, are added on the Clickmax screen) or a poll. A message set holds up to 200 variants (each ≤ 1024 chars); each send draws one, which spreads the same message across different wordings. Variables: `{{name}}`, `{{name|fallback}}`.
- a native poll: question (≤ 255), 2–12 options (≤ 100 each), `selectableCount` (1 = single choice). No variants, no variables.

Destination:

|Destination|What it is|Pick it from|
|-|-|-|
|contact (default)|the contact walking the flow|—|
|specific contact (`leadId`)|always the same person (e.g. notify the seller); text filled with the flow contact's data|`leads_search`|
|group (`groupJid`)|one fixed group of the number|`whatsapp_web_groups_list`|
|trigger group|the group whose event started the flow; needs a group trigger|—|
|launch (`launchId`)|the launch group the contact is in; no group → `failed` output|`group_launches_list`|

A group send is ONE post to the group, not one per contact, filled with the data of the contact that started the run; the same step posts at most once per group in a throttle window. `mentionEveryone` (group only) notifies every member, a strong spam signal: use only when the user asks.

Waits and outputs (handles → [step types](step-types.md#output-handles)):

- wait for reply (`callback`), `noReplyAfter` hours → `noReply`, reply buttons (≤ 3, ≤ 20 chars, beta): contact destination only. A poll with "wait for vote" branches per option, in a group too.
- `linkClickWait` works with the contact or a group; in a group whoever clicks counts for the run.
- A specific-contact destination never waits (no reply, vote or link click): the answer would come from someone else.

Ban risk: the more contacts a send reaches, the more variants the message set needs and the slower the rhythm should be. Below the recommended variants the rhythm stays cautious. Prefer a message set with several real variants for anything beyond a few contacts, keep group posts infrequent, and never promise delivery speed.

## Other Web steps

Shapes and exits → [step types](step-types.md):

- Group action (`whatsappWebGroup`): add/remove the contact, open/close posting, send the invite link, update name/description/photo. The number must be a group admin. It sends no message itself: chain a send step after it (the invite link is in the step output).
- Number check (`whatsappWebCheckNumber`, "Validar WhatsApp"): `hasWhatsapp` / `noWhatsapp` / `unverified` (could not check: no phone, daily limit, disconnected number). Never treat `unverified` as "no WhatsApp".
- Condition `whatsappWebGroupMember`: is the contact in a group (or any launch group) now.

## Triggers

Group `whatsappWeb` in `flows_triggers_catalog`; `channelInstanceId` is required on all → [trigger events](trigger-events.md#whatsapp-web): message received (1:1), group message received, group participant joined/left, poll voted. Only these set the number for `numberStrategy: 'context'`; only the group events set the trigger group.
