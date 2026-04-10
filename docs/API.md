# OpenCode API Reference

This document covers the HTTP API, SSE event system, and internal event architecture of OpenCode. It is intended both as a reference for API integrators and as a debugging guide for understanding event flow.

## Table of Contents

- [Server Architecture](#server-architecture)
- [Authentication](#authentication)
- [Routing](#routing)
- [REST Endpoints](#rest-endpoints)
  - [Global Routes](#global-routes)
  - [Instance Routes](#instance-routes)
  - [Session Routes](#session-routes)
- [SSE Endpoints](#sse-endpoints)
  - [GET /event](#get-event)
  - [GET /global/event](#get-globalevent)
  - [GET /global/sync-event](#get-globalsync-event)
- [Event System Architecture](#event-system-architecture)
  - [BusEvent (Transient)](#busevent-transient)
  - [SyncEvent (Persistent)](#syncevent-persistent)
  - [GlobalBus](#globalbus)
  - [Event Flow Diagram](#event-flow-diagram)
- [Session Turn Lifecycle](#session-turn-lifecycle)
  - [Prompt Flow](#prompt-flow)
  - [Runner State Machine](#runner-state-machine)
  - [Events Emitted During a Turn](#events-emitted-during-a-turn)
  - [Turn Completion Sequence](#turn-completion-sequence)
- [Message Model](#message-model)
- [Event Type Reference](#event-type-reference)

---

## Server Architecture

OpenCode runs an HTTP server built on **Hono** with **Node.js HTTP adapter** (`@hono/node-server`). WebSocket support is provided via `@hono/node-ws`.

**Source:** `packages/opencode/src/server/server.ts`

The server is created via `Server.listen()` which:
1. Builds a Hono app with all routes and middleware
2. Creates a Node HTTP server via `createAdaptorServer()`
3. Injects WebSocket support
4. Listens on the specified port (defaults to 4096, falls back to ephemeral)
5. Optionally publishes via mDNS for non-loopback addresses

SSE endpoints are explicitly excluded from gzip compression (`server.ts:39-43`).

## Authentication

Optional basic auth is controlled by the `OPENCODE_SERVER_PASSWORD` environment variable. When set, all requests (except CORS preflight) require HTTP Basic Authentication with username from `OPENCODE_SERVER_USERNAME` (default: `"opencode"`). An `auth_token` query parameter is also accepted as an alternative to the `Authorization` header.

**Source:** `packages/opencode/src/server/server.ts:50-61`

## Routing

Routes are organized into two tiers:

### Control Plane (prefix-less or `/global`)

Mounted directly on the root app in `ControlPlaneRoutes()` (`server.ts:47-239`):

| Path | Description |
|------|-------------|
| `/global/*` | Global routes (health, events, config, dispose, upgrade) |
| `/auth/:providerID` | Auth credential management (PUT/DELETE) |
| `/doc` | OpenAPI spec (auto-generated) |
| `/log` | Remote log ingestion |

### Instance (workspace-scoped)

All remaining paths are handled by `WorkspaceRouterMiddleware` (`server/router.ts`), which resolves the target workspace from the `directory` query param, `x-opencode-directory` header, or `process.cwd()`. It then provides the appropriate `Instance` context before dispatching to `InstanceRoutes` (`server/instance.ts`).

| Path prefix | Description |
|---|---|
| `/session` | Session CRUD, messages, prompts, commands |
| `/event` | Instance-scoped SSE event stream |
| `/project` | Project metadata |
| `/config` | Instance config |
| `/provider` | Provider/model listing |
| `/permission` | Permission requests |
| `/question` | Question/answer flow |
| `/pty` | Pseudo-terminal (WebSocket) |
| `/mcp` | MCP server management |
| `/tui` | TUI-specific endpoints |
| `/file` | File serving |
| `/*` | Embedded web UI fallback (or proxy to app.opencode.ai) |

---

## REST Endpoints

### Global Routes

**Source:** `packages/opencode/src/server/routes/global.ts`

| Method | Path | OperationId | Description |
|--------|------|-------------|-------------|
| GET | `/global/health` | `global.health` | Health check. Returns `{healthy: true, version}`. |
| GET | `/global/event` | `global.event` | SSE stream of all events across instances. See [SSE Endpoints](#sse-endpoints). |
| GET | `/global/sync-event` | `global.sync-event.subscribe` | SSE stream of sync events only. |
| GET | `/global/config` | `global.config.get` | Get global configuration. |
| PATCH | `/global/config` | `global.config.update` | Update global configuration. |
| POST | `/global/dispose` | `global.dispose` | Dispose all instances and emit `global.disposed`. |
| POST | `/global/upgrade` | `global.upgrade` | Upgrade OpenCode to a target version. |

### Instance Routes

**Source:** `packages/opencode/src/server/instance.ts`

| Method | Path | OperationId | Description |
|--------|------|-------------|-------------|
| GET | `/path` | `path.get` | Get filesystem paths (home, state, config, worktree, directory). |
| GET | `/vcs` | `vcs.get` | Get VCS info (branch, default branch). |
| GET | `/vcs/diff` | `vcs.diff` | Get current working tree diff. |
| GET | `/command` | `command.list` | List available commands. |
| GET | `/agent` | `app.agents` | List available agents. |
| GET | `/skill` | `app.skills` | List available skills. |
| GET | `/lsp` | `lsp.status` | Get LSP server status. |
| GET | `/formatter` | `formatter.status` | Get formatter status. |
| POST | `/instance/dispose` | `instance.dispose` | Dispose current instance. |

### Session Routes

**Source:** `packages/opencode/src/server/routes/session.ts`

| Method | Path | OperationId | Description |
|--------|------|-------------|-------------|
| GET | `/session` | `session.list` | List sessions. Supports `directory`, `roots`, `start`, `search`, `limit` query params. |
| GET | `/session/status` | `session.status` | Get status of all sessions (idle/busy/retry map). |
| GET | `/session/:id` | `session.get` | Get session by ID. |
| GET | `/session/:id/children` | `session.children` | Get child sessions forked from this session. |
| GET | `/session/:id/todo` | `session.todo` | Get session todo list. |
| POST | `/session` | `session.create` | Create a new session. |
| DELETE | `/session/:id` | `session.delete` | Delete session and all data. |
| PATCH | `/session/:id` | `session.update` | Update session title or archive time. |
| POST | `/session/:id/init` | `session.init` | Initialize session (create AGENTS.md). |
| POST | `/session/:id/fork` | `session.fork` | Fork session at a specific message. |
| POST | `/session/:id/abort` | `session.abort` | Cancel the active turn. |
| POST | `/session/:id/share` | `session.share` | Create shareable link. |
| DELETE | `/session/:id/share` | `session.unshare` | Remove shareable link. |
| GET | `/session/:id/diff` | `session.diff` | Get file diffs for a message (`messageID` query param). |
| POST | `/session/:id/summarize` | `session.summarize` | Run compaction/summarization. |
| GET | `/session/:id/message` | `session.messages` | Get messages. Supports cursor pagination via `limit` and `before` query params. |
| GET | `/session/:id/message/:mid` | `session.message` | Get a single message with parts. |
| DELETE | `/session/:id/message/:mid` | `session.deleteMessage` | Delete a message. |
| PATCH | `/session/:id/message/:mid/part/:pid` | `part.update` | Update a message part. |
| DELETE | `/session/:id/message/:mid/part/:pid` | `part.delete` | Delete a message part. |
| POST | `/session/:id/message` | `session.prompt` | Send a message (synchronous, streams response). |
| POST | `/session/:id/prompt_async` | `session.prompt_async` | Send a message (async, returns 204 immediately). |
| POST | `/session/:id/command` | `session.command` | Execute a command. |
| POST | `/session/:id/shell` | `session.shell` | Run a shell command. |
| POST | `/session/:id/revert` | `session.revert` | Revert a message's changes. |
| POST | `/session/:id/unrevert` | `session.unrevert` | Restore reverted messages. |
| POST | `/session/:id/permissions/:pid` | `permission.respond` | Respond to a permission request (deprecated). |

---

## SSE Endpoints

All SSE endpoints share a common streaming pattern using `AsyncQueue<string | null>` (`util/queue.ts`). The queue bridges event subscriptions to the SSE stream:

1. A `null` push signals end-of-stream.
2. A heartbeat is sent every 10 seconds to prevent proxy/connection timeouts.
3. `stream.onAbort()` cleans up subscriptions.
4. The `stop()` function is idempotent (guarded by a `done` flag).

**Important:** There is no server-side replay. The server does not honor `Last-Event-ID`. If the client disconnects and reconnects, it will miss any events that occurred during disconnection.

### GET /event

**Source:** `packages/opencode/src/server/routes/event.ts`

Instance-scoped event stream. Subscribes to `Bus.subscribeAll()`, which listens on the instance's wildcard PubSub. Only receives events published within the current instance context (determined by the `directory` query param or `x-opencode-directory` header).

**Payload shape:**
```json
{"type": "<event-type>", "properties": { ... }}
```

**Special behavior:** The stream self-terminates when a `server.instance.disposed` event is received (`event.ts:66-68`).

**Synthetic events:**
- `server.connected` — sent immediately on connection
- `server.heartbeat` — sent every 10s

### GET /global/event

**Source:** `packages/opencode/src/server/routes/global.ts:93-132`

Cross-instance event stream. Subscribes directly to `GlobalBus.on("event", ...)`. Receives events from **all** instances, plus global-only events.

**Payload shape:**
```json
{"directory": "<project-dir>", "payload": {"type": "<event-type>", "properties": { ... }}}
```

Note the extra `directory` wrapper compared to `/event`. Clients can use the `directory` field to filter events by instance.

**Synthetic events:**
- `server.connected` — sent as a `payload` wrapper on connection
- `server.heartbeat` — sent every 10s

### GET /global/sync-event

**Source:** `packages/opencode/src/server/routes/global.ts:134-178`

Sync events only. Subscribes to `SyncEvent.subscribeAll()` (the internal SyncEvent `EventEmitter`, not the Bus). Only receives persistent event-sourced events, not transient BusEvents.

**Payload shape:**
```json
{"payload": {"type": "<event-type>/<version>", "id": "...", "seq": 0, "aggregateID": "...", "data": { ... }}}
```

This stream includes the raw event-sourcing fields (`id`, `seq`, `aggregateID`) and versioned type strings (e.g., `"message.updated.1"`).

---

## Event System Architecture

OpenCode has a layered event system. Understanding it is critical for debugging event-related issues.

### BusEvent (Transient)

**Source:** `packages/opencode/src/bus/bus-event.ts`, `packages/opencode/src/bus/index.ts`

BusEvents are in-memory, transient events. They are not persisted to the database.

- **Definition:** `BusEvent.define(type, zodSchema)` — registers an event type with a Zod schema.
- **Publishing:** `Bus.publish(def, properties)` — publishes to:
  1. The typed PubSub for this event type (if any subscribers exist)
  2. The wildcard PubSub (all-events)
  3. **`GlobalBus.emit("event", { directory, payload })`** — always, unconditionally

**Key insight:** Every `Bus.publish()` call unconditionally emits to GlobalBus (`bus/index.ts:93-97`). There is no filtering or deduplication.

### SyncEvent (Persistent)

**Source:** `packages/opencode/src/sync/index.ts`, `packages/opencode/src/sync/README.md`

SyncEvents are event-sourced: they are written to SQLite and can be replayed. They automatically re-publish as BusEvents for backwards compatibility.

- **Definition:** `SyncEvent.define({ type, version, aggregate, schema, busSchema? })` — the `aggregate` field names the property used as the aggregate ID (e.g., `"sessionID"`). An optional `busSchema` provides a different schema for Bus-level consumption.
- **Publishing:** `SyncEvent.run(def, data)` — executes inside an **immediate** SQLite transaction:
  1. Reads the current sequence number for the aggregate
  2. Calls `process(def, event, { publish: true })`

**The `process()` function** (`sync/index.ts:105-160`) is the heart of the event system:

```
process(def, event, { publish: true })
  1. Calls projector(tx, event.data)     // DB mutation inside transaction
  2. Writes to EventSequenceTable        // seq tracking (if EXPERIMENTAL_WORKSPACES)
  3. Writes to EventTable                // event log (if EXPERIMENTAL_WORKSPACES)
  4. Database.effect(() => {             // DEFERRED until after tx commits
       SyncEvent.Bus.emit(...)           // Internal sync bus
       if (publish) {
         convertEvent(type, data)        // Optional reshape (e.g., session.updated)
         Bus.publish(def, convertedData) // → PubSub + GlobalBus
       }
     })
```

**`Database.effect()`** (`storage/db.ts:144-151`) queues a callback to run **after the enclosing transaction commits**. This is critical: event emission is deferred until the DB write is durable. If called outside a transaction, the callback runs immediately.

**`convertEvent`** (`server/projectors.ts:11-24`) is a hook that reshapes event data before Bus publication. Currently only used for `session.updated` events, where the sync event contains a partial update but the Bus event needs the full session object (read from DB after the projector writes).

### GlobalBus

**Source:** `packages/opencode/src/bus/global.ts`

A plain Node.js `EventEmitter` singleton with a single event channel: `"event"`. Every `Bus.publish()` call emits here. The `/global/event` SSE endpoint subscribes here.

```typescript
export const GlobalBus = new EventEmitter<{
  event: [{ directory?: string; payload: any }]
}>()
```

### Event Flow Diagram

```
SyncEvent.run(def, data)
  │
  ├─ [SQLite IMMEDIATE transaction]
  │   ├─ projector(tx, data)          // writes to DB tables
  │   ├─ EventSequenceTable.upsert()  // seq tracking
  │   └─ EventTable.insert()          // event log
  │
  └─ [After tx commit — Database.effect()]
      │
      ├─ SyncEvent.Bus.emit("event")  ──► /global/sync-event subscribers
      │
      └─ Bus.publish(def, data)
          │
          ├─ PubSub(typed)            ──► Bus.subscribe(def) listeners
          ├─ PubSub(wildcard)         ──► /event subscribers (instance-scoped)
          └─ GlobalBus.emit("event")  ──► /global/event subscribers
```

For plain BusEvents (non-sync), the flow starts directly at `Bus.publish()`:

```
Bus.publish(def, properties)
  ├─ PubSub(typed)
  ├─ PubSub(wildcard)
  └─ GlobalBus.emit("event")
```

---

## Session Turn Lifecycle

Understanding how a session "turn" (user prompt → assistant response) works is essential for debugging event behavior.

### Prompt Flow

**Source:** `packages/opencode/src/session/prompt.ts`

1. **Entry:** Client calls `POST /session/:id/message` (sync) or `POST /session/:id/prompt_async` (async, returns 204).
2. **`SessionPrompt.prompt()`** validates input, creates user message parts, publishes user message via `sessions.updateMessage()` (which calls `SyncEvent.run(MessageV2.Event.Updated, ...)`), then calls `loop()`.
3. **`SessionPrompt.loop()`** (`prompt.ts:1530-1534`) delegates to `SessionRunState.ensureRunning()`, which creates or reuses a `Runner` for this session.
4. **`Runner.ensureRunning()`** (`effect/runner.ts:104-132`):
   - If **Idle**: starts the work, transitions to Running
   - If **Running** or **ShellThenRun**: returns a Deferred that resolves when the current run finishes (coalesces concurrent callers)
   - If **Shell**: queues the run for after the shell finishes
5. **`runLoop()`** (`prompt.ts:1302-1527`) is the main turn loop:
   - Sets status to `busy`
   - Reads message history, determines if the loop should continue
   - Creates an assistant message → `sessions.updateMessage()` → **SyncEvent**
   - Calls `processor.create()` then `handle.process()` for LLM streaming
   - During streaming: `message.part.delta` (BusEvent), `message.part.updated` (SyncEvent), `message.updated` (SyncEvent)
   - Checks finish reason and tool calls to decide continue/break
   - On break: exits the while loop
6. **Post-loop** (`prompt.ts:1525-1526`): forks `compaction.prune()` (in background), returns `lastAssistant(sessionID)`.
7. **Runner completion** (`run-state.ts:58-61`): when the work Effect completes, the Runner's `onIdle` callback fires:
   - Deletes the runner from the map
   - Calls `status.set(sessionID, { type: "idle" })`

### Runner State Machine

**Source:** `packages/opencode/src/effect/runner.ts`

```
            ensureRunning(work)
  ┌─────────────────────────────────┐
  │                                 v
Idle ──── ensureRunning(work) ──► Running ──── work completes ──► Idle
  │                                 │                              ▲
  │                                 │ cancel                       │
  │                                 └──────────────────────────────┘
  │
  └──── startShell(work) ──► Shell ──── ensureRunning(work) ──► ShellThenRun
                               │                                    │
                               │ shell completes                    │
                               └──► Idle               shell done ──┘──► Running
```

**Key property:** `ensureRunning()` is idempotent. If the runner is already Running, callers receive the same Deferred and wait for the existing run. This prevents duplicate concurrent turns.

### Events Emitted During a Turn

Listed in chronological order for a typical turn:

| Event | Type | When | Source |
|-------|------|------|--------|
| `message.updated` | SyncEvent | User message created | `prompt.ts` (prompt) |
| `session.status` `{type: "busy"}` | BusEvent | Turn starts | `status.ts:75` |
| `message.updated` | SyncEvent | Assistant message created | `prompt.ts:1416` |
| `message.part.updated` | SyncEvent | Each part created/modified | `processor.ts` |
| `message.part.delta` | BusEvent | Streaming text chunks | `processor.ts` |
| `message.updated` | SyncEvent | Assistant message updated (tokens, cost, finish) | `processor.ts` |
| `session.status` `{type: "idle"}` | BusEvent | Turn finishes | `status.ts:75` |
| `session.idle` | BusEvent (deprecated) | Turn finishes | `status.ts:77` |

**Note:** `message.updated` fires **multiple times** per turn — at minimum once for creation and once for completion. Do not use it as a turn-completion signal. Use `session.status {type: "idle"}` or `session.idle` instead.

### Turn Completion Sequence

When the `runLoop` while-loop exits:

1. `compaction.prune()` is forked in the background (`prompt.ts:1525`)
2. `lastAssistant(sessionID)` reads the latest assistant message from DB and returns it
3. The Runner's work Effect completes
4. `finishRun()` (`runner.ts:66-77`) transitions Runner to Idle and calls `onIdle`
5. `onIdle` (`run-state.ts:58-61`):
   - `data.runners.delete(sessionID)` — removes runner from the map
   - `status.set(sessionID, { type: "idle" })` — publishes final status events
6. `SessionStatus.set()` (`status.ts:73-81`):
   - Publishes `session.status` BusEvent with `{type: "idle"}`
   - Publishes `session.idle` BusEvent (deprecated)
   - Deletes session from status map

**Background work after turn completion:**
- `compaction.prune()` — may trigger further SyncEvents if it removes old parts
- `SessionSummary.summarize()` — kicked off at step 1 of the loop (`prompt.ts:1446`), runs in background, may update the session (triggering `session.updated` SyncEvents)
- Share system — if sharing is enabled, may subscribe to message events

---

## Message Model

**Source:** `packages/opencode/src/session/message-v2.ts`

Messages come in two roles:

### User Message

```typescript
{
  id: MessageID,
  sessionID: SessionID,
  role: "user",
  time: { created: number },
  agent: string,           // which agent to use
  model: { providerID, modelID, variant? },
  format?: OutputFormat,   // text or json_schema
  // ... system, tools, summary
}
```

### Assistant Message

```typescript
{
  id: MessageID,
  sessionID: SessionID,
  role: "assistant",
  parentID: MessageID,     // links to the user message that triggered this
  time: { created: number, completed?: number },
  agent: string,
  modelID: ModelID,
  providerID: ProviderID,
  cost: number,
  tokens: { input, output, reasoning, cache: { read, write } },
  finish?: string,         // "stop", "tool-calls", "length", etc.
  error?: ErrorObject,
  structured?: any,        // structured output result
  // ...
}
```

### Parts

Messages have associated **parts** stored in `PartTable`. Part types:

| Type | Description |
|------|-------------|
| `text` | Text content (user input or assistant output) |
| `reasoning` | Model reasoning/thinking content |
| `tool` | Tool call with state machine: pending → running → completed/error |
| `file` | Attached file (image, PDF, etc.) |
| `step-start` / `step-finish` | Step boundaries with token/cost tracking |
| `snapshot` / `patch` | Git snapshot/patch references |
| `subtask` | Delegated subtask |
| `compaction` | Context compaction marker |
| `retry` | Retry attempt record |
| `agent` | Agent delegation |

### Pagination

`GET /session/:id/message` supports cursor-based pagination:
- `limit` — max messages to return
- `before` — opaque base64url cursor from a previous response's `X-Next-Cursor` header or `Link` header

---

## Event Type Reference

### BusEvents (Transient)

| Type | Properties | Source |
|------|-----------|--------|
| `session.status` | `{sessionID, status: {type: "idle"|"busy"|"retry", ...}}` | `session/status.ts` |
| `session.idle` | `{sessionID}` | `session/status.ts` (deprecated) |
| `session.error` | `{sessionID, error}` | `session/index.ts` |
| `session.diff` | `{sessionID, diff}` | `session/index.ts` |
| `message.part.delta` | `{sessionID, messageID, partID, field, delta}` | `session/message-v2.ts` |
| `server.instance.disposed` | `{directory}` | `bus/index.ts` |
| `server.connected` | `{}` | Synthetic (SSE only) |
| `server.heartbeat` | `{}` | Synthetic (SSE only) |
| `global.disposed` | `{}` | `server/routes/global.ts` |
| `installation.updated` | `{version}` | `server/routes/global.ts` |

### SyncEvents (Persistent, also published to Bus)

| Type | Version | Aggregate | Schema |
|------|---------|-----------|--------|
| `session.created` | 1 | `sessionID` | `{sessionID, info: Session.Info}` |
| `session.updated` | 1 | `sessionID` | `{sessionID, info: Partial<Session.Info>}` (sync) / `{sessionID, info: Session.Info}` (bus, via convertEvent) |
| `session.deleted` | 1 | `sessionID` | `{sessionID}` |
| `message.updated` | 1 | `sessionID` | `{sessionID, info: MessageV2.Info}` |
| `message.removed` | 1 | `sessionID` | `{sessionID, messageID}` |
| `message.part.updated` | 1 | `sessionID` | `{sessionID, part: MessageV2.Part, time}` |
| `message.part.removed` | 1 | `sessionID` | `{sessionID, messageID, partID}` |

### SyncEvent → Bus Republication

When a SyncEvent is published via `SyncEvent.run()`, it is automatically republished to the Bus. The `convertEvent` hook (`server/projectors.ts:11-24`) can transform the data before Bus publication. Currently:

- `session.updated` → reads the full session row from DB and replaces the partial update with the complete `Session.Info` object
- All other events → passed through unchanged

---

## Debugging Notes

### Common Pitfalls

1. **`message.updated` fires many times per turn.** It fires when the assistant message is created, during streaming updates, and at completion. Never treat a single `message.updated` as a "turn finished" signal. Use `session.status {type: "idle"}` instead.

2. **GlobalBus has no filtering.** Every `Bus.publish()` from every instance unconditionally emits to GlobalBus. If you're subscribed to `/global/event`, you see everything. Filter by the `directory` field.

3. **`Database.effect()` defers event emission.** Events are not emitted during the transaction — they fire after the transaction commits. If the transaction is the outermost one (not nested), effects run immediately after `.run()`. When called outside any transaction, the callback runs synchronously.

4. **No server-side replay.** SSE endpoints do not honor `Last-Event-ID`. On reconnect, events emitted during disconnection are lost.

5. **The `convertEvent` hook for `session.updated`** reads from the database. If the session row has been updated between the SyncEvent write and the Bus publish (which happens after tx commit), the Bus event will contain the latest DB state, not necessarily the state at the time of the SyncEvent.

6. **Background work after turn completion** can produce additional events:
   - `compaction.prune()` — forked after the loop exits (`prompt.ts:1525`)
   - `SessionSummary.summarize()` — forked at step 1 (`prompt.ts:1446`), may update the session after the turn completes
   - Share system — may subscribe to message events and produce session updates

7. **`Runner.ensureRunning()` coalesces concurrent callers.** If two callers invoke `loop()` for the same session simultaneously, the second caller waits for the first run to complete. It does not start a second run.

### Tracing an Event

To trace how a specific event reaches `/global/event`:

1. Find the `SyncEvent.run()` or `Bus.publish()` call that originates the event
2. For SyncEvents: check the projector in `session/projectors.ts` (DB mutation) and `server/projectors.ts` (convertEvent reshape)
3. The event flows through `Database.effect()` → `Bus.publish()` → `GlobalBus.emit("event")`
4. The `/global/event` handler's `GlobalBus.on("event", ...)` listener pushes the JSON to the `AsyncQueue`
5. The `for await` loop in `streamEvents()` writes it as an SSE frame
