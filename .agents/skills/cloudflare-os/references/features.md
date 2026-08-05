# Feature catalog

Every user-facing capability, with the API method and code that backs it. Method names are on
`AuthenticatedApi`, `Overseer`, `GadgetClient` or `AdminApi` in `packages/workshop-shared/src/api.ts`
unless stated otherwise.

## Frontend routes (`workshop-frontend/src/routes/`)

`/` home · `/workspaces` + `/workspace/$id` · `/gadget/$id` (legacy redirect) · `/blueprints` (yours)
· `/explore` (deployment + public blueprints) · `/blueprint/$id` (public landing page, viewable
logged-out) · `/outputs` · `/gatekeepers` + `/gatekeepers/$appId` (a gatekeeper's own management app)
· `/context` · `/providers` (AI models) · `/profile` · `/admin` · `/signup`.

## Workspaces

- Create (`newGadget`), list (`listGadgets`), open with optional share-key redemption in the same
  round trip (`openGadget(id, shareKey?, configureObservers?)`), title, pin, delete.
- **Provisional workspaces**: a new workspace stays hidden from the home page and is auto-deleted
  until it sees real activity (a chat message or code edit). Creating a gatekeeper does *not* clear
  the bit — that's deliberate, so the composer can pre-create resources before the first message.
- Live **presence** roster (`subscribeToPresence`) for the lifetime of each open session.
- **Workpiece list** (`subscribeToWorkpieces`) — v1 publishes gadget workpieces only; gatekeeper
  workpieces (capsules, ambient singletons, connections) are deliberately not listed.
- Console logs from the gadget worker stream live (`subscribeToConsoleLogs`); they are not stored,
  so you only see them while subscribed.

## Gadgets

- `createGadget(title, chatId?, bindingName?)` — with `chatId` the gadget is provisional to that chat
  (merge keeps it, revert deletes it). Binding names are unique per workspace, including names held
  by another chat's pending gadget.
- `getUiBundle(chatId?)` and `connectToGadget(chatId?)` — render and talk to a gadget, optionally
  with a chat's un-merged changes applied. This is how "preview before accepting" works.
- `exportPdf(chatId?)` — platform-owned PDF export via the `BROWSER` binding. Gadgets must never add
  their own print UI or call `window.print()`; they should only add `@media print` / `@page` CSS.
  See `browser-export.ts` / `browser-export-runtime.ts`.
- **Bindings**: `listBindings(chatId?)`, `bind`, `bindWithSuggestedName`, `unbind`, `renameBinding`,
  `getBinding`. A binding is an edge *name → workpiece* in the gadget's `env`; the same gatekeeper
  can be bound by several gadgets under different names. Blueprint annotations
  (`get/setBlueprintAnnotation`) live on the edge, not on the gatekeeper.
- Multi-gadget workspaces are supported: the agent can build several gadgets that call each other.

## Chat

- Threads: `listChats`, `newChat`, `sendChatMessage`, `getChatHistory` (paginated backwards),
  `getChatMessage`, `setChatTitle` (auto-titled by the "quick model" if configured), `deleteChat`,
  `stopAgent`, `retryAgent`.
- **Subscribe before you read**: `subscribeToChat(subscriber, startAfter?)` first, then backfill —
  otherwise you can miss a message in the gap.
- `modelId: null` inhibits the AI entirely, which turns chat into human-to-human messaging.
- **Streaming events** (`AiChatStreamEvent`) are provisional and must not be persisted by the client:
  `textDelta`, `reasoningDelta`, `compacting`/`compacted`, etc. Discard them when the durable
  `message()`/`changes` arrives or when `activeAgent` clears.
- **Attachments**: `uploadChatAttachment` (pre-upload while the user is still typing) →
  `ChatAttachmentHandle` → commit with the message. Images inline into the message; other types are
  fetched on demand with `getChatAttachmentContent`. PDF handling in `chat-attachment-pdf.ts`,
  validation in `chat-attachment-validation.ts`.
- **Capsules** — inline pill-shaped capability references. Pasting a link offers to turn it into a
  capsule, which creates a gatekeeper *and* grants the agent access to it in that chat. Carries a
  denormalized `ResourceDescription` so rendering doesn't need to wake the gatekeeper, and a
  `bindingName` stamped at turn start.
- **Format chips** (`MessageFormatRef`) — naming a standard output format in a message renders as a
  chip. Display only; it carries no authority, and the agent just reads the noun as text.
- **Slash commands** — `listSlashCommands()` aggregates commands offered by attached gatekeepers
  (`SlashCommandProvider`) plus the built-in `/compact`. A command always produces a visible chat
  event even when it sends nothing to the agent; commands can't carry capsules or attachments.

## Proposed changes (the branch/merge model)

Edits made while a chat is open are **proposals**, not commits:

- Live draft edits accumulate against the chat (`updateCode(update, chatId)`).
- `finalizeChatDraft` materializes the draft into one durable `changes` message without merging;
  `discardChatDraftChanges` throws it away.
- `mergeChanges(chatId, mergeThrough, {includeDraft})` accepts everything through a sequence number;
  `revertChanges(chatId, revertFrom)` rolls back from one.
- Provisional gadget creations and binding additions ride the same mechanism (`createdGadgets`,
  `addedBindings` on the `changes` message).

## Blueprints (`docs/blueprints.md`)

- Publish from a gadget: `GadgetClient.createBlueprint(title?, description?, screenshot?)`. Always
  owned by the workspace owner regardless of which collaborator publishes.
- Captures code (a history-stripped Yjs snapshot) + binding *shapes* + metadata. Never storage,
  chat history, or credentials.
- Maintain from the workspace: `listBlueprints`, `updateBlueprint({title, description, updateCode,
  updateBindings, screenshot})` (atomic, one propagation pass), `deleteBlueprint`,
  `retryBlueprintPublish`, `deleteOrphanedBlueprint` (works after the source workspace is gone).
- Share by link `https://<host>/blueprint/<id>`; metadata is publicly viewable, instantiating needs
  auth. IDs are random 128-bit hex, except bundled ones which have stable readable IDs
  (`format.document`).
- **Library & pinning**: `addBlueprintToLibrary` (by reference), `importBlueprint` (a `.gadget`
  archive from another instance — stored locally), `removeBlueprintFromLibrary`,
  `setBlueprintPinned`, `listFeaturedBlueprints` (KV snapshot of the deployment's featured set).
- **Instantiate**: `newGadgetFromBlueprint(blueprintId, bindings)` — every required binding must be
  assigned (`gatekeeper` account+URL, `aiModel` modelId, or `agentSpawner` modelId). The agent can
  also instantiate one via its `createGadget` tool with a `blueprintId`.
- Three binding types mirror the three gatekeeper types. `spawnerOnly` bindings exist purely to feed
  an agent spawner's env and are not bound into the gadget itself; `SpawnerEnvTarget` re-symbolizes
  spawner env entries because workpiece IDs are workspace-local.

## Output formats

A **format** is an ordinary blueprint an admin has *promoted* — that's what fills the "New Doc / New
Slides / …" menu (`listOutputFormats`) and the list the agent is told to prefer. What a blueprint
*declares* is `BlueprintMetadata.output` (grouping `id`, `noun`, `plural`, `icon` from the closed
`OUTPUT_ICONS` set); a gadget instantiated from it inherits that and it drives the workspace tab,
chat cards, and the Outputs page. Declaring it is presentation only and grants nothing; being
offered as a deployment standard is the separate admin decision (`AdminConfig.formats`, with
`FormatCuration.overrides` applied on every instantiation path).

Deployments can ship blueprints as data in `workshop-backend/format-blueprints/` (`<name>.gadget` +
`<name>.json` sidecar), bundled by `scripts/build-format-blueprints.mjs` (override the directory
with `FORMAT_BLUEPRINTS_DIR` to ship your own set). They have stable IDs, no owning User DO, and are
installed on the first `/api` request after their manifest fingerprint changes. **Never change a
`blueprintId` after deploy** — install and promotion are keyed on it, so a rename orphans the entry.
Manage with `pnpm import:format-blueprint`.

**Outputs page** (`listOutputs`) is a cross-workspace index of things the user made, so they don't
have to remember which workspace made them. Each workspace pushes into an index in the user's own
account; a shared workspace contributes from the first time the user opens it and stops when access
is revoked. Provisional gadgets are never included.

## Connections (gatekeepers, user-facing)

- `listGatekeeperVendors(filter?)`, `connectAccount(vendorId, resourceUrlPatterns?)` → OAuth URL to
  open in a new tab, `subscribeConnectedAccounts` (subscription-based precisely because the flow
  finishes in another window), `disconnectAccount`, `reconnectAccount` (expired credentials),
  `ensureAccountResources` (incremental scope expansion for extra resource types).
- `startResourceConfigurator(accountId, resourceUrlPattern)` — the gatekeeper's own picker UI, run as
  a sandboxed frame (`SandboxedResourceConfigurator.tsx`, `ResourceConfiguratorHost.tsx`).
- **Ambient / auto-provisioning gatekeepers**: some gatekeepers mint an account with no OAuth at all.
  The admin picks a per-vendor mode — `disabled` / `optional` / `enabled` (default `optional`,
  resolved in `provisioning-policy.ts`). `listAddableGatekeepers()` + `provisionAmbientAccount()`
  are the user's opt-in path for `optional` ones.
- **Gatekeeper management apps**: `listGatekeeperApps()` / `getGatekeeperApp(id)` — gatekeepers that
  declare `providesUi` get a nav entry and a full page at `/gatekeepers/<vendorId>`, hosted as a
  sandboxed iframe with the gatekeeper's `ui` capability over a MessagePort RPC session.
- In-workspace: `newGatekeeper(accountId, resourceUrl)`, `newAiModelGatekeeper(modelId)`,
  `newAgentSpawnerGatekeeper(config)`, `getGatekeeperById`.

## Actions, approvals, hooks

- `listActions`, `subscribeToActions(subscriber, startAfter?)`, `approveAction`, `rejectAction`.
  Every observation and action a gatekeeper performs is logged here.
- **Auto-approval rules** are workspace-wide per gatekeeper and per action *kind*:
  `listPreApprovableActions`, `setAutoApprovedActionKind`, `removeAutoApprovedActionKind`,
  `listAutoApprovedActionKinds`. Only actions the gatekeeper author marked `autoApprovable` qualify;
  enabling a rule also applies any matching pending actions immediately (`auto-approval.ts`).
- **Hooks** wake a gadget asynchronously (inbound email, a schedule, a webhook):
  `listHooks` / `enableHook` / `disableHook` / `deleteHook`. Hooks span the workspace and each entry
  names the gadget it wakes. Registration from gadget code uses persistent stubs via `ctx.restore()`
  plus a `[restore](params)` method on the gadget class.
- **Connection requests**: the agent's `requestConnection` renders an accept/deny card;
  `acceptConnectionRequest(requestId, {gatekeeperId})` resumes the agent with the new named binding,
  `denyConnectionRequest` deliberately does *not* resume it so the user can redirect the work.

## Sharing & collaboration (`docs/sharing.md`)

- Roles: **build** (everything the owner can do, modulo owner-only exceptions) and **use** (render,
  interact, export, read basic metadata — enforced by the separate `Use*` capability classes).
- Collaborators: `listCollaborators`, `addCollaborator(username, role, note?)`, `removeCollaborator`,
  `previewRemoveCollaborator`. Nobody can grant a role above their own.
- Permission **graph**, not a list: effective role = the max reachable from the owner through valid
  edges, each edge granting `min(edge role, sharer's effective role)`. Revocation is lazy and
  transitive; `keepUsers` re-roots people you want to retain, and the preview methods drive the
  confirmation checkboxes.
- Share links: `createShareLink(role, note?)` returns a raw 128-bit key (only its HMAC-SHA-256 hash
  is stored), `newShareLinkKey` mints additional secrets for the same link, `listShareLinks`,
  `updateShareLink`, `revokeShareLink` (revokes every secret ever minted for that link),
  `previewRevokeShareLink`.
- **Observers** (`docs/observers.md`): a collaborator viewing data the gadget previously read must be
  able to reach that data themselves. `listObserverRequirements(role)` reports the cost of sharing
  before granting anything; on open, non-owners are asked (via `ObserverConfigCallback`) to pick
  connected accounts for the gatekeeper bindings they must verify.
- Real-time multiplayer inside a gadget is the gadget's own doing — Cap'n Web callbacks over its DO.
  The agent implements it by default when the app implies collaboration.
- `dismissSharedGadget` hides a shared workspace from the home page without revoking access.

## AI models

- Per-user model config: `listModels`, `addModel(profile, config)`, `deleteModel`,
  `setQuickModel`/`getQuickModel` (cheap model for titles and binding-name generation),
  `setPreferredModel`/`getPreferredModel` (from onboarding; `null` = "No agent"), `getAiConfig`.
- Providers: `openai`, `anthropic`, `google`, `cloudflare` (Workers AI), `ollama` (self-hosted);
  `SUGGESTED_MODELS` in `api.ts` lists the curated set. BYOK by default; AI Gateway mode swaps in
  server-managed keys (`ai-gateway.ts`, `ai-models.ts`, `ai-invoke.ts`).
- Optional Cloudflare free-tier billing flow: `getCloudflareUsage`, `listCloudflareAccounts`,
  `selectCloudflareAccount` (`ai-gateway-billing/`, `docs/ai-gateway-billing.md`).

## Account & deployment admin

- Profile: `whoami`, `setOwnDisplayName`, `setAvatar`/`getAvatar`, `changePassword`,
  `hasPasswordLogin` (false for OAuth-created accounts — hide the change-password UI).
- Onboarding wizard: `isOnboardingCompleted` / `completeOnboarding` (`OnboardingWizard.tsx`).
- UI feature flags: `getUiFeatureFlags` (Flagship-backed, dev defaults when `DEV`).
- Admin (`amIAdmin`, `getAdminApi()` → capability or `null`; the check happens once when the
  capability is minted, so its methods don't re-check): agent instance instructions (≤8000 chars),
  site name/logo/theme, announcement banners, featured blueprints, format promotion and overrides,
  and which gatekeeper connectors/resources are offered (default enabled — the UI opts *out*), plus
  the three-state auto-provisioning mode per vendor. Backed by `admin-config.ts` / `admin-settings.ts`.
  Authentication config is *not* here by design.
