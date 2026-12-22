---
name: clickmax-studio
description: Use when the user wants to plan, write, review, approve, produce, schedule or measure content in the Cx Studio pauta or Produção — editorial lines, ideas, scripts/posts, the video or images, or the monthly results of a brand — or to make a video, image or carousel now in the Cx Studio editor.
---

## When this applies

Use this skill for the Cx Studio pauta: the production board that takes a content idea to a published post, per brand (the client) and editorial line.

Not this skill:

- the brand voice itself (tone, words, samples) -> `brand_get` / `brand_save_draft`
- a social post that is not born from a script -> `clickmax-social`
- one video, image or carousel made now, outside the pauta -> the editor in the panel (Execute guide, "Video now" / "Image or carousel now"); always standalone, never through a line

## Key assumptions

- MODE per workspace: `mcp__plugin_clickmax_clickmax__studio_production_mode` → `legacy` (pauta: inbox + scripts, `studio_ideas_*` / `studio_scripts_*`) | `production` (Produção: one board of POSTS by stage, `studio_production_*`). Call it first; with `production`, `studio_production_*` are the source of truth (`studio_scripts_*` still work but hide posts without a line; `studio_ideas_*` = Ideia posts without a line, same ids). Switching mode = app-only (admin toggle + "Gerenciar").
- PRODUÇÃO stages: `idea` → `briefing` → `copywriting` → `visual` → `finishing` → `ready` (Pronto para agendar) → `scheduled` → `published` → `archived` (discarded, or live > 30 days; `publishedAt` kept). Move = forward only, up to `ready`, checked per stage: briefing needs a line | copywriting needs `postType` + `brief.goal` + `brief.message` + `networks` + `brief.references` | visual = approved copy | finishing = approved visual | ready = caption + final media + `plannedFor`. 409 lists `missing` (also on `studio_production_get`). `scheduled`/`published`/`archived` = system (Social status, reconciled every 10 min); `to: archived` = discard. Back = `studio_production_review` `changes`, never a move.
- PRODUÇÃO approvals = badge in the stage: `copyReview` (copywriting) / `visualReview` (visual) = `pending` | `changes`. Copy approved → Visual on its own; visual approved + media + date → `ready` on its own. Editing the copy after approval → back to `copywriting`, both approvals cleared. Line gates and agents work as below. Idea posts may have no line (`studioProjectId` null; `source.suggestedProjectId` = triage/ideas-agent suggestion); text step label = "Roteiro" for reel, "Legenda" for image/carousel (`postType`).
- BRAND = the client. LINE (editorial line, `studio_lines_*`) belongs to one brand and sets who speaks, instructions, the single deliverable (`outputType`: reel | carousel | image), video defaults, the weekly `cadence` slots, the review `gates` (both also `agent`), `automation` (what runs alone) and the social `accounts`. Every script lives in one line.
- LINE `defaults.voice` = fixed narration voice of every video of the line: `clickmax` (AI voice catalog or a voice the workspace trained) or `elevenlabs` (`connectorId` of the ElevenLabs key in Studio connectors + `voice_id`). Absent = the agent picks per video.
- LINE `automation` (all off by default; runs every 10 min): `autoPlan` → content plan stage: the ideas agent (`ideaAgentId`, empty = Clickmax AI) proposes ideas with `ideaPrompt` from the line RSS/Atom sources (`studio_lines_feeds_*`, ≤ 10 per line; adding needs "Gerenciar") and the published results, up to `maxOpenIdeas` (default 10) open ideas = line inbox + plan ideas without text, at most every 6 h; `gates.ideaReview` `approval` (default) → ideas wait in the inbox with the line suggested (`sourceKind: agent`, `authorAgentName`, `hook`), `auto` → straight to the plan | `autoProduce` → keeps `minBuffer` (default 5) videos in `production`+`produced` by sending the approved scripts an agent ranks by past performance | `evaluate` → weak topic back to `writing` with the reason | `producer` `person` (+`producerUserId`) or `machines` (rotation between online `studio_lines_machines`) | `autoSchedule` → each rendered video in the next free cadence slot | `reviewNotify` approver/people/none. `visualReview: agent` → agent approves, asks video changes (≤ `reviewMaxRounds`, default 2) or redoes copy, else hands to a person. History marks these `auto`.
- LINE stage owners = the workspace AI agents (`studio_lines_agents`; BYOK, no Clickmax credits; a paused agent or one without a working key fails its first call and the script goes to a person with the reason in the history): `copyAgentId` writes (`studio_scripts_write`) and rewrites rejected copy | `copyReview: agent` + `copyReviewAgentId` + `copyReviewPrompt` → approves or rejects with scene notes; rejected → copy agent rewrites and it is reviewed again, ≤ `copyReviewMaxRounds` (default 2) rejections, then a person reviews (no copy agent → back to the writer in `changes`) | `evaluateAgentId` + `evaluatePrompt` picks/screens for production | `reviewAgentId` does the final review (empty = Clickmax AI). Agent paused/without key → reviews go to a person, and `studio_scripts_write` fails with 422 until the agent is fixed or removed from the line; the production pick falls back to pauta order without screening. Taking a script or video away from an agent ("Revisar eu mesmo") and handing it back are app-only, not MCP tools.
- INBOX idea (`studio_ideas_*`) = no line and no date yet. Promoting it creates a script.
- SCRIPT status: `idea` -> `writing` -> `review` ⇄ `changes` -> `approved` -> `production` -> `produced` -> `scheduled` -> `published`; `discarded`. `published` comes from the social post. Board stages inside `produced`: Revisão final (no `videoApprovedAt`) -> Aprovado (approved, no `videoDriveFileId` yet) -> Renderizado.
- Content is versioned. Editing a script in `review` / `approved` sends it back to `writing`. From `production` on the copy is locked. Every edit needs the `revision` read last (409 = someone saved first: read again).
- Gates per line: `copyReview` / `visualReview` = `approval` (someone with "Gerenciar" approves), `auto` (moves on alone) or `agent` (an AI agent reviews). Approving, asking for changes, approving the video and redo need "Gerenciar" on Pauta do Studio (403 otherwise).
- Final review plays the video in the public-link player (`previewShareId`), WITHOUT rendering. The MP4 is rendered only after `studio_scripts_video_approve`, by the Cx Studio DESKTOP app of the person in `assignedUserId`, only while it is open. The agent queues it; it cannot render. Scheduling needs the MP4 (`videoDriveFileId`).
- AI tools (`studio_scripts_plan`, `studio_scripts_write`, `studio_scripts_hooks`, `studio_ideas_suggest`) spend workspace AI credits on every call, except `studio_scripts_write` on a line with `copyAgentId`: then the line's AI agent writes with the account's own provider key.
- Metrics = the social post readings at 24h and 7d, summed across networks.

## Thought process

1. Pauta/Produção only (never for "Video now"): read before writing: `mcp__plugin_clickmax_clickmax__studio_lines_list` for line ids (and the brand of each). No line yet -> create one with the user (brand, name, deliverable).
2. Plan proposes, the person picks: `mcp__plugin_clickmax_clickmax__studio_scripts_plan` saves nothing; show the ideas, then create only the chosen ones.
3. Approvals are the person's call: never approve copy or video on your own judgment; ask, and only then transition/approve.
4. Prefer reversible: discard (`studio_scripts_transition` to `discarded`, `studio_ideas_update` `status: discarded`) or archive a line over deleting.

## Execute guide

- Video now = every "cria/faz um vídeo" (2D, avatar, from a Raio-X, with her voice), standalone. NEVER ask for, create or use a line, script or post (`studio_lines_*`, `studio_scripts_*`, `studio_production_*`, `studio_method_narration_create`, `studio_method_avatar_render`): those are only for a planned calendar the user explicitly asks for. No `panel_open` (MCP clients) -> say the person creates it in Cx Studio.
- Video now, prerequisites: check, and open a screen only for what is missing, one step at a time; wait for its `<studio_screen_event>`:
  - her own voice → `mcp__plugin_clickmax_clickmax__speech_voices_list`; no cloned voice → `voices` `abrir=clonar` → `voice.created` (voiceId)
  - Raio-X of a reference video → `xray` `drive=<Drive fileId>` or `ref=<referenceId>` → `xray.created` (referenceId). Instagram post/reel not in the Drive: its `video_url` (external tools post fetch, or a stored result) → `mcp__plugin_clickmax_clickmax__drive_videos_import` `{ url, name: "reel-<post code>" }` → `fileId`; other sites: the user uploads it
  - avatar → `mcp__plugin_clickmax_clickmax__studio_method_heygen_account_get`; not connected → `studioconnectors` `abrir=heygen` → `connector.connected`; then `mcp__plugin_clickmax_clickmax__studio_method_avatars_list`; none `ready` → `avatars` `abrir=treinar` → `avatar.created`
- Video now, create: `panel_open` kind `video`:
  - exact narration → `texto` = the text (you write it or extract it; ≤ 2000 chars) | `fala` = referenceId whose transcript is the text (long speech); + `voz` = voiceId (omit = workspace default) | `avatar` = avatarId | `raiox` = referenceId (shapes only the scenes) | `marca` = brand id. The formula collection opens and the user picks the formula and 2D template.
  - free brief → `pedido` = subject, format, duration, narration, captions, music, CTA (≤ 2000 chars) (+ `voz`/`avatar`/`marca`).
  - then: change it (editing style, Raio-X style, join avatar + 2D) → `panel_open` `video` with `video=<id>` (from `screen` or `video.created`) + `pedido` = the instruction to the Studio agent.
  - The editor opens next to the chat and the Studio agent produces on the person's instance (computer or cloud machine; none = the panel asks to connect). Never say the video is done: render and export are in the editor (`video.rendered`).
- Image or carousel now ("cria um carrossel", "criativos de Natal", a post/story, no line asked for): same `panel_open` kind `video`; `params.pedido` names the piece ("Carrossel de 6 slides 4:5", "Post", "Story") + the text of each slide + the CTA, never duration or video words, not even negated ("sem vídeo, sem narração", "no video"): they make it a video; `params.marca` = the brand id. The Studio agent makes the pages with AI images in the editor. Never answer with only a line, ideas or a script: the pauta is for a planned calendar the user asked for.

- Studio screens next to the chat (Max only; `panel_open`, view kinds take `params`): `voices` `abrir=clonar|desenhar` (clone / design voice modal) | `avatars` `abrir=treinar|heygen` (train, or import from HeyGen; no HeyGen account → connectors open) | `xray` `ref=<referenceId>` opens one, `drive=<Drive fileId>` makes a Raio-X of that video (mp4/mov/webm ≤ 300 MB, 3 s–5 min) and opens it, `abrir=upload` | `studioconnectors` `abrir=heygen|elevenlabs` | `script` id = `scriptId` | `production` `linhas`, `post`. The modal opens once per `panel_open`; the user does the consent/recording, never claim it is done. What the user creates there comes back as a `<studio_screen_event>` message with the id (voiceId, avatarId, referenceId, provider, videoId, render file): use it, do not ask for it. `studio_method_*` = Cx Studio method tools (Raio-X references, narration, avatars, recordings, edit templates, scenes, pronunciation, learnings).

- Monthly pauta: `mcp__plugin_clickmax_clickmax__studio_scripts_plan` (`studioProjectId`, `count`, `mix` of kinds, `from`/`to`, `notes`, `usePerformance`) -> show title, kind, date and `why` -> `mcp__plugin_clickmax_clickmax__studio_scripts_create_bulk` with the picked ones, each with its `idea`.
- Capture an idea: `mcp__plugin_clickmax_clickmax__studio_ideas_create`. Triage the inbox: `mcp__plugin_clickmax_clickmax__studio_ideas_suggest` -> read `suggestedProjectId` / `suggestedDiscard` -> confirm -> `mcp__plugin_clickmax_clickmax__studio_ideas_promote` (line, date, kind per idea) or discard.
- Write: `mcp__plugin_clickmax_clickmax__studio_scripts_write` (AI, in the brand voice) or write it yourself and save with `mcp__plugin_clickmax_clickmax__studio_scripts_update` (`aiAuthored: true`). Better opening: `mcp__plugin_clickmax_clickmax__studio_scripts_hooks`, then update the first scene. Before saving/review: `mcp__plugin_clickmax_clickmax__studio_scripts_check` (no AI credits; pass `content` to check a draft) -> fix until no `error`, cut `warning`s.
- Copy review: `mcp__plugin_clickmax_clickmax__studio_scripts_transition` `to: review` (+ reviewer from `workspace_members_list`). Changes: `mcp__plugin_clickmax_clickmax__studio_scripts_comments_add` first, then `to: changes`. The same correction keeps coming back in the line → offer to make it a line rule: `mcp__plugin_clickmax_clickmax__studio_lines_rules_add` (`kind` `avoid` | `require`, `scriptId`, `commentId`), after the user confirms the exact text. Approve after the user says yes: `to: approved` (+ who produces).
- Video: `mcp__plugin_clickmax_clickmax__studio_scripts_produce` (`assignedUserId` or `machines: true`, `options`) -> later `mcp__plugin_clickmax_clickmax__studio_scripts_list` (`productionState`: `queued` + `queuePosition` | `rendering`; jump the queue: `mcp__plugin_clickmax_clickmax__studio_scripts_queue_bump`) -> `produced` -> `/public-videos/<previewShareId>` on the API gateway for the person to watch (`mcp__plugin_clickmax_clickmax__studio_scripts_video_url` only after the render) -> `mcp__plugin_clickmax_clickmax__studio_scripts_video_approve`, or `mcp__plugin_clickmax_clickmax__studio_scripts_video_request_changes` (video only) / `mcp__plugin_clickmax_clickmax__studio_scripts_redo` (copy and video); instruction optional on both.
- Schedule: `mcp__plugin_clickmax_clickmax__studio_lines_next_slot` -> `mcp__plugin_clickmax_clickmax__social_posts_create` (draft, the script video = Drive file `videoDriveFileId`, the script caption, the line accounts) -> confirm -> `mcp__plugin_clickmax_clickmax__social_posts_schedule` -> `mcp__plugin_clickmax_clickmax__studio_scripts_link_social_post`.
- Produção (`mode = production`): board = `mcp__plugin_clickmax_clickmax__studio_production_board` (`stage`, `limit`/`offset`, `total`; filters `studioProjectIds`, `noLine`, `approval`, `search`; posts in `posts`) | new post = `mcp__plugin_clickmax_clickmax__studio_production_create` (title, optional line, `sourceUrl`/`notes`) | briefing, date, copy = `mcp__plugin_clickmax_clickmax__studio_production_update` (`revision` from `studio_production_get`) | advance = `mcp__plugin_clickmax_clickmax__studio_production_move` | copy `request`/`approve`/`changes` (+`note`), visual `approve`/`changes` = `mcp__plugin_clickmax_clickmax__studio_production_review`. Writing with AI = `studio_scripts_write` (post needs a line). Scheduling a Produção post = app-only ("Agendar" in Pronto para agendar: one Social post from the approved content); the line's `autoSchedule` does it alone.
- Results: `mcp__plugin_clickmax_clickmax__studio_scripts_report` (`brandId`, `month`, optional line). Recreate a hit (`performance.tier` = `outlier`): `mcp__plugin_clickmax_clickmax__studio_scripts_create_similar` then write it.

## Report

- Name scripts by title, with line, planned date and status.
- After planning: one line per idea (date, kind, title, why).
- Results: planned / approved / scheduled / published, `tiers` (outlier/average/flop/smallBase), reach and saves; ranking is by `performance.tier` (CSS = comments+shares+saves vs the account × network 180-day average; `tier` null = account under 30 measured posts), `vsAverage` = reach vs the brand month average.

## Warnings

- `studio_lines_update` replaces `defaults`, `cadence`, `gates`, `rules`, `automation` and `accounts` as a whole: send the full value. `automation` or `visualReview: agent` → needs approve permission and makes the line approve/schedule alone: confirm with the user.
- Cadence advice: `mcp__plugin_clickmax_clickmax__studio_lines_recommended_slots` (best weekday × time of the line, empty = too few published posts). Carousel/image scripts: images only exist after copy approval + `mcp__plugin_clickmax_clickmax__studio_scripts_produce` (the producer's Studio makes them), then `mcp__plugin_clickmax_clickmax__studio_scripts_images_list` instead of the video link; say so instead of promising images. Templates a flow can fill per contact: `mcp__plugin_clickmax_clickmax__studio_templates_list`.
- Line `rules` = guard rail (`avoid`, `require`). `studio_scripts_get` → `guardRail.violations` (term + scene, `beatIndex` null = caption): fix before review; with a violation an `auto` copy gate does not approve. `studio_lines_rules_add` adds one rule with its origin (script + comment) and keeps the rest; `studio_lines_update` keeps origins only of rules still in the list.
- A video in `production` only moves when the assigned person opens the Cx Studio app.
- Scheduling puts content on a PUBLIC profile: confirm caption, video, accounts and time first.

## Anti-patterns

- Creating every idea from `studio_scripts_plan` without the person choosing.
- Approving copy or video without an explicit yes.
- Asking for changes without a comment saying what to change.
- Promising the video is ready right after `studio_scripts_produce`.

---

Clickmax skill revision: `ec35e4c912c1`
