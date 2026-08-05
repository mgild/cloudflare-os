# Security model

The product's central claim is that a non-technical user can "go nuts" — build and run arbitrary
AI-written code — and nothing bad happens. Four mechanisms carry that claim.

## 1. Sandboxing

- **Gadget server** runs in a Dynamic Worker (a DO facet) with internet access *disabled*. It can
  reach only what its `env` bindings expose. No `fetch()` to the outside.
- **Gadget client** runs in a sandboxed iframe with a restrictive `Content-Security-Policy`. Its only
  channel is a Cap'n Web session over `postMessage()` to the parent frame, which reaches its own
  server DO and nothing else. Modal dialogs (`alert`/`confirm`) are unavailable.
- **Gatekeeper UIs** (management apps and resource configurators) are Workshop-owned opaque-origin
  `srcDoc` frames talking over MessagePort/postMessage; the host accepts messages only from the known
  frame window with origin `null`. No direct cross-origin reporting from a gatekeeper domain.
- Because the platform controls the whole channel, a bug in a gadget cannot leak another user's
  data — every user runs their own private instance.

## 2. Capability-based access control

Agents and gadgets start with access to **nothing**, even when the workspace's owner has many
connected accounts. Access arrives only by explicit *introduction*:

- pasting a link → a capsule (creates a gatekeeper and grants it for that chat),
- picking a resource in the UI,
- the agent asking via `requestConnection` and the user accepting,
- an admin/user enabling an auto-provisioning gatekeeper, which yields an ambient singleton.

This is the deliberate contrast with MCP-style harnesses where every configured server is ambiently
available in every chat.

Enforcement chokepoints worth knowing:

- `user.ts:getGatekeeperClassFor()` — the single place where admin-disabled gatekeepers/resources are
  rejected *before* a capability is minted. Gadget and agent code cannot reach it directly.
- `AuthenticatedApi.getAdminApi()` — the admin check happens once when the capability is minted;
  methods on the returned stub don't re-check.
- `UseOverseerInterface` / `UseGadgetClientInterface` — the `use` role is a *different, smaller
  object*, not a permission flag consulted per call.
- A gatekeeper may never assert its own ambience; only user or admin configuration can.

## 3. Approval queue with asynchronous human-in-the-loop

The genuinely novel piece. Traditional HITL blocks the agent until a human approves, which is why
people end up auto-approving everything. Here:

1. Read-only calls go through `authorizeObservation()` and are logged.
2. Anything with an external side effect is `submitAction()`ed and **not performed**.
3. The gatekeeper **simulates** the outcome locally, so subsequent reads see the world as if the
   action had landed and the agent keeps working.
4. The human reviews later — one by one or in bulk — and `applyAction()` runs the real thing;
   rejection tells the gatekeeper to unwind its simulation.

`ActionDescription`/`ActionKind` describe each action; an author may mark a kind `autoApprovable`,
which lets the user enable a workspace-wide auto-approval rule per gatekeeper
(`setAutoApprovedActionKind`, `auto-approval.ts`). Enabling a rule also applies matching pending
actions immediately. For MCP, the trust decision is centralized in `mcp-shared/tools.ts`:
`readOnlyHint: true` ⇒ observation, everything else ⇒ queued, and auto-applying a write additionally
requires a `vetted` endpoint that only an admin-configured portal can produce.

## 4. Sharing, roles, and observers

**Roles**: `build` (owner-equivalent, modulo owner-only exceptions in `docs/sharing.md`) and `use`
(render/interact/export + basic metadata). Nobody may grant above their own effective role.

**Permission graph** — not a list. Edges point sharer → recipient; effective role is the maximum
reachable from the owner, each edge granting `min(edge role, sharer's effective role)`. The owner is
the implicit root at `build`. Revocation is **lazy**: removing an edge invalidates everything
reachable only through it, transitively. `previewRemoveCollaborator` / `previewRevokeShareLink` show
who would be affected; `keepUsers` re-roots the ones you want to keep with fresh edges from the
caller. Live sessions are terminated on revocation.

**Share links**: the server generates a random 128-bit key and stores only its HMAC-SHA-256 hash —
the raw key is never persisted. One link can back several secrets (`newShareLinkKey`); revoking the
link revokes them all.

**Observers** (`docs/observers.md` — 555 lines, the definitive treatment). Problem: a collaborator
opening a shared gadget may see data the gadget read through *the owner's* credentials. Solution:
each observer must prove they could read it themselves. The Overseer keeps an `observers` collection;
the User DO mints a verifier for a chosen account; each gatekeeper implements
`getVerifier()`/`addObserver()`/`removeObserver()` and applies forward exclusion in
`authorizeObservation()`; observers are removed when sharing changes. `listObserverRequirements(role)`
tells the sharer what the recipient will have to verify *before* anything is granted, and
`ObserverConfigCallback` is how a non-owner picks accounts at open time. Per-gatekeeper strategy
selection has a decision table in §9 of that doc.

## Authentication (`docs/oauth-signin.md`, `src/auth/`)

Three mutually compatible modes, all env-driven and deliberately outside `AdminConfig` so a
compromised admin session cannot change who may log in:

- **Password** — client-side hashing with `SERVICE_SALT`; see `PublicApi.login()`. Disable with
  `DISABLE_PASSWORD_AUTH` (only honored when at least one auth gatekeeper is allowlisted, so nobody
  gets locked out).
- **Auth gatekeepers** — `AUTH_GATEKEEPERS` allowlists vendor ids that also advertise `providesAuth`
  (google, github, cloudflare today). Identity is the **verified email**; the sign-in grant requests
  minimal scopes and is discarded right after reading it. Resource scopes are requested separately
  and incrementally (`ensureAccountResources`).
- **Cloudflare Access** — `CF_ACCESS_AUD` + `CF_ACCESS_ISS` for SSO deployments.

`ADMINS` (a list of usernames) designates deployment admins.

## Logging discipline

Never log secrets, prompts, headers, tokens, or request/response bodies — this applies to log fields,
error-reporter attributes, and thrown exception messages alike (exception messages and stacks reach
the external Reporter). Frontend reports and frame metadata are diagnostic only and never convey
identity or authority; automatic capture belongs only in trusted first-party surfaces, never in
gadget or user-authored code.
