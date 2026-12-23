# Triage quiz with grades A to E

A grade is a band of `$score`, not a field of its own. One triage = scored questions + `scoring` (the band label on each submission, optionally on a contact field) + one `qualification` rule per band applying that band's tag (what CRM filters, segments and automations read) + a result screen per band + the automation that puts the lead in the pipeline. Without that automation the quiz grades leads that never reach the sales board: it is part of the triage, not a later extra.

Draft first: per question, single-choice options with integer points; per grade `A..E` (A = top score) a closed range `min..max` that tiles every possible total with no gap (E.min = sum of each question's lowest option, A.max = sum of the highest, each `min` = the band below's `max + 1`), a tag name, and what the result screen offers (call booking, entry offer or nothing).

## Build order (each step needs ids from the previous ones)

1. Tags: `mcp__plugin_clickmax_clickmax__tags_list`, then `mcp__plugin_clickmax_clickmax__tags_create` for each missing grade tag (same prefix, e.g. "Triagem A".."Triagem E"). Keep the 5 ids.
2. Targets: pipeline + its entry stage (e.g. "Novo lead") via `mcp__plugin_clickmax_clickmax__pipelines_list` + `mcp__plugin_clickmax_clickmax__stages_list`; booking link for grades that book via `mcp__plugin_clickmax_clickmax__appointment_schedules_embed_get` → `publicUrl`; entry offer = a real checkout (see [quiz build](quiz-build.md)). Missing booking page or checkout → build the rest, leave that button out and report it as pending.
3. `mcp__plugin_clickmax_clickmax__forms_create` `{ name, kind: 'quiz' }` (no schema, stays a draft) → `mcp__plugin_clickmax_clickmax__forms_get`.
4. Steps with `mcp__plugin_clickmax_clickmax__forms_steps_upsert`, shapes in [quiz build](quiz-build.md):

|Step|Blocks|
|-|-|
|intro (the seed step, edited)|`text` + `button` `next`|
|one per question|`options` with `required: true`, each option's `score`, no `goto`|
|capture, right after the last question|the seed `capture` block (name, email, telephone): the contact must exist before the grade tags apply on submit|
|one result per grade, created before the router|`text` (title + copy) + `button` `url` → booking `publicUrl`, or `offer` for the entry offer, or nothing|
|router, `index` right after capture|5 `loading` blocks, each `displayRule.when` = `$score gte <min>` AND `$score lte <max>`, `goto` = that grade's result step|

5. `mcp__plugin_clickmax_clickmax__forms_get` again, then `mcp__plugin_clickmax_clickmax__forms_replace_schema` with its `updatedAt` as `expectedUpdatedAt` and the whole document plus:
   - `scoring`: `{ mode: 'points', grades: [{ label: 'A', min }, … { label: 'E', min }] }`; add `mapping` only when the grade should also land on a contact custom field.
   - `qualification`: per grade `{ when: [{ field: '$score', op: 'gte', value: min }, { field: '$score', op: 'lte', value: max }], applyTagIds: [<grade tag id>] }`.
   - consent asked → `settings.showLgpd: true`, `settings.lgpdRequired: true`, `settings.lgpdText`.
6. Entry automation (`clickmax-flows`): trigger `crm.lead.captured.v1` scoped by `formId` = the quiz id (scope `quizForm`) → `assignOpportunity` with the pipeline id in `opportunityId` and the entry `stageId`. It fires when the quiz captures the contact, before the grade tags exist: routing by grade (e.g. only A–C to the pipeline) = trigger `crm.tag.lead.apply.v1` on those grade tags instead.
7. Publish (`mcp__plugin_clickmax_clickmax__forms_update` `{ status: 'active' }`) and activate the automation only when the user asks; report the quiz, the 5 tags, the automation and any pending button.

## Traps

- `multiple: true` or `scale` questions break the bands (several or free points per answer); triage questions are single choice.
- `qualification` and `scoring` only change through `forms_replace_schema`; `forms_steps_upsert` cannot set them.
- A gap between bands = a lead with no grade tag and no result screen, with no error anywhere.
