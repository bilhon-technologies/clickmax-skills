---
name: clickmax-apps-external
description: Use when coding a Clickmax App hosted on your own server (OAuth install, installation token, panel iframe bridge, session token exchange), not in Max Maker.
---

## When this applies

The user writes, in their own repo and on their own host, a system that many workspaces install (a SaaS integration, an internal tool, a screen inside the Clickmax panel). The app is created by a person in **Settings > Connections**, **My apps** tab; everything after that is code on the app's server.

Not this skill:

- app or site hosted by Clickmax (code uploaded to a Max App, manifest `.clickmax/app.json`) → `clickmax-max-design`; there publishing creates the app, the credentials and the bridge files, so none of the flows below are hand-written
- one workspace, script or backend integration with no install flow → an **API key** (Settings > Connections, **API keys**) is simpler
- operating Clickmax data from an AI client → the Clickmax MCP itself, no app

## Key assumptions

- **Docs are the contract.** Exact parameters, response fields and error codes live in the docs pages below; read them with `mcp__plugin_clickmax_clickmax__docs_pages_get` (or `mcp__plugin_clickmax_clickmax__docs_search` first) before coding, and on conflict they win over this skill. Never guess an endpoint, grant type or field.

  |Need|Docs page path|
  |-|-|
  |OAuth, tokens, bridge, limits, full examples|`/reference/api/clickmax-apps`|
  |Install paths, Private vs Unlisted, per-installation permissions|`/features/settings/how-clickmax-apps-work`|
  |Creating the app in My apps (UI steps for the user)|`/features/settings/my-clickmax-apps`|
  |TypeScript SDK (`@clickmax/public-sdk`)|`/reference/api/sdk`|
  |API base, errors, rate limit, OpenAPI YAML|`/reference/api`|
  |Permission names and roles|`/reference/permissions`|

- **The person creates the app, not the code.** There is no API to create an app or read its secret. Ask the user to create it in **My apps** (name, Redirect URLs, Setup URL, Address in Clickmax, Requested permissions, Who can install) and to put the client ID and secret (`cxp_cs_…`, shown once) in their secret store as env vars. Never ask them to paste the secret into the conversation, never commit it, never send it to the browser.
- **Three tokens, three jobs.**

  |Token|Who acts|Use for|
  |-|-|-|
  |Installation token|the installation (no person)|background work, webhooks, sync; 10 min, renew anytime with `installation_id`|
  |Exchanged session token|the person through the app (installation permission AND person permission)|screens opened inside the panel|
  |Sign in with Clickmax (`openid profile email`, no `install`)|nobody|login only; the API refuses it|

- **Store `installation_id` per workspace.** It does not expire and reinstalling returns the same one; there is no refresh token anywhere. On `401` request a new token and retry once; `invalid_grant` on the token request = installation gone or suspended.
- **Install path decides what you know.** Install started in the app's system (authorize with `install` + PKCE `S256` + `state`) is the only path that ties the installation to an account in your system. Installs from Clickmax (install link, **Install** button, Private app auto-install) reach the Setup URL with an `installation_id` anyone can forge: verify it with the installation endpoint and the client credentials before storing.
- **Permissions are granted per installation.** Requested permissions are a ceiling; each workspace grants what the installer can, the rest stays pending until approved in **Installed apps**. A missing one fails with `missing_permission` and names the `capability`; the installation list shows `grantedCapabilities`/`pendingCapabilities`. Some operations need more than one permission (lead search by filters also needs Lists and segments › View).
- **An app owns no records.** With the installation token, "their own" permissions reach nothing: opportunities, calendar, conversations, tickets and custom objects need the "everyone's" variant. Apps never get Apps, API and MCP keys, People with access (Manage) or Account details (Manage), and never send through a person's connected WhatsApp, Instagram or email. Full list in the reference's limits section.

## Thought process

1. Classify the app: server integration only | screen inside the panel | screen also opened outside the panel | login only. This picks which flows to build.
2. Confirm the app exists in **My apps** with the right Redirect URL (exact port and path; `http` only on `localhost`/`127.0.0.1`/`[::1]` for local tests) and the permissions the features need. Missing → give the user the UI steps, wait.
3. Read the matching sections of `/reference/api/clickmax-apps` and copy the contract from there.
4. Prefer `@clickmax/public-sdk` for install code exchange, installation tokens and the installation list; it renews tokens itself. The panel bridge and session token exchange are plain `postMessage` + one `fetch` (examples in the reference).
5. Test locally with a loopback Redirect URL and a **Private** app installed in the user's own workspace before switching to **Unlisted**.

## Execute guide

### Server integration (install from your system)

- Connect button → server route builds the authorize URL with `scope` containing `install` (add `openid email` to know who installed), new PKCE verifier and `state` per click, kept server-side.
- Callback → check `state` against the session, exchange `code` (10 min, single use) with HTTP Basic client credentials, store `installation_id` + `workspace_id`.
- Each API call → installation token (`resource` = the API resource from the reference), `Authorization: Bearer` on the v0 API.
- Also handle installs from Clickmax if the app is Unlisted: Setup URL handler or periodic read of the installation list (120 req/min on those endpoints).

### Screen inside the panel

- The user fills **Address in Clickmax** (`https`, not a Clickmax origin) in **My apps**. Opening it needs **View and open installed apps**.
- Page: send `clickmax:ready`, read `clickmax:context` (theme, locale, workspace, installation, `surface`, brand colors); accept messages only from the panel origin and post only to it. Initial theme also arrives in the URL fragment `#clickmax_theme=`.
- Every server call: request a fresh session token over the bridge (60 s, one exchange) and send it in `x-clickmax-session-token`; cookies are blocked in the iframe.
- Server: token exchange with the client credentials; trust `workspace_id`/`installation_id` from the exchange response, never from the page. `invalid_grant` → tell the page to ask for a new session token; other errors are the server's fault.
- UX through the bridge, not inside the iframe: `clickmax:modal` for dialogs (an overlay drawn in the iframe darkens only the app), `clickmax:open` for contacts, opportunities, appointments and custom object records, `clickmax:toast`, `clickmax:navigate` so reload keeps the screen, `clickmax:close` with `refresh` from modals.
- Buttons on panel screens (`actions`) exist only for Max Maker apps.

### Same screen outside the panel

- No bridge: **Sign in with Clickmax** popup opened with a new random `state` per attempt → on return, reject the token unless `clickmax_state` equals that attempt's `state` (otherwise someone else's login can land in this session), then strip the fragment → same exchange, which also returns a renewal token (30 days rolling, 90 max). Keep it server-side or encrypted by the server; renew with the `app-refresh` token type.

## Report

- Start by naming the flow(s) built and which token each route uses.
- List what the user must do in **My apps** (URLs, permissions, Who can install) as UI steps, separate from the code.
- List env vars by name only. Never echo secret values.
- End with how to test locally (loopback URL, Private app) and which permissions an installer must approve.

## Warnings

- Session token: one exchange each. Caching it, or reusing one for parallel calls, fails with `invalid_grant`.
- Generating a new secret in **My apps** invalidates the old one at once for new token requests.
- Switching Unlisted → Private suspends other workspaces' installations (`suspended: app_private`).
- During Clickmax support access, apps do not open in the panel; the installation token still works.
- ID tokens are EdDSA (Ed25519); libraries limited to RS256 need it enabled.

## Anti-patterns

- Using the Sign in with Clickmax token, or the code-exchange `access_token`, to call the v0 API.
- Storing tokens instead of `installation_id`, or expecting a refresh token from the install flow.
- Trusting `installation_id` from a Setup URL, a query string or the iframe without checking it server-side.
- Requesting "their own" permissions for background work and reading empty lists as "no data".
- Copying Max Maker helpers (`startClickmax`, `clickmaxFetch`, `.clickmax/app.json`) into an externally hosted app; they exist only in Max App projects.
- Hardcoding a workspace or panel URL instead of the IDs returned by the token endpoints.

---

Clickmax skill revision: `1ee113e66433`
