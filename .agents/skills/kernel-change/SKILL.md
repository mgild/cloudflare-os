---
name: kernel-change
description: The review bar and structural rules for changing packages/workshop-backend and the packages/workshop-shared API — capability facades, storage schema and lazy migrations, provisional-change semantics, enforcement chokepoints, and how to split the work. Load before adding or modifying anything in the kernel or the client/server RPC contract, and when reviewing such a change.
---

# Changing the kernel

`workshop-backend` is the kernel, and `workshop-shared` is its published contract. Reviewers read
**every line** of both. This skill is what that review checks for; `AGENTS.md` is the source it comes
from.

Assume nothing here is stylistic. Each rule exists because breaking it either weakens the security
model or bakes a mistake into stored data that can't be taken back.

## Before you start

- **Scope the diff down.** Kernel lines are the scarce resource. Reuse an existing mechanism rather
  than adding a parallel one; if you find yourself introducing a second way to do something the
  Overseer already does, that's the design smell to resolve before writing code.
- **Split by concern.** A large change ships as several PRs. At minimum, group commits so
  `workshop-backend`/`workshop-shared` can be reviewed apart from UI changes.
- **Check the in-flight migration.** `plans/multi-gadget.md` describes the workspace/workpiece
  refactor that's still partly landed; a lot of legacy naming (`openGadget`, `newGadget`,
  `listGadgets`, `nextGatekeeperId`, `gatekeeperId` on capsules) means *workspace* or *workpiece*.
  Don't "fix" those names casually — they are storage keys and wire-compatible field names.

## Changing the API (`workshop-shared/src/api.ts`, `gatekeeper.ts`)

1. **Doc-comment every exported member** — types, consts, and functions, not just interfaces. These
   files are the spec that both the frontend and every gatekeeper author read.
2. **Never mirror an RPC interface with a hand-written interface plus `as unknown as`.** Derive from
   the real type, or rethink the design. This cast is a standing review rejection.
3. **Design for pipelining.** Methods that return a stub should *throw* on failure rather than
   return null, so callers can pipeline further calls onto the returned promise without awaiting
   (`openGadget`, `getGadget`, `newGadgetFromBlueprint` all do this). Where a caller needs to
   distinguish expected failures, carry a code — see `OPEN_GADGET_ERROR_CODES` /
   `createOpenGadgetError()`.
4. **Subscriptions** take a subscriber stub and return `Promise<RpcStub<{}>>` that the caller
   disposes to cancel; the implementation `.dup()`s the subscriber to keep it past the call, and
   cleans up on `onRpcBroken`. Deliver an initial snapshot, then increments (`entry()`/`removed()`
   plus `ready()` where the client needs to know the backfill ended).
5. **Denormalize display data that would otherwise wake a facet** (capsule `description`/`vendorId`,
   `BoundHookInfo`, `PreApprovableAction`) — and mark it clearly as display-only, trusted no more
   than the sender. Denormalized fields are never authority.

## The capability facades — the rule people miss

`Overseer` and `GadgetClient` each have **two** implementations in `overseer.ts`:

| Role | Classes |
|---|---|
| `build` (owner-equivalent) | `OverseerClientInterface`, `GadgetClientImpl` |
| `use` (render/interact/export only) | `UseOverseerInterface`, `UseGadgetClientInterface` |

The `Use*` classes `implement` the same interface, so **adding a method to `Overseer` will not
compile until you decide its `use`-role story** — allow it, or route it to `#deny()`. That
compile error is the design review; don't silence it by widening the interface or casting. Same
reasoning applies to `AdminApi`: it is minted by `getAdminApi()` after a single `#isAdmin()` check,
so its methods deliberately don't re-check — never expose an admin operation anywhere else.

Other chokepoints not to route around:

- `user.ts:getGatekeeperClassFor()` — the only place admin-disabled gatekeepers/resources are
  rejected, and it runs *before* any capability is minted. Gadget and agent code cannot reach it.
- `ApprovalQueue` — observations (`authorizeObservation`) and actions (`submitAction`/`applyAction`).
  Nothing with an external side effect may bypass it.
- `prepareChatBindings()` — the single turn-start point where chat binding names are minted/reused.
- Ambience is user/admin configuration only. A gatekeeper must never assert its own ambience.

## Storage (`makeOverseerStorage`, `typed-storage`)

The Overseer's schema is one `createTypedStorage()` call: `singletons` (scalars with defaults) and
`collections` (typed records with a primary key and optional unique/non-unique indexes). Read the
comments there before adding to it — several encode invariants that are not recoverable if broken:

- **`version` + `#migrateStorage()`** (run in the constructor) gate lazy migrations. Adding a
  migration means minting a new version and making the upgrade idempotent and crash-safe — a
  half-migrated workspace must be re-runnable, not corrupt.
- **`defaultGadgetId` must NEVER change** after workspace initialization, even if that gadget is
  deleted, because old records that omit a `gadgetId` are interpreted as referring to it.
- **The registry collection, not the data, enumerates.** `gadgets` is the source of truth for which
  gadgets exist: Yjs roots can't be deleted, so content can linger in (or be resurrected into) a
  deleted gadget's files root. Such content is inert precisely because nothing lists, loads,
  executes, or renders anything without a registry entry. Preserve that property.
- **`nextGatekeeperId` allocates IDs for every workpiece type**, despite the name.
- Facet names are storage keys (`gadgetFacetName()`), which is why the migrated legacy gadget keeps
  the bare name `"gadget"`. Renaming a facet orphans its storage.
- New singletons need a sensible default for existing DOs; new collections need to behave correctly
  when empty on old workspaces.

## Provisional-change semantics

Anything a chat can propose must honor the branch/merge model, or the user loses the ability to
reject the agent's work:

- Code edits with a `chatId` are drafts; `finalizeChatDraft` materializes them into a durable
  `changes` message, `mergeChanges` commits, `revertChanges` deletes.
- Created gadgets and added binding edges carry `chatId` until accepted (`createdGadgets`,
  `addedBindings` on the `changes` body). Revert must undo them; merge must clear the marker.
- Tools whose effects cannot be re-run must record their outputs in the chat log so replay and crash
  recovery reproduce them without acting again (`createGadget` → `{gadgetId, changeId,
  blueprintNotes}`, `setGadgetBinding` → the resolved edge, `webFetch` → the formatted result).
- Binding names are unique per workspace **including names held by another chat's pending gadget**.

If you add a new kind of workspace mutation, decide explicitly whether it is provisional, and make
revert actually reverse it.

## Two RPC systems

`cloudflare:workers` RPC (Worker↔Worker, DO facets) is imported in `overseer.ts` aliased as
`NativeRpcStub` / `NativeRpcTarget`; `capnweb` RPC (browser and gadget sessions) uses the unaliased
names. They are not interchangeable, and the native system does not yet implement `onRpcBroken`
(see the TODO in `server.ts`). Keep the aliasing convention in any file that touches both.

## Logging and reporting

Module-scoped logger with a stable dot-separated `component`; concrete `event` names; typed fields;
caught values passed as `error`. `reportIssue()` for failures that should also reach the external
Reporter. **Never log or throw secrets, prompts, tokens, headers, or request/response bodies** —
exception messages and stacks reach the Reporter. Details in the `cloudflare-os` skill's
`references/workflow.md`.

## Before you push

```bash
pnpm lint     # oxlint + recursive tsc --noEmit — exactly what CI enforces
pnpm build    # type checks, and runs the generators
pnpm test
```

Also: if the change touches deployable worker config, regenerate and review the release manifest
golden (`UPDATE_GOLDEN=1 node --test scripts/release-manifest.test.js`). If it touches cross-worker
behavior, see `docs/integration-testing.md` — those tests run on real `workerd` and have real
constraints (no fake timers, fixture gatekeeper rather than a real one, entry modules may export
only classes and the default handler).

## Review checklist

- [ ] Is there an existing mechanism this should reuse instead?
- [ ] Every new exported member of the shared API doc-commented?
- [ ] No mirrored interface + `as unknown as`?
- [ ] `Use*` facades: allowed or `#deny()`d, deliberately?
- [ ] Capability minted only downstream of the right chokepoint?
- [ ] Storage: default for existing DOs, migration versioned and idempotent, no renamed keys?
- [ ] Provisional path: does revert fully undo it, and does replay avoid re-acting?
- [ ] Stubs: `.dup()` what outlives the call, dispose what doesn't, `onRpcBroken` cleanup?
- [ ] Nothing sensitive in logs, errors, or reports?
- [ ] Diff split so the kernel can be reviewed apart from UI?
