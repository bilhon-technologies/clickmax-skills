# Funnel node types and edges

## Main node families

- `page` / `draft`
  - use embedded triggers
  - create/edit triggers with `funnels_nodes_create` / `funnels_nodes_triggers_update`
  - connect with `funnels_triggers_connect`
  - starts with NO page: author it or create the plain checkout, then link with `funnels_nodes_connect_page` → [pages and checkout](pages-and-checkout.md#ways-to-fill-a-page-node)
  - EXTERNAL page (hosted outside Clickmax): the node carries `config.externalUrl` (+ `pageId` of the registered external page); the deploy 302-redirects to that URL and the user must install the Browser SDK script. Build it by composing `pages_create_external` -> `funnels_nodes_create` (type `page`) -> `funnels_nodes_connect_page` (connecting an external page auto-sets `node.config.externalUrl`) -> `pages_get_external_script` (install snippets). Never use `pages_create` for an external URL (makes an empty internal page).

- `ab_test`
  - routes by variants
  - update all variants with `funnels_abtest_variants_update`
  - connecting a variant = filling `connectedTo`
  - ending, winning criterion and autopilot with `funnels_abtest_settings_update`; current state = `abTest` in `funnels_structure_get` / `funnels_nodes_get`
  - round closed without a winner → repeat it with the same versions via `funnels_abtest_round_restart`

- `traffic_source`
  - one output path
  - update with `funnels_traffic_source_update`
  - output target lives in `connectedTo`
  - several channels / UTMs → [traffic sources and UTMs](#traffic-sources-and-utms)

- `conditional`
  - routes by branches
  - update all branches with `funnels_conditional_branches_update`
  - exactly one fallback false branch

- `workflow`
  - a PARALLEL side-effect off a page trigger, NOT a visitor step. Target only, no outgoing edge: it fires its linked Flow, it does NOT forward the visitor to a next page — never give it an outgoing edge or a `flow_completed`/`page_viewed` exit to "continue" the funnel
  - embeds an automation Flow via `flowId`; link/swap/unlink with `funnels_workflow_flow_set` (resolve `flowId` with `flows_list` or create one with `flows_create`; `flowId: null` unlinks) — or pass `config.flowId` at `funnels_nodes_create` time
  - connect a page trigger INTO it with `funnels_triggers_connect` (target = workflow id): with a linked flow this records the link in the workflow's `inputTriggers` (a real FlowTrigger, mapped event + constraints) and LEAVES the trigger's `connectedTo` (page route) intact — so the SAME trigger sends the visitor to a page AND starts the automation. Shows in `funnels_structure_get` as an edge `via: "workflow_input"`; disconnecting (`target: null`)/deleting removes it, relinking re-syncs
  - the flow's goal ("Objetivo": criteria that count a conversion and optionally remove the lead from the flow) belongs to the linked flow and is set by the user on the node — it is NOT a page-navigation edge
  - a workflow without `flowId` is flagged by `funnels_validate.workflowsMissingFlow`

- `quiz`
  - serves a quiz (`crm.Form` `kind: "quiz"`): keep it empty in drafts/tests. Only with explicit activation approval link it with `quizFormId` on `funnels_nodes_create`, or link/swap it on an existing node with `funnels_nodes_connect_quiz` (activates the quiz; never delete the node to relink)
  - no page triggers: its exit is "quiz completed", set with `funnels_nodes_connect_quiz` `nextNodeId`; `funnels_triggers_connect` refuses quiz nodes
  - state = `quiz` (`formId`, `url`, `nextNodeId`) in `funnels_structure_get` / `funnels_nodes_get`; `formId: null` = empty node (`pendingSetup: "quiz"`): `funnels_publish` refuses it when listed and the trigger leading to it redirects nowhere
  - a page trigger INTO the quiz (e.g. `contact_captured` → quiz node) is a normal `funnels_triggers_connect` on the page

- `notes`
  - informational node
  - usually excluded from publish node ids

## Traffic sources and UTMs

Layout = the user's choice, both work and results are counted per link either way:

|Layout|Build|
|-|-|
|Separate|one `traffic_source` node per channel, one link each, every node with its own `connectedTo`|
|Grouped|one `traffic_source` node, one link per channel in `links`, a single `connectedTo`|

- User already said it ("tudo junto", "um bloco para cada") or the funnel already follows one layout → follow it, no question.
- 2+ channels and no hint → ask once, before creating: separate or grouped. One channel → one node, no question.
- Channels going to different pages → separate (a node has a single output); say why.

UTMs = `urlParams` of each link:

```json
{
  "type": "facebook",
  "label": "Meta Ads",
  "urlParams": [
    { "key": "utm_source", "value": "facebook" },
    { "key": "utm_medium", "value": "paid_social" },
    { "key": "utm_campaign", "value": "lancamento" }
  ]
}
```

- "Add the UTMs" = save them with `funnels_traffic_source_update`. Never answer that the node does not accept UTMs, nor only hand over URLs to paste.
- Existing links: `funnels_get` → `nodes[].config.links` → resend ALL links of the node whole, same `id`, changing only `urlParams`. A new or missing `id` breaks the tracking of links already published.
- Loose `utm_*` fields on a link (`utm_source` beside `label`) = saved in the wrong place, invisible in the editor → move them into `urlParams` and drop them. A key already in `urlParams` wins: the user may have typed it.
- `lk` is reserved (click attribution, the editor adds it): never put it in `urlParams`.
- After saving, read `funnels_get` again and confirm each link's `urlParams` before saying it is done. Then point to the link row on the card → "Copiar link": that URL has the UTMs and `lk`. A URL written by hand without `lk` is not counted on that link.
- Link with `redirectLinkId` (custom link): after changing UTMs the shortcut keeps the old ones until the user clicks "Ativar link" again → tell them.
- Switching layout on an existing funnel: grouping = copy the whole links (same `id`) into one node, confirm by reading, then delete the emptied nodes with the user's yes; separating = create the nodes, move each link with its `id`, remove it from the original node.

## Unified edge model

`funnels_structure_get.edges` normalizes all node families into one list.

Each edge includes:

- `via` = `trigger | variant | branch | output`
- `handleId` = the trigger / variant / branch / output handle identifier

## Practical rule

Choose the connection tool by node family, not by habit:

- page trigger -> `funnels_triggers_connect`
- A/B variant -> `funnels_abtest_variants_update`
- traffic source output -> `funnels_traffic_source_update`
- conditional branch -> `funnels_conditional_branches_update`
- quiz exit / quiz link -> `funnels_nodes_connect_quiz`
- workflow flow link -> `funnels_workflow_flow_set` (page trigger INTO a workflow still uses `funnels_triggers_connect`)
