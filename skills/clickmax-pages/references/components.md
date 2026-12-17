# Components and contracts

`<script>` is stripped on import. Everything below is CSS-only or a declarative contract the runtime honors.

## Marker contracts

|Marker|What it does|
|-|-|
|`data-cx-section="<id>"`|Names a section so the recipe's structure can be verified. Every required id must appear at least once|
|`data-cx-cta`|Marks the link or button that advances the funnel. Without it the funnel shows "button click" as unavailable on this page even though the CTA renders fine — styling never implies intent|
|`data-cx-ingest-form`|Makes the runtime take over the form and record the lead|
|`data-cx-field="..."`|Maps an input to a CRM field|
|`data-cx-checkout`|Marks where the real checkout block is inserted|
|`data-cx-motion="..."`|Declares a safe entrance animation|

## Capture form

```html
<form data-cx-ingest-form id="lead-form">
  <label for="email">Your best email</label>
  <input id="email" type="email" name="email" data-cx-field="email" required />
  <button type="submit">I want the 15-minute routine</button>
</form>
```

Contract:

- exactly one `<button type="submit">`
- input types limited to `checkbox`, `email`, `hidden`, `tel`, `text` (single-select only)
- no `action`, `method`, or `formaction` attributes
- at least one field marked `data-cx-field="email"` or `data-cx-field="telephone"` (or `name="email"` / `name="telephone"`)
- other supported keys: `data-cx-field="name"` and `data-cx-field="lgpdApproved"`; any other key becomes a CRM custom field
- **one form per page** — two forms record the lead twice and make the funnel's form trigger ambiguous
- the runtime owns the submit: never send the lead from page JavaScript (`fetch`, submit handler, `preventDefault`, `cxs('lead', …)`). Only a submit of the marked form redirects to the funnel's next step; a lead sent from code is recorded and the visitor stays on the page

A plain `<form>` without the marker is rejected. Fix the markup; do not reach for a different tool.

Validation is native and costs nothing: `required`, `minlength`, and an email `pattern` that demands a top-level domain, with the field's `title` carrying the message shown. `type="email"` on its own accepts `ana@wrong`.

A real `<label for="...">` above every field. A placeholder is not a label — it disappears the moment someone types.

## Checkout

```html
<div data-cx-checkout></div>
```

Pass `offerId` on the same import. The server replaces the marker with the real checkout block and binds the offer.

- Never hand-write the payment markup. The runtime looks for specific ids, and a mistake there breaks charging with no visible symptom.
- One checkout per page.
- `offerId` with no marker, or a marker with no `offerId`, both come back as warnings — the block exists but nothing charges, or the offer is bound with nowhere to pay.
- Order bumps are attached after the page exists, and the call full-replaces the list.
- Selling through the workspace's Whop, Hotmart, Stripe, Pagar.me, PagBank, InfinitePay or Appmax account: same marker, `externalCheckout` instead of `offerId` — [external checkout](external-checkout.md). Native order bumps and `checkouts_set` do not apply.

## FAQ — `<details>`, never JavaScript

```html
<section data-cx-section="faq">
  <details>
    <summary>Do I need previous experience?</summary>
    <p>No. The first session starts from zero.</p>
  </details>
</section>
```

Native, keyboard-accessible, survives import. Style `summary` with a visible focus state and a rotation marker driven by `details[open]`.

## Capture form in a pop-up

Use only when there is a value exchange **before** the signup — the person wrote an idea, took a diagnostic, made a choice — so the micro-commitment is already made. For an ordinary lead magnet, the inline form converts better.

```html
<button type="button" class="cm-button-open-popup" id="open-capture">I want in</button>

<div class="cm-popup not-visible">
  <div class="cm-popup-overlay"></div>
  <div class="cm-popup-modal">
    <div class="cm-popup-close-button">✕</div>
    <h2>One step left</h2>
    <form data-cx-ingest-form id="lead-form"><!-- capture form contract above --></form>
  </div>
</div>
```

- The only modal/pop-up pattern: the [popup](#popup) contract and its rules apply (one `.cm-popup` per page, never style the root). Never a hand-made modal (`:target`, `href="#id"` + hidden `div`, `.modal` classes): the page editor cannot open or edit it, nor swap its form for the editor's lead form.
- Opener = `.cm-button-open-popup`, no `href` (`#id` jumps the page) and no `data-cx-cta` (the funnel exit is the form submit).
- The form stays in the DOM from load, so capture, the funnel's form trigger and its redirect work normally. Still one form per page, pop-up included.

## Section header

The most reusable block in a long page. Three parts, same order everywhere: a pill badge with the section label, the headline, and a subtitle whose desktop width fixes its line breaks. Repeating it verbatim across sections is what gives a long page a spine; redesigning the heading treatment per section is what makes it read as assembled from parts.

## Persistent conversion furniture

- **Urgency bar** at the very top, only when the deadline is real. Use the real countdown timer (see Interactive components below) — never fake the number as static text.
- **Fixed action bar** at the bottom with the price and the same CTA label as the hero. Compresses to label + CTA on narrow screens.
- **Progress meter** for a limited batch:

```html
<div
  role="progressbar"
  aria-valuenow="57"
  aria-valuemin="0"
  aria-valuemax="100"
  aria-label="Spots taken in the current batch"
>
  <span style="width: 57%"></span>
</div>
```

The number must be real. A fabricated scarcity meter is the fastest way to lose a buyer who comes back the next day and sees the same percentage.

## Interactive components

Six components hydrate via the platform's runtime bundle, already inlined into every published page — same classes/attributes the visual editor emits, no `<script>` needed. `pages_validate_html` catches the common mistakes below as warnings, never hard errors.

### Countdown/timer

```html
<div class="cm-stopwatch" id="promo-timer" timer-type="countdown" data-end-date="2026-12-31" data-end-time="23:59">
  <div class="cm-stopwatch-item visible-block" data-unit="hours"><div class="cm-stopwatch-value">00</div></div>
  <div class="cm-stopwatch-item visible-block" data-unit="minutes"><div class="cm-stopwatch-value">00</div></div>
</div>
```

- `id` unique on the page — the runtime keys its instance map by it
- `timer-type="countdown"` (or omitted) needs `data-end-date="YYYY-MM-DD"` + `data-end-time="HH:MM"`, or it starts at zero/expired
- only units carrying `visible-block` are shown; the import derives the editor's `data-show-<unit>` flags from them, so the timer keeps working after the page is opened and saved in the visual editor
- `data-unit`: `hours` \| `minutes` \| `seconds` \| `days` \| `weeks` \| `months` \| `years`

Per-visitor countdown (each visitor gets the same duration from their first visit): `timer-type="visitor-evergreen"` + `evergreen-duration-clock="HH:MM:SS"` (+ optional `evergreen-duration-days`), no end date; `evergreen-on-complete="reset"` (default) restarts, `"stop"` stops. On zero (fixed date or `stop`): `action-type="link"` + `data-action-link="https://…"` redirects.

### Accordion

```html
<div class="cm-accordion-item">
  <div class="cm-accordion-header">Do I need previous experience?</div>
  <div class="cm-accordion-content">No. The first session starts from zero.</div>
</div>
```

Toggled purely by class; header and content must share the same parent. No companion CSS needed.

### Popup

```html
<button class="cm-button-open-popup">See the bonus</button>

<div class="cm-popup not-visible">
  <div class="cm-popup-overlay"></div>
  <div class="cm-popup-modal">
    <div class="cm-popup-close-button">✕</div>
    <div class="bonus-card">...</div>
  </div>
</div>
```

```css
/* visual on the modal or a wrapper inside it — never on .cm-popup */
.cm-popup-modal {
  width: min(92vw, 480px);
  border-radius: 16px;
  background: #fff;
}
.cm-popup-overlay {
  background: rgba(0, 0, 0, 0.55);
} /* optional; keep it semi-transparent */
```

- contract: `div.cm-popup.not-visible > div.cm-popup-modal`, **only one `.cm-popup` per page** — a second one is silently inert
- **never style `.cm-popup`** — no CSS rule, no `style` attribute. The runtime already makes the root a transparent fixed full-screen layer; any background or size there covers the whole page when it opens (`pages_validate_html` warns `POPUP_ROOT_STYLED`)
- all visual styling goes on `.cm-popup-modal` or a wrapper inside it
- backdrop: optional `.cm-popup-overlay` before the modal, semi-transparent by default; if restyled, keep an `rgba` background
- keep `not-visible` on the root or it opens on load (skip only when `on-load="show"` is set on `.cm-popup-modal` on purpose)
- close: `.cm-popup-close-button` inside the modal
- capture form inside it → [capture form in a pop-up](#capture-form-in-a-pop-up)
- optional attributes on `.cm-popup-modal`: `on-load="show"`, `on-see="#targetId"`, `when-click="#targetId"`, `close-page="show"`

### WhatsApp button

```html
<a
  id="cta-whatsapp"
  class="cm-button"
  data-cx-whatsapp
  href="https://wa.me/5511999990000?text=Oi"
  target="_blank"
  rel="noopener"
  >Falar no WhatsApp</a
>
```

Digits only after `wa.me/`, with country code (10–15 digits); unknown number → ask, never invent one.

### Video pop-up and audio

```html
<div class="cm-video-popup">
  <img class="cm-video-popup-image cm-image" src="<cover>" alt="" />
  <div class="cm-video-popup-modal">
    <div class="cm-video-popup-overlay"></div>
    <div class="cm-video">
      <iframe
        class="cm-video-player"
        src="https://www.youtube.com/embed/<id>?enablejsapi=1&rel=0"
        allowfullscreen
      ></iframe>
    </div>
  </div>
</div>
<div class="cm-audio" data-has-audio="true">
  <audio controls class="cm-audio-player">
    <source class="cm-audio-source" type="audio/mpeg" src="https://…/audio.mp3" />
  </audio>
</div>
```

Click on the cover opens the modal; click on the overlay closes it.

### Order-bump toggle

```html
<input class="cm-checkmark-checkbox" type="checkbox" data-orderbump-id="<offerId>" />
```

Or `<button class="cm-checkmark-button" data-orderbump-id="<offerId>">`. `offerId` must match one of the ids passed to the checkout's order-bump list, or the toggle has nothing to attach to.

### Icon action

```html
<span class="cm-icon" action-type="open-link" action-link="https://example.com"></span>
```

`action-type` needs its matching attribute:

|`action-type`|Required attribute|
|-|-|
|`open-link`|`action-link`|
|`scroll-to`|`scroll-element` (an id)|
|`show-or-hide`|`data-show` and/or `data-hide` (comma-separated ids)|
|`open-popup` / `close-popup`|`popup-id`|
|`mark-complete`|`complete-element` (an id)|
|`nothing-happens`|none|

### Navigation

```html
<nav class="cm-navigation">
  <a class="cm-navigation-item" href="#pricing">Pricing</a>
</nav>
```

- in-page links: `href="#<id>"` pointing at an element with that exact, unique `id` (e.g. `<section id="pricing">`); the runtime scrolls to it smoothly, also inside the editor canvas and preview
- dropdown: `<div class="cm-has-dropdown">Label <div class="cm-submenu"><a class="cm-navigation-item" href="#faq">FAQ</a></div></div>`
- the editor turns these links into its own menu on the first load, so they stay editable in **Gerenciar Menu** and survive every save
- the mobile toggle button self-creates — never hand-write it

## Logo belt

Two identical strips side by side, the track translated by `calc(-100% - var(--gap))` so strip two ends exactly where strip one began. The strip must be wider than the viewport, or a gap opens at the end of the cycle. Wrap the animation in `prefers-reduced-motion` — when motion is reduced, show the first set statically.

## Video

### YouTube / Vimeo

An `<iframe>` from YouTube or Vimeo is the only plain embed that survives import. Give it a `title`, a bounded aspect ratio, and never autoplay with sound.

### VTurb

```html
<div data-cx-vturb="<videoId>" data-cx-vturb-script="<player.js url>"></div>
```

- Source = embed code the user pastes (Vturb panel → `</>` next to the video). No snippet in the conversation → ask for it; never invent, guess or rebuild ids/URLs
- `videoId` = `id` of its `<vturb-smartplayer>` (or legacy `<div id="vid_...">`), copied as is | `data-cx-vturb-script` = its `https://scripts.converteai.net/.../player.js` `src`
- server resolves the marker into the real `<vturb-smartplayer>`; the published page loads its player script on its own
- without `data-cx-vturb-script` → `videoId` must exist on the workspace's connected Vturb account (`vturb_players_list`), else the marker is dropped with a `VTURB_PLACEHOLDER_WARNING`
- a hand-written `<script>` for VTurb is always stripped — it never boots the player; the marker is the only working path
- one Vturb video per page: the same `videoId` twice leaves the second player empty
- page open in the editor → mounted `editor` `codemode.setVturbVideo(...)`, never re-import: add = `targetId`+`position`+`embedCode`; adjust = `componentId` (optional with ONE block) + only what changes — `embedCode` (swap video) | `css` (wrapper: max-width, width, margin, border-radius, border, padding, box-shadow; keep aspect-ratio) | `timerSeconds` (0 = off) + `showIds`/`hideIds` (`[]` clears). Move/remove the block = `moveComponent`/`removeComponent`; its content is protected from `editComponent`/`setComponentStyle`

### Watch-gate (optional)

Reveal or hide other elements once a timer elapses. Works on a plain YouTube/Panda/Bunny Stream/Clickmax iframe or on a VTurb marker:

```html
<iframe data-provider="youtube" id="unique-id" data-video-id="..." data-timer="00:05:00" data-cx-show="ctaId"></iframe>
<div data-cx-vturb="<videoId>" data-vturb-timer="300" data-cx-show="ctaId" data-cx-hide="lockId"></div>
```

- `data-cx-show` / `data-cx-hide`: comma-separated element ids to reveal/hide once the timer elapses
- the iframe path additionally needs `data-provider="youtube|panda|bunny|clickmax"` + `id` + `data-video-id` + `data-timer="HH:MM:SS"` (Bunny: `src` = `https://player.mediadelivery.net/embed/{libraryId}/{videoId}`, `data-video-id` = videoId)
- Clickmax (workspace video library): `src` = `https://video.clickmax.io/{videoId}`, `data-video-id` = videoId; the published page swaps it for a signed player, plays only on the workspace's own domains; when it can't play it shows "unavailable" and releases its gated elements at once
- the VTurb path additionally needs `data-vturb-timer="<seconds>"` on the same marker (plain seconds, e.g. `300` = 5 min); the marker stays as the player wrapper, so every attribute on it (id, class, gate) survives
- prefer `data-cx-show`/`data-cx-hide`; the legacy `component-to-show`/`component-to-hide` still work but are kept only for pages built by hand in the editor

## Images

### Reserved image slots

Real image unknown at authoring time (product photo, logo, person, scene) → MARK the place, never invent a URL:

```html
<img
  class="cm-image"
  alt="Produto em uso"
  data-cx-image-slot="hero"
  data-cx-image-hint="Foto do produto, 21:9"
  data-cx-image-kind="brand"
/>
<section data-cx-image-slot="mood" data-cx-image-hint="Escritório com luz natural, 16:9" data-cx-image-kind="ambient">
  …
</section>
```

- `<img>` slot → class `cm-image`, NO `src`, real `alt`. Background slot → same 3 attributes on the element; no `background-image` yet.
- `data-cx-image-slot` = id from `imageSlots` in the generation context (recipe + design); unique per page. Unmarked → `IMAGE_SLOT_MISSING` warning.
- `data-cx-image-hint` = what it shows + ratio (`21:9`, `4:3`, `1:1`). It becomes the editor placeholder ("Adicionar imagem · 21:9 · foto do produto") and sizes it.
- `data-cx-image-kind`: `brand` (logo, product, person — only from the user's library/upload, never stock) | `ambient` (scene/mood — stock search allowed).
- Empty slot: placeholder in the editor, hidden on the published page, listed in the first-publish review. Fill later in the editor with `codemode.setImageSrc` (see the editor workflow) — never by regenerating the block.

### Images with a real URL

- Use an asset the user supplied, or search a real, license-clear stock photo with `mcp__plugin_clickmax_clickmax__pages_images_search`. Never hand-write or guess a photo URL — a broken image in production is worse than a section with none.
- Hotlink the returned URL **verbatim** in `<img src>`: never re-host it, never edit its path or query.
- Search with concrete visual terms in the page's language ("mulher treinando academia"), never marketing abstractions ("sucesso").
- The `openverse` provider requires rendering `credit.author` and `credit.license` on the page. `picsum` returns random placeholders and is only acceptable when the user explicitly asked for placeholders.
- **Silent-fallback trap:** when the stock provider's key is missing or its quota is spent, the server answers with random Lorem Picsum photos instead of failing. If every result carries a Lorem Picsum credit while you asked for a topical search, those images are unrelated to the query — ship the section without a photo or ask for a real asset, and never present them as topical.
- Meaningful `alt` on informative images; empty `alt` plus `aria-hidden="true"` on decorative artwork.
- `sizes` must match the real slot width. A `sizes` smaller than the slot is the most common cause of a blurry page: the browser downloads the small variant and stretches it. The source needs at least twice the slot width.
- Never `loading="lazy"` on an image that enters the viewport by animation. The off-screen copies sit outside the lazy trigger's reach and render as empty boxes mid-cycle — the symptom looks exactly like a broken animation.
- Never bake copy into an image. It cannot be translated, searched, read aloud, or edited.

## Motion

```html
<h1 data-cx-motion="fade-up" data-cx-motion-duration="450" data-cx-motion-delay="80">…</h1>
```

- Presets: `fade-in` · `fade-up` · `slide-left` · `slide-right` · `scale-in` · `blur-up` · `reveal-circle` · `wipe-right` · `tilt-up` · `rotate-up` · `zoom-up`
- `data-cx-motion-duration` and `data-cx-motion-delay` are optional, in milliseconds
- `data-cx-motion-stagger="<preset>"` on a container animates its direct children one after another, 75ms apart (a child with its own `data-cx-motion` keeps it): `<ul data-cx-motion-stagger="blur-up">…</ul>`
- `reveal-circle` and `wipe-right` clip the element while it is visible: never on an element that has its own `clip-path`
- Runs once on entering the viewport, respects reduced-motion, and leaves content visible when unsupported
- **Text is born visible.** Never write a custom reveal toggle; without JavaScript it would hide the content permanently
- One entrance per section, chosen for it (text and media of the section, or its list items with `data-cx-motion-stagger`); vary it between sections instead of `fade-up` everywhere

## Accessibility floor

- One `h1`; heading levels in order after it, with no skipped levels.
- Every decorative element gets `aria-hidden="true"`.
- Visible keyboard focus on every interactive element — an outline with an offset, in a color legible against both the light and dark surfaces used on the page.
- Touch targets 48×48px minimum with 8px of clearance.
- Links and buttons describe their destination or action; never use a non-interactive element as a control.
- Contrast is checked against the section's real background, and information is never carried by color alone.
- `lang` on the document matches the copy's language.
- Anything that moves is wrapped in `prefers-reduced-motion`.
