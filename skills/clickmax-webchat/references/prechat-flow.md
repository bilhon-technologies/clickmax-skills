# Webchat pre-chat flow: exact step shapes and branching

Source of truth = `preChatFlow` accepted by `mcp__plugin_clickmax_clickmax__webchat_channels_update` /
`mcp__plugin_clickmax_clickmax__webchat_channels_create` (`WebChatPreChatFlowSchema` in the platform models). Guessing a
field is what makes the update reject; use these shapes verbatim.

## Document

```json
{ "enabled": true, "steps": [ ...Step ] }
```

- `enabled: false`, `steps: []` or `preChatFlow: null` → the widget opens straight into live chat.
- Max 40 steps. Array order is the DEFAULT path: a step without `next` falls through to the next
  step in the array. `next` overrides that with another step `id`, `"handoff"` (human takes over)
  or `"end"` (closes the conversation).
- Every `id` is unique, 1–64 chars. Use readable ids (`s_welcome`, `q_goal`, `h_sales`).

## Steps (discriminated by `type`)

- `message` — bot bubble. `{ id, type: "message", text, next?, waitNotes?, waitMs? }` (`text` 1–2000
  chars). `waitNotes` (≤5, ≤120 chars) rotate under the typing dots for `waitMs` (500–10000) first.
- `capture` — collects data; each answer is saved on the CRM lead as soon as the step is sent.
  `{ id, type: "capture", text?, fields: [{ key, type?, label?, placeholder?, required, requireFullName?, mask?, field? }], next? }`
  — 1 to 6 fields, `required` mandatory. `key` = any id unique in the step (`name`/`email`/`phone`
  without `type` = legacy fields of that type). `type`: `name` | `email` | `phone` | `text` |
  `number`; name/email/phone always identify the contact. `mask` (text/number) like
  `(XX) XXXXX-XXXX` (`X`/`9`/`#` digit, `A` letter, `*` either). `field` = lead field to fill (native
  key or `cf.<customFieldId>`). `requireFullName` (name) demands first + last name. Put it BEFORE
  the qualifying questions; one field per step = diagnostic format.
- `question` (clickable options, default) — `{ id, type: "question", text, options: [{ id, label, next?, points? }], answerField?, display?, placeholder? }`
  — 1 to 40 options, `label` ≤120 chars. `display`: `"buttons"` | `"select"` (modal list, search
  from 13; the editor's default for new questions); `"buttons"` or absent = buttons stacked in the chat. `points` (integer) add to the visitor score. Each option branches by its own `next`; an option
  without `next` falls through to the next step in the array. No `next` on the step itself.
- `question` (free text) — `{ id, type: "question", text, answerMode: "text", options: [], next?, answerField?, placeholder?, validation? }`
  — the visitor types; single exit through `next`. `validation`: `"none"` | `"full_name"` |
  `"phone"` | `"email"`.
- `answerField` (either question mode) maps the answer to a lead field: a native key (`name`,
  `email`, `telephone`, `city`, …) or `cf.<customFieldId>` for a custom field. Omit when in doubt.
- `condition` — IF over the last choice or a captured field.
  `{ id, type: "condition", variable: "choice" | "name" | "email" | "phone" | "score" | "grade", op: "contains" | "equals" | "exists" | "gte" | "lte" | "in", value?, next?, elseNext? }`
  — `value` unused with `exists`; `next` = true branch, `elseNext` = false branch. `gte`/`lte` with
  `score`; `equals` with `grade`; `in` takes a comma list (`"A,B,C"`), one condition per route.
- `ai` — free-text answer classified into branches by the model.
  `{ id, type: "ai", text, instruction?, branches: [{ id, label, description?, next? }], fallbackNext? }`
  — 1 to 8 branches; `label`/`description` are what the model matches on; `fallbackNext` when
  nothing matches. Prefer a clickable `question` when the options are few and known.
- `handoff` — terminal; sends the conversation to a human in LiveChat.
  `{ id, type: "handoff", text?, assignTo? }` — `assignTo` is an attendant user id; omit it so the
  conversation lands in the open queue.
- `end` — terminal; closes the conversation. `{ id, type: "end", text?, cta?: { label, url }, doneNote?, redirectUrl? }`
  — `cta` button + `doneNote` (✓ line) at the end; `redirectUrl` navigates after `text`. URLs
  `http(s)` only, never personal data in them.

Ad pixel on a step: every type except `condition` takes `pixelEvent` (`viewContent` | `contact` |
`schedule` | `submitApplication` | `completeRegistration` | `initiateCheckout` | `startTrial` |
`subscribe`) OR `customPixelEvent` (free name, letters/digits/`_`, ≤40, Meta only), fired when the
visitor reaches the step. `pixelValue?: { amountCents?, currency?, rules?: [{ when: [{ variable, op,
value? }], amountCents }] }` = the value it carries: cents, first rule whose `when` all match, else
the default `amountCents`; `variable`/`op` as in `condition`; no `currency` = BRL; no effect without
an event. Value per profile = `variable: "grade"`, `op: "equals"`, on a step AFTER the scored
questions. Editing a flow → resend these fields as read, or the step stops firing.

Texts accept `{{first_name}}`, `{{name}}`, `{{email}}`, `{{phone}}`, `{{score}}`, `{{grade}}`,
`{{answer.<stepId>}}`; an empty variable is removed.

Flow-level `restartOnReturn?` (default `true`): a returning visitor answers the flow again instead
of seeing the old conversation; never while a human attendant is in it.

Flow-level `scoring?: { field?, grades?: [{ label, min }], mode?, matrix? }` (≤10 grades): grade =
highest `min` reached by the score; `field` (native key or `cf.<uuid>`) receives the grade (or
score) when the flow ends. `mode: "matrix"` + `matrix: { rowStepId, colStepId, cells: [{ row, col,
grade }], fallback? }` takes the grade from the cell of the two chosen option ids (two option
questions) instead (optional third question: `layerStepId` + `layer` = its option id in EVERY cell) — use it when the grade is not a sum (e.g. revenue × role); `min` is ignored,
`grades` only list the labels; missing cell/answer = `fallback`.
Grade labels are free text (`"A"`, `"Hot"`, `"90"`). When the flow ends the session stores `score`
and `result` (shown in the channel's submissions); the lead only gets them through `field`. The
chatbot never touches opportunities: a Flows automation copies the lead field if needed.

## Canonical flow (sales qualification)

```json
{
  "enabled": true,
  "steps": [
    { "id": "s_welcome", "type": "message", "text": "Oi! Posso te ajudar a encontrar o plano certo." },
    {
      "id": "s_capture",
      "type": "capture",
      "text": "Antes, me diz seu nome e e-mail:",
      "fields": [
        { "key": "name", "required": true },
        { "key": "email", "required": true },
        { "key": "phone", "required": false }
      ]
    },
    {
      "id": "q_size",
      "type": "question",
      "text": "Quantas pessoas tem no seu time?",
      "options": [
        { "id": "o_solo", "label": "Só eu", "next": "e_selfserve" },
        { "id": "o_small", "label": "2 a 10", "next": "q_goal" },
        { "id": "o_big", "label": "Mais de 10", "next": "h_sales" }
      ]
    },
    {
      "id": "q_goal",
      "type": "question",
      "text": "O que você quer resolver primeiro?",
      "options": [
        { "id": "o_leads", "label": "Gerar leads", "next": "h_sales" },
        { "id": "o_support", "label": "Atender clientes", "next": "h_support" }
      ]
    },
    { "id": "h_sales", "type": "handoff", "text": "Perfeito, vou te passar pra um especialista." },
    { "id": "h_support", "type": "handoff", "text": "Vou chamar alguém do atendimento." },
    {
      "id": "e_selfserve",
      "type": "end",
      "text": "Você consegue começar sozinho pelo plano gratuito. Qualquer dúvida, é só chamar!"
    }
  ]
}
```

Checklist before sending: every `next` points to an existing `id`, `"handoff"` or `"end"`; no path
falls off the end of the array without a terminal; `capture` comes before the questions; each
clickable `question` has ≥1 option.

## Diagnostic format (appearance, only when asked)

`mode: "fullscreen"` + `inlineAnswers: { enabled: true }` (answer right below the last question).
Optional: `logoUrl`, `fontFamily` (`inter` | `system` | `serif`), `backgroundColor`/`headerColor`
(`#rrggbb`), `consent.mode: "notice"` (text only, no checkbox), `offerBanner: { enabled, title?,
highlight?, subtitle?, priceFrom?, priceTo?, note?, countdown?: { enabled, weekday 0–6, time "HH:MM" } }`
(countdown in Brasília time, renews weekly).

Hosted chat page (`/chat/<slug>` or custom domain), only when asked: `ogTitle` (browser tab + share
card; empty = attendant/channel name), `ogDescription`, `ogImageUrl` (1.91:1), `faviconUrl` (tab icon).
