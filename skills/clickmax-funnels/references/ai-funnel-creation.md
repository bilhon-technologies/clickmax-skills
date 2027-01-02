# AI funnel creation

Use this workflow in any MCP client when the user wants the assistant to research, design, and assemble a complete funnel with connected pages.

Choose the authoring path once. New page-based model + Max studio → workflow below, even when Max Maker is available. Explicit Max App or no studio with Max Maker → [one site](pages-and-checkout.md#max-maker-site-pages). Otherwise author through `clickmax-pages`. Apply discovery, phase limits and final checks to every path.

## Max studio workflow

1. Model + niche without conversion objective → ask once and wait before writing. Reuse stated goals. Follow the actual [model map](templates-and-starters.md), including guide variants, before choosing tools. Blueprint-only stops before mutation. Build requests authorize real unpublished drafts within the requested scope.
2. Resolve the project and products. Within the authorized phase, for each sale (ticket and main offer separately), inspect `clickmax-products` and `clickmax-offers`. Reuse verified matches. When authorized and required facts are supplied, create the missing product with its main offer once or a missing offer on the existing product. No guessed terms. Missing data → continue the drafts, retain the native checkout marker, report that the checkout cannot charge, ask for missing facts. After answers bind with `mcp__plugin_clickmax_clickmax__checkouts_set` and verify with `mcp__plugin_clickmax_clickmax__checkouts_get`. No test charges.
3. One empty draft with `mcp__plugin_clickmax_clickmax__funnels_create` and the real objective. Call `funnel_draft_sync` with that funnelId and plan.steps in visitor order, one stable key per page and a niche-specific note explaining its job and exit. This owns nodes, notes, traffic, connections and validation. Never also scaffold a sequence. Use `salesSplit` for two parallel sales pages. Specialized graphs (quiz, schedule, conditional, external checkout) use their dedicated tools and the manual path below.
4. Set pauseAfterFirst only for an explicit structure + first-page review. Build the full graph and **save and link the first page** before waiting. No later artboards, offers or pages outside the agreed phase. Track both approvals separately. On approval of both, call the same tool with funnelId and approvedStructureAndFirstPage=true, then finish every remaining key without another prompt. A preview-only request never authorizes saving.
5. Use the studio page contract (page design reference) through `clickmax-pages`. Use each returned page type and include primaryCtaId (when present) in the writer brief. For each allowed key author one matching artboard, check, then `page_design_approve` with placement.projectId, placement.funnelId and pages[].funnelStep = key. Reuse the chosen style. Include the real offerId when known. After the first failed image request leave slots empty and keep building. Process per-page errors, then follow progress.next through the final thank-you, even without an offer.
6. Resume by funnelId alone. A saved page with a failed link needs sync, never recreation. An unknown creation outcome → verify the exact saved draft via the studio links and page reads before `recover` with key and pageId. The tool verifies publication status, membership, creation time, path and the conversion revision. If ambiguous, stop that step and report it. An explicit path conflict means nothing was created. Correct that path before retrying. On switching to Code Mode reread the graph there before writing. Never infer approval, delete or replace pages to recover.

## Verification for every path

- After any error or stale version, read the existing funnel and pages before writing. Compare actual IDs, page types, notes and exits to the plan. Use fresh expectedUpdatedAt, serialize mutations, retry only missing work. Unknown funnel creation → search this project and confirm identity first. Duplicates or conflicting edges → report, ask before destructive cleanup, reread after deletion. Failed deletion is unresolved.
- Verify each saved page by ID and the exact node.pageId in `mcp__plugin_clickmax_clickmax__funnels_get`. Check `mcp__plugin_clickmax_clickmax__funnels_structure_get` from traffic through every branch and `mcp__plugin_clickmax_clickmax__funnels_validate`. A disconnected upsell, duplicate, missing page, wrong exit or missing checkout offer still matters with valid=true. Linked annotation notes need no traffic. Inspect CTA/form bindings and distinguish unused optional triggers from required exits.
- Report saved and linked drafts, pending approvals and missing facts separately. No invented price, guarantee, video, event, delivery or email. Do not claim conversion, payment or delivery tests without evidence. Never publish from a build approval.

## Discovery modes

Load `clickmax-pages` and follow its **content discovery** reference before authoring. Guided discovery is the default for missing content; default design only delegates visual decisions. Explicit automatic creation or skip-discovery bypasses optional questions, never the need to distinguish facts from assumptions.

Use the client's structured input when available, otherwise ask in normal conversation and wait. Ask only missing facts (especially proof, mentors/assets and real delivery links); reuse every answer across the funnel. No questionnaire UI is required.

Both modes produce one internal brief:

`objective | audience | offer | positioning hypothesis | page sequence | CTA path | visual preset | narrative | motion | verified proof/assets | selected omissions | explicitly requested fictional draft samples | assumptions | factual gaps`

An existing request to create the funnel authorizes continuing draft assembly after discovery; do not request approval again. A blueprint-only request ends at the blueprint. Publishing remains separate.

## Safe inference

Infer reversible creative choices from verified context. Missing proof, fictional sample labels and unavailable delivery destinations follow `clickmax-pages` content discovery. Explicitly requested fictional samples are draft-only and must be replaced/removed before publication. Skipping discovery never authorizes invented testimonials, customers, metrics, certifications, dates, scarcity, guarantees, awards, press mentions or outcome claims.

A positioning hypothesis is copy, not evidence. Avoid turning it into a guaranteed or historical result.

## One design for the whole funnel

The design is chosen **once, before the first page**, and reused consistently on every page after it. This is the funnel-scoped half of the rule; how to choose and apply a design is in `clickmax-pages`.

- Resolve one base through `clickmax-pages` and record its resource name plus chosen palette/variants in the brief. Record a catalog id only when an actual catalog design was selected; never invent an id for a bundled default.
- Vary section composition by page purpose; never redesign the visual system per page.
- Reuse shared typography, palette, spacing and component rules; adapt layout to sales, checkout and thank-you purposes using the matching page-authoring base.
- The server inherits brand tokens through the funnel, but it does **not** control layout. Shared tokens alone do not establish a coherent layout; preserve the same component language while varying composition.
- The motion level chosen in discovery (`subtle | balanced | expressive`) applies funnel-wide: expressive means at most 1-2 focal moments per viewport, not motion on every block.

## Page authoring inside a funnel

Outside the studio and Max Maker, follow the pipeline in `clickmax-pages` for every page. Two things are specific to building inside a funnel:

- A **new** page carries the funnel: `placement.projectId` + `funnelId`, plus a unique name and path and the node's page type. That is what makes it inherit the funnel's brand tokens.
- A **re-import** that must keep the funnel style uses `pageId` + `funnelId` — never a `placement` used only to carry the funnel, because its name, type, and path would be silently ignored.
- Choose the recipe from the **node's** page type: a `checkout` node requires the `checkout` recipe, with the `<div data-cx-checkout></div>` marker and `offerId` ([checkout page](pages-and-checkout.md#checkout-page)). Never a page template for one step of an authored funnel.
- Automatic creation always ends in an unpublished draft, page by page and funnel-wide.

## Assemble without funnel_draft_sync

1. Resolve the real project, product, offer, and usable assets; never guess ids.
2. Build one blueprint: funnel family, ordered pages, node types, exits, offer/form contracts, the chosen design, and assumptions.
3. Respect any explicit phase gate. Continue the requested draft after discovery; ask for assembly only if the user requested a blueprint without creation.
4. Call `mcp__plugin_clickmax_clickmax__funnels_create` exactly once; exact match only → `mcp__plugin_clickmax_clickmax__funnels_sequences_create`, custom graph or linked notes → `mcp__plugin_clickmax_clickmax__funnels_nodes_create`, with userHelpMessage on each step, never both for the same skeleton. Include one traffic source and route it to entry.
5. Max Maker available → build every planned page as a route of the funnel's Max App ([Max Maker site pages](pages-and-checkout.md#max-maker-site-pages)); link each route's draft page (`routePages` from `design_checkpoint`) to its node with `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`; publishing the site later turns them live. Otherwise author each page through the `clickmax-pages` pipeline, ending in `mcp__plugin_clickmax_clickmax__pages_import_html_draft` with the funnel target described above.
6. Attach every returned page with `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`; route page triggers with `mcp__plugin_clickmax_clickmax__funnels_triggers_connect` and other node families with their dedicated connection tool.
7. Call `mcp__plugin_clickmax_clickmax__funnels_structure_get`, verify every intended edge, then `mcp__plugin_clickmax_clickmax__funnels_validate`. Repair the existing funnel/page in place; never restart by creating duplicates.
8. Report draft ids/paths, mode, assumptions, factual placeholders, visual/motion choices, and validation gaps. Publish only after separate explicit consent and a fresh validation pass.
