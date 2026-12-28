# HTML pages (`editorVersion: html`)

Every new page is an HTML page: authored import, page design, template copy, clone or plain checkout. It stores one document (`html` body + `css` + `embeds` + `js` + `head`/`footer`) instead of the editor blocks of older `v3` pages. `mcp__plugin_clickmax_clickmax__pages_get` → `editorVersion` says which kind the page is; decide the edit path from it, never from memory.

An HTML page is edited in the new page editor ("Edit" in Clickmax), in the design artboard it came from ("Edit in the design", then `mcp__plugin_clickmax_clickmax__pages_apply_design`), or with the tools below. An existing v3 page becomes html only when the user asks to move it to the new editor: `mcp__plugin_clickmax_clickmax__pages_convert_to_html` with `dryRun: true`, tell the `warnings`, then without `dryRun` after they confirm (same id, URL and funnel; the live page changes on the next publish). html never goes back to v3.

## Which tool

|Job on an `html` page|Tool|
|-|-|
|Read before any change|`mcp__plugin_clickmax_clickmax__pages_source_get` → keep `contentRevision`|
|One text, one section, one attribute, a color, new CSS rules|`mcp__plugin_clickmax_clickmax__pages_source_patch` (selectors + `appendCss`)|
|Change touching most of the page, or explicit rebuild of the document|`mcp__plugin_clickmax_clickmax__pages_source_update` (full `doc`)|
|Rebuild from a new generated artifact (recipe, manifest, validation)|authoring pipeline → `mcp__plugin_clickmax_clickmax__pages_import_html_draft` with `pageId` (page stays `html`)|
|Undo a change|`mcp__plugin_clickmax_clickmax__pages_revisions_list` → `mcp__plugin_clickmax_clickmax__pages_revisions_restore`|
|Address the comments people pinned in the page editor|`mcp__plugin_clickmax_clickmax__pages_comments_list` → `mcp__plugin_clickmax_clickmax__pages_source_patch` per comment → `mcp__plugin_clickmax_clickmax__pages_comments_answer`|
|New look from a design artboard on an existing html page|`mcp__plugin_clickmax_clickmax__pages_apply_design_check` → `mcp__plugin_clickmax_clickmax__pages_apply_design` → [page design](page-design.md)|

Copying a v3 page or template (`mcp__plugin_clickmax_clickmax__pages_create` with `templateId`, `mcp__plugin_clickmax_clickmax__pages_clone`) converts the copy to html; the source stays v3. `PAGE_CONVERSION_BUSY` → retry once after a minute; `PAGE_CONVERSION_TIMEOUT` | `PAGE_CONVERSION_FAILED` | `PAGE_CONTENT_NOT_CONVERTIBLE` → never retry: another source, or author the page. Nothing was created.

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

## "Put a countdown/checkout/form here"

The user asks for a component at a spot of an `html` page (editor or chat): `pages_source_get` → copy the block from `nativeBlocks` (`pages_generation_context_get`) → `pages_source_patch` inserting it before/after the element they pointed at → say which field still needs filling in the editor panel (Properties tab, opens when the block is selected).

- Countdown, FAQ, popup (+ its open button), progress bar, WhatsApp button, video pop-up, audio, lead form and extra fields: markup from `nativeBlocks` / [components](components.md); fill what you know (end date, number, link), leave the rest for the panel.
- Native checkout: `<div data-cx-checkout></div>` + `mcp__plugin_clickmax_clickmax__checkouts_set` for the offer; one per page.
- External checkout (Whop, Hotmart, Ticto, Stripe, Pagar.me, PagBank, InfinitePay, Appmax): with the choice known, re-import with `externalCheckout` → [external checkout](external-checkout.md); otherwise insert `<div class="cm-<gateway>-checkout" data-cm-<gateway>-block-id="<10 random [a-z0-9]>"></div>` and tell the user to pick account and offer in the panel. Until then publishing turns the block off (fail-closed), never sells wrong.
- Styling afterwards ("make it pretty"): change CSS around the block and its children; never the classes or `data-*` attributes it ships with.
