---
name: cloudflare-os
description: Deep working knowledge of the Cloudflare OS monorepo — its architecture (workspaces, gadgets, gatekeepers, blueprints, the code-mode agent), its full user-facing feature set, its security model, and its build/dev conventions. Load whenever working in this repo, answering "how does X work here", locating the code behind a feature, or designing a change to the Workshop backend/frontend, a gatekeeper, the agent loop, sharing, blueprints, or admin config.
---

# Cloudflare OS

An "operating system" for AI productivity, built entirely on Cloudflare Workers by the Workers team.
Users chat with an agent that builds **gadgets** — small private apps, one instance per user — inside
sandboxes that can reach the outside world only through **gatekeepers** (capability-mediating
Workers with an approval queue). Open source so other companies can fork it into "*Their Company* OS".

The OS analogy is literal and is the fastest way to orient:

| Normal OS | Cloudflare OS |
|---|---|
| kernel | `packages/workshop-backend` (`overseer.ts` above all) |
| device drivers | `packages/gatekeeper-*` |
| shell | `packages/workshop-frontend` |
| processes | gadgets (Dynamic Worker facets of the workspace DO) |
| executables | blueprints |
| ACLs | shared permissions (see `docs/sharing.md`) |
| — | agents (no OS equivalent; the interesting part) |

## The five nouns

Get these right and everything else follows. They are not synonyms.

- **Workspace** — the unit the user opens and shares. One `OverseerDurableObject`. Owns chats, code
  (one Yjs doc), the action log, collaborators, share links, hooks, blueprints. `Overseer` in
  `packages/workshop-shared/src/api.ts` is its RPC surface. (Legacy names in the API still say
  "gadget" where they mean workspace: `openGadget`, `newGadget`, `listGadgets`.)
- **Workpiece** — anything inside a workspace, addressed by a numeric `WorkpieceId`. Today two
  types: **gadget** and **gatekeeper**. `WorkpieceClient` is the shared base; `GadgetClient` and
  `GatekeeperClient<Session>` are the type-specific capabilities.
- **Gadget** — one app. Two files that matter: `server.js` (exports `class Gadget extends
  DurableObject`, runs as a DO facet in a Dynamic Worker) and `client.js` (runs in a sandboxed
  iframe, gets a global `gadget` Cap'n Web stub to its server). No `index.html`. No network access
  except through its `env` bindings.
- **Gatekeeper** — a separate Worker mediating one external service, installed into a workspace as a
  facet. Provides a capability-based Cap'n Web API, OAuth, per-resource scoping, logging,
  approval-with-simulation, and observer verification.
- **Blueprint** — a shareable snapshot of a gadget's code plus the *shape* of its bindings. Never
  credentials, storage, or chat history. Instantiating one stamps out a fresh gadget.

Plus the **agent**: a Code Mode agent. It does not get a tool per integration; it gets
`executeCode` and writes JavaScript against `env.<bindingName>`.

## Where to read next

| Question | File |
|---|---|
| Runtime topology, DOs/facets, request routing, package map, storage | `references/architecture.md` |
| What the product does — every user-facing feature and where it lives | `references/features.md` |
| Gatekeeper contract, the shipped catalog, writing a new one | `references/gatekeepers.md` |
| Agent loop, tools, chat branching/merge, capsules, spawner, models | `references/agent.md` |
| Capability model, sandbox, approvals, sharing graph, observers, auth | `references/security.md` |
| Build/lint/test/run, RPC gotchas, logging, release pipeline | `references/workflow.md` |

Sibling skills, for doing rather than understanding:

| Task | Skill |
|---|---|
| Write/debug gadget code, or change the agent's gadget prompt | `write-gadget` |
| Change `workshop-backend` or the `workshop-shared` API | `kernel-change` |
| Anything passing stubs, subscribing, or crossing an RPC boundary | `capnweb` |
| Build a new gatekeeper | `write-gatekeeper` |

Ground truth beyond these: `README.md` (product framing), `AGENTS.md` (repo conventions — read it
before changing anything), `docs/*.md` (blueprints, sharing, observers, oauth-signin,
ai-gateway-billing, public-server, integration-testing), and `.agents/skills/write-gatekeeper/`
(step-by-step gatekeeper authoring).

## Invariants worth memorizing

1. **`workshop-backend` is the kernel and is reviewed line by line.** Keep diffs small; doc-comment
   every exported member of the `workshop-shared` public API; split large kernel changes into
   separate PRs from UI changes.
2. **Nothing is ambient.** An agent or gadget starts with access to *nothing*. Access arrives only
   by explicit introduction: a pasted link becomes a capsule, or the user accepts a
   `requestConnection`. A gatekeeper may never assert its own ambience — only user/admin config can.
3. **Every side effect goes through the approval queue.** Reads call `authorizeObservation()`;
   writes call `submitAction()` and do nothing until `applyAction()`. Approval is *asynchronous*:
   the gatekeeper simulates the result so the agent keeps working and the human approves in bulk later.
4. **Code edits are branch-then-merge.** Edits made with a chat open are provisional to that chat
   until `mergeChanges()`; `revertChanges()` throws them away. Gadget creation and binding additions
   are provisional the same way.
5. **The agent addresses things by binding name, never by ID.** `env.GITHUB`, `env.MY_DECK` — the
   naming chokepoint is `prepareChatBindings` in `overseer.ts`.
6. **Cap'n Web everywhere, with promise pipelining.** Don't `await` a stub-returning RPC just to
   call a method on it. Dispose stubs (`[Symbol.dispose]()` / `using`). Never put a raw stub in
   React `useState` — wrap it in an object.
7. **pnpm, not npm.** `pnpm lint` (oxlint + recursive `tsc --noEmit`) is what CI enforces.

## Fast orientation commands

```bash
pnpm run-local      # whole stack on wrangler/workerd -> http://localhost:8787
pnpm dev-server     # + pnpm dev-client in another terminal -> http://localhost:3000
pnpm lint           # lint:check + types:check (what CI runs)
pnpm build          # recursive build; also runs the format-blueprint generator
```
