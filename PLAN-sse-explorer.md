# Implementation Plan: OpenCode SSE Stream Explorer TUI

> Drop this document into a Claude Code session to build the tool from scratch.
> Reference `API.md` in this repository for the complete OpenCode API specification.

---

## Goal

Build **`oc-explorer`**, a standalone Terminal User Interface that connects to a running OpenCode server's SSE event stream and presents a real-time visual dashboard of everything happening in the instance. This is a read-only diagnostic/observability tool -- it does not send prompts or modify state.

## Non-goals

- Sending prompts or commands to OpenCode (this is an observer, not a client)
- Replacing the built-in OpenCode TUI
- Supporting the sync-event stream (`/global/sync-event`) -- only `/global/event`
- Persisting event history to disk

---

## 1. Technology Stack

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Runtime | **Bun** | Matches OpenCode ecosystem; native TypeScript, fast startup |
| TUI framework | **ink** (v5+) with **React** | Mature, well-documented, composable components, good box/flexbox layout |
| SSE client | **Raw `fetch()` + manual parsing** | The SDK's `client.global.event()` wraps SSE but returns an async generator that's awkward to integrate with React state. Raw fetch with `ReadableStream` gives us direct control over reconnection, backpressure, and error handling. |
| State management | **React `useReducer`** + context | Simple, no external deps; event reducer pattern maps naturally to SSE events |
| CLI argument parsing | **`parseArgs`** (Node built-in) | Zero deps; we only need `--url`, `--directory`, `--filter` |
| Package manager | **bun** | Already in use in the repo |

### Why not use the SDK?

The SDK's SSE support (`client.global.event()`) returns `ServerSentEventsResult` with an async generator. This works but:
1. Reconnection logic is baked in with defaults we can't fully control from inside an ink render loop.
2. We'd need `@opencode-ai/sdk` as a dependency, which brings in `@hey-api/openapi-ts` runtime code.
3. For a diagnostic tool, seeing the raw SSE wire format is more valuable than typed wrappers.

We'll parse the raw `data: {...}\n\n` lines ourselves. This is ~30 lines of code and gives us full control.

---

## 2. Project Structure

```
packages/oc-explorer/
  package.json
  tsconfig.json
  src/
    index.tsx                 # Entry point: CLI arg parsing, launch app
    app.tsx                   # Root <App> component, layout shell
    sse/
      connection.ts           # SSE fetch + reconnect logic
      parser.ts               # Parse raw SSE lines into typed events
      types.ts                # Event type definitions (from API.md catalog)
    state/
      store.ts                # useReducer + context provider
      reducer.ts              # Event reducer: events -> dashboard state
      types.ts                # Dashboard state shape
    components/
      connection-status.tsx   # Top bar: URL, connection state, uptime
      session-panel.tsx       # Left panel: session list with statuses
      event-log.tsx           # Center panel: scrollable event stream
      detail-panel.tsx        # Right panel: selected event detail
      tool-tracker.tsx        # Sub-panel: active tool executions
      token-counter.tsx       # Footer: aggregate token/cost counters
      alert-bar.tsx           # Permission/question/error alerts
      help-bar.tsx            # Bottom: keybinding hints
    hooks/
      use-sse.ts              # Hook: manages SSE connection lifecycle
      use-keyboard.ts         # Hook: keyboard navigation
      use-filter.ts           # Hook: event type filtering
    util/
      format.ts               # Timestamp, cost, token formatters
      truncate.ts             # Truncate long strings for display
      colors.ts               # Event-type to color mapping
  test/
    parser.test.ts            # SSE parser unit tests
    reducer.test.ts           # State reducer unit tests
    format.test.ts            # Formatter unit tests
    connection.test.ts        # SSE connection with mock server
    components/
      session-panel.test.tsx  # Component snapshot tests
      event-log.test.tsx
      app.test.tsx            # Full app integration test
    fixtures/
      events.ts               # Sample event payloads for all event types
```

---

## 3. SSE Connection Layer

### 3.1 Wire format

The `/global/event` endpoint emits SSE in this format:
```
data: {"directory":"/path/to/project","payload":{"type":"session.status","properties":{"sessionID":"ses_01J...","status":{"type":"busy"}}}}\n\n
```

Key facts from API.md:
- **Envelope:** `{ directory: string, payload: { type: string, properties: Record<string, unknown> } }`
- **Heartbeat:** `server.heartbeat` every 10 seconds (use to detect stale connections)
- **Initial event:** `server.connected` on first connect
- **No Last-Event-ID replay** -- server ignores it; we must re-fetch state on reconnect
- **No compression** on SSE endpoints

### 3.2 Connection state machine

```
DISCONNECTED -> CONNECTING -> CONNECTED -> DISCONNECTED
                    |                          ^
                    v                          |
               CONNECT_FAILED ----[backoff]----+
```

States:
- `DISCONNECTED` -- initial, or after explicit close
- `CONNECTING` -- fetch in flight
- `CONNECTED` -- stream active, receiving events
- `CONNECT_FAILED` -- fetch failed or stream broke; backoff before retry

### 3.3 `connection.ts` specification

```typescript
type ConnectionState = "disconnected" | "connecting" | "connected" | "connect_failed"

type ConnectionOptions = {
  url: string                           // Full URL: e.g. "http://127.0.0.1:4096/global/event"
  directory?: string                    // Optional directory filter
  onEvent: (event: GlobalEvent) => void
  onStateChange: (state: ConnectionState) => void
  onError: (error: Error) => void
  maxRetries?: number                   // Default: 50
  signal?: AbortSignal
}

function createConnection(options: ConnectionOptions): {
  connect(): void
  disconnect(): void
  state: ConnectionState
}
```

Implementation notes:
- Use `fetch()` with `signal` for cancellation.
- Read response body as `ReadableStream<Uint8Array>`, decode with `TextDecoder`, split on `\n\n`.
- Exponential backoff on reconnect: 1s, 2s, 4s, 8s, capped at 30s.
- Detect stale connection: if no event (including heartbeat) for 30s, force reconnect.
- On reconnect, emit a synthetic `_reconnected` event so the UI can show a gap marker.
- Pass `directory` as query param if provided: `?directory=encodeURIComponent(dir)`.

### 3.4 `parser.ts` specification

```typescript
type GlobalEvent = {
  directory: string
  payload: {
    type: string
    properties: Record<string, unknown>
  }
}

function parseSSELine(line: string): GlobalEvent | null
// Strips "data: " prefix, JSON.parse, validates shape. Returns null for heartbeats/empty lines.

function createSSEParser(): {
  feed(chunk: string): GlobalEvent[]
  // Buffers partial lines, splits on \n\n, returns complete parsed events.
}
```

### 3.5 `types.ts` -- event type definitions

Define a string literal union for all known event types (from API.md event catalog):

```typescript
type EventType =
  // Session lifecycle
  | "session.created" | "session.updated" | "session.deleted"
  | "session.status" | "session.idle" | "session.compacted"
  | "session.diff" | "session.error"
  // Messages
  | "message.updated" | "message.removed"
  | "message.part.updated" | "message.part.removed" | "message.part.delta"
  // Permissions
  | "permission.updated" | "permission.replied"
  // Questions
  | "question.asked" | "question.replied" | "question.rejected"
  // Files & VCS
  | "file.edited" | "file.watcher.updated" | "vcs.branch.updated" | "project.updated"
  // Infrastructure
  | "server.connected" | "server.heartbeat" | "server.instance.disposed" | "global.disposed"
  | "installation.updated" | "installation.update-available"
  | "lsp.updated" | "lsp.client.diagnostics" | "mcp.tools.changed" | "mcp.browser.open.failed"
  | "command.executed"
  // PTY
  | "pty.created" | "pty.updated" | "pty.exited" | "pty.deleted"
  // Workspaces
  | "workspace.ready" | "workspace.failed" | "worktree.ready" | "worktree.failed"
  // TUI
  | "tui.prompt.append" | "tui.command.execute" | "tui.toast.show" | "tui.session.select"
  // Todos
  | "todo.updated"

type EventCategory = "session" | "message" | "permission" | "question" | "file"
                   | "infra" | "pty" | "workspace" | "tui" | "todo"

function categorize(type: EventType): EventCategory
function colorForCategory(category: EventCategory): string
```

---

## 4. Dashboard State

### 4.1 State shape (`state/types.ts`)

```typescript
type DashboardState = {
  // Connection
  connection: {
    state: ConnectionState
    url: string
    connectedAt: number | null
    reconnectCount: number
    lastEventAt: number | null
  }

  // Sessions (keyed by sessionID)
  sessions: Map<string, {
    info: SessionSummary
    status: SessionStatus          // {type:"idle"} | {type:"busy"} | {type:"retry",...}
    lastActivity: number
    activeTools: ToolExecution[]    // Currently running tools
    messageCount: number
    totalCost: number
    totalTokens: { input: number, output: number, reasoning: number }
  }>

  // Event log (ring buffer, most recent first)
  events: {
    items: EventLogEntry[]
    maxSize: number                // Default: 500
  }

  // Alerts (permissions, questions, errors -- newest first)
  alerts: Alert[]

  // Aggregate counters
  counters: {
    totalEvents: number
    eventsByType: Map<string, number>
    totalCost: number
    totalTokens: { input: number, output: number }
    filesEdited: Set<string>
  }

  // UI state
  ui: {
    selectedSessionID: string | null
    selectedEventIndex: number
    filter: EventCategory[] | null  // null = show all
    detailExpanded: boolean
    panel: "sessions" | "events" | "detail"  // which panel has focus
  }
}

type SessionSummary = {
  id: string
  title: string
  directory: string
  slug: string
}

type SessionStatus = { type: "idle" } | { type: "busy" } | { type: "retry", attempt: number, message: string, next: number }

type ToolExecution = {
  callID: string
  tool: string
  sessionID: string
  status: "pending" | "running"
  startedAt: number
}

type EventLogEntry = {
  id: number                     // Monotonic counter
  timestamp: number
  directory: string
  type: string
  category: EventCategory
  summary: string                // One-line human-readable summary
  properties: Record<string, unknown>
}

type Alert = {
  id: string
  type: "permission" | "question" | "error"
  sessionID: string
  title: string
  timestamp: number
  properties: Record<string, unknown>
}
```

### 4.2 Reducer (`state/reducer.ts`)

The reducer processes `GlobalEvent` payloads and updates the dashboard state. Key transitions:

| Event type | State mutation |
|------------|---------------|
| `server.connected` | Set connection state to connected, record timestamp |
| `session.created` | Add session to map with idle status |
| `session.updated` | Update session info (title, summary) |
| `session.deleted` | Remove session from map |
| `session.status` | Update session status (`idle`/`busy`/`retry`) |
| `session.idle` | Set session status to idle, clear active tools |
| `session.error` | Add alert |
| `message.updated` | Increment session messageCount; if assistant with cost/tokens, accumulate |
| `message.part.updated` | If tool part: update activeTools (add pending/running, remove completed/error) |
| `message.part.delta` | No state change needed (too noisy for the log) -- optionally filter out |
| `permission.updated` | Add permission alert |
| `permission.replied` | Remove permission alert |
| `question.asked` | Add question alert |
| `question.replied` / `question.rejected` | Remove question alert |
| `file.edited` | Add to filesEdited counter |
| `todo.updated` | No-op (or show in session detail) |
| `command.executed` | Log only |
| `*` (any event) | Append to event log ring buffer, increment counters |

**Summary generation:** Each event gets a one-line summary for the event log:
- `session.created` -> `"Session created: {title}"`
- `session.status` -> `"Session {id}: {status.type}"`
- `message.updated` -> `"Message from {role} in {sessionID}" (+ cost if assistant)`
- `message.part.updated` -> `"[{part.type}] {tool name or text preview}"`
- `permission.updated` -> `"Permission requested: {title}"`
- `file.edited` -> `"File edited: {path}"`
- `server.heartbeat` -> filtered out of log (but updates lastEventAt)

---

## 5. UI Layout

```
+--[Connection: http://127.0.0.1:4096 | CONNECTED | 5m23s | 847 events | $0.42]--+
|                          |                               |                       |
|  Sessions (4)            |  Event Stream                 |  Detail               |
|                          |                               |                       |
|  > [BUSY] Fix auth bug   |  12:34:05 [session] status:   |  session.status        |
|    [IDLE] Refactor DB     |           busy ses_01J..      |  ───────────────       |
|    [IDLE] Add tests       |  12:34:06 [message] part:     |  sessionID: ses_01J... |
|    [RETRY] Deploy fix     |           [tool] bash running |  status:               |
|                          |  12:34:07 [file] edited:      |    type: busy          |
|  ── Active Tools ──      |           src/auth/index.ts   |                       |
|  bash (ses_01J..) 3.2s   |  12:34:08 [perm] requested:  |  Raw JSON:             |
|  read (ses_01J..) 0.1s   |           bash: npm install   |  { "type": "session... |
|                          |  12:34:09 [message] part:     |                       |
|                          |           [text] "I'll fix..." |                       |
+──────────────────────────+───────────────────────────────+───────────────────────+
| [!] Permission pending: bash "npm install" in ses_01J... (3s ago)                |
+────────────────────────────────────────────────────────────────────────────────-──+
| q:quit  tab:panel  j/k:scroll  enter:expand  f:filter  c:clear  ?:help          |
+----------------------------------------------------------------------------------+
```

### Layout breakdown

| Region | Component | Size |
|--------|-----------|------|
| Top bar | `<ConnectionStatus>` | 1 row, full width |
| Left panel | `<SessionPanel>` + `<ToolTracker>` | 30% width |
| Center panel | `<EventLog>` | 40% width |
| Right panel | `<DetailPanel>` | 30% width |
| Alert bar | `<AlertBar>` | 1-2 rows, full width (hidden when no alerts) |
| Bottom bar | `<HelpBar>` | 1 row, full width |

### Color scheme

| Category | Color | Badge |
|----------|-------|-------|
| session | cyan | `[session]` |
| message | green | `[message]` |
| permission | yellow/bold | `[perm]` |
| question | magenta | `[question]` |
| file | blue | `[file]` |
| infra | dim/gray | `[infra]` |
| pty | white | `[pty]` |
| error/alert | red/bold | `[error]` |
| tool states | pending=dim, running=yellow, completed=green, error=red | |
| session status | idle=green, busy=yellow, retry=red | |

---

## 6. Keyboard Navigation

| Key | Action |
|-----|--------|
| `Tab` / `Shift+Tab` | Cycle focus between panels (sessions -> events -> detail) |
| `j` / `Down` | Scroll down in focused panel |
| `k` / `Up` | Scroll up in focused panel |
| `Enter` | In event log: show full detail in right panel. In sessions: select and filter events to that session. |
| `Escape` | Clear selection / collapse detail |
| `f` | Open filter picker (toggle event categories on/off) |
| `c` | Clear event log |
| `p` | Pause/resume event ingestion (buffer events while paused) |
| `/` | Search/filter event log by text |
| `1`-`4` | Jump to panel by number |
| `q` / `Ctrl+C` | Quit |
| `?` | Toggle help overlay |

---

## 7. CLI Interface

```
oc-explorer [options]

Options:
  --url, -u        OpenCode server URL (default: http://127.0.0.1:4096)
  --directory, -d  Filter events to specific project directory
  --filter, -f     Comma-separated event categories to show (default: all)
                   Categories: session,message,permission,question,file,infra,pty,workspace,tui,todo
  --no-color       Disable colors
  --json           Output raw events as NDJSON to stdout (no TUI, for piping)
  --help, -h       Show help
  --version, -v    Show version

Examples:
  oc-explorer                                    # Connect to default local server
  oc-explorer --url http://192.168.1.5:4096      # Connect to remote server
  oc-explorer -d /Users/me/myproject             # Filter to one project
  oc-explorer -f session,message,permission      # Only show these categories
  oc-explorer --json | jq '.payload.type'        # Pipe raw events
```

The `--json` mode skips the TUI entirely and writes each `GlobalEvent` as a JSON line to stdout. This enables piping into `jq`, `grep`, log files, or other tools.

---

## 8. Implementation Steps

Execute these in order. Each step should result in a working (if incomplete) state.

### Step 1: Project scaffolding
- Create `packages/oc-explorer/` with `package.json`, `tsconfig.json`.
- Dependencies: `ink` (^5), `react` (^18), `@types/react`.
- Dev dependencies: `bun-types`, `@types/bun`.
- Add `bin` field pointing to `src/index.tsx`.
- Verify `bun run src/index.tsx --help` prints usage.

### Step 2: SSE parser and connection
- Implement `src/sse/parser.ts` with `createSSEParser()`.
- Implement `src/sse/types.ts` with event type definitions.
- Implement `src/sse/connection.ts` with `createConnection()`.
- Write `test/parser.test.ts` and `test/connection.test.ts`.
- Verify by running against a live OpenCode server with `--json` mode (just print events to stdout).

### Step 3: State management
- Implement `src/state/types.ts` (dashboard state shape).
- Implement `src/state/reducer.ts` (event -> state transitions).
- Implement `src/state/store.ts` (React context + `useReducer`).
- Write `test/reducer.test.ts` with fixture events covering every event type.

### Step 4: Minimal TUI shell
- Implement `src/app.tsx` with ink `<Box>` layout (three columns + top/bottom bars).
- Implement `src/components/connection-status.tsx` (top bar).
- Implement `src/components/help-bar.tsx` (bottom bar with keybindings).
- Implement `src/hooks/use-sse.ts` (connect on mount, dispatch events to reducer).
- Verify: app renders, connects to server, shows connection status changing.

### Step 5: Event log panel
- Implement `src/components/event-log.tsx` (scrollable list of event summaries).
- Implement `src/util/format.ts` (timestamps, truncation).
- Implement `src/util/colors.ts` (category colors).
- Implement keyboard scrolling (`j`/`k`/`Up`/`Down`).
- Verify: events stream into the log in real time.

### Step 6: Session panel
- Implement `src/components/session-panel.tsx` (session list with status badges).
- Implement `src/components/tool-tracker.tsx` (active tool list below sessions).
- Wire session selection to filter event log.
- Verify: sessions appear/disappear, status badges update, tool executions tracked.

### Step 7: Detail panel and alerts
- Implement `src/components/detail-panel.tsx` (selected event JSON + formatted view).
- Implement `src/components/alert-bar.tsx` (permission/question/error alerts).
- Implement `src/components/token-counter.tsx` (footer aggregate stats).
- Wire `Enter` key to expand detail.
- Verify: selecting an event shows its full payload; alerts appear for permission events.

### Step 8: Filtering, search, pause
- Implement `src/hooks/use-filter.ts` (category toggle state).
- Implement `f` key filter picker.
- Implement `p` pause/resume.
- Implement `/` text search within event log.
- Implement `c` clear.
- Implement `--filter` and `--directory` CLI args.

### Step 9: Polish and edge cases
- Handle terminal resize gracefully.
- Handle extremely rapid events (throttle renders to 30fps).
- Handle very long event properties (truncation, horizontal scroll in detail).
- Add elapsed-time display on active tools.
- Test with a session that generates hundreds of rapid tool calls.
- Test reconnection by killing and restarting the server.

### Step 10: JSON output mode
- Implement `--json` flag that skips ink render and writes NDJSON to stdout.
- Ensure clean exit on pipe close (EPIPE).

---

## 9. Test Plan

### Unit tests (run with `bun test`)

| Test file | What it covers | Cases |
|-----------|---------------|-------|
| `parser.test.ts` | SSE line parsing | Valid data lines, partial chunks, empty lines, malformed JSON, multi-event chunks, heartbeat filtering |
| `reducer.test.ts` | State transitions | Every event type from the catalog; session lifecycle (create -> busy -> idle -> delete); tool state machine (pending -> running -> completed); alert lifecycle (permission asked -> replied); ring buffer overflow; counter accumulation; cost/token aggregation from assistant messages |
| `format.test.ts` | Display formatters | Timestamp formatting (relative and absolute); cost formatting ($0.0042 vs $1.23); token count formatting (1,234 vs 1.2M); string truncation; session ID shortening |
| `connection.test.ts` | SSE connection | Successful connect (mock HTTP server returning SSE); reconnect on stream close; exponential backoff; abort signal cancellation; stale connection detection (no heartbeat for 30s); error callback on non-200 response |

### Component tests (ink testing utilities)

| Test file | What it covers |
|-----------|---------------|
| `session-panel.test.tsx` | Renders session list; status badge colors; selected session highlight; empty state |
| `event-log.test.tsx` | Renders event entries; scrolling; category coloring; filter application; search highlighting |
| `app.test.tsx` | Full app renders without crash; keyboard navigation between panels; filter toggle |

### Integration tests

| Scenario | Method |
|----------|--------|
| **Live connection** | Start `opencode serve`, run explorer, verify events appear. Manual test, not automated. |
| **Reconnection** | Start server, connect explorer, kill server, restart server, verify explorer reconnects and shows gap. Manual. |
| **High throughput** | Send 100 rapid events via a test script posting to `/log`; verify no dropped events and UI remains responsive. |
| **JSON mode pipe** | `oc-explorer --json --url ... \| head -5` -- verify 5 clean JSON lines and clean exit. |

### Test fixtures (`test/fixtures/events.ts`)

Export a `SAMPLE_EVENTS` object with one example payload per event type, sourced from the API.md event catalog. These are used across all unit tests. Example:

```typescript
export const SAMPLE_EVENTS = {
  "session.created": {
    directory: "/Users/dev/myproject",
    payload: {
      type: "session.created",
      properties: {
        sessionID: "ses_01JTEST",
        info: {
          id: "ses_01JTEST", slug: "fix-auth-bug", title: "Fix auth bug",
          projectID: "prj_01J", directory: "/Users/dev/myproject",
          version: "1.0.0", time: { created: Date.now(), updated: Date.now() }
        }
      }
    }
  },
  // ... one per event type
}
```

---

## 10. API Integration Gotchas

These are distilled from `API.md` pitfalls and are directly relevant to this tool's implementation. Keep these in mind during development.

1. **Heartbeat is the liveness signal.** `server.heartbeat` fires every 10s. If 30s pass with no event of any kind, the connection is dead -- force reconnect. Do not rely on TCP keepalive.

2. **`server.connected` is your handshake.** It fires once on initial connection. Use it to confirm the connection is live and to trigger an initial state fetch if needed. On reconnect (after stream break), you get a new `server.connected`.

3. **`message.part.delta` is high-frequency noise.** These fire for every text chunk during streaming. Either filter them out of the event log by default, or batch/debounce them. They contain `{ field, delta }` where `delta` is a string fragment.

4. **`session.status` uses object variants, not strings.** All three states are `{type:"idle"}`, `{type:"busy"}`, `{type:"retry",...}`. Never compare with `=== "idle"`.

5. **`session.deleted` carries the full session, not just an ID.** The payload is `{info: Session}`, not `{sessionID: string}`. Extract the ID from `info.id`.

6. **`session.diff` field is `diff` (singular).** Not `diffs`. The payload is `{sessionID, diff: FileDiff[]}`.

7. **Permission events use different names in the SDK vs Bus.** The SSE stream emits `permission.updated` (not `permission.asked`). The payload is the flat `Permission` object, not wrapped in `{request: ...}`.

8. **The directory field in the envelope may differ per event.** `/global/event` wraps every event in `{directory, payload}`. The directory indicates which OpenCode instance emitted the event. If monitoring multiple projects, use this for routing.

9. **No replay on reconnect.** After reconnection, any events during the gap are lost. For sessions panel accuracy, consider fetching `GET /session/status` on reconnect to refresh all session states. This is a REST call, not part of the SSE stream.

10. **`AssistantMessage` carries cost and token data.** When `message.updated` fires with `role: "assistant"`, extract `cost` (USD float) and `tokens: {input, output, reasoning, cache: {read, write}}` for the dashboard counters.

---

## 11. Release Guidance

### Package configuration

```json
{
  "name": "oc-explorer",
  "version": "0.1.0",
  "type": "module",
  "bin": { "oc-explorer": "./src/index.tsx" },
  "files": ["src/", "README.md"],
  "engines": { "bun": ">=1.0" },
  "dependencies": {
    "ink": "^5.0.0",
    "react": "^18.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.0.0",
    "bun-types": "latest"
  }
}
```

### Pre-release checklist

- [ ] All unit tests pass (`bun test`)
- [ ] Manual test: connect to live OpenCode server, observe session lifecycle events
- [ ] Manual test: reconnection after server restart
- [ ] Manual test: `--json` mode pipes cleanly to `jq`
- [ ] Manual test: `--directory` filter works
- [ ] Manual test: `--filter` category filter works
- [ ] Manual test: `--no-color` works
- [ ] Terminal resize doesn't crash
- [ ] Clean exit on `q` and `Ctrl+C` (no dangling connections)
- [ ] Works in terminals: iTerm2, Terminal.app, VS Code integrated terminal
- [ ] No TypeScript errors (`bun run --bun tsc --noEmit`)

### Versioning

- `0.1.0` -- MVP with all panels, keyboard nav, filtering
- `0.2.0` -- Reconnection state recovery (fetch session status on reconnect)
- `0.3.0` -- Event recording/playback mode (save/load NDJSON files)

### Distribution

For now, run directly from the monorepo with `bun run packages/oc-explorer/src/index.tsx`. If this proves useful, consider publishing to npm as `oc-explorer` or adding it to the OpenCode install bundle.

---

## 12. Open Questions

Decisions to make during implementation, not before:

1. **Should reconnection trigger a REST call to `/session/status`?** This would give accurate session states after a gap, but adds a REST dependency to what's otherwise a pure SSE consumer. Start without it; add if the stale-state problem is noticeable.

2. **Should `message.part.delta` events be shown at all?** They're noisy but show real-time text streaming. Option: show them only when a specific session is selected, collapsed into a single "streaming..." indicator otherwise.

3. **Should the tool tracker show elapsed time with a live-updating counter?** ink supports `setInterval`-based re-renders, but this adds continuous CPU usage. Option: update elapsed time only when new events arrive (event-driven refresh).

4. **Should we support connecting to multiple OpenCode servers?** The `/global/event` stream already multiplexes by directory, so one server connection covers all instances on that server. Multiple server support would require multiple connections and a server-selector UI. Defer unless needed.
