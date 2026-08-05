# Working in this repo

`AGENTS.md` is the authoritative conventions document — read it before changing code. This file is a
navigational summary plus the traps that actually bite.

## Commands

```bash
pnpm run-local        # whole stack on wrangler/workerd -> localhost:8787, data in .wrangler/
pnpm dev-server       # dev backend + router (run-dev-server.js); proxies to Vite
pnpm dev-client       # Vite frontend -> localhost:3000
pnpm build            # recursive build = TypeScript type checks; runs generators first
pnpm test             # node --test scripts/*.test.js + per-package tests
pnpm lint             # lint:check (oxlint) + types:check (recursive tsc --noEmit) — what CI enforces
pnpm lint:fix
```

**pnpm, never npm.** Generated artifacts (`src/generated/format-blueprints.ts`, gatekeeper
configurator bundles, `app.txt`) are gitignored and rebuilt by `build`/`types:check`/`test`.

Linting notes: oxlint config in `.oxlintrc.json` with `correctness` + `suspicious` as errors. Unused
imports and locals are errors; unused function parameters and caught errors are not. Some rules
(e.g. `no-shadow`) are warnings for incremental cleanup and don't block CI. Type-aware rules are
intentionally off (tsgo's `rootDir`/`baseUrl` requirements conflict with cross-package source
imports), so `no-floating-promises` is not enforced — which suits RPC promise pipelining, where
unawaited promises are the point.

## Review expectations

- `workshop-backend` is the **kernel**; reviewers read every line, and every line of API changes in
  `workshop-shared`. Keep kernel diffs small and elegant; split large changes by concern into
  separate PRs, and at minimum group commits so backend/shared can be reviewed apart from UI.
- Doc-comment **every** exported member of the `workshop-shared` public API — types, consts, and
  functions, not just interfaces.
- Never hand-write an interface that mirrors an RPC interface plus an `as unknown as` cast. Derive
  from the real type, or rethink the design.
- Prefer reusing an existing mechanism over adding a parallel one.
- External contributions are limited to small, trivially-verified fixes (see `CONTRIBUTING.md`).

## Cap'n Web traps

1. **Pipeline.** If an RPC returns a stub, don't await it — use the promise as the stub. You can
   also pass an unresolved promise as an argument; it's resolved server-side before delivery. Read
   `packages/workshop-shared/node_modules/capnweb/README.md`.
2. **Dispose.** Stubs leak server-side resources. `stub[Symbol.dispose]()`, or `using`. In React, a
   stub obtained in `useEffect` must be disposed in the cleanup function.
3. **Never put a raw stub in `useState`.** All stubs look callable, and `setState` calls a function
   argument to compute the next state. Wrap the stub in an object.
4. **Subscribe before you read.** Initiate `subscribeToChat()` / `subscribeToActions()` before
   `listChats()`/`getChatHistory()`, or you can miss events in the gap. You don't have to await the
   subscribe call — just issue it first.
5. **`.dup()` long-lived callbacks** and watch `onRpcBroken`; a stub received as a parameter is
   implicitly disposed at the end of the call.

## Logging (`@gadgets/backend-utils/logger`)

Module-scoped logger with a stable dot-separated `component` (and `vendorId` for gatekeepers):

```ts
const logger = createLogger<GitHubLogFields>({component: "gatekeeper.github", vendorId: VENDOR_ID});
logger.warn("failed to notify credential expiry",
    {event: "credentials.expiry.notify.failed", error: err});
```

Concrete event names, typed fields, one indexed object per call; module/child fields are inherited.
Use immutable `logger.with(fields)` for object-owned context, and prefer module/object loggers over
passing loggers as parameters. For bounded operation context needed by deep helpers, use
`createObservabilityContext` from `@gadgets/backend-utils/observability-context` — re-establish it
per operation; it does not cross RPC, hibernation, or restart, and needs `nodejs_als`/`nodejs_compat`.

Pass caught values as `error`; the helper normalizes `Error`s and primitives and adds stacks. Keep
that normalization small — don't traverse causes or copy arbitrary properties. Levels: `error` needs
attention, `warn` continues best-effort, `info` is notable lifecycle, `debug` is breadcrumbs.

`reportIssue(failureSite, caught, options?)` from `@gadgets/backend-utils/error-reporting` also
dispatches to the optional external Reporter; it no-ops without the `ERROR_REPORTER` binding.
Frontend reporting is separate and opt-in: `@gadgets/error-reporting`,
`VITE_FRONTEND_ERROR_REPORTING=true`, `POST /api/client-errors`, dispatching only when both
`FRONTEND_ERROR_REPORTER` and `FRONTEND_ERROR_RATE_LIMITER` are bound.

## Testing

Most packages have no unit tests yet. `packages/integration-tests` runs real cross-worker tests on
`workerd` — read `docs/integration-testing.md` before adding to it. Findings baked into its design:
fake timers can't work there; the overseer's own logic is tested against a *fixture* gatekeeper, not
a real one; storage isolation is by convention; wrangler and workerd versions are coupled; worker
entry modules may export only classes and the default handler.

## Release pipeline (`scripts/release/`)

- `build-release.mjs` — bundles every deployable worker byte-identically (wrangler dry-run, pinned
  wrangler), builds the Access-mode frontend, and generates the release manifest from each package's
  `wrangler.jsonc` with account-specific values replaced by placeholders (`$ACCOUNT_ID`,
  `$WORKER_NAME(...)`, `$SECRET(...)`, `$PUBLIC_BASE_URL`).
- `upload-release.mjs` — mirrors to R2 content-addressed, manifest last. `--candidate` puts the
  manifest under `candidates/<id>/` (invisible to the deploy service) for e2e verification.
- `promote-release.mjs` — copies the verified candidate's manifest to `releases/<id>/`. Publishing is
  that single all-or-nothing copy. Not isolated against concurrent promotions, so CI serializes
  promotes with a GitLab resource group; the script skips candidates a later release superseded.
- The manifest has a golden-file test: after an intentional change,
  `UPDATE_GOLDEN=1 node --test scripts/release-manifest.test.js` and review the diff.
- Deploy-wizard inputs default to OAuth `CLIENT_ID`/`CLIENT_SECRET` per gatekeeper; override with a
  per-package `deploy-inputs.json`, or add to `NO_DEFAULT_CRED_INPUTS` in `manifest-lib.mjs` when the
  gatekeeper needs no third-party credentials (an unfilled required secret blocks Install).
- Backend instance-state vars (`ADMINS`, `DEPLOY_URL`, …) are injected by the deploy service at PUT
  time, never manifest-templated.

## Where to look first

| Task | Start here |
|---|---|
| Change the client/server API | `workshop-shared/src/api.ts` (+ doc comments), then `overseer.ts` facades |
| Workspace behavior, bindings, facets, approvals | `workshop-backend/src/overseer.ts` |
| Agent behavior, prompts, tools | `workshop-backend/src/agent.ts` (+ `agent-compaction.ts`, `agent-catalog.ts`) |
| Users, accounts, models, blueprint library | `workshop-backend/src/user.ts` |
| HTTP entry, WebSocket upgrade, endpoints | `workshop-backend/src/server.ts` |
| Admin panel semantics | `admin-config.ts`, `admin-settings.ts`, `provisioning-policy.ts` |
| A new gatekeeper | `.agents/skills/write-gatekeeper/`, `workshop-shared/src/gatekeeper.ts` |
| Sharing/permissions | `sharing.ts` + `docs/sharing.md` + `docs/observers.md` |
| Frontend behavior | `workshop-frontend/src/` — routes in `src/routes/`, big ones are `ChatInterface.tsx`, `GadgetEditor.tsx`, `GadgetUI.tsx`, `ShareModal.tsx`, `Connections.tsx`, `AdminPage.tsx` |
