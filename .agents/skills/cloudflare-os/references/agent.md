# The agent

`packages/workshop-backend/src/agent.ts` (~3200 lines). `runAgent()` is the loop; `OverseerImpl`
implements `AgentHooks`, so every tool ultimately calls back into the workspace DO. Inference goes
through `@earendil-works/pi-ai` (`ai-invoke.ts`, `ai-models.ts`, `ai-gateway.ts`).

It is a **Code Mode** agent: instead of one tool per integration, it writes JavaScript and runs it.
It is also fully general-purpose — plenty of chats never produce a gadget at all.

## Tools

| Tool | Notes |
|---|---|
| `readFile` / `writeFile` / `editFile` | Take a `gadget` (binding name) + `filename`. Older workspaces have a `defaultGadgetId` fallback; new code should always pass the name. |
| `executeCode` | The core. Takes a complete ES module exporting `export default async function(self, env, ctx)`. `env` holds the chat's bindings, `ctx` is the Workers execution context (incl. `ctx.restore()`), `self` points back at the chat thread. Output streams as `toolOutputDelta`. |
| `describeBinding` | Get the TypeScript API of one binding by name. This is how the agent learns a gatekeeper's Session interface — the JSDoc in the gatekeeper's `types.d.ts` is the documentation it reads. |
| `createGadget` | `{title, bindingName, blueprintId?}`. Provisional to the chat. Records `{gadgetId, changeId, blueprintNotes}` because a creation can't be re-run during replay. |
| `setGadgetBinding` | Wire one of the chat's bindings into a gadget's own binding list (provisional; recorded in `addedBindings`). |
| `setBindingHook` | Point a binding's hook at a gadget entrypoint, or clear it. |
| `listBlueprints` | The owner's blueprints + library + deployment featured set. |
| `listConnectableResources` | Resource patterns for a vendor — surfaced on demand, deliberately *not* in the system prompt. |
| `requestConnection` | `{vendorId, resourceUrl?, reason, bindingName}` → an accept/deny card. Non-blocking: the turn ends; accept resumes the agent, deny doesn't. |
| `webFetch` | `{url, raw?}`; output stored (YAML frontmatter + body) so replay never re-fetches. `web-fetch.ts`. |
| `observeUserChanges` | Should never appear in logs unless the agent misunderstands it. |
| `giveUp` | Explicit failure. |

Legacy tool names appear in old logs only: `saveCapsuleAsBinding` (predecessor of
`setGadgetBinding`, from before named chat bindings).

## What the system prompt teaches

`SYSTEM_PROMPT` in `agent.ts` is the authoritative statement of the gadget programming model — read
it before changing anything about how gadgets are written. It covers:

- Workspaces contain any number of gadgets; a new workspace has none, so `createGadget` first.
- **Always consider a blueprint first.** Users ask for "a doc", "a tracker", "a deck" — every one of
  those is a request for a new gadget, and so a prompt to check `listBlueprints`. Having an existing
  gadget in the workspace does not make the request an edit to it.
- `server.js` exports `class Gadget extends DurableObject` (no fetch handler — routing is automatic;
  DO KV + SQLite storage available). `client.js` runs in the iframe with a global `gadget` stub.
  No `index.html`; the UI is built entirely from JS.
- No `fetch()` to the internet, no `alert()`/`confirm()` (the iframe sandbox forbids modals), no
  print/export UI (`@media print` CSS only — export is platform-owned).
- Server→client subscriptions: pass functions over Cap'n Web, `.dup()` the callback stub to keep it
  alive, use `onRpcBroken` to drop disconnected subscribers. Don't import `RpcTarget` in `client.js`
  (already there); import it from `cloudflare:workers` in `server.js`.
- Design tips: persist state in DO storage (memory is cache only), assume multiple clients, assume
  no client-side session, keep a `README.md` in the gadget for future agents.
- **Persistent stubs**: hooks that fire in the future need `ctx.restore(params)` plus a
  `[restore](params)` method on the gadget class (symbol-named so it isn't exposed over RPC).
  Usually registered once from `executeCode`, not from gadget code.

`SPAWNER_SYSTEM_PROMPT` is the variant for programmatically spawned agents: the first message is
from an automated system, and any later messages are from a human adding requests.

The prompt is assembled from slots at runtime: base prompt + deployment `instanceInstructions`
(admin-configured) + a rendering of the workspace's gadgets (files and bindings, with env names) +
the connections section + always-available resources.

## Chat bindings and naming

The agent addresses everything by `env` name. Names are minted at a single turn-start chokepoint,
`prepareChatBindings` in `overseer.ts`, which folds together:

- the workspace's default binding list (per-gadget bindings),
- capsules pasted into messages (stamped with a `bindingName`; an existing name for the same
  workpiece is reused rather than minting a second),
- ambient singletons from auto-provisioned gatekeepers,
- resources granted by an accepted `requestConnection`,
- for spawned agents, the spawner's snapshotted seed layer *only*.

Reading a binding in `executeCode` (`getSession`/`getAgentCatalog`) is recorded as an observation.

## Compaction (`agent-compaction.ts`)

Long chats are summarized rather than truncated. Compaction triggers at 85% of the input budget and
targets 30% for retained messages. The canonical history keeps every message so the UI can page
back; only agent *replay* starts at the checkpoint. Budgets come from `getModelTokenLimits()` —
`SUGGESTED_MODELS` supplies context window and output limit, defaulting to a 128k window. The
summarization prompt explicitly tells the model to ignore instructions inside the transcript it is
summarizing. `/compact` runs it on demand and reports `nothingToCompact` when there's nothing before
the newest message.

## Replay and crash recovery

The persisted chat log is the source of truth for reconstructing model messages. Tools whose effects
can't be re-run record their outputs (`createGadget` → `{gadgetId, changeId, blueprintNotes}`,
`setGadgetBinding` → the resolved edge, `webFetch` → the formatted result, `listBlueprints` /
`listConnectableResources` → their text). This also lets recovery re-adopt an addition whose
`changes` message never flushed.

## Agent spawner

`AgentSpawnerConfig = {displayName, modelId, env}` — gadget code can start an agent chat
programmatically. `env` maps names to workpieces and is snapshotted into the spawned chat's seed
layer at spawn time (dead targets dropped); the spawned agent sees *only* those bindings, never the
workspace default list. A spawner may define bindings its owning gadget doesn't hold. `modelId: null`
creates a chat that flags itself as needing attention instead of running an agent. In blueprints,
spawner env entries become symbolic `SpawnerEnvTarget`s (`{type:"binding", name}` or
`{type:"gadget"}`) because workpiece IDs are workspace-local; `spawnerOnly` bindings are filled at
instantiation but never bound into the gadget.

## Provisional-by-default

Everything the agent changes while a chat is open is a proposal. File edits accumulate as a live
draft, then become durable `changes` messages; created gadgets and added bindings carry `chatId`
until accepted. `mergeChanges` commits, `revertChanges` discards, and reverting a creation deletes
the gadget. Preview un-merged work with `getUiBundle(chatId)` / `connectToGadget(chatId)`.

Note the known limitation documented in `executeCode`: a file edit and an `executeCode` emitted in a
*single* step can mis-order the `changes` message. Not observed in practice; fixing it needs a
broader refactor.
