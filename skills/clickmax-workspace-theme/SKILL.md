---
name: clickmax-workspace-theme
description: Use when the user wants to change the workspace colors and themes (Settings › Personalization › Colors and brand), for example "apply a theme like Nubank's", "use this DESIGN.md", "make the app purple
---

## When this applies

Changes to the colors every member of the workspace sees (Settings › Personalization › Colors and brand): the Principal, Secundária, Texto, Fundo, Cards and Estados palettes, in the light and the dark theme. Also "make it look like brand X", "use this DESIGN.md" and "why is the app purple?".

## Not this skill

- menu order, names, icons, links → `clickmax-workspace-menu`
- logo, favicon, fonts, corner radius → not available here; the user does it on the screen (logo) or it does not exist yet (fonts, radius)
- colors of a page, funnel or email → the page/email tools, never the workspace theme

## Key assumptions

- Applying a new theme is ONE step: `workspace_personalization_apply_theme` builds the colors, adds them to the theme list as a new item, activates it and publishes it. The previous themes stay in the list. There is no draft and no separate publish.
- The approval card of that tool is the permission. It shows the preview of each enabled mode, the theme name, the contrast notice and one "Approve and publish" button. Never ask the user about light/dark, saving or publishing before calling it.
- Only the Colors and brand section is touched. The menu draft stays as it is.
- The account needs the Colors and brand tab. Without it the tools answer that the account does not have it: tell the user, do not look for a workaround.
- Only colors are copied from a reference. Never copy a third-party logo or name into `brand`; `brandName` is only what the user says.
- Screens that still use fixed colors do not follow the theme. Say so in the report.

## Execute guide

1. Pick the input of `workspace_personalization_apply_theme`, exactly one of:
   - the user pasted a DESIGN.md → `designMd`;
   - "like brand X" → `page_designs_list` for a catalog match, then `pageDesignId`. No match → write a short DESIGN.md yourself from the brand's public colors (a markdown table `Name | Value | Token | Role` with the brand color, page background, text and surface; or YAML frontmatter with `colors`) and send it as `designMd`. Say it was built from public colors and may differ from the brand's real palette;
   - only a color ("purple #820AD1") → `colors: { primary }`, plus `background`/`text` when the user gave them.
2. `name`: the brand or the user's wording ("Bank", "Purple 820AD1"), short.
3. `enabledThemes`: leave it out (both modes) unless the user named one: "only dark" → `["dark"]`, "only light" → `["light"]`.
4. Call it. The card appears; wait for the click. Do not describe the colors in text before it and do not print token JSON.
5. Rejected, or the user asks for a change ("darker", "swap the blue"): call it again with the adjusted input and a new card shows. Nothing was saved before.
6. Errors: `THEME_CONTRAST_TOO_LOW` → nothing was applied; offer another base color or design instead of editing tokens to force it. `THEME_LIMIT_REACHED` → the workspace has 30 themes; the user deletes one in Settings › Personalization › Colors and brand.
7. Fine adjustment of an EXISTING theme ("make the button darker in theme X") is not this flow: `workspace_personalization_get_draft` → `workspace_personalization_update_theme_draft` with just those tokens, then `workspace_personalization_publish` with `scope: "theme"` once the user asks.

## Report

Say what changed in terms the user sees ("main color is now purple, cards are white, the dark theme uses the Clickmax dark with the purple accent"), that the theme is already active and published, and where to find it (Settings › Personalization › Colors and brand). Mention that screens with fixed colors will not change.

## Warnings

- A design that describes only one theme (common with dark-only designs) leaves the other theme on Clickmax neutrals. Say so.
- Pairs between 3:1 and 4.5:1 are allowed but hard to read; the card says so.
- `replaceTokens: true` in `update_theme_draft` clears every color you did not send.
- `workspace_personalization_theme_from_design` with `save: true` replaces the colors of the ACTIVE theme in the draft; use `apply_theme` to add a new theme instead.
- `workspace_personalization_discard_draft` with `scope: "theme"` throws away every pending color change, the admin's too. Confirm first.

## Anti-patterns

- Asking "light or dark?", "save?" or "publish?" before `apply_theme`.
- Using `theme_from_design` with `save: true` to give the workspace a new theme.
- Inventing token keys or hex values instead of letting `apply_theme` build them.
- Copying a brand logo or name into `brandName`.
- Promising that the whole app will change color.

---

Clickmax skill revision: `3b54f86764a5`
