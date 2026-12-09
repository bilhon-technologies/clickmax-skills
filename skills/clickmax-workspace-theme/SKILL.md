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

- Draft → publish, like the menu. Saving only fills the draft the admin also sees on the screen; members see it after `workspace_personalization_publish` with `scope: "theme"`.
- Only the Colors and brand section is touched. The menu draft stays as it is, and publishing `theme` does not publish the menu.
- The account needs the Colors and brand tab. Without it the tools answer that the account does not have it: tell the user, do not look for a workaround.
- Only colors are copied from a reference. Never copy a third-party logo or name into `brand`; `brandName` is only what the user says.
- Screens that still use fixed colors do not follow the theme. Say so in the report.

## Execute guide

1. `workspace_personalization_get_draft`. If `document.theme` already has tokens, tell the user the new theme will replace them (`theme_from_design` with `save: true` replaces the tokens; `enabledThemes`, `defaultTheme` and `brandName` stay).
2. Pick the input of `workspace_personalization_theme_from_design`, exactly one:
   - the user pasted a DESIGN.md → `designMd`;
   - "like brand X" → `page_designs_list` for a catalog match, then `pageDesignId`. No match → write a short DESIGN.md yourself from the brand's public colors (a markdown table `Name | Value | Token | Role` with the brand color, page background, text and surface; or YAML frontmatter with `colors`) and send it as `designMd`. Say it was built from public colors and may differ from the brand's real palette;
   - only a color ("purple #820AD1") → `colors: { primary }`, plus `background`/`text` when the user gave them.
3. Call it WITHOUT `save` and show the preview: the main colors per theme (brand, background, cards, text), which theme the design came from (`sourceMode`; the other one keeps Clickmax neutrals with the brand color) and every `warnings` item that matters. Never print token JSON.
4. `errors` not empty (a pair under 3:1): nothing can be saved. Offer another base color or design instead of editing tokens to force it.
5. User confirms → call again with `save: true`; check `saved: true`. Fine adjustments after that (one token, "make the text darker") → `workspace_personalization_update_theme_draft` with just those tokens.
6. Ask before `workspace_personalization_publish` with `scope: "theme"`, unless the user already asked to publish. Publishing is refused under 3:1 contrast.

## Report

Say what changed in terms the user sees ("main color is now purple, cards are white, the dark theme uses the Clickmax dark with the purple accent"), whether it is published or still a draft, and where to review it (Settings › Personalization › Colors and brand). Mention that screens with fixed colors will not change.

## Warnings

- A design that describes only one theme (common with dark-only designs) leaves the other theme on Clickmax neutrals. Offer to adjust it.
- Pairs between 3:1 and 4.5:1 are allowed but hard to read; list them from `warnings` and let the user decide.
- `replaceTokens: true` in `update_theme_draft` clears every color you did not send.
- `workspace_personalization_discard_draft` with `scope: "theme"` throws away every pending color change, the admin's too. Confirm first.

## Anti-patterns

- Saving without showing the preview first.
- Inventing token keys or hex values instead of using `theme_from_design`.
- Publishing right after saving without the user's go-ahead.
- Copying a brand logo or name into `brandName`.
- Promising that the whole app will change color.

---

Clickmax skill revision: `08e608b5cc99`
