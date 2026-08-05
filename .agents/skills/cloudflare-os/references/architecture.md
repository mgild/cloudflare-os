# Architecture

## Package map

| Package | Role |
|---|---|
| `workshop-backend` | **The kernel.** Workspace DO (`overseer.ts`), agent loop (`agent.ts`), user DO (`user.ts`), HTTP entry (`server.ts`), auth, admin settings, blueprints, AI model routing. |
| `workshop-shared` | The client/server contract. `api.ts` (~2900 lines) is the RPC API; `gatekeeper.ts` (~1100) is the gatekeeper contract. Both are heavily doc-commented and are the canonical spec. |
| `workshop-frontend` | The shell. React + TanStack Router + Vite + Kumo UI + Phosphor icons. Pure SPA; talks to the backend over one persistent WebSocket carrying a Cap'n Web session. |
| `router` | The public origin. Serves frontend assets, routes `/api/*` and `/blueprint-screenshot/*` to the backend and `/gatekeeper/<name>/*` to whichever gatekeepers are bound. Doubles as the dev router (no `ASSETS` binding ⇒ proxy to Vite). |
| `gatekeeper-*` | One Worker per external service. See `gatekeepers.md`. |
| `mcp-shared` | Library behind `gatekeeper-mcp` and `gatekeeper-mcp-portal`: MCP client, OAuth chain, account DO base, resource-URL scope grammar, queued-action store. Not a Worker. |
| `configurator-ui` | Type-only helpers for optional gatekeeper resource-configurator UI modules. |
| `backend-utils` | Shared server utilities — notably `logger` and `observability-context`. |
| `error-reporting` | Vendor-neutral browser/Worker error event contract. |
| `typed-storage` | Typed wrapper over DO storage collections. |
| `integration-tests` | Cross-worker tests on real `workerd` (see `docs/integration-testing.md`). |

## Runtime topology

```
browser ── WebSocket (Cap'n Web) ──► router ──► workshop-backend
   │                                   │            ├── UserDurableObject        (per user)
   │                                   │            ├── OverseerDurableObject    (per workspace)
   │                                   │            │     ├── facet: gadget <id>      (Dynamic Worker, no net)
   │                                   │            │     └── facet: gatekeeper <id>  (installed by a gatekeeper Worker)
   │                                   │            └── AdminSettings DO         (deployment-wide)
   └── sandboxed iframe (gadget client.js) ─ postMessage Cap'n Web ─► its gadget facet
                                       └──► gatekeeper-* Workers  (/gatekeeper/<name>/*, OAuth callbacks)
```

Key Workers-runtime features this leans on — several were added to the runtime *for* this product:
**Durable Objects**, **Dynamic Workers** (user code loaded at runtime), **Facets** (nested DOs
inside a parent DO's storage/lifetime), and **Cap'n Web** (bidirectional object-capability RPC that
works in browsers over WebSocket, with promise pipelining).

## The workspace DO (`overseer.ts`, ~9500 lines)

The single biggest file in the repo, and the thing to read when in doubt. Shape:

- `OverseerImpl` — the real implementation, and the agent's host (`implements AgentHooks`).
- `OverseerDurableObject` — the DO wrapper.
- `OverseerClientInterface` / `UseOverseerInterface` — two RPC facades implementing `Overseer`. The
  `Use*` variants are the **restricted capability** handed to `use`-role collaborators; anything not
  on them simply isn't reachable. Same pattern for `GadgetClientImpl` / `UseGadgetClientInterface`.
- `GatekeeperClientImpl`, `ApprovalQueueImpl`, `SlashCommandAuthorizerImpl`.
- `AgentSpawnerGatekeeper` + `AgentSpawnerBindingImpl` — the binding that lets gadget code spawn agents.
- Loopback entrypoints (`GatekeeperLoopback`, `GatekeeperHookLoopback`, `AgentSelfLoopback`,
  `TransientStubLoopback`, `GadgetTailLoopback`, `CodeModeTailLoopback`) — how facets and dynamic
  workers call back into the kernel across the isolate boundary.

Facet naming: `gadgetFacetName(id)` is a storage key, so the pre-multi-gadget default gadget keeps a
legacy name. `getGadgetFacetFetcher(gadgetId, chatId)` returns a fetcher for the gadget's server
*as of a chat's proposed changes* when `chatId` is given — that's how you preview un-merged code.

## Code storage

All of a workspace's files live in **one Yjs doc**. Each file-owning workpiece has its own root
`Y.Map` (filename → `Y.Text`), named by `WorkpieceSummary.filesRoot` (usually the decimal workpiece
ID; the migrated legacy gadget uses `""`). `subscribeToCode()` streams whole-doc updates with a
version number; `updateCode(update, chatId?)` writes either mainline or a chat's live draft.

Version numbers matter to the agent: once a turn observes code at version N, the server tries to
hold that version for the rest of the turn (`observedCodeVersion` on tool calls, and the base
version recorded on `changes` messages).

## Persistence layout

- **User DO** (`user.ts`) — identity, password hash, connected accounts (OAuth tokens), configured
  AI models, preferred/quick model, avatar, workspace list, own blueprints, blueprint library,
  outputs index, onboarding state. `getGatekeeperClassFor()` here is the single chokepoint where
  admin-disabled gatekeepers/resources are enforced before any capability is minted.
- **Overseer DO** — everything workspace-scoped, incl. the `observers` collection.
- **AdminSettings DO** — authoritative `AdminConfig`; mirrors to one reserved KV key (`.adminConfig`)
  so hot paths read it with a single cheap KV get via `readAdminConfig(env)`. The DO is the only writer.
- **KV**: `BLUEPRINTS` (public blueprint lookup), `AVATARS`. **R2**: `BLUEPRINT_CONTENT` (code
  snapshots) and blueprint screenshots.

Blueprint propagation is one-way: Gadget DO → User DO → KV/R2, with a `dirty` flag and
`retryBlueprintPublish()` when a hop fails.

## Deployment / configuration

Everything optional is off by default, driven by env vars on the backend Worker
(`workshop-backend/src/env.d.ts` is the annotated list):

- **Auth**: `CF_ACCESS_AUD`/`CF_ACCESS_ISS` (Cloudflare Access SSO), `AUTH_GATEKEEPERS`
  (comma-separated vendor allowlist for "Continue with …"), `DISABLE_PASSWORD_AUTH`, `ADMINS`.
  Deliberately **not** in `AdminConfig`, so a compromised admin session can't change who can log in.
- **AI Gateway mode**: `CF_AI_GATEWAY` (+ `CF_AI_GATEWAY_ACCOUNT_ID`/`_API_TOKEN`, required) routes
  supported providers through Cloudflare AI Gateway with server-managed keys, so users need no keys
  of their own. Outside gateway mode every provider — including Workers AI — is BYOK.
  `ENABLE_CLOUDFLARE_LIMITS` turns on the free-tier limit + top-up flow. See `docs/ai-gateway-billing.md`.
- **Optional bindings**: `PRODUCT_ANALYTICS` (Pipelines), `FRONTEND_ERROR_REPORTER` +
  `FRONTEND_ERROR_RATE_LIMITER` (both required before reports dispatch), `BROWSER` (Browser Run,
  used for PDF/gadget export), `FLAGS` (Flagship feature flags; `DEV` short-circuits to dev defaults).
- **Gatekeeper service bindings** are intentionally *not* declared in `env.d.ts`. The backend
  discovers them generically by scanning env for the `GATEKEEPER_` prefix
  (`buildGatekeeperVendorMap`) and never names a specific gatekeeper. Installing a gatekeeper is
  purely a binding change — the router discovers them the same way.

Deployment paths: `pnpm run-local` (wrangler/workerd, data in `.wrangler/`), the hosted wizard at
`os.cloudflare.app/deploy`, the `cloudflare-os-starter` repo for real deployments, and eventually
plain `workerd` on your own servers. See `docs/public-server.md`.
