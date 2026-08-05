---
name: capnweb
description: Cap'n Web RPC idioms as used throughout this repo — promise pipelining, stub disposal, .dup() for retained callbacks, onRpcBroken, subscription patterns, the React useState trap, session setup over WebSocket/MessagePort, and how Cap'n Web differs from Workers native RPC. Load when writing or reviewing any code that passes stubs, subscribes to updates, or crosses a client/server or Worker/facet boundary.
---

# Cap'n Web RPC

Cap'n Web is Cloudflare's object-capability RPC: bidirectional, capability-passing, browser-capable
over WebSocket or MessagePort, with **promise pipelining** in the Cap'n Proto sense. It is the
transport for every boundary a user's data crosses in this product, which makes its idioms
load-bearing rather than stylistic.

Upstream reference: `packages/workshop-shared/node_modules/capnweb/README.md` (present after
`pnpm install`) and <https://github.com/cloudflare/capnweb>.

## Where it's used

| Boundary | Session |
|---|---|
| Browser ↔ backend | `newWebSocketRpcSession<PublicApi>(wsUrl)` in `workshop-frontend/src/main.tsx`; backend side `newWorkersRpcResponse` in `server.ts` |
| Gadget UI ↔ its server DO | `newMessagePortRpcSession` — the iframe posts a `MessageChannel` port to the parent (`GadgetUI.tsx`) |
| Sandboxed gatekeeper UIs / resource configurators | `newMessagePortRpcSession` (`SandboxedGatekeeperApp.tsx`, `SandboxedResourceConfigurator.tsx`) |
| Gadget/agent code ↔ gatekeeper session | the `env` binding's session object |
| PDF/browser export runtime | `RpcSession` over a custom `RpcTransport` (`browser-export.ts`) |

**Two RPC systems coexist.** Worker↔Worker and DO-facet calls use Workers' *native* RPC from
`cloudflare:workers`; `overseer.ts` imports those aliased as `NativeRpcStub` / `NativeRpcTarget` to
keep them straight. They are not interchangeable, and native RPC does not yet implement
`onRpcBroken` (TODO in `server.ts`). Match the aliasing convention in files that touch both.

## 1. Pipeline — don't await stubs

If a call returns a stub, the returned *promise* already acts as that stub. Awaiting it costs a
round trip for nothing:

```ts
// Good: one round trip. The whole chain ships together.
let overseer = api.openGadget(id, shareKey);
let gadget = overseer.getGadget(gadgetId);
let bindings = await gadget.listBindings();

// Bad: three round trips.
let overseer = await api.openGadget(id, shareKey);
let gadget = await overseer.getGadget(gadgetId);
```

You can also pass an unresolved promise as an *argument*; it is replaced by its resolution on the
server before the call is delivered. This is why `openGadget()` can redeem a share key and open in a
single trip, and why stub-returning methods **throw** instead of returning null — a null can't be
pipelined onto.

Note the lint consequence: `no-floating-promises` is deliberately not enforced here, because
pipelining intentionally leaves promises unawaited.

## 2. Dispose — stubs are server-side resources

Every stub holds something alive on the other end. Drop one without disposing and it leaks until the
session dies.

```ts
using session = await gatekeeper.openSession();     // preferred where the scope is a block
// or
let stub = await gk.openSession();
try { /* ... */ } finally { stub[Symbol.dispose](); }
```

In React, a stub obtained in `useEffect` **must** be disposed in the cleanup function:

```tsx
useEffect(() => {
  let sub = overseer.subscribeToActions(new Subscriber());
  return () => { sub.then(s => s[Symbol.dispose]()); };
}, [overseer]);
```

An `RpcTarget` implementation may define `[Symbol.dispose]()` to run its own teardown — that's how
`UseOverseerInterface` leaves presence and the outputs fanout when a session closes.

## 3. `.dup()` — anything that outlives the call

A stub received as a parameter is implicitly disposed when the call returns. If you're storing it —
which every subscription does — duplicate it first:

```ts
async subscribeToWorkpieces(subscriber: RpcStub<WorkpiecesSubscriber>) {
  subscriber = subscriber.dup();          // keep stub after return
  this.#subscribers.add(subscriber);
  subscriber.onRpcBroken(() => this.#subscribers.delete(subscriber));
  return this.ctx.exports.…               // a stub the caller disposes to unsubscribe
}
```

Forgetting `.dup()` produces the classic symptom: the first callback works, everything after it
fails with a disposed-stub error.

## 4. `onRpcBroken` — the disconnect signal

Register it on any retained stub to clean up when the peer vanishes. It is also the frontend's
reconnect trigger: `main.tsx` calls `currentStub.onRpcBroken(handleBroken)`, which backs off
(1s doubling to 10s), starts a fresh `newWebSocketRpcSession`, re-registers the handler, and notifies
subscribers so the UI can re-establish its own subscriptions. `markConnectionRestored()` clears the
banner only once the app has actually talked to the backend again.

**Only the top-level stub survives a reconnect.** In a gadget, the global `gadget` stub is re-acquired
transparently and calls made during the gap wait; every other stub passed in either direction is
dead and must be re-acquired — which is what a client-side `[Symbol.dispose]()` that resubscribes is
for (see the `write-gadget` skill).

## 5. The React `useState` trap

All stubs are callable at runtime (the system can't know whether the far side is a function). React's
setter calls a function argument to compute the next state — so storing a stub directly means React
*invokes your RPC* and stores the result.

```tsx
const [stub, setStub] = useState<{stub: RpcStub<Overseer>} | null>(null);
setStub({stub: overseer});   // always wrap in an object
```

## 6. Subscribe before you read

Initiate the subscription *before* any backfill read, or you can miss an event in the gap:

```ts
overseer.subscribeToChat(subscriber);      // don't even need to await it
let page = await overseer.getChatHistory(chatId);
```

The API's own doc comments say this explicitly for `subscribeToChat` / `subscribeToActions`. Several
subscriptions accept a `startAfter`/`fromVersion` so a reconnecting client can replay what it missed
rather than refetching everything.

## 7. Passing functions and objects

Functions and `RpcTarget`s travel **by reference**: the receiver gets a stub and can call back. This
is how server→client push works with no extra machinery, and it means an object you pass is a
*capability* — the receiver can do anything the object exposes, for as long as they hold it. Design
interfaces so that handing over an object hands over exactly the authority you intend (one interface
per logical resource, no god-objects with an id parameter on every method).

Subclass `RpcTarget` to expose an object over RPC. In a gadget's `client.js`, `RpcTarget` is already
injected — **do not import it**; in `server.js` import it from `cloudflare:workers`.

## Review checklist

- [ ] Any `await` whose only purpose is to get a stub? Pipeline it instead.
- [ ] Every retained stub `.dup()`ed, and every acquired stub disposed (including React cleanup)?
- [ ] `onRpcBroken` cleanup registered on stored subscriber stubs?
- [ ] Stubs kept out of raw `useState` (wrapped in an object)?
- [ ] Subscriptions initiated before backfill reads?
- [ ] Reconnect path: does the code re-acquire non-top-level stubs?
- [ ] Native vs Cap'n Web types kept distinct (`NativeRpcStub`/`NativeRpcTarget` aliases)?
