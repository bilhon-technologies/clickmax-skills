---
name: clickmax-blog
description: Use when the user wants to write, edit, organize, send for review, schedule or publish blog posts or pages in Clickmax, or create blog categories and tags.
---

## When this applies

Use this skill for the Blog module (Marketing → Blog): posts and pages of a blog, their text, SEO fields, categories, tags and status.

Not this skill:

- "post" in Redes sociais (Instagram, Facebook, TikTok, YouTube) -> `clickmax-social`. IF the person only says "post" and both modules could fit -> ask which one.
- sales/landing pages built in the page editor -> `clickmax-pages`.

## Key assumptions

- `type: post` = article in the blog feed, with categories, tags, featured flag and comments. `type: page` = standalone page (About, Contact): no categories, tags or comments.
- status: `draft` -> `pendingReview` (sent for review) -> `scheduled` | `published`. Create always makes a `draft`; nothing is public until publish or schedule.
- text = simple HTML in `contentHtml` (never `contentJson`, the editor's internal format). Kept: `h2`, `h3`, `h4`, paragraphs, bulleted and numbered lists, blockquote, code block, `hr`, links (`https`, `http`, `mailto`), bold, italic, underline, strike, inline code, images by `https` URL. Dropped: `h1` (becomes a paragraph), scripts, iframes, styles, forms. Videos (YouTube/Vimeo) and signup forms are blocks the person adds in the editor.
- the title is a separate field and the page heading: never repeat it as the first heading of `contentHtml`. Start sections at `h2`.
- `contentHtml` on update replaces the WHOLE text. To change one passage, read the post, edit its `contentHtml`, send it all back.
- rights are the person's own: create/update = write posts; publish, schedule, unpublish and editing a live post = the publish right ("Gerenciar" in Posts do blog). A 403 on publish/schedule -> the person cannot publish -> offer `mcp__plugin_clickmax_clickmax__blog_posts_submit_for_review`.
- categories and tags are per blog. Creating a category needs the right to edit the blog settings; a tag also works with the right to write posts.

## Thought process

1. Default = draft. Publish or schedule ONLY when the person asked for it in this chat. "Write a post about X" is a draft request, not a publish request.
2. Reuse before creating: list terms and match names ignoring case before `mcp__plugin_clickmax_clickmax__blog_terms_create`.
3. Write real content. No invented facts, prices, testimonials, statistics, quotes or links; IF the article needs a number or a claim the person did not give -> leave a clear placeholder or ask.
4. Live post (`published` or `scheduled`): edit it ONLY when the person asked to change that post. Say what will change on the public page and confirm first, then `mcp__plugin_clickmax_clickmax__blog_posts_update_live`. `mcp__plugin_clickmax_clickmax__blog_posts_update` refuses live posts.
5. Concurrency: `expectedUpdatedAt` = `updatedAt` from the latest `mcp__plugin_clickmax_clickmax__blog_posts_get`. A 409 = someone saved after that read -> get again, reapply the change, send again. Never retry blindly with an old value.

## Execute guide

- Find the blog: `mcp__plugin_clickmax_clickmax__blogs_list` (one blog -> use it; several -> ask which).
- Terms (optional): `mcp__plugin_clickmax_clickmax__blog_terms_list` with `taxonomy: category` and `taxonomy: tag` -> reuse ids in `termIds`; create only what is missing.
- New draft: `mcp__plugin_clickmax_clickmax__blog_posts_create` with `type`, `title`, `contentHtml`, optional `excerpt` and `termIds`. SEO fields (`seoTitle`, `seoDescription`) go through `mcp__plugin_clickmax_clickmax__blog_posts_update` after create.
- Edit: `mcp__plugin_clickmax_clickmax__blog_posts_get` -> `mcp__plugin_clickmax_clickmax__blog_posts_update` (draft, pendingReview) or `mcp__plugin_clickmax_clickmax__blog_posts_update_live` (published, scheduled) with only the fields that change + `expectedUpdatedAt`.
- Review flow: `mcp__plugin_clickmax_clickmax__blog_posts_submit_for_review` when the person cannot publish or wants someone to check it.
- Publish now, only on request: `mcp__plugin_clickmax_clickmax__blog_posts_publish`. Schedule, only on request: `mcp__plugin_clickmax_clickmax__blog_posts_schedule` with `scheduledAt` in the future (UTC ISO; convert from the person's local time and say the local time back).
- Find a post: `mcp__plugin_clickmax_clickmax__blog_posts_list` (paginated; filter by `status`, `search`, `termId`; read every page before saying a post does not exist).

## Report

- After a draft: title, type, status `draft`, terms used, and where to review it (Marketing → Blog → the post opens in the editor). Offer, do not perform, the next step (review, publish, schedule).
- After publish: the public address of the post (blog `publicUrl` + post `slug`). After schedule: the local date and time.
- Lists: title, status and date, last changed first; cap at 20 lines and say `+N more`.

## Warnings

- Publishing and scheduling put the text on the public blog; a live post edited with `mcp__plugin_clickmax_clickmax__blog_posts_update_live` changes the live page at once.
- Changing the `slug` of a published post moves its address (the old one redirects).
- AI writing inside the blog editor spends workspace credits; the tools here do not, and they have no AI writing step: the agent writes the text itself.

## Anti-patterns

- Publishing or scheduling because the text "looks ready" without the person asking.
- Editing a published or scheduled post the person did not ask to change.
- Repeating the title as an `h1`/`h2` at the top of `contentHtml`.
- Sending `contentJson`, Markdown, or a full HTML document (`<html>`, `<body>`, inline styles).
- Creating a duplicate tag or category with a different case of an existing name.
- Overwriting after a 409 without reading the post again.

---

Clickmax skill revision: `b404ec1adea4`
