---
name: write-gadget
description: The gadget programming model — what client.js and server.js may contain, what the sandbox allows, Cap'n Web subscriptions, persistent stubs for hooks, and how gadget code is stored and previewed. Load when writing, reviewing, or debugging gadget code, when changing the agent's gadget-authoring prompt, or when authoring a format/bundled blueprint.
---

# Writing a gadget

A gadget is one app: a Durable Object facet running in a Dynamic Worker, plus a browser UI in a
sandboxed iframe. Every user gets their own private instance.

**The authoritative spec is `SYSTEM_PROMPT` in `packages/workshop-backend/src/agent.ts`** (search for
`let SYSTEM_PROMPT`) — that string is what the agent is told, so it *is* the contract. The runtime
that enforces it is `overseer.ts` (worker definition, ~line 2285) and
`workshop-frontend/src/GadgetUI.tsx` (iframe bootstrap). If you change one, check the others.

## Where gadget code lives

Not on disk. Files live in the workspace's single Yjs doc, in the root `Y.Map` named by the gadget's
`filesRoot` (usually the decimal workpiece ID; the pre-multi-gadget gadget uses `""`). You edit them
through the Workshop editor, the agent's file tools, or a `.gadget` blueprint archive — never with a
text editor on a checkout.

**Only `.js` files become modules.** The worker loader copies exactly the files ending in `.js`;
`README.md` and anything else is inert storage (still useful — the agent is told to keep a
`README.md` documenting the gadget for future agents).

## server.js

```js
import { DurableObject } from "cloudflare:workers";

export class Gadget extends DurableObject {
  greet(name) {
    return `Hello, ${name}!`;
  }
}
```

- Must export the class as **`Gadget`**. `mainModule` is `server.js`.
- **No fetch handler.** The platform routes calls to the class; a method call on the client's stub
  invokes the same-named method here.
- Storage: the normal DO KV and SQLite APIs via `this.ctx.storage`. **Always persist state there** —
  memory is a cache only, and users expect a restart to be invisible.
- Bindings: `this.env.<NAME>`. That is the *only* way out of the sandbox.
- Runtime config (from `overseer.ts`): `compatibilityDate: "2026-02-01"`, flag
  `allow_irrevocable_stub_storage` (this is what makes `ctx.restore()` available),
  **`globalOutbound: null`** — `fetch()` to the internet is dead on arrival — and a tail worker that
  ships `console` output to the Workshop.
- `RpcTarget` is importable from `cloudflare:workers` here (unlike client.js — see below).

## client.js

```js
let greeting = await gadget.greet("World");
document.body.appendChild(document.createTextNode(greeting));
```

- **There is no `index.html`.** The whole UI is built from JS.
- The file is served raw, unbundled (`GadgetClientImpl.getUiBundle()` literally returns `client.js`),
  and inlined into a `srcDoc` iframe as a module. So: **no npm imports, no relative imports, no
  build step.** One file of plain modern JS.
- The bootstrap prefix (`INJECTED_CODE_PREFIX` in `GadgetUI.tsx`) gives you, already imported:
  `RpcTarget`, `RpcStub`, `newMessagePortRpcSession`, and the global **`gadget`** — an RPC stub to
  the server DO. **Do not import `RpcTarget` in client.js**; it is already there.
- The iframe is `sandbox="allow-scripts allow-popups allow-popups-to-escape-sandbox"` under CSP
  `default-src 'none'; script-src data: 'unsafe-inline'; style-src data: 'unsafe-inline';
  img-src data:; media-src data:; object-src 'none'; connect-src 'none'`. Consequences the agent
  gets wrong most often:
  - No `fetch`/XHR/WebSocket of any kind — talk to your server, which talks to bindings.
  - **No external images, fonts, or stylesheets.** Images and media must be `data:` URIs; style with
    inline CSS and system fonts.
  - No nested iframes, no `<object>`, no form submissions.
  - No `alert()` / `confirm()` / `prompt()` — sandboxed frames block modals. Build your own UI.
  - `window.open()` is monkey-patched to fail. For links out, use `<a target="_blank">` (the
    bootstrap adds `rel="noopener"` for you).
- `console.*`, uncaught errors, and unhandled rejections are forwarded to the Workshop, which streams
  them via `Overseer.subscribeToConsoleLogs()`. They are **not stored** — you only see logs while
  subscribed. Escape keypresses are forwarded so the shell can exit fullscreen.

## Client ↔ server RPC (Cap'n Web)

Bidirectional and capability-passing: functions and objects passed over RPC travel *by reference*,
so the receiver gets a stub it can call back on. This is how real-time multiplayer gets implemented
without any extra infrastructure — and the agent is told to do it by default whenever an app implies
collaboration.

Server:

```js
async subscribe(callback) {
  let callbackDup = callback.dup();          // stubs passed in are disposed when the call returns
  this.subscribers.add(callbackDup);
  callbackDup.onRpcBroken(error => {         // client vanished
    this.subscribers.delete(callbackDup);
  });
}
```

Client:

```js
class Callback extends RpcTarget {
  update(state) { /* re-render */ }
  [Symbol.dispose]() {
    gadget.subscribe(new Callback());        // connection lost: resubscribe on the new one
  }
}
gadget.subscribe(new Callback());
```

The top-level `gadget` stub survives backend reconnects, and calls made while a replacement is being
acquired will wait. **Every other stub passed in either direction is disposed on disconnect** and
must be re-acquired — hence the `[Symbol.dispose]` resubscribe above.

See the `capnweb` skill for pipelining, disposal, and the rest of the RPC idioms.

## Persistent stubs and hooks (`ctx.restore()`)

A callback that must survive until some future event (inbound email, a schedule firing) can't be an
ordinary stub. Define a symbol-named restorer on the class and mint the stub through `ctx.restore()`:

```js
import { DurableObject, restore } from "cloudflare:workers";

export class Gadget extends DurableObject {
  async [restore](params) {
    if (params.type == "greeter") return new Greeter(params.greeting);
    throw new TypeError("Unknown type: " + params.type);
  }
}
```

```js
let greeter = await ctx.restore({type: "greeter", greeting: "Howdy"});
env.SOME_BINDING.registerGreeter(greeter);
```

When the hook fires later, the platform re-runs `[restore](params)` to rebuild a live object. The
symbol name keeps the restorer off the RPC surface. `ctx` is the DO constructor's `ctx`
(`this.ctx` in the class) or the third argument in `executeCode` — registration is usually a
one-time `executeCode` step, not gadget code.

Hooks the user can then see and control via `Overseer.listHooks()` / `enableHook` / `disableHook` /
`deleteHook`.

## Export and printing

PDF export is platform-owned (`GadgetClient.exportPdf(chatId?)`, Browser Run via the `BROWSER`
binding). **Never add print/export UI to a gadget and never call `window.print()`.** To improve
export quality, add only print CSS: `@media print`, `@page`, and CSS fragmentation properties.

## Design rules the agent is given

- Persist in DO storage; memory is cache.
- Assume multiple simultaneous clients, and broadcast updates.
- Assume no client-side storage and frequent reloads, so **no long-lived sessions**: let any client
  choose any player/role, allow several clients to pick the same one, and for turn-based games let
  any client make any move.
- Keep a `README.md` describing the gadget for whoever (human or agent) edits it next — high-level
  intent and non-obvious decisions, not what the code already says.

## Previewing, debugging, and shipping

- Un-merged work: `getUiBundle(chatId)` and `connectToGadget(chatId)` render/serve the gadget *as
  proposed in that chat*. Merging (`mergeChanges`) commits it; `revertChanges` throws it away.
- Runtime errors surface as forwarded console output (subscribe first — nothing is retained).
- Shipping code to others: publish a **blueprint** (`GadgetClient.createBlueprint()`), which captures
  code + binding shapes and nothing else. A deployment can bundle blueprints as data under
  `workshop-backend/format-blueprints/` (`pnpm import:format-blueprint`); their ids are stable and
  must never be renamed after deploy. See the `cloudflare-os` skill's `references/features.md`.

## When editing the agent's prompt

Changing gadget rules means editing `SYSTEM_PROMPT` in `agent.ts`. Keep it consistent with the two
enforcement points — the worker definition in `overseer.ts` and the iframe bootstrap/CSP in
`GadgetUI.tsx` — and remember that anything you promise there is a promise to *every* gadget the
agent has already written, since old gadgets keep running.
