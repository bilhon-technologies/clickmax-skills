---
name: clickmax-stores
description: Use when the user wants to create, fill, style, publish, unpublish or archive a store (Loja do Produtor, "Minhas lojas") in Clickmax, build its pages and menu, organize its collections, set an offer's store page, connect a custom domain, set store pixels, moderate or reply to buyer reviews, or read the store's visits and sales.
---

## When this applies

A store = public storefront that groups offers and funnels in collections (Produtos & Entregáveis → Minhas lojas).

Not this skill:

- price, checkout or approval of an offer -> `clickmax-offers`. The store only shows offers that already exist.
- sales or landing page -> `clickmax-pages`; funnel -> `clickmax-funnels`.

## Key assumptions

- status: `draft` -> `published` -> back to `draft` with unpublish. Archive is final for the person, and the archived store keeps its `slug`: a new store cannot use it.
- `locale` and `currency` can be set only in `mcp__plugin_clickmax_clickmax__stores_create`; no tool or screen changes them later. Languages the screen offers: `pt-BR`, `en-US`, `es-ES`. Defaults: `pt-BR`, `BRL`.
- font: the store loads only `Inter` (default), `Plus Jakarta Sans`, `Lora`, `Manrope`, `Montserrat`, `Nunito`, `Playfair Display`, `Poppins`, `Roboto` and `Space Grotesk`. Any other name is accepted, but most visitors see a generic font.
- `theme`: `mode` (page background), `shape` (corners; `classic` = the default) and `card` (offer cards). Null = the default look. A dark `mode` needs `logoDarkUrl` when the logo is dark.
- the person asks for a new look -> propose colors, font and `theme` together, with one line on why they fit the brand, before the write.
- home page = `homeSections.blocks` in `mcp__plugin_clickmax_clickmax__stores_update`, in order, max 25. Sell: `collections` (every visible collection without a block of its own), `collection`, `collectionList`, `offer`. Open: `banner`, `marquee`. Tell: `text` (image beside text), `richText`, `columns`, `rows`, `gallery`, `video` (one YouTube or Vimeo video, not a channel). Trust: `benefits`, `testimonials`, `reviews`, `faq`. Space: `divider`. Images need a URL already hosted. Every block takes `background` and `spacing`.
- `homeSections.announcement` = bar at the top of every page, 1 to 5 messages. Left out, the bar stays as it is; `null` removes it.
- extra pages = `pages` in `mcp__plugin_clickmax_clickmax__stores_update`, max 20, each at `/p/<slug>` with its own `blocks` (same types and rules as the home page) and no cover. `pages` replaces every page: read the store, send all of them back. The menu (`menu.header`, `menu.footer`, max 8 links each) is how buyers reach a page; a page out of the menu is found only by its link and search.
- `theme.showCover: false` hides the store name and header image above the blocks. Use it when the first block is a `banner`.
- the person asks for a home page -> propose the blocks and their texts before the write. Good order: banner, collections, benefits, reviews, FAQ, text about the producer. Keep one block that sells, or the home sells nothing.
- `testimonials`: only quotes the person gave, with the customer's permission. Never invent a customer, a quote or a number.
- footer links: only addresses the person gave. Never invent legal pages or social profiles.
- images (logo, banner, blocks, offer gallery, funnel card) are public `https` URLs. Source = a file in the person's Drive: `mcp__plugin_clickmax_clickmax__drive_files_upload_begin` -> PUT -> `mcp__plugin_clickmax_clickmax__drive_files_upload_complete` when the person sends one, then `mcp__plugin_clickmax_clickmax__drive_public_folders_list` (folder with `origin: store_asset`) -> `mcp__plugin_clickmax_clickmax__drive_public_folders_copy_file` -> use `publicUrl`. Never use an image URL found on the web as the person's own.
- the offer's page in the store (gallery, long description, FAQ, short pitch, badge) belongs to the offer, not to one store: `mcp__plugin_clickmax_clickmax__store_offer_pages_update` changes it in every store that shows it.
- AI agents and search: every published store has `/sitemap.xml`, `/robots.txt` and `/llms.txt` (offers, collections and pages for AI assistants). `allowAiCrawlers: false` blocks AI crawlers; Google and Bing keep reading.
- rights are the person's own, in the **Loja** permission: create a store or collection and add items = **Criar**; change, hide, reorder, publish and unpublish = **Editar**; archive, delete a collection and remove an item = **Excluir**; moderate and reply = **Gerenciar**. A 403 for a missing permission -> say which one; do not retry.
- custom domain: `mcp__plugin_clickmax_clickmax__store_domains_add` counts in the plan and needs DNS records that the person creates at the registrar; the domain goes live by itself after DNS propagates. Only a host the person owns and named.
- only on the screen, no tool: creating a pixel (Traffic > Accounts > Pixels), the visual editor's drag and drop.

## Thought process

1. Read before writing: `mcp__plugin_clickmax_clickmax__stores_list`, then the collections. Reuse what exists.
2. New store: agree on name, `slug`, language and which offers go in before the first write.
3. Publish ONLY when the person asked in this chat. "Create a store" ends at a draft.
4. On a published store every change is live, with no second publish. Say what buyers will see before changing it.
5. To take something off the store, prefer what can be undone: unpublish before archive, hide before delete.

## Execute guide

- New store: `mcp__plugin_clickmax_clickmax__stores_create` -> `mcp__plugin_clickmax_clickmax__stores_pickable_offers_list` -> `mcp__plugin_clickmax_clickmax__store_collections_create` -> `mcp__plugin_clickmax_clickmax__store_collection_items_add_offers` (one call per collection) -> `mcp__plugin_clickmax_clickmax__stores_branding_update` -> `mcp__plugin_clickmax_clickmax__stores_update` (home blocks, pages, menu, footer) -> report the draft -> `mcp__plugin_clickmax_clickmax__stores_publish` on request.
- Offer page: `mcp__plugin_clickmax_clickmax__store_offer_pages_locations_get` -> `mcp__plugin_clickmax_clickmax__store_offer_pages_get` -> propose texts -> `mcp__plugin_clickmax_clickmax__store_offer_pages_update`.
- Custom domain: `mcp__plugin_clickmax_clickmax__store_domains_add` -> give the `dnsRecords` -> after the person created them, `mcp__plugin_clickmax_clickmax__store_domains_recheck` -> `mcp__plugin_clickmax_clickmax__store_domains_get` until `connected` -> `mcp__plugin_clickmax_clickmax__store_domains_set_primary` on request.
- Pixels: `mcp__plugin_clickmax_clickmax__store_pixels_list` + `mcp__plugin_clickmax_clickmax__store_pixels_available_list` -> `mcp__plugin_clickmax_clickmax__store_pixels_set` with the full list to keep.
- Offer not in the picker: search again with `status: all`. IF it is there without approval -> approve it first (`clickmax-offers`).
- Reviews: `mcp__plugin_clickmax_clickmax__store_reviews_list` with `status: pending_moderation` -> `mcp__plugin_clickmax_clickmax__store_reviews_get` -> propose a decision for each one -> act after the person's yes.
- Visits, buy clicks and number of sales: `mcp__plugin_clickmax_clickmax__stores_stats_get`. Revenue and average ticket per store: an Insights dashboard (`clickmax-insights-dashboards`), from the `Loja do Produtor` template or with a sales widget split by `segmentBy: store`.

## Report

- After a draft: name, `slug`, collections with the number of items, and what is missing to publish.
- After publish: the store name and that it is live; the person opens it with **Ver loja**.
- Stats: period, visits, offers viewed, buy clicks, sales, and the step with the largest drop.

## Warnings

- 403 `MODULE_DISABLED` on any store tool = the account does not have the Store yet (released per workspace by Clickmax). No tool turns it on: tell the person to contact support.
- Links already shared: a new store `slug` redirects the old address for 90 days; a new collection `slug` breaks the old link at once.
- E-mails to the buyer: approve, reject (with the reason, so write it for the buyer) and the first reply. To change a reply, reply again; delete followed by a new reply sends another e-mail.
- A review the buyer deleted (`deletedByBuyer` in the list) cannot be moderated; only the buyer can send it again.

## Anti-patterns

- Rejecting or hiding a review only because the rating is low. Say that it is a real buyer's opinion and offer a reply.
- Putting the buyer's full name, e-mail or purchase data in a public reply.
- Inventing a WhatsApp number, coupon, image URL, guarantee, number, testimonial or store text as if the person gave it.
- Archiving when the person asked to take the store offline for a while.

---

Clickmax skill revision: `0bfa59260aab`
