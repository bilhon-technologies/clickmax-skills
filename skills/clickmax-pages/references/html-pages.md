# HTML pages (`editorVersion: html`)

An HTML page is created from an approved page design artboard or by an HTML import, and stores one document (`html` body + `css` + `embeds` + `js` + `head`/`footer`) instead of editor blocks. `mcp__plugin_clickmax_clickmax__pages_get` → `editorVersion` says which kind the page is; decide the edit path from it, never from memory.

An HTML page has no manual editor: "Edit" in Clickmax opens the design artboard it came from (with "Update page"), or the assistant when no design is linked. So every change happens either in that artboard (then `mcp__plugin_clickmax_clickmax__pages_apply_design`) or with the tools below. There is no conversion in either direction: a v3 page stays v3 and an html page stays html.

## Which tool

|Job on an `html` page|Tool|
|-|-|
|Read before any change|`mcp__plugin_clickmax_clickmax__pages_source_get` → keep `contentRevision`|
|One text, one section, one attribute, a color, new CSS rules|`mcp__plugin_clickmax_clickmax__pages_source_patch` (selectors + `appendCss`)|
|Change touching most of the page, or explicit rebuild of the document|`mcp__plugin_clickmax_clickmax__pages_source_update` (full `doc`)|
|Rebuild from a new generated artifact (recipe, manifest, validation)|authoring pipeline → `mcp__plugin_clickmax_clickmax__pages_import_html_draft` with `pageId` (page stays `html`)|
|Undo a change|`mcp__plugin_clickmax_clickmax__pages_revisions_list` → `mcp__plugin_clickmax_clickmax__pages_revisions_restore`|
|New look from a design artboard on an existing html page|`mcp__plugin_clickmax_clickmax__pages_apply_design_check` → `mcp__plugin_clickmax_clickmax__pages_apply_design` → [page design](page-design.md)|

New pages: with HTML pages on for the workspace, `mcp__plugin_clickmax_clickmax__pages_import_html_draft` with `placement` creates an `html` page by itself, and a blank `mcp__plugin_clickmax_clickmax__pages_create` (no `templateId`) does too, so a later import with its `pageId` stays `html`; the authoring pipeline does not change.

## Edit loop

`pages_source_get → patch/update with baseRevision = contentRevision → (CONTENT_REVISION_CONFLICT → get again → reapply only your change → save)`

- Every Max save keeps the previous state as an `ai` revision → a bad edit is undone by restoring it, never by re-guessing the old HTML.
- Conflict = the user (or another session) saved after your read. Never resend the old document: it would erase their work.
- Patch selectors: prefer `#id` and `[data-cx-section="<id>"]`; a selector that matches nothing or several elements saves nothing and says so. `all: true` only when every match must change.
- Patch HTML fragments follow the same contracts as the import (form, CTA, motion, Vturb, interactive components); copy native markup from `nativeBlocks` in `mcp__plugin_clickmax_clickmax__pages_generation_context_get` instead of inventing it.
- Saves change only the draft; publishing stays a separate approved step.

## Do not break

- Native blocks keep their config in classes + `data-*` attributes (checkouts `data-cm-<gateway>-*`, countdown, popup, reveal, motion). Edit text/style around them; never strip, rename or rewrite those attributes.
- Keep existing `id`s on CTAs, forms and checkouts: funnel triggers point to them.
- Checkout: native = `<div data-cx-checkout></div>` + page offer via `mcp__plugin_clickmax_clickmax__checkouts_set`, one per page. External checkout blocks are kept as they are; a new one only comes from a re-import with `externalCheckout` → [external checkout](external-checkout.md).
- `<script>` and `on*` in `html` are stripped on save. Custom code = `embeds[id]` + `<div class="cm-html-js" data-cx-embed="<id>"></div>`; page JS = `js`.
- `pages_source_update` replaces the whole document: send back every field you did not change (`embeds`, `js`, `head`, `footer`, `bodyAttributes`).
