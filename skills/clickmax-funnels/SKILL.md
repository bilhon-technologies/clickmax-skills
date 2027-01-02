---
name: clickmax-funnels
description: Use when the user wants to create, inspect, change, publish, deactivate, delete, or analyze a Clickmax funnel graph.
---

## When this applies

Use this skill when the user wants to operate a Clickmax funnel: inventory it, create/edit graph nodes, connect triggers/pages, validate, publish, deactivate, delete, or inspect analytics.

Not this skill:

- Funnel step backed by an EXTERNAL page (URL hosted outside Clickmax, e.g. the user's own site/domain) -> STAY here: compose the granular tools (see the external-page common flow below). Never use `pages_create` for an external URL — that makes an empty INTERNAL page.
- Script-install help for an EXISTING external page (no graph change) -> `clickmax-external-pages`
- Connecting/fixing the funnel's custom domain (DNS, status, domain home `/`) -> `clickmax-domains`; come back here for the graph
- Lead/payment cohort analysis inside a funnel -> solve that with the relevant sales/CRM skill first
- "Is my funnel ready / vou lançar hoje / status do funil / why isn't my funnel working", no change asked -> `clickmax-launch-readiness` (checks the funnel plus receiving, offers, channels, e-mail and automations it depends on); come back here to fix a finding
- Overview of how a funnel and its automations are doing ("como está meu funil junto com as automações", where it loses people), no change asked -> the flow canvas (`canvas_render` with the funnel layout); read it with `mcp__plugin_clickmax_clickmax__funnels_structure_get`, `mcp__plugin_clickmax_clickmax__funnels_automations_list` and `mcp__plugin_clickmax_clickmax__funnels_analytics`, never answer it as a table
- Full AI-authored funnel, named model or guide → follow [AI funnel creation](references/ai-funnel-creation.md) and [model maps](references/templates-and-starters.md). Use the Max studio first when available.
- ONE page, with no funnel graph involved (create, restyle, rebuild, configure, publish a single page) -> `clickmax-pages`
- Fine-grained visual edits after creation (moving one block or changing one mounted element) -> page editor UI.

## Discovery before authoring

For AI-authored pages, read [AI funnel creation](references/ai-funnel-creation.md) and load `clickmax-pages` before mutation. Guided discovery is the default for missing proof, people/assets and delivery links; “use the platform default design” does not skip it. Reuse supplied facts, accept an explicit skip, and continue an already requested draft after answers without another assembly approval.

## Build completion rule (mandatory)

- One build, one draft. Reconcile before retrying any write, including cleanup. Never delete without explicit consent or recreate an uncertain result. Respect explicit review gates.
- Do NOT publish until the build is complete and `funnels_validate` is clean and the user asked to go live — never publish an attempt you might abandon.
- Creating nodes is only half the job. A funnel build is incomplete until its nodes are routed.
- After creating page nodes you must connect them with `funnels_triggers_connect` and, for non-page node families, with the type-specific tool (`funnels_abtest_variants_update`, `funnels_conditional_branches_update`, `funnels_traffic_source_update`).
- Never end the turn with page nodes whose triggers still have no `target`: unrouted triggers show up as loose, disconnected nodes with no edges in the editor.
- Multi-node builds should do create + connect as one continuous workflow, not in stop-and-go calls that might stop before the connect step.
- Before reporting done: call `funnels_structure_get`, confirm every intended route has an edge, then call `funnels_validate`; if there are leftover `disconnectedTriggers` or `orphanNodeIds`, surface them instead of silently finishing.
- Report only what this turn's reads returned: "ligado" = the edges seen in `funnels_structure_get` after the last connect; "validação passou" = a `funnels_validate` called in this turn with `valid: true` and nothing left to surface. Not called → say it was not validated. `funnels_triggers_connect` error (unknown `triggerId`) → use the node's triggers listed in the error, never report it as connected.
- Missing offer → author and link every page including the designed checkout with its unbound marker. Follow [checkout page](references/pages-and-checkout.md#checkout-page). State that it cannot charge.
- Ending the turn still needing user data (offer name/price, a missing link…) = ask it with the `question` tool, never only as the last line of the report; a plan phase left `in_progress` with the turn over reads as a stalled build.

## Key assumptions

- Scope = one workspace + one project; never ask for workspace id
- Funnel lifecycle = `draft` -> `published` -> `unpublished_changes` after graph edits -> republish, or `disabled` after deactivate
- Graph = nodes + embedded triggers/variants/branches/outputs depending on node type
- Trigger, branch, and variant ids are server-generated; always read them from create/structure output
- Manual node creation is not a stopping point by itself; after `funnels_nodes_create`, always finish the wiring step
- Funnel workflow nodes own the entry (page trigger feeding the flow) and exit (flow-membership end) of their linked flow — this is flow membership, not page routing; a workflow never forwards the visitor to a page. Do not also configure standalone flow triggers for that embedded automation
- `funnels_validate.valid` is not enough by itself; still inspect disconnected triggers, orphan nodes, and missing page links
- Delete tools are destructive and should be confirmed unless deletion was already explicit
- Connections define the visual flow: the builder arranges the funnel left-to-right by following routed edges. Disconnected nodes have no graph flow, so they tend to stack in the first column.
- One domain per funnel: the funnel serves every published node on its domain (`funnels_get.settings.domain`, else the project's public domain), and every next-step redirect opens there. A page with its own `domainId` inside a funnel on another domain → the visitor leaves the page's address on the next step. Page created for / linked to a funnel → same `domainId` as the funnel (`null` when the funnel has none). Change the funnel's domain = `funnels_update` `domainId` (from `domains_list`, `null` clears) → applies on the next `funnels_publish`; connecting the domain itself → `clickmax-domains`

- Read [lifecycle and safety](references/lifecycle-and-safety.md) when deciding between draft edits, publish, deactivate, or destructive delete.
- Read [node types and edges](references/node-types-and-edges.md) when choosing node types and the correct connection tool for each edge family.
- Read [templates and starters](references/templates-and-starters.md) when the user wants a standard funnel shape that maps to a sequence template.
- Read [AI funnel creation](references/ai-funnel-creation.md) when the user wants discovery, automatic decisions, or a full assembled funnel.
- Page path is decided once per build by [AI funnel creation](references/ai-funnel-creation.md).
- Load the `clickmax-pages` skill whenever a build has to produce page content outside Max Maker. It owns the page authoring pipeline, the visual system, the section spine and copy, and the form/checkout/CTA/motion contracts; nothing here restates them.

## Thought process

1. Classify the request: read/list/analytics vs create/build/connect vs AI-authored funnel vs publish/deactivate/delete.
2. Resolve `projectId` and `funnelId` first. Funnel for pages that already exist (a page design's artboards → `page_design_check`, its `pages`, or a `<page_design_page_link>` note = a page the studio created, with its project; pages the user named) → their project, never asked. Funnel for those pages = the one they already belong to | one the user named | else a NEW funnel; never reuse a project funnel by name or replace its pages (`funnels_nodes_connect_page` `replacedPageId`) without asking.
3. Prefer the graph templates (`funnels_sequences_create`) for common funnel families; prefer manual graph creation only when the user describes a custom route.
4. Use `funnels_structure_get` as the canonical graph view before connecting, publishing, deleting, or diagnosing.
5. Keep graph wiring separate from page authoring: page nodes can exist before page ids are connected.
6. Always finish the wiring after node creation. A build that created nodes but skipped connecting them is not done.
7. Publish only after validation is clean enough and the user explicitly wants the funnel live.

## Execute guide

Use the tools in dependency order when later ids come from earlier results.

- Client renders interactive panels in the chat AND `mcp__plugin_clickmax_clickmax__funnels_map_show` is available → for "show me my funnel / mapa do funil / how is this funnel performing", call it once with the `funnelId` (unknown or several funnels → `mcp__plugin_clickmax_clickmax__funnels_list` first; ask only when the name is ambiguous). One panel = every step linked by the visitor's paths (purchase, accept, decline), visitors, conversion, sales and revenue per step and the steps with a problem. Write only the takeaway (the main problem or the weakest step); the panel already shows the numbers, revenue in cents of `currency`. Not enabled for the workspace or not available → `mcp__plugin_clickmax_clickmax__funnels_structure_get` + `mcp__plugin_clickmax_clickmax__funnels_analytics`.

- Resolve the target project with `mcp__plugin_clickmax_clickmax__projects_filters` or list funnels with `mcp__plugin_clickmax_clickmax__funnels_list` when the project or funnel is not yet known. Pages already exist (page design → `page_design_check` `pages` first) → their project, no question. No project named and no existing pages → follow `clickmax-projects` (ask when the workspace has projects; "Sem projeto" = omit `projectId`); never create a project just for the funnel.
- Read one funnel with `mcp__plugin_clickmax_clickmax__funnels_get`, passing the `funnelId`.
- Use `mcp__plugin_clickmax_clickmax__funnels_structure_get`, passing the `funnelId`, as the canonical graph view before wiring, publishing, deleting, or diagnosing.
- For a standard starter, create the funnel with `mcp__plugin_clickmax_clickmax__funnels_create`, then scaffold the graph with `mcp__plugin_clickmax_clickmax__funnels_sequences_create`. Set `objective` on create to the funnel's obvious goal (`capture` | `sales` | `scheduling` | `diagnosis`); it pre-configures the Analytics metrics. When you scaffold from a template, the objective + metrics are auto-derived — don't re-set them.
- For a custom graph, create nodes with `mcp__plugin_clickmax_clickmax__funnels_nodes_create`, then read back the generated trigger, branch, variant, or output ids before routing them.
- For page nodes or other trigger-based draft nodes, connect outgoing edges with `mcp__plugin_clickmax_clickmax__funnels_triggers_connect`.
- For A/B test nodes, route each variant with `mcp__plugin_clickmax_clickmax__funnels_abtest_variants_update`, giving every variant its OWN distinct page node in `connectedTo` (clone the base page once per variant with `mcp__plugin_clickmax_clickmax__pages_clone` first); two variants sharing one page is not a test.
- For traffic source nodes, route the output with `mcp__plugin_clickmax_clickmax__funnels_traffic_source_update`. Several channels or UTMs asked → [traffic sources and UTMs](references/node-types-and-edges.md#traffic-sources-and-utms): one node per channel or all grouped = the user's choice; UTMs are saved in the link, never handed over to copy and paste.
- For conditional nodes, route each branch with `mcp__plugin_clickmax_clickmax__funnels_conditional_branches_update`.
- When real page ids already exist, attach them to the correct page nodes with `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page` before publishing.
- Rename a step (the name its card shows) or move it on the canvas with `mcp__plugin_clickmax_clickmax__funnels_nodes_update`; read current positions from `mcp__plugin_clickmax_clickmax__funnels_structure_get` to place it next to another step.
- Validate with `mcp__plugin_clickmax_clickmax__funnels_validate`, passing the `funnelId`, then re-read structure if you need to confirm every intended edge is present.
- Publish only when the user wants the funnel live: use `mcp__plugin_clickmax_clickmax__funnels_publish` with the `funnelId` and the content steps that should go live (pages, quizzes, workflows). Routing nodes (A/B test, conditional, external link) and webchat/calendar/webinar/pipeline nodes always go live with the funnel; "publish the pages" therefore leaves an A/B test working. `funnels_publish` refuses the whole call (nothing goes live) while a node it would publish has `pendingSetup` (structure): a listed quiz without a quiz → `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_quiz`; a calendar/webchat/webinar without its schedule/channel/webinar → no tool links it: tell the user to pick it on the node card in the funnel editor, or delete the node if the funnel does not need it.
- Page-level operations on a linked page: publish a single page on its own with `mcp__plugin_clickmax_clickmax__pages_publish`, adjust its checkout/settings with `mcp__plugin_clickmax_clickmax__pages_update_config`, or duplicate it with `mcp__plugin_clickmax_clickmax__pages_clone` (e.g. to seed A/B variations from one built page).

Common flows:

- AI-authored funnel = [AI funnel creation](references/ai-funnel-creation.md), including persistence, resumption and final checks. This takes priority over generic starters.
- Exact graph-only starter without a studio plan = `mcp__plugin_clickmax_clickmax__funnels_sequences_create` once. Adapt the map before creation if any step differs.
- Custom funnel = use `mcp__plugin_clickmax_clickmax__funnels_nodes_create`, then the correct connection tool for that node family, then `mcp__plugin_clickmax_clickmax__funnels_structure_get`, then `mcp__plugin_clickmax_clickmax__funnels_validate`.
- Go live with existing pages = use `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`, then `mcp__plugin_clickmax_clickmax__funnels_validate`, then `mcp__plugin_clickmax_clickmax__funnels_publish`.
- Funnel from page design artboards (or pages that already exist) = funnel in the project of the existing pages, never a project picked again; empty scaffold pages never replace them. Sequence + project conflict → `clickmax-pages` page design reference, "Funnel with the design's pages".
- Pages built as a Max Maker site = funnel + one page node per route -> all routes in one Max App of the funnel's Clickmax project -> `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page` per route with its draft page (`design_checkpoint` `routePages`) -> site published when the user approves, same pages go live -> `mcp__plugin_clickmax_clickmax__funnels_sites_connect` groups them under one `repository` node and suggests arrows from the site's links. Selling inside the site (checkout, upsell, downsell routes) = one `checkout`/`upsell`/`downsell` component per route on a node of the same `pageType`, offer = its `hash` written in the site's code (another offer = code change + republish); a checkout outside the site stays a Clickmax checkout page the buttons link to. See [pages and checkout](references/pages-and-checkout.md#max-maker-site-pages).
- Page WITH a checkout: funnel pages authored → author the checkout too, same visual system: `clickmax-pages` pipeline, `checkout` recipe, `<div data-cx-checkout></div>` where it goes + `offerId` on `mcp__plugin_clickmax_clickmax__pages_import_html_draft`. Plain checkout, no design asked → `mcp__plugin_clickmax_clickmax__pages_create` (`type: "checkout"` + `offerId` + `funnelId`, no `templateId`): born with the checkout block bound to the offer. Clickmax template only when the user asks for one. Then `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`. See [pages and checkout](references/pages-and-checkout.md).
- Step that sells through the workspace's Whop, Hotmart, Stripe, Pagar.me, PagBank, InfinitePay or Appmax account = an `external_checkout` node (`config.provider` `whop`|`hotmart`|`stripe`|`pagarme`|`pagbank`|`infinitepay`|`appmax`) + a page built with `externalCheckout` of the same provider, linked with `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`. Start with `mcp__plugin_clickmax_clickmax__external_checkout_accounts_list`; its `setup` not null (not connected / incomplete) → relay the instructions and stop before creating the node. See [pages and checkout](references/pages-and-checkout.md#whop-hotmart-stripe-pagarme-pagbank-infinitepay-or-appmax-checkout-step).
- Funnel step is an EXTERNAL page (the user gives a URL hosted OUTSIDE Clickmax — their own site/domain/landing) = compose these granular tools in order (NEVER `pages_create` — that makes an empty INTERNAL page):
  1. `mcp__plugin_clickmax_clickmax__pages_create_external` (`projectId` + `externalUrl` + `name` + `type`) -> returns the `pageId`. `projectId` = the FUNNEL's project; a page from another project is refused at connect time.
  2. `mcp__plugin_clickmax_clickmax__funnels_nodes_create` (`funnelId`, `type: "page"`, a `slug`, `pageType`, and `triggers` = one `contact_captured` + one `undefined`) -> returns the page node id.
  3. `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page` (`funnelId` + `nodeId` + `pageId`) — linking an EXTERNAL page auto-wires `node.config.externalUrl`, so the funnel 302-redirects visitors to the URL and tracks them (no manual config needed). ONE page per node: repeat 2+3 per page (each page needs its OWN node).
  4. `mcp__plugin_clickmax_clickmax__funnels_triggers_connect` to route the `contact_captured` trigger to the next node (e.g. the thank-you page).
  5. `mcp__plugin_clickmax_clickmax__pages_get_external_script` (`pageId`) -> returns `headScript` (paste in `<head>`); for lead-capture + redirect snippets use the `clickmax-external-pages` skill references. The external page does NOT track or advance until `headScript` is installed.
- Checkout page WITH order bumps = set them after the checkout page exists and is linked to its node, with `mcp__plugin_clickmax_clickmax__checkouts_set_order_bump`. Bumps ARE offers, so create them first with `mcp__plugin_clickmax_clickmax__offers_create`/`mcp__plugin_clickmax_clickmax__products_create`. Full parameter semantics are in `clickmax-pages`.
- A/B test across pages = the split only tests something if each variant resolves to a DIFFERENT page. Build the base page once (`clickmax-pages` pipeline), then `mcp__plugin_clickmax_clickmax__pages_clone` it once PER additional variant (each clone is a separate editable page); connect each page to its own page node (`mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`), create the `ab_test` node (`mcp__plugin_clickmax_clickmax__funnels_nodes_create`), and call `mcp__plugin_clickmax_clickmax__funnels_abtest_variants_update` with EACH variant's `connectedTo` set to a DIFFERENT page node id and the `percentage` split across them. The variant pages may reconverge downstream (e.g. all route on to one checkout), but their `connectedTo` targets must be distinct — never point two variants at the same page.
- A/B test ending, winning criterion or autopilot ("piloto automático") = `mcp__plugin_clickmax_clickmax__funnels_abtest_settings_update` on the `ab_test` node, after its variants are routed. Autopilot asked → `autopilot: true` in the same call (it also turns on the automatic ending and the custom criterion it depends on); set `customCriterion.metric` to the test's goal (`lead` capture, `sale` checkout). Confirm with the returned `abTest` (`autopilot.active`). Autopilot unavailable for the workspace → say so; the ending and criterion stay saved. On a live funnel the change goes live on the next publish.
- A/B round closed with no winner (`abTest.roundCompleted: true`, `winnerVariantId: null`: no conversions or a tie) and the user wants to keep testing = `mcp__plugin_clickmax_clickmax__funnels_abtest_round_restart`: next round with the same versions, no AI/credits; it republishes the live funnel (unpublished edits go with it: `publishesDrafts`). A round with a winner moves on with "Criar desafiante" in the editor, not this tool.
- Funnel WITH a quiz step (qualification, diagnosis) → create one draft per `clickmax-forms-quizzes`. In drafts/tests leave a `type: "quiz"` node empty (no triggers, no `quizFormId`). Report the pending link. Route the previous page to that node with `mcp__plugin_clickmax_clickmax__funnels_triggers_connect` (e.g. `contact_captured`).
- Only with explicit activation approval, pass `quizFormId` on create or use `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_quiz` on the existing node. This activates the public URL BEFORE graph persistence. Set the completion exit with `nextNodeId`. Even on failure check `mcp__plugin_clickmax_clickmax__forms_get` status and `mcp__plugin_clickmax_clickmax__funnels_nodes_get` quiz.formId + quiz.nextNodeId. Report partial activation. Never recreate the node, assume rollback or move a quiz from another funnel.
- Funnel WITH an embedded automation (e.g. "on lead capture, run an email automation") = build the capture page AND its page route (e.g. to the thank-you page) first, then call `mcp__plugin_clickmax_clickmax__funnels_workflow_automation_create` with `funnelId` + `projectId` + the capture page node id (`capturePageNodeId`, from `mcp__plugin_clickmax_clickmax__funnels_structure_get`) + a `title` (those four ONLY — there is NO next-page/connect parameter). That ONE atomic call adds the workflow node, wires the capture lead trigger into it as a PARALLEL side-effect (the trigger KEEPS routing the visitor to its existing page — nothing is disconnected), creates the flow, and links them (funnel-managed, shown in the canvas as a `workflow_input` edge). The workflow is TERMINAL: it does NOT forward the visitor onward, so never try to give it an outgoing edge or exit to "reach" the thank-you page — the visitor path continues from the page trigger's own route, in parallel. Idempotent per capture trigger: do NOT re-call it to "start over" (that stacks duplicate automations) — fix the existing one in place, or `mcp__plugin_clickmax_clickmax__funnels_nodes_delete` a bad attempt. It returns `flowId` + `entryStepId`; then add the message AFTER the entry with `mcp__plugin_clickmax_clickmax__flows_graph_apply` `{op:'add', type:'send_message', input:{…}, after:{step: entryStepId}}` (or a `mcp__plugin_clickmax_clickmax__flows_send_*` tool with `after: {step: entryStepId}`) — the entry step is the SOURCE; never pass `entryStepId` as the message's `target` (that wires the message back into the entry), then `mcp__plugin_clickmax_clickmax__flows_validate`. Only fall back to building it by hand (`funnels_nodes_create` type=workflow → `funnels_workflow_flow_set` → `funnels_triggers_connect`, in that order so the flow is linked before the trigger is wired) for a non-standard shape; never hand-set the flow's `funnelId` or its start triggers for an embedded automation.

- Full "capture + thank-you (+ email on capture)" build: resolve the project with `mcp__plugin_clickmax_clickmax__projects_filters`, create one funnel with `mcp__plugin_clickmax_clickmax__funnels_create`, and scaffold its capture and thank-you nodes with `mcp__plugin_clickmax_clickmax__funnels_sequences_create` using the `lead-magnet` template. For authored content, build the pages as Max Maker routes when Max Maker is available (common flow above), else create each page with `mcp__plugin_clickmax_clickmax__pages_import_html_draft`; the user asked for a ready-made template → `mcp__plugin_clickmax_clickmax__pages_create` with `templateId`. Connect each returned page id to its matching node with `mcp__plugin_clickmax_clickmax__funnels_nodes_connect_page`; Max Maker routes link their draft page from `design_checkpoint` `routePages`, also in a draft funnel. For email, follow the embedded-automation recipe above using the capture node id from `mcp__plugin_clickmax_clickmax__funnels_structure_get`, then validate with `mcp__plugin_clickmax_clickmax__funnels_validate`. Publish only if asked.
- Read [templates and starters](references/templates-and-starters.md) to choose between `sales`, `lead-magnet`, `webinar`, `tripwire`, `vsl-auto`, and `upsell-downsell`.
- Read [node types and edges](references/node-types-and-edges.md) when deciding which connection tool owns each edge.
- Read [lifecycle and safety](references/lifecycle-and-safety.md#publish-checklist) before publishing, deactivating, or deleting.
- Changing a funnel other people rely on: skill `clickmax-second-brain` -> search the workspace second brain (notes in the Drive) by the entity id (`funnels`) before the change, record the decision right after it. A 403 on that search = the workspace has no Drive: skip both steps, say nothing.

## Report

- For reads: `name | id | projectId | status | publishedAt | node count | key problems`
- For create/build: return funnel id, discovery mode, assumptions, visual direction, created page/node labels, validation summary, factual gaps, and next action
- Build or change leaving the funnel `draft`/`unpublished_changes` with a capture → next page edge on Clickmax or external pages: state that the redirect after capture only works once the funnel is published (testing before that records the lead and stays on the page), and offer to publish; publish only on the user's yes
- For publish: report started | live | failed per `clickmax-pages` `references/page-design.md` "Go live" step 4 (page links only when live), how many nodes were sent, and any remaining manual element wiring
- For deactivate: explain that the funnel is offline, not deleted
- For analytics: summarize the main period metrics instead of dumping raw payloads
- Cap long node/trigger lists and prefer graph summaries
- After a create/publish that finishes the requested work, follow `clickmax-getting-started` to close with at most one opt-in offer of the next setup task.

## Warnings

- Resolve real `projectId`, `funnelId`, `nodeId`, `triggerId`, and `pageId`; never invent them
- Publish from fresh structure data, not stale ids captured before later edits
- `valid=true` can still hide non-blocking but important issues like missing pages or disconnected triggers
- API-created graphs may need visual rearrangement in the builder; do not promise tidy coordinates
- Use the correct edge tool for the node family (`funnels_triggers_connect`, `funnels_abtest_variants_update`, `funnels_traffic_source_update`, `funnels_conditional_branches_update`, `funnels_nodes_connect_quiz` for the quiz exit)
- `funnels_nodes_connect_page` rules, all refused server-side: target = `page`/`draft` node ONLY (never `ab_test`/`conditional`/`workflow`/`traffic_source`/`quiz` — connect THOSE to a page node instead) | page and funnel in the SAME project | one page per node, so a second call REPLACES the first and returns the swapped-out page in `replacedPageId` — read it before reporting two pages as linked
- `funnels_validate.nodesWithUnusedPage` = node carrying a page its type never serves (legacy link); the visitor never reaches that page
- `funnels_validate` sales-route warnings (never flip `valid`): `checkoutsMissingOffer` = checkout page without offer → charges nothing (`clickmax-offers` / page editor) | `externalCheckoutIssues` = unknown provider or provider block missing on the page (fix in the page editor) | `stepsWithoutNextStep` = sales CTA / purchase / upsell-downsell accept-decline leading nowhere → ask before connecting, a last step may end on purpose
- External page node (`externalUrl`) only advances once its head script fires → `pages_tracking_status` (`lastPageViewAt: null` = never seen) → `clickmax-external-pages`
- "Captures but doesn't redirect" → first check the funnel status: `draft` = no edge is live; `unpublished_changes` = edges added/changed since the last publish are not live → offer `mcp__plugin_clickmax_clickmax__funnels_publish`; then check the page sends the lead through its marked form, not page JavaScript ([pages and checkout](references/pages-and-checkout.md#linking-and-routing))
- "Lead doesn't reach the next page" / next step on an unexpected address → compare `pages_get.domainName` of each funnel page with the funnel domain before touching triggers; fix = align the domain (`pages_update` `domainId` or `funnels_update` `domainId` for the funnel) + republish, only with user approval
- For a `workflow` node, link its flow (`funnels_workflow_flow_set`, resolving `flowId` via `flows_list`/`flows_create`) — its goal ("Objetivo", the conversion that can end the lead's stay) is configured by the user on the node or in the flow editor, not by a tool; a workflow without a linked flow does not fire automation and is flagged by `funnels_validate.workflowsMissingFlow`
- For a `workflow` node, configure entry/exit from the funnel side; flow-level start events are for standalone automations, not funnel-embedded flows
- Creating nodes without connecting them leaves a broken-looking graph: no routed edges and stacked nodes
- When the target project, product, or offer is ambiguous, ask the user to choose an existing entity or explicitly request a new one before mutation.
- Never fabricate factual proof or commercial facts while filling skipped discovery answers. Explicitly requested fictional testimonial samples follow the draft-only labeling and publication rules in `clickmax-pages`.

## Anti-patterns

- Asking for workspace id
- Using raw `funnels_get` as the only planning source when `funnels_structure_get` gives the compact graph view
- Connecting nodes by slug/label instead of real ids
- Creating page nodes and stopping before `funnels_triggers_connect`, leaving loose unrouted nodes in the editor
- Splitting create and connect across separate incomplete steps so the build stops before routing is finished
- Deleting a funnel when the user only wants it offline or paused
- Stopping before the pages because the offer is missing and leaving every page node empty — build the pages that do not depend on it and bind the offer later (`checkouts_set`)
- Delivering a page without its content: a sales/capture page left empty or with placeholder copy (`pages_create` never writes copy → author it with `pages_import_html_draft`), or a checkout with an offer available and not bound (`offerId` at creation, `checkouts_set` after)
- Picking a template for the checkout by default — a checkout needs none, and a template brings another look into an authored funnel
- Building an `ab_test` and pointing every variant's `connectedTo` at the SAME page (all the percentages bound to one page) — that splits traffic to one destination and tests nothing; clone the base page (`pages_clone`) once per variant and give each variant a distinct page node
- Connecting two pages to the SAME node and reporting both as added — the second silently replaced the first (`replacedPageId` says which); one node per page
- Retrying a failed/imperfect build by calling `funnels_create` again — it leaves duplicate funnels (all published/live if you also publish each try). One build = one funnel: fix the existing `funnelId` in place, or `funnels_delete` the broken attempt before restarting; never stack a fresh funnel on top of a failed one
- Creating page nodes BOTH ways in one build — `funnels_nodes_create` by hand AND `funnels_sequences_create` — leaves the manually-created nodes orphaned and forces a messy delete/reconnect cleanup. Decide the skeleton ONCE up front: for a standard family (capture→thank-you, sales, webinar, …) use `funnels_sequences_create` alone and connect pages to ITS nodes; use `funnels_nodes_create` only for a custom graph the templates don't cover — never both
- Treating a `workflow` as a step BETWEEN pages — it is a parallel side-effect with no visitor output, so giving it a `flow_completed`/`page_viewed` exit to "reach" the next page does nothing. On lead capture the SAME trigger routes the visitor to the page AND feeds the automation in parallel (`funnels_workflow_automation_create` keeps the page route); never re-point the capture trigger onto the workflow to add an automation — that used to disconnect the page

---

Clickmax skill revision: `4ec974e55417`
