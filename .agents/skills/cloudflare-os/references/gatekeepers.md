# Gatekeepers

A gatekeeper is a Worker that mediates *all* access between a gadget/agent and one external service.
"Like supercharged MCP servers": a clean Cap'n Web API, OAuth, narrow per-resource scoping, an audit
log of every call, and asynchronous human-in-the-loop approval with local simulation.

Canonical contract: `packages/workshop-shared/src/gatekeeper.ts` (read the JSDoc — it *is* the spec).
Authoring guide: `.agents/skills/write-gatekeeper/SKILL.md` + `SKELETON.md`. Load that skill before
writing or reviewing a gatekeeper implementation.

## Three-tier hierarchy

| Tier | Type | Scope |
|---|---|---|
| **Vendor** | `GatekeeperVendor` (a `WorkerEntrypoint`) | one per service; describes itself via `VendorDescription`, lists `SupportedResource`s, starts connect flows |
| **User/Account** | `GatekeeperUser` (`WorkerEntrypoint` with `ctx.props`) | one human's authenticated connection; token storage/refresh/revocation in a `UserAccount` DO |
| **Instance** | `Gatekeeper<Session>` (a DO **facet of the Overseer**) | per-resource, per-binding; hands out the Session API the gadget actually calls |

Discovery is by binding name: the backend and router both scan env for `GATEKEEPER_*`, so installing
a gatekeeper is purely a binding change. The vendor id is the lowercased suffix (`GATEKEEPER_GITHUB`
→ `github`), which is also the URL slug for its management app and its `/gatekeeper/<name>/*` routes.

## The seven responsibilities

1. **Auth** — OAuth (or equivalent) on behalf of the human; connected-account lifecycle.
2. **API design** — a capability-shaped TypeScript wrapper: one interface per logical resource, not a
   god-object with IDs on every method (a *specific* Google Doc, not `getDoc(id)`). **Design the API
   and stop for review before implementing the rest** — this is the delicate part. The JSDoc in
   `types.d.ts` is the agent's only documentation for the API.
3. **Fine-grained granting** — meaningful granularities only (service / project / issue — not
   individual fields). Each granularity is a `urlPattern` that `getGatekeeperClassFor()` matches.
4. **Logging & approvals** — reads call `authorizeObservation()`; anything with an externally visible
   side effect goes through `submitAction()` and must not happen until `applyAction()`.
5. **Caching** — cache remote content in DO storage; it both speeds up repeat reads and lets you
   expose a nicer API than the upstream shape (e.g. rich thread summaries where Gmail returns bare IDs).
6. **Simulation** — a submitted-but-unapplied action should read back as if it had happened, so the
   agent keeps going and the human batch-approves later. Either update the cache on submit (and
   repair on reject) or store pending actions separately and adjust reads at query time.
7. **Observer verification** — `getVerifier()` / `addObserver()` / `removeObserver()` so a
   collaborator can only observe data they could have read themselves. The methods are mandatory for
   type-checking; the *strategy* is a phase-2 security decision (`docs/observers.md` §9 has the
   decision table).

## Optional capabilities a gatekeeper can declare

- `autoProvisionsAccount` — mint an account with no OAuth flow (`GatekeeperVendor.createAccount()`
  takes no user identity). Admin then picks `disabled`/`optional`/`enabled` per vendor
  (`provisioning-policy.ts`). The account capability, not an asserted identity, is the authority
  thereafter. **A gatekeeper must never assert its own ambience** — only user/admin config can.
- `AccountDescription.singleton: {tsType}` — an agent singleton the Workshop folds into every chat's
  env as an ambient named binding (named by `suggestedBindingName`; see `prepareChatBindings`). Not
  bound into any gadget by default; the agent can wire it in with `setGadgetBinding` if needed.
- `providesUi` — a full-page management app at `/gatekeepers/<vendorId>` via `startAppUi({isAdmin})`.
  Orthogonal to singleton: either, both, or neither.
- `providesAuth` — eligible to drive sign-in when allowlisted in `AUTH_GATEKEEPERS`
  (`docs/oauth-signin.md`).
- Resource configurator UI — an in-Workshop picker for choosing a specific resource
  (`configurator-ui`, built by `scripts/build-gatekeeper-configurator.mjs`).
- `SlashCommandProvider` — contribute `/commands` to the chat composer.
- `HookController` / `HookInitiator` — push events that wake a gadget (email arrival, schedule fire).
- `getAutoApprovableActions()` — action kinds the user may pre-approve.

## Shipped gatekeepers

**External services (OAuth):**
- `github` — repos/issues/PRs; also a sign-in provider (sign-in grant requests only
  `read:user user:email` and is discarded after reading the primary verified email).
- `google` — Docs/Drive/Gmail/Calendar; also a sign-in provider (`openid`, `userinfo.email`,
  `userinfo.profile`).
- `cloudflare` — Cloudflare API; also a sign-in provider, and the account used by the optional AI
  Gateway billing/top-up flow.
- `notion` — pages and databases (public integration).
- `confluence` — Atlassian Cloud spaces, pages, blogs, comments, labels, attachments; bodies
  converted to/from Markdown (OAuth 3LO).
- `linear` — issues via Linear's GraphQL API (`linear-api.ts` is a thin HTTP wrapper; normalization
  into Session shapes happens in `linear.ts`).
- `slack` — **read-only**: channels, DMs, threads, members, search. Never sends or modifies.
- `supabase` — Management API; **project** granularity recommended (Postgres + auth + storage + edge
  functions), with read-only and write SQL behind the approval queue.
- `spotify` — catalog search, library/playlists, follows, and playback control on Connect devices.
  Two granularities: whole account, and narrower.
- `zoominfo` — GTM API, single whole-account resource (OAuth + PKCE).
- `homeassistant` — long-lived access token + URL instead of OAuth (every HA instance has its own
  URL and LLATs don't expire). Read state, call services, edit Lovelace, render templates, history.

**MCP:**
- `mcp` — the user pastes any MCP endpoint; the gatekeeper runs OAuth discovery and turns each tool
  into a typed session method. One Worker covers every MCP server.
- `mcp-portal` — one admin-configured portal URL; everyone reaches every org-approved server through
  it and no user ever types an endpoint.
- Both are built on `packages/mcp-shared`. **The trust boundary is `tools.ts`, and nothing outside it
  reads a tool's annotations**: `readOnlyHint: true` runs as an observation, everything else is
  queued for approval, and auto-*applying* a write additionally requires a `vetted` endpoint — which
  only the portal can produce (`MCP_PORTAL_TRUST_ANNOTATIONS`). Always pass `sdkFetch(...)` to SDK
  OAuth operations so endpoint and SSRF checks survive redirects.

**Gatekeepers that *are* the service:**
- `email` — a Cloudflare Email Worker. A gadget receives mail at `<name>@<host>` via a hook; the
  resource URL scheme is `…/gatekeeper/email/mailbox/<name>`.
- `context` — the **Context Library**. Auto-provisioned account providing an agent read singleton
  (`getSession()`, `getAgentCatalog()`) plus a management UI. Collections are **private**
  (single-account) or **public** (admin-authored, readable by everyone, auto-enabled). State lives in
  `ContextCollectionDurableObject`, `UserLibraryDurableObject`, `LibraryRegistryDurableObject` plus a
  KV namespace, all namespaced by `sharingDomain` so several workshops can share one instance. Its UI
  is a single-file React SPA in `app/` bundled into `src/generated/app.txt`.
- `scheduler` — **Scheduled Tasks**. Auto-provisioned ambient singleton for registering persistent
  workspace callbacks (intervals, wall-clock recurrences, one-shots), delivered from one shared alarm
  in an account-scoped `ScheduleDriver` DO, plus a read-only management app at `/gatekeepers/scheduler`.

**Vendorless (kernel-provided) binding types**, created by `Overseer` rather than a gatekeeper
Worker: **AI model** bindings (`newAiModelGatekeeper`) and **agent spawner** bindings
(`newAgentSpawnerGatekeeper`, implemented by `AgentSpawnerGatekeeper` in `overseer.ts`).

## Setup

Each gatekeeper's README documents its OAuth app registration. In dev, client id/secret are seeded
from shell vars by `run-dev-server.js`. The deploy wizard's per-gatekeeper inputs default to
`CLIENT_ID`/`CLIENT_SECRET` secrets; override with a `deploy-inputs.json`, or list the package in
`NO_DEFAULT_CRED_INPUTS` (`scripts/release/manifest-lib.mjs`) when it takes no third-party OAuth
credentials — a spurious required secret makes a gatekeeper uninstallable.
