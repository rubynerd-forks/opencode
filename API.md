# OpenCode API Reference

> Complete integration guide for the OpenCode local HTTP API and `@opencode-ai/sdk` JavaScript SDK.
> Auto-generated OpenAPI spec lives at `packages/sdk/openapi.json` (12,662 lines, OpenAPI 3.1.1).

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Server Lifecycle](#server-lifecycle)
3. [SDK Quick Start](#sdk-quick-start)
4. [Authentication](#authentication)
5. [Request Conventions](#request-conventions)
6. [Endpoints Reference](#endpoints-reference)
7. [Core Domain Types](#core-domain-types)
8. [Server-Sent Events (SSE)](#server-sent-events-sse)
9. [Error Handling](#error-handling)
10. [Integration Pitfalls](#integration-pitfalls)

---

## Architecture Overview

OpenCode runs as a **local HTTP server** (Hono on Bun) that exposes a REST+SSE API. Clients interact with it either via raw HTTP or the typed `@opencode-ai/sdk` package. The server manages AI sessions, tool execution, file operations, and provider credentials locally.

**Key facts:**
- **Framework:** Hono (routes defined via `describeRoute()` decorators, auto-generates OpenAPI spec)
- **Runtime:** Bun (`Bun.serve()` with native WebSocket support)
- **Database:** SQLite via Drizzle ORM (sessions, messages, parts, permissions, todos)
- **LLM integration:** Vercel AI SDK (`ai` package) with `streamText()` for provider-agnostic streaming
- **Internal architecture:** Effect.js services with dependency injection, Zod validation throughout
- **SDK generation:** `@hey-api/openapi-ts` v0.90.10 auto-generates the TypeScript SDK from the OpenAPI spec

**Communication patterns:**
| Pattern | Count | Usage |
|---------|-------|-------|
| REST/JSON | ~100 endpoints | CRUD, commands, config |
| Server-Sent Events | 3 endpoints | Real-time events |
| WebSocket | 1 endpoint | PTY terminal sessions |

---

## Server Lifecycle

### Starting the server

```bash
# CLI
opencode serve --hostname 127.0.0.1 --port 4096

# Programmatic (SDK)
import { createOpencodeServer } from "@opencode-ai/sdk/server"

const server = await createOpencodeServer({
  hostname: "127.0.0.1",  // default
  port: 4096,             // default; 0 = auto-select
  timeout: 5000,          // ms to wait for startup
  config: { logLevel: "DEBUG" },
})
// server.url → "http://127.0.0.1:4096"
// server.close() → kills the process
```

The SDK spawns `opencode serve` as a child process, passes config via `OPENCODE_CONFIG_CONTENT` env var, and waits for the stdout line `"opencode server listening on <url>"`.

**Port selection:** If port is 0, the server tries 4096 first, then falls back to a kernel-assigned ephemeral port.

### Stopping the server

```
POST /global/dispose     → shuts down all instances
POST /instance/dispose   → shuts down current instance only
```

---

## SDK Quick Start

```bash
npm install @opencode-ai/sdk
```

### Convenience: server + client

```typescript
import { createOpencode } from "@opencode-ai/sdk"

const { client, server } = await createOpencode({ port: 4096 })

// Use client...
const sessions = await client.session.list()

// Clean up
server.close()
```

### Client-only (connect to existing server)

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk/client"

const client = createOpencodeClient({
  baseUrl: "http://127.0.0.1:4096",
  directory: "/path/to/project",  // sets x-opencode-directory header
})
```

### Package exports

| Import path | Purpose |
|-------------|---------|
| `@opencode-ai/sdk` | Full: `createOpencode()`, `createOpencodeClient()`, `createOpencodeServer()`, all types |
| `@opencode-ai/sdk/client` | Client only: `createOpencodeClient()`, all types |
| `@opencode-ai/sdk/server` | Server only: `createOpencodeServer()`, `createOpencodeTui()` |
| `@opencode-ai/sdk/v2` | V2 API (adds workspace support via `experimental_workspaceID`) |
| `@opencode-ai/sdk/v2/client` | V2 client only |

### Client configuration

```typescript
createOpencodeClient({
  baseUrl: string,          // Required: server URL
  directory?: string,       // Project directory (→ x-opencode-directory header)
  fetch?: typeof fetch,     // Custom fetch (default: global fetch with timeout=false)
  headers?: Record<string, string>,
  throwOnError?: boolean,   // Default false — errors in response object, not thrown
})
```

### Response shape

With `throwOnError: false` (default):
```typescript
const result = await client.session.list()
// result: { data?: T, error?: E, request: Request, response: Response }
```

With `throwOnError: true`:
```typescript
const data = await client.session.list({ throwOnError: true })
// Returns data directly; throws on HTTP error
```

---

## Authentication

### Server-level auth (HTTP Basic)

Optional. Enabled by setting environment variables:
- `OPENCODE_SERVER_PASSWORD` — required to enable auth
- `OPENCODE_SERVER_USERNAME` — defaults to `"opencode"`

When enabled, all requests except CORS preflight (OPTIONS) require Basic Auth.

### Provider credentials

Stored in the platform-specific data directory (mode 0o600):
- **macOS:** `~/Library/Application Support/opencode/auth.json`
- **Linux:** `~/.local/share/opencode/auth.json`
- **Windows:** `%LOCALAPPDATA%/opencode/auth.json`

Format:

```json
{
  "anthropic": { "type": "api", "key": "sk-ant-..." },
  "openai": { "type": "oauth", "access": "...", "refresh": "...", "expires": 1234567890 },
  "custom": { "type": "wellknown", "key": "...", "token": "..." }
}
```

Three credential types: `api` (bearer key), `oauth` (OAuth2 with refresh), `wellknown` (dual key+token).

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| `PUT` | `/auth/{providerID}` | Set credentials for a provider |
| `DELETE` | `/auth/{providerID}` | Remove credentials for a provider |
| `GET` | `/provider` | List providers with available models |
| `GET` | `/provider/auth` | Get auth methods for providers |
| `POST` | `/provider/{providerID}/oauth/authorize` | Start OAuth flow → returns `{ url }` |
| `POST` | `/provider/{providerID}/oauth/callback` | Complete OAuth with `{ code, state? }` |

**Important:** Provider IDs with trailing slashes are normalized (e.g., `openai/` → `openai`). The `Auth.all()` method silently drops malformed entries from `auth.json` — if providers appear missing, check the file for JSON issues.

---

## Request Conventions

### Directory & workspace routing

Every endpoint accepts optional routing parameters:

| Parameter | Source | Purpose |
|-----------|--------|---------|
| `directory` | Query param or `x-opencode-directory` header | Routes request to the correct project instance |
| `workspace` | Query param or `x-opencode-workspace` header | Routes to a specific workspace (V2/experimental) |

The SDK automatically converts `directory` from the header to a query param on GET/HEAD requests via a request interceptor.

### Content types

- **Request bodies:** `application/json`
- **Responses:** `application/json` (REST), `text/event-stream` (SSE)
- **WebSocket:** `/pty/{ptyID}/connect`

### Pagination

- **Session lists:** `GET /session` supports `limit`, `start` (timestamp — sessions updated on/after), `search`, `roots` (boolean).
- **Experimental session list:** `GET /experimental/session` adds `cursor` (timestamp) and `archived` (boolean) params.
- **Messages:** `GET /session/{sessionID}/message` supports `limit` and `before` (a message ID string, **not** a timestamp or cursor). Setting `before` requires `limit` to be set.

### CORS policy

Allowed origins:
- `localhost:*` (any port)
- `127.0.0.1:*` (any port)
- `tauri://localhost`, `http://tauri.localhost`, `https://tauri.localhost` (Tauri desktop app)
- `*.opencode.ai` over HTTPS
- Custom origins via `--cors` flag

### Compression

gzip enabled on all endpoints **except** SSE streams and `POST /session/{sessionID}/prompt_async`.

---

## Endpoints Reference

### Global / System

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/global/health` | `global.health` | Health check → `{ healthy: true, version }` |
| `GET` | `/global/event` | `global.event` | SSE stream of all cross-instance events |
| `GET` | `/global/sync-event` | `global.sync-event.subscribe` | SSE stream of sync events |
| `GET` | `/global/config` | `global.config.get` | Get global config |
| `PATCH` | `/global/config` | `global.config.update` | Update global config |
| `POST` | `/global/dispose` | `global.dispose` | Shut down all instances |
| `POST` | `/global/upgrade` | `global.upgrade` | Upgrade OpenCode to specified version |
| `POST` | `/instance/dispose` | `instance.dispose` | Shut down current instance |

### Sessions (core feature)

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/session` | `session.list` | List sessions. Query: `directory?`, `search?`, `roots?`, `start?`, `limit?` |
| `POST` | `/session` | `session.create` | Create session. Body: `{ parentID?, title? }` |
| `GET` | `/session/status` | `session.status` | Status of all sessions → `Record<id, {type:"idle"} \| {type:"busy"} \| {type:"retry",...}>` |
| `GET` | `/session/{sessionID}` | `session.get` | Get session details |
| `PATCH` | `/session/{sessionID}` | `session.update` | Update session (title, archive) |
| `DELETE` | `/session/{sessionID}` | `session.delete` | Delete session (cascades messages/parts) |
| `GET` | `/session/{sessionID}/children` | `session.children` | Get forked child sessions |
| `GET` | `/session/{sessionID}/todo` | `session.todo` | Get session todo list |
| `GET` | `/session/{sessionID}/diff` | `session.diff` | Get file diffs for session |
| `POST` | `/session/{sessionID}/init` | `session.init` | Analyze app and create AGENTS.md |
| `POST` | `/session/{sessionID}/fork` | `session.fork` | Fork session at optional messageID |
| `POST` | `/session/{sessionID}/abort` | `session.abort` | Abort current operation |
| `POST` | `/session/{sessionID}/summarize` | `session.summarize` | Summarize session |
| `POST` | `/session/{sessionID}/revert` | `session.revert` | Revert to `{ messageID?, partID? }` |
| `POST` | `/session/{sessionID}/unrevert` | `session.unrevert` | Restore reverted messages |
| `POST` | `/session/{sessionID}/share` | `session.share` | Create shareable URL |
| `DELETE` | `/session/{sessionID}/share` | `session.unshare` | Remove share |

### Messages & Prompting

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/session/{sessionID}/message` | `session.messages` | List messages. Query: `limit?`, `before?` (message ID) |
| `GET` | `/session/{sessionID}/message/{messageID}` | `session.message` | Get message with parts |
| `DELETE` | `/session/{sessionID}/message/{messageID}` | `session.deleteMessage` | Delete message |
| `DELETE` | `/session/{sessionID}/message/{messageID}/part/{partID}` | `part.delete` | Delete part |
| `PATCH` | `/session/{sessionID}/message/{messageID}/part/{partID}` | `part.update` | Update part |
| **`POST`** | **`/session/{sessionID}/message`** | **`session.prompt`** | **Send prompt (synchronous) — blocks until AI completes** |
| **`POST`** | **`/session/{sessionID}/prompt_async`** | **`session.prompt_async`** | **Send prompt (async) — returns 204 immediately, completion via SSE** |
| `POST` | `/session/{sessionID}/command` | `session.command` | Execute named command |
| `POST` | `/session/{sessionID}/shell` | `session.shell` | Run shell command via AI agent |

**Prompt request body:**
```typescript
{
  parts: Array<TextPartInput | FilePartInput | AgentPartInput | SubtaskPartInput>,
  messageID?: string,      // parent message (for threading)
  model?: { providerID: string, modelID: string },
  agent?: string,          // agent name
  system?: string,         // additional system prompt
  noReply?: boolean,       // store message without generating response
  format?: OutputFormat,   // "text" or { type: "json_schema", schema, retryCount }
  tools?: Record<string, boolean>,  // deprecated
}
```

**Prompt response:** `{ info: AssistantMessage, parts: Part[] }`

### Files & Search

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/file` | `file.list` | List directory. Query: `path` (required) |
| `GET` | `/file/content` | `file.read` | Read file. Query: `path` (required), `encoding?` |
| `GET` | `/file/status` | `file.status` | Git file status (added/modified/deleted) |
| `GET` | `/find` | `find.text` | Ripgrep text search. Query: `query` (required), `context?` |
| `GET` | `/find/file` | `find.files` | Find files by name/pattern. Query: `query` (required) |
| `GET` | `/find/symbol` | `find.symbols` | Find workspace symbols via LSP. Query: `query` (required) |

### Configuration

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/config` | `config.get` | Get instance config |
| `PATCH` | `/config` | `config.update` | Update instance config |
| `GET` | `/config/providers` | `config.providers` | List configured providers |
| `GET` | `/path` | `path.get` | Get paths: `{ home, state, config, worktree, directory }` |
| `GET` | `/vcs` | `vcs.get` | Get VCS info: `{ branch }` |

### Permissions

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/permission` | `permission.list` | List pending permission requests |
| `POST` | `/permission/{requestID}/reply` | `permission.reply` | Reply: `{ reply: "once"\|"always"\|"reject", message? }` |
| `POST` | `/session/{sessionID}/permissions/{permissionID}` | `permission.respond` | Session-scoped permission response |

### Projects

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/project` | `project.list` | List all projects |
| `GET` | `/project/current` | `project.current` | Get current project |
| `PATCH` | `/project/{projectID}` | `project.update` | Update project properties |
| `POST` | `/project/git/init` | `project.initGit` | Initialize git repo |

### Providers & Auth

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/provider` | `provider.list` | List providers with models |
| `GET` | `/provider/auth` | `provider.auth` | Get auth methods |
| `POST` | `/provider/{providerID}/oauth/authorize` | `provider.oauth.authorize` | Start OAuth → `{ url }` |
| `POST` | `/provider/{providerID}/oauth/callback` | `provider.oauth.callback` | OAuth callback: `{ code, state? }` |

### MCP (Model Context Protocol)

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/mcp` | `mcp.status` | All MCP server statuses |
| `POST` | `/mcp` | `mcp.add` | Add MCP server |
| `POST` | `/mcp/{name}/connect` | `mcp.connect` | Connect to MCP server |
| `POST` | `/mcp/{name}/disconnect` | `mcp.disconnect` | Disconnect MCP server |
| `POST` | `/mcp/{name}/auth` | `mcp.auth.start` | Start MCP OAuth → `{ url }` |
| `POST` | `/mcp/{name}/auth/callback` | `mcp.auth.callback` | MCP OAuth callback |
| `POST` | `/mcp/{name}/auth/authenticate` | `mcp.auth.authenticate` | Full MCP OAuth flow (opens browser) |
| `DELETE` | `/mcp/{name}/auth` | `mcp.auth.remove` | Remove MCP auth |

### PTY (Pseudo-Terminal)

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/pty` | `pty.list` | List PTY sessions |
| `POST` | `/pty` | `pty.create` | Create PTY: `{ command?, args?, cwd?, title?, env? }` |
| `GET` | `/pty/{ptyID}` | `pty.get` | Get PTY details |
| `PUT` | `/pty/{ptyID}` | `pty.update` | Update PTY |
| `DELETE` | `/pty/{ptyID}` | `pty.remove` | Remove PTY |
| `GET` | `/pty/{ptyID}/connect` | `pty.connect` | **WebSocket** connection to PTY |

### Tools (Experimental)

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/experimental/tool/ids` | `tool.ids` | List all tool IDs |
| `GET` | `/experimental/tool` | `tool.list` | List tools with schemas. Query: `provider`, `model` (required) |

### Other

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `POST` | `/log` | `app.log` | Write to server log: `{ service, level, message, extra? }` |
| `GET` | `/experimental/session` | `experimental.session.list` | List sessions across all projects (returns `GlobalSession[]`). Query: `archived?`, `cursor?`, `limit?` |
| `GET` | `/experimental/resource` | `experimental.resource.list` | List all MCP resources from connected servers |
| `GET` | `/event` | `event.subscribe` | Instance-level SSE event stream |
| `GET` | `/agent` | `app.agents` | List all agents |
| `GET` | `/skill` | `app.skills` | List all skills |
| `GET` | `/command` | `command.list` | List all commands |
| `GET` | `/question` | `question.list` | List pending questions |
| `POST` | `/question/{requestID}/reply` | `question.reply` | Answer a question |
| `POST` | `/question/{requestID}/reject` | `question.reject` | Reject a question |
| `GET` | `/lsp` | `lsp.status` | LSP server statuses |
| `GET` | `/formatter` | `formatter.status` | Formatter statuses |
| `POST` | `/tui/*` | `tui.*` | TUI control commands (14 endpoints) |
| `GET` | `/experimental/worktree` | `worktree.list` | List git worktrees |
| `POST` | `/experimental/worktree` | `worktree.create` | Create worktree: `{ startCommand? }` |
| `DELETE` | `/experimental/worktree` | `worktree.remove` | Remove worktree |
| `POST` | `/experimental/worktree/reset` | `worktree.reset` | Reset worktree |
| `GET/POST/DELETE` | `/experimental/workspace` | `experimental.workspace.*` | Workspace management |

---

## Core Domain Types

### Session

```typescript
type Session = {
  id: string                    // ULID
  slug: string                  // URL-safe display identifier
  projectID: string
  workspaceID?: string          // Optional, used with workspace routing
  directory: string             // Working directory
  parentID?: string             // Set on forked sessions
  title: string
  version: string               // OpenCode version that created it
  summary?: {
    additions: number
    deletions: number
    files: number
    diffs?: FileDiff[]
  }
  share?: { url: string }
  revert?: {
    messageID: string
    partID?: string
    snapshot?: string
    diff?: string
  }
  permission?: PermissionRuleset
  time: {
    created: number             // Unix ms
    updated: number
    compacting?: number         // Set while AI summarization is running
    archived?: number
  }
}
```

### Message (discriminated union on `role`)

```typescript
type Message = UserMessage | AssistantMessage

type UserMessage = {
  id: string
  sessionID: string
  role: "user"
  time: { created: number }
  agent: string
  model: { providerID: string, modelID: string }
  system?: string
  tools?: Record<string, boolean>   // deprecated
  format?: OutputFormat
  summary?: { title?: string, body?: string, diffs: FileDiff[] }
}

type AssistantMessage = {
  id: string
  sessionID: string
  role: "assistant"
  time: { created: number, completed?: number }
  parentID: string              // References the user message
  modelID: string
  providerID: string
  agent: string
  mode: string                  // deprecated
  path: { cwd: string, root: string }
  cost: number                  // USD
  tokens: {
    total?: number
    input: number
    output: number
    reasoning: number
    cache: { read: number, write: number }
  }
  summary?: boolean             // True if this was a compaction summary
  variant?: string              // Model variant
  finish?: string               // Finish reason
  structured?: unknown          // Structured output (if json_schema format used)
  error?: ProviderAuthError | APIError | ContextOverflowError
         | MessageAbortedError | MessageOutputLengthError
         | StructuredOutputError | UnknownError
}
```

### Part (discriminated union on `type`)

Parts are the content units within messages. Each has `id`, `sessionID`, `messageID`.

| Type | Key Fields | Description |
|------|-----------|-------------|
| `text` | `text`, `synthetic?`, `ignored?` | Text content |
| `reasoning` | `text`, `time: {start, end?}` | Extended thinking / chain-of-thought |
| `tool` | `callID`, `tool`, `state: ToolState` | Tool invocation & result |
| `file` | `mime`, `filename?`, `url`, `source?` | File attachment (data: or https: URL) |
| `snapshot` | `snapshot` | Compressed file system snapshot |
| `patch` | `hash`, `files[]` | Incremental file changes |
| `agent` | `name`, `source?` | Agent delegation marker |
| `subtask` | `prompt`, `description`, `agent` | Delegated subtask |
| `compaction` | `auto`, `overflow?` | Session summarization marker |
| `retry` | `attempt`, `error: APIError` | Retry attempt record |
| `step-start` | `snapshot?` | Agentic step boundary start |
| `step-finish` | `reason`, `cost`, `tokens`, `snapshot?` | Agentic step boundary end |

### ToolState (discriminated union on `status`)

```typescript
type ToolState =
  | { status: "pending", input: Record<string, unknown>, raw: string }
  | { status: "running", input: Record<string, unknown>, title?: string,
      metadata?: Record<string, unknown>, time: { start: number } }
  | { status: "completed", input: Record<string, unknown>, output: string, title: string,
      metadata: Record<string, unknown>, time: { start: number, end: number, compacted?: number },
      attachments?: FilePart[] }
  | { status: "error", input: Record<string, unknown>, error: string,
      time: { start: number, end: number } }
```

### Provider & Model

```typescript
type Provider = {
  id: string
  name: string
  source: "env" | "config" | "custom" | "api"
  env: string[]                 // Env var names for API keys
  key?: string
  options: Record<string, unknown>
  models: Record<string, Model>
}

type Model = {
  id: string
  providerID: string
  name: string
  api: { id: string, url: string, npm: string }
  capabilities: {
    temperature: boolean
    reasoning: boolean
    attachment: boolean
    toolcall: boolean
    input: { text, audio, image, video, pdf: boolean }
    output: { text, audio, image, video, pdf: boolean }
  }
  cost: {
    input: number               // $ per 1M tokens
    output: number
    cache: { read: number, write: number }
  }
  limit: { context: number, output: number }
}
```

### Agent

```typescript
type Agent = {
  name: string
  description?: string
  mode: "subagent" | "primary" | "all"
  builtIn: boolean
  hidden?: boolean
  native?: boolean
  topP?: number
  temperature?: number
  color?: string
  variant?: string
  steps?: number                // Max agentic iterations
  model?: { modelID: string, providerID: string }
  prompt?: string
  tools: Record<string, boolean>
  options: Record<string, unknown>
  permission?: PermissionConfig
}
```

Built-in agent names: `build` (default primary), `plan`, `general`, `explore`, `title`, `summary`, `compaction`. Custom agents can be defined in `Config.agent`.

### Todo

```typescript
type Todo = {
  id: string
  content: string
  status: "pending" | "in_progress" | "completed" | "cancelled"
  priority: "high" | "medium" | "low"
}
```

### Question (blocking flow)

When the AI invokes the `question` tool, the session blocks (like permissions) until a reply is received.

```typescript
type QuestionRequest = {
  id: string                    // Prefix: "que"
  sessionID: string
  questions: QuestionInfo[]
  tool?: { messageID: string, callID: string }
}

type QuestionInfo = {
  question: string
  header: string
  options: QuestionOption[]
  multiple?: boolean            // Allow multiple selections
  custom?: boolean              // Allow free text (defaults true)
}

type QuestionOption = { label: string, value: string }

// Reply with: { answers: string[][] }  — one string[] per question
```

### Command

```typescript
type Command = {
  name: string
  description?: string
  agent?: string
  model?: string
  template: string
  subtask?: boolean
  source: "command" | "mcp" | "skill"
  hints?: string[]
}
```

### Config

```typescript
type Config = {
  theme?: string
  logLevel?: "DEBUG" | "INFO" | "WARN" | "ERROR"
  model?: string                // default model (providerID/modelID format)
  small_model?: string          // model for lightweight tasks (titles, etc.)
  default_agent?: string        // default primary agent (falls back to "build")
  username?: string
  snapshot?: boolean
  share?: "manual" | "auto" | "disabled"
  autoupdate?: boolean | "notify"
  disabled_providers?: string[]
  enabled_providers?: string[]
  provider?: Record<string, ProviderConfig>
  mcp?: Record<string, McpLocalConfig | McpRemoteConfig>
  agent?: Record<string, AgentConfig>
  command?: Record<string, { template: string, description?: string, agent?: string }>
  server?: ServerConfig         // { port, hostname, mdns, mdnsDomain, cors }
  permission?: PermissionConfig
  lsp?: false | Record<string, LspConfig>
  formatter?: false | Record<string, FormatterConfig>
  plugin?: string[]
  skills?: { paths?: string[], urls?: string[] }
  instructions?: string[]
  keybinds?: KeybindsConfig
  tui?: { scroll_speed?: number, diff_style?: "auto" | "stacked" }
  watcher?: { ignore?: string[] }
}
```

`McpLocalConfig` and `McpRemoteConfig` both accept a `timeout?: number` field (ms) for controlling MCP server request timeouts. Default: 5000ms (5 seconds).

### Permission

**Note on type divergence:** The internal server uses `PermissionRequest` (shown below) for the permission-asking flow. However, the generated SDK type `Permission` has a different shape (`{id, type, pattern?, sessionID, messageID, callID?, title, metadata, time}`). When consuming SSE events via the SDK, the payload uses the SDK's `Permission` type, not the internal `PermissionRequest`.

```typescript
// Internal request shape (used in /permission list and permission.asked events)
type PermissionRequest = {
  id: string
  sessionID: string
  permission: string            // Resource identifier (e.g., "bash", "edit")
  patterns: string[]            // Wildcard patterns being requested
  metadata: Record<string, unknown>
  always: string[]              // Patterns that are always allowed
  tool?: { messageID: string, callID: string }
}

// SDK-generated Permission type (used in SSE event payloads)
type Permission = {
  id: string
  type: string
  pattern?: string | string[]
  sessionID: string
  messageID: string
  callID?: string
  title: string
  metadata: Record<string, unknown>
  time: { created: number }
}

// Reply with:
{ reply: "once" | "always" | "reject", message?: string }
```

To pre-configure permissions and skip the interactive flow, set `permission` in `Config.agent` or `Session.permission` with rules like:
```typescript
type PermissionConfig = {
  read?: "ask" | "allow" | "deny"
  edit?: "ask" | "allow" | "deny"
  bash?: Record<string, "ask" | "allow" | "deny">
  // ... other tool types: glob, grep, list, task, webfetch, websearch, etc.
}
```

### File types

```typescript
type FileNode = { name: string, path: string, absolute: string, type: "file"|"directory", ignored: boolean }
type FileContent = { type: "text"|"binary", content: string, diff?: string, patch?: object, encoding?: "base64", mimeType?: string }
type File = { path: string, added: number, removed: number, status: "added"|"deleted"|"modified" }
type FileDiff = { file: string, before: string, after: string, additions: number, deletions: number }
```

### MCP Status

```typescript
type MCPStatus =
  | { status: "connected" }
  | { status: "disabled" }
  | { status: "failed", error: string }
  | { status: "needs_auth" }
  | { status: "needs_client_registration", error: string }
```

---

## Server-Sent Events (SSE)

### Endpoints

| Endpoint | Scope | Description |
|----------|-------|-------------|
| `GET /global/event` | Cross-instance | All events wrapped in `{ directory, payload }` |
| `GET /global/sync-event` | Cross-instance | Sync events (event-sourced, versioned) |
| `GET /event` | Current instance | Instance-scoped events |

### Connection behavior

- **Heartbeat:** `server.heartbeat` event every 10 seconds
- **Initial event:** `server.connected` sent immediately on connection
- **Headers set:** `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`
- **Server does not honour `Last-Event-ID`** — the SDK tracks and resends it on reconnect, but the server ignores it. After reconnect, re-fetch current state to reconcile.
- **SDK auto-retry:** The SDK retries SSE connections with exponential backoff (default: 3s initial, 30s max, **unlimited attempts** unless `sseMaxRetryAttempts` is set). Set this option to avoid ghost subscribers.
- **Format:** `data: {"type":"...", "properties":{...}}\n\n`
- **Sync event format differs:** `/global/sync-event` uses `{ type: "...", aggregate: "...", data: {...} }` (versioned type names like `message.updated.1`, with `data` envelope instead of `properties`)

### End-to-end integration example

```typescript
import { createOpencode } from "@opencode-ai/sdk"

const { client, server } = await createOpencode({ port: 4096 })

// 1. Create a session
const session = await client.session.create({
  body: { title: "My task" },
  query: { directory: "/path/to/project" },
})

// 2. Subscribe to instance events (before sending prompt)
const events = await client.global.event()
const listener = (async () => {
  for await (const event of events.stream) {
    const { type, properties } = event.payload
    if (type === "permission.updated") {
      // 3a. Handle permission requests (or pre-configure in config)
      await client.permission.reply({
        path: { requestID: properties.id },
        body: { reply: "once" },
      })
    }
    if (type === "session.idle" && properties.sessionID === session.data.id) {
      break // 4. Session finished
    }
  }
})()

// 3. Send async prompt
await client.session.promptAsync({
  path: { sessionID: session.data.id },
  body: { parts: [{ type: "text", text: "List the files in this project" }] },
})

// 4. Wait for completion
await listener

// 5. Fetch final messages
const messages = await client.session.messages({
  path: { sessionID: session.data.id },
})

server.close()
```

### SDK streaming

```typescript
// Subscribe to global events
const result = await client.global.event()
for await (const event of result.stream) {
  console.log(event.type, event.properties)
}

// SSE on any endpoint (e.g., streaming prompt response)
const result = await client.session.prompt.sse({
  path: { sessionID: "..." },
  body: { parts: [{ type: "text", text: "Hello" }] },
  onSseEvent: (event) => console.log(event.data),
  onSseError: (error) => console.error(error),
})
for await (const data of result.stream) { /* ... */ }
```

### Event catalog

**Session lifecycle:**
- `session.created` — `{ sessionID, info: Session }`
- `session.updated` — `{ sessionID, info: Session }`
- `session.deleted` — `{ info: Session }` (carries full session object, not just ID)
- `session.status` — `{ sessionID, status: SessionStatus }`
- `session.idle` — `{ sessionID }` (**use this as the completion signal for `prompt_async`**)
- `session.compacted` — `{ sessionID }`
- `session.diff` — `{ sessionID, diff: FileDiff[] }` (note: field is `diff`, not `diffs`)
- `session.error` — `{ sessionID, error }`

**Messages:**
- `message.updated` — `{ sessionID, info: Message }`
- `message.removed` — `{ sessionID, messageID }`
- `message.part.updated` — `{ sessionID, part: Part, time }`
- `message.part.removed` — `{ sessionID, messageID, partID }`
- `message.part.delta` — `{ sessionID, messageID, partID, field, delta }` (Bus-only, not sync)

**Permissions** (note: SDK event type name differs from internal Bus name):
- `permission.updated` — `{ ...Permission }` (SDK event name; internal Bus uses `permission.asked`)
- `permission.replied` — `{ sessionID, permissionID, response }`

**Questions:**
- `question.asked` — `{ ...QuestionRequest }`
- `question.replied` — `{ requestID, answers }`
- `question.rejected` — `{ requestID }`

**Files & VCS:**
- `file.edited` — `{ path }`
- `file.watcher.updated` — `{ ... }`
- `vcs.branch.updated` — `{ branch }`
- `project.updated` — `{ ...Project }`

**Infrastructure:**
- `server.connected` — `{}`
- `server.instance.disposed` — `{ directory }`
- `global.disposed` — `{}` (emitted on `POST /global/dispose`)
- `installation.updated` — `{ version }`
- `installation.update-available` — `{ version }`
- `lsp.updated` — `{ ... }`
- `lsp.client.diagnostics` — `{ ... }`
- `mcp.tools.changed` — `{ ... }`
- `mcp.browser.open.failed` — `{ mcpName, url }` (headless MCP OAuth — surface the URL to the user)
- `command.executed` — `{ name, sessionID, arguments, messageID }`

**PTY:**
- `pty.created`, `pty.updated`, `pty.exited`, `pty.deleted`

**Workspaces & Worktrees:**
- `workspace.ready` — `{ name }`
- `workspace.failed` — `{ message }`
- `worktree.ready` — `{ name, branch }`
- `worktree.failed` — `{ message }`

**TUI:**
- `tui.prompt.append`, `tui.command.execute`, `tui.toast.show`, `tui.session.select`

**Todos:**
- `todo.updated` — `{ sessionID, todos: Todo[] }`

---

## Error Handling

### HTTP error responses

Two standard error schemas used across all endpoints:

**400 Bad Request** (53 endpoints):
```json
{
  "success": false,
  "data": null,
  "errors": [{ "message": "...", "path": ["field"] }]
}
```

**404 Not Found** (34 endpoints):
```json
{
  "name": "NotFoundError",
  "data": { "message": "..." }
}
```

### Message-level errors

`AssistantMessage.error` is a discriminated union:

| Error name | Key fields | Meaning |
|------------|-----------|---------|
| `ProviderAuthError` | `providerID`, `message` | Missing/invalid credentials |
| `APIError` | `message`, `statusCode?`, `isRetryable`, `responseBody?` | Provider API error |
| `ContextOverflowError` | `message`, `responseBody?` | Context window exceeded |
| `MessageAbortedError` | `message` | User aborted |
| `MessageOutputLengthError` | `{}` | Output limit reached |
| `StructuredOutputError` | `message`, `retries` | JSON schema validation failed |
| `UnknownError` | `message` | Catch-all |

### SDK error handling

```typescript
// Default: errors in response object
const { data, error } = await client.session.get({ path: { sessionID: "bad-id" } })
if (error) {
  // error is typed per-endpoint (e.g., NotFoundError for 404)
}

// Throw mode
try {
  const session = await client.session.get({ path: { sessionID: "bad-id" }, throwOnError: true })
} catch (e) { /* HTTP error thrown */ }

// SSE errors
await client.global.event({
  onSseError: (error) => { /* network/parse errors */ },
})
```

---

## Integration Pitfalls

### 1. Synchronous vs asynchronous prompting

- `POST /session/{sessionID}/message` (**sync**) blocks the HTTP connection until the AI finishes. This can take minutes for complex tasks. Use appropriate timeouts.
- `POST /session/{sessionID}/prompt_async` (**async**) returns `204 No Content` immediately. You **must** subscribe to SSE events (`/event` or `/global/event`) to detect completion. The correct completion signal is the **`session.idle`** event (fires exactly once when the session finishes). Do not use `message.updated` as a completion signal — it fires many times during streaming.
- The SDK sets `timeout: false` on fetch requests by default to handle long-running sync prompts.

### 2. `Auth.all()` silently drops malformed entries

If the auth.json file (see [Authentication](#authentication) for platform-specific path) contains malformed entries (wrong type discriminator, missing fields), they are silently excluded. If providers appear missing despite credentials existing, validate the JSON structure manually.

### 3. Directory routing is required for multi-project setups

The server multiplexes instances by directory. If you don't pass `directory` (via query param, header, or SDK config), the server defaults to its own CWD, which may not be your project. Always set this explicitly.

### 4. SSE has no server-side replay

The SDK sends `Last-Event-ID` on reconnect, but the server ignores it. On reconnect, you miss any events that occurred during disconnection. After reconnecting, re-fetch current state (sessions, messages) to reconcile. Also note: the SDK retries SSE connections indefinitely by default — set `sseMaxRetryAttempts` to prevent ghost subscribers.

### 5. Part deltas vs full updates

During streaming, `message.part.delta` events contain incremental text chunks, while `message.part.updated` contains the full current state. Deltas are Bus-only (not persisted as sync events). If you only subscribe to sync events, you'll get periodic snapshots, not character-by-character streaming.

### 6. Tool state machine

Tool parts progress through states: `pending` → `running` → `completed` | `error`. Never assume a tool part is final until `status` is `completed` or `error`. The `time.compacted` field on completed tools indicates the output was truncated during session compaction.

### 7. Session compaction changes message history

When a session is compacted (summarized to fit context), old messages are replaced with a summary. The `compaction` part type marks where this happened. `filterCompacted()` is applied internally — messages before the compaction boundary may be absent from `GET /session/{sessionID}/message` responses unless you paginate backwards.

### 8. File paths must be within the project

The `file.read` endpoint validates that requested paths are within the project directory (via `Instance.containsPath()`). Attempting to read files outside the project returns an error. Binary files are returned base64-encoded with `encoding: "base64"`.

### 9. Experimental endpoints may change

All endpoints under `/experimental/` (tools, worktrees, workspaces, resources) are unstable. The V2 SDK (`@opencode-ai/sdk/v2`) adds workspace support but the API surface is still evolving.

### 10. MCP server timeout

MCP server request timeout defaults to **5 seconds** (not 30). This is configurable per-server via `McpLocalConfig.timeout` / `McpRemoteConfig.timeout` in the `Config.mcp` map, and can be set at runtime via `POST /mcp`. Slow MCP servers will need an explicit higher timeout.

### 11. Provider ID format

Model references use `providerID/modelID` format in config (e.g., `"anthropic/claude-opus-4-1"`), but separate `providerID` and `modelID` fields in API request/response bodies. Don't pass the combined format where separate fields are expected.

### 12. Permission and question flows are both blocking

When a tool requests permission, the session blocks until a reply is received via `POST /permission/{requestID}/reply`. Similarly, when the AI asks a structured question, the session blocks until `POST /question/{requestID}/reply` is called with `{ answers: string[][] }`. If you're building a headless integration, you must subscribe to both `permission.updated` and `question.asked` events and reply programmatically, or pre-configure permission rules in `Config.agent[name].permission` to skip the interactive flow.

### 13. Snapshot system is opt-in

File snapshots (for revert functionality) require `snapshot: true` in config. Without it, `session.revert` and snapshot-related parts won't function. Snapshots exclude files >2MB and are pruned after 7 days.

### 14. The OpenAPI spec is auto-generated

The spec at `packages/sdk/openapi.json` is generated from Hono route decorators (`describeRoute()`), not hand-written. It may lag behind the actual route implementations. When in doubt, read the route handler source in `packages/opencode/src/server/routes/`.

### 15. `session.list` excludes archived sessions

`GET /session` silently omits archived sessions. To include them, use `GET /experimental/session?archived=true`. If a session appears to have vanished, check if it was archived via `PATCH /session/{sessionID}`.

### 16. One active prompt per session

A session can only process one prompt at a time. Sending a prompt to a session with status `{ type: "busy" }` will fail. Check `GET /session/status` before sending, or handle the error. All status variants are objects with a `type` discriminant: `{type:"idle"}`, `{type:"busy"}`, `{type:"retry", attempt, message, next}`.

### 17. Resource ID prefixes are enforced

All resource IDs use typed ULID prefixes validated by regex: sessions `ses*`, messages `msg*`, parts `prt*`, permissions `per*`, questions `que*`, PTYs `pty*`, workspaces `wrk*`. Passing an ID with the wrong prefix returns **400** (validation error), not 404. This can be confusing when debugging "not found" issues.

### 18. SDK `directory` header is URL-encoded

The SDK's `createOpencodeClient()` applies `encodeURIComponent()` to the `directory` value when setting the `x-opencode-directory` header. If building a raw HTTP client, pass the directory as-is — the server decodes it. If using the SDK, do not pre-encode the directory or you'll get double-encoding.

### 19. `OPENCODE_CONFIG_CONTENT` env var for programmatic config

When spawning the server via `createOpencodeServer()`, config is passed as `JSON.stringify(config)` in the `OPENCODE_CONFIG_CONTENT` environment variable. This can be used to inject credentials, model choices, MCP servers, or permission rules without writing config files.
