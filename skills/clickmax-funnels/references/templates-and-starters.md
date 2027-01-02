# Funnel templates and starters

## Requested map comes first

A model request means the complete draft unless the user asks only for a map. Preserve the named model, goal and explicit additions/exclusions. Use the AI funnel creation workflow. Compare the actual starter before any write.

- VSL with capture → capture → VSL sales → checkout → thank-you. Add upsell/downsell only for requested offers. The `vsl-auto` starter includes an upsell and only one sales page.
- CX-19 VSL map → capture → A/B → two separate sales pages (A, B) → same checkout → thank-you. No upsell. In the studio list capture, vsl A, vsl B, checkout, thankYou and set salesSplit.firstKey to A, percentageA 50 unless specified. Outside the studio use one ab_test, two distinct page targets totaling 100%. Never stack sequences. If the guide isn't identified and the map is missing, ask about the ambiguous branch.
- Webinar → signup → confirmation → event/replay. With a sale add sales → checkout → final thank-you. The webinar starter ends at checkout. For registration only, end at confirmation or include the requested event/replay. In either webinar model use plan role `webinar` for the event content page. The studio returns type `sales` for this HTML page on a custom node because editor import rejects type `webinar`. No additional sale is implied. A live webinar resource requires the dedicated tools.
- Paid webinar → ticket sales → ticket checkout → confirmation → event → main sales → main checkout → thank-you. Separate products/offers. Omit the back-end sale when only selling admission. No paid-webinar starter.
- Sales → sales → checkout → thank-you. Newsletter/lead magnet → capture → thank-you/delivery. Tripwire → capture → front-end offer/checkout → agreed upsell → thank-you. For upsell/downsell route acceptance to completion and refusal to the agreed downsell or completion, then both downsell exits to completion.
- Other families follow the agreed blueprint. Capture → contact captured, sale → CTA, checkout → purchase approved, never purchase on a sales page. Traffic precedes the first step. A note per page describes purpose, next step and missing inputs.

## Sequence templates

Use `funnels_sequences_create` only for a standalone starter graph outside the studio workflow. Never combine it with `funnel_draft_sync`.

Supported starters:

- `sales`
- `lead-magnet`
- `webinar`
- `tripwire`
- `vsl-auto`
- `upsell-downsell`

## When to prefer a template

Use a template when the user describes a common funnel family and does not need unusual routing logic.

Examples:

- sales page + checkout + thank you -> `sales`
- opt-in for a free asset -> `lead-magnet`
- webinar registration / reminder / replay shape -> `webinar`
- low-ticket front-end into upsell path -> `tripwire`
- VSL-first automated sales journey -> `vsl-auto`
- checkout plus one-click upsell/downsell structure -> `upsell-downsell`

## When to build manually

Build manually when:

- the user describes custom pages and custom trigger routing
- you need conditional branches or traffic-source outputs beyond the standard starter
- you need to attach existing editor pages in a non-standard sequence

## Funnel sequence templates vs page templates

These are different things:

- `funnels_sequences_create` templates (above) scaffold the GRAPH — the nodes and their trigger connections. They create NO page; the page nodes start empty and each one gets its page linked.
- Clickmax PAGE templates (`pages_templates_list`) are ready-made page designs. Use one only when the user asks for a template; the copy opens in the page editor like any new page. Default content of a node = authored page, and a checkout needs no template: [pages and checkout](pages-and-checkout.md#ways-to-fill-a-page-node).
