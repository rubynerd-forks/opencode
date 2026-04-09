# OpenCode Plugins: Authoring, Distribution, and Enterprise Marketplace Feasibility

A practical reference for building OpenCode plugins, publishing them inside an
enterprise, and a best-effort assessment of building an internal "plugin
marketplace" on top of the current architecture.

All file paths in this document refer to the OpenCode monorepo
(`github.com/sst/opencode` — this working tree). Line numbers are snapshots at
the time of writing and may drift.

---

## 1. What a plugin is, at the code level

OpenCode ships a public package, `@opencode-ai/plugin`
(`packages/plugin/package.json:1`), which is the *only* thing a third-party
plugin author needs to depend on. It defines the types, the `tool()` builder,
and the TUI plugin surface. Everything else — discovery, installation,
sandboxing, hook dispatch — lives inside the `opencode` CLI runtime in
`packages/opencode/src/plugin/`.

There are two kinds of plugins, gated by the directory the CLI is loading for:

- **`server` plugins** — run inside the `opencode` server process and
  participate in the chat/tool/auth pipeline. This is what almost every plugin
  is.
- **`tui` plugins** — run inside the terminal UI process and get a SolidJS-like
  rendering surface (`packages/plugin/src/tui.ts`). Out of scope for this doc;
  the authoring contract is analogous.

The plugin kind is selected by which named export the CLI finds in the plugin
module, driven by `PluginKind = "server" | "tui"` in
`packages/opencode/src/plugin/shared.ts:37`.

### 1.1 The `PluginModule` contract

A modern ("V1") plugin is an ES module whose **default export** is an object
with a `server` (or `tui`) function. From `packages/plugin/src/index.ts:42-48`:

```ts
export type Plugin = (
  input: PluginInput,
  options?: PluginOptions,
) => Promise<Hooks>

export type PluginModule = {
  id?: string
  server: Plugin
  tui?: never
}
```

The CLI validates this shape in `readV1Plugin()`
(`packages/opencode/src/plugin/shared.ts:272-304`). It refuses modules that
export both `server` and `tui`, and requires a matching entry for the kind
being loaded.

A "legacy" format is still tolerated for backwards compatibility: the module
can `export default` (or export named members that are) a bare `Plugin`
function. See `getLegacyPlugins()` in
`packages/opencode/src/plugin/index.ts:70-83`. New plugins should use the V1
shape — every internal plugin does.

### 1.2 `PluginInput` — what the plugin receives

From `packages/plugin/src/index.ts:27-34`:

```ts
export type PluginInput = {
  client: ReturnType<typeof createOpencodeClient>
  project: Project
  directory: string
  worktree: string
  serverUrl: URL
  $: BunShell
}
```

- `client` — a fully-typed OpenCode SDK client, already wired to the
  in-process server (`packages/opencode/src/plugin/index.ts:114-123`). Plugins
  should use this to talk to OpenCode rather than re-implementing HTTP.
- `$` — Bun's shell, injected so plugins can run subprocesses ergonomically
  (`packages/opencode/src/plugin/index.ts:133-134`).
- `project`, `directory`, `worktree`, `serverUrl` — the usual ambient context.

The second argument, `options`, is an arbitrary `Record<string, unknown>`
(`packages/plugin/src/index.ts:36`). Users supply it from their config by
passing a tuple instead of a bare string; see §2.2.

### 1.3 Hooks — what a plugin returns

A plugin's returned `Hooks` object is its entire extension surface. The full
list is in `packages/plugin/src/index.ts:189-282`. Summarised:

| Hook                                       | Purpose                                             |
|--------------------------------------------|-----------------------------------------------------|
| `event`                                    | Catch-all bus subscriber                            |
| `config`                                   | Called with the resolved config at startup          |
| `tool`                                     | Register custom tools (see §1.4)                    |
| `auth`                                     | Provide an auth provider (OAuth or API-key flow)    |
| `provider`                                 | Dynamically list models for a provider              |
| `chat.message`                             | Observe inbound user messages                       |
| `chat.params`                              | Mutate LLM params (temperature, topP, maxTokens)    |
| `chat.headers`                             | Mutate outbound HTTP headers                        |
| `permission.ask`                           | Auto-allow/deny permission prompts                  |
| `command.execute.before`                   | Intercept slash-command execution                   |
| `tool.execute.before`                      | Mutate tool args just before invocation             |
| `tool.execute.after`                       | Mutate/observe tool output                          |
| `tool.definition`                          | Rewrite tool descriptions/parameters sent to LLM    |
| `shell.env`                                | Inject env vars into shell tool invocations         |
| `experimental.chat.messages.transform`     | Rewrite the full message history                    |
| `experimental.chat.system.transform`       | Rewrite the system prompt                           |
| `experimental.session.compacting`          | Customise compaction prompt                         |
| `experimental.text.complete`               | Transform assistant text output                     |

Hook signatures follow an `(input, output) => Promise<void>` pattern where
`input` is read-only identifying data and `output` is a mutable reference the
plugin edits in place. The dispatcher (`Plugin.trigger()` in
`packages/opencode/src/plugin/index.ts:244`) calls every registered plugin
sequentially and returns the final `output`. Registration order — and therefore
execution order — is deterministic.

### 1.4 Registering tools

Tools are the most common extension point. From
`packages/plugin/src/tool.ts:1-39`:

```ts
import { tool } from "@opencode-ai/plugin/tool"

tool({
  description: "Fetch a ticket from Jira",
  args: {
    key: tool.schema.string().describe("JIRA ticket key, e.g. PROJ-42"),
  },
  async execute(args, ctx) {
    return JSON.stringify(await jira.get(args.key))
  },
})
```

`args` is a Zod `ZodRawShape`; OpenCode turns it into JSON Schema for the LLM
and validates arguments on every call.

### 1.5 A complete minimal plugin

Taken from `packages/plugin/src/example.ts`, lightly adapted to V1:

```ts
import type { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin/tool"

const server: Plugin = async (ctx, opts) => {
  return {
    tool: {
      mytool: tool({
        description: "Say hi to someone",
        args: { name: tool.schema.string() },
        async execute(args) {
          return `Hello ${args.name}!`
        },
      }),
    },
  }
}

export default { id: "acme.hello", server }
```

Package notes:

- `"type": "module"` — plugins must be ESM; the loader uses dynamic `import()`
  (`packages/opencode/src/plugin/loader.ts:102`).
- Declare `@opencode-ai/plugin` as a **peer** dependency, or at most a
  `devDependency`, so that plugin installs don't duplicate the package.
- Optional: set `"engines": { "opencode": ">=1.4.0" }`. The loader enforces
  this via `checkPluginCompatibility()`
  (`packages/opencode/src/plugin/shared.ts:194-205`) — incompatible plugins are
  *skipped with a warning*, not a crash.
- `exports` can expose distinct `./server` and `./tui` entry points; the
  loader resolves them in `resolvePackageEntrypoint()`
  (`packages/opencode/src/plugin/shared.ts:103-114`). If neither is present it
  falls back to `main`.

---

## 2. How the runtime loads plugins

### 2.1 The lifecycle

`Plugin.layer` in `packages/opencode/src/plugin/index.ts:102-242`:

1. Creates an in-process SDK client bound to the server (lines 114-123).
2. Loads `INTERNAL_PLUGINS` — six built-ins (Codex, Copilot, GitLab, Poe,
   two Cloudflare auth plugins) that are statically imported
   (`packages/opencode/src/plugin/index.ts:50-57`).
3. Loads external plugins via `PluginLoader.loadExternal()` (see §2.3).
4. Calls each plugin's `config` hook with the resolved config (lines 218-226).
5. Subscribes to the internal event bus and re-emits every event to each
   plugin's `event` hook (lines 229-238).

### 2.2 Config-driven discovery

Plugins are declared in the `plugin` array of `opencode.jsonc` (or the global
`~/.opencode/opencode.jsonc`). The schema is defined in
`packages/opencode/src/config/config.ts:46-56`:

```ts
const PluginOptions = z.record(z.string(), z.unknown())
export const PluginSpec = z.union([
  z.string(),
  z.tuple([z.string(), PluginOptions]),
])
```

Example:

```jsonc
{
  "plugin": [
    "@acme/opencode-jira",                        // npm, latest
    "@acme/opencode-sso@^2.1.0",                  // npm, pinned
    ["@acme/opencode-jira", { "host": "jira.corp.internal" }],  // with options
    "./.opencode/plugins/hello-world",            // relative path
    "file:///srv/opencode/plugins/policy"         // absolute file URL
  ]
}
```

Classification is done by `isPathPluginSpec()`
(`packages/opencode/src/plugin/shared.ts:171-173`): a spec is treated as a
filesystem path if it starts with `file://`, `.`, `/`, or a Windows drive
letter; everything else is an npm package. Relative paths are resolved against
the config file that declared them, so a plugin listed in
`~/.opencode/opencode.jsonc` and a plugin listed in `./.opencode/opencode.jsonc`
each anchor to their own config directory
(`packages/opencode/src/config/config.ts:42` imports
`resolvePathPluginTarget`, and see the install flow in
`packages/opencode/src/plugin/install.ts:421-439`).

Each loaded origin is tagged as `global` or `local` scope
(`packages/opencode/src/config/config.ts:52-57`) — useful later when thinking
about marketplaces.

### 2.3 Resolve → load

`PluginLoader.resolve()` (`packages/opencode/src/plugin/loader.ts:54-97`) runs
one of two paths depending on the spec source
(`packages/opencode/src/plugin/shared.ts:207-213`):

- **`file`** — validated via `resolvePathPluginTarget()`; the directory must
  contain either a `package.json` or an `index.{ts,tsx,js,mjs,cjs}`
  (`packages/opencode/src/plugin/shared.ts:175-192`).
- **`npm`** — delegated to `Npm.add(pkg)`, which is OpenCode's thin wrapper
  around Bun's package installer. Plugins are installed into a shared plugin
  store and resolved to their on-disk directory. The loader then walks
  `package.json` `exports` (or `main`) to find the server entry.

Once resolved, `load()` (`packages/opencode/src/plugin/loader.ts:99-108`)
performs a plain dynamic `import(row.entry)`. There is **no sandbox and no
permission scoping** — plugins run in the same process as the OpenCode server
with full Node/Bun privileges. This is by design; it's also the single biggest
security consideration for enterprise deployments (§4).

### 2.4 Turning plugins off

`OPENCODE_PURE=1` causes the loader to skip every external plugin, even if
they're listed in config (`packages/opencode/src/plugin/index.ts:148-151`,
also enforced in the TUI runtime at
`packages/opencode/src/cli/cmd/tui/plugin/runtime.ts:995`). Internal plugins
still load. This is the emergency-brake switch you want documented in any
incident-response runbook.

### 2.5 Install command

Users don't have to hand-edit JSONC. The `opencode` CLI has an install
pipeline in `packages/opencode/src/plugin/install.ts` that:

1. Resolves the spec to a package directory
   (`install.ts:78-80` — `defaultInstallDeps.resolve`).
2. Reads the plugin's `package.json` to discover which targets
   (`server`/`tui`) it supports (`readPluginManifest` et al.).
3. Patches `.opencode/opencode.jsonc` and/or `.opencode/tui.jsonc` with
   `jsonc-parser` (preserving comments and formatting).

This is the mechanism any enterprise tooling should hook into — it's the
supported, comment-preserving way to mutate user config.

---

## 3. Authoring workflow (recommended)

1. `bun init` a new package; set `"type": "module"`.
2. `bun add -d @opencode-ai/plugin @opencode-ai/sdk typescript`.
3. Create `src/index.ts` exporting the V1 module shape shown in §1.5.
4. Build to `dist/index.js` (or rely on Bun to import `.ts` directly if you
   ship source — Bun handles both; Node-only consumers will need a build).
5. Set `package.json`:
   - `"main": "dist/index.js"` **or** `"exports": { "./server": "./dist/index.js" }`
   - `"engines": { "opencode": ">=1.4" }`
   - `"peerDependencies": { "@opencode-ai/plugin": "*" }`
   - `"opencode": { "targets": ["server"] }` — consumed by the install
     pipeline's `readPluginManifest` to decide which config files to patch.
6. **Local smoke test** by pointing an `opencode.jsonc` at the directory:
   ```jsonc
   { "plugin": ["./path/to/plugin"] }
   ```
7. Ship.

For debugging, the runtime logs every load attempt and every failure stage
(`install`/`entry`/`compatibility`/`load`) through the plugin service logger
and also publishes an error event onto the session bus
(`packages/opencode/src/plugin/index.ts:170-191`), so failures are visible in
the TUI rather than silent.

---

## 4. Distributing plugins inside an enterprise

OpenCode itself has *no* opinion about where plugin bytes come from beyond
"npm or disk". That makes enterprise distribution a choice between a few
well-established patterns. In descending order of recommended-ness:

### 4.1 Internal npm registry (strongly recommended)

Stand up (or reuse) an internal registry — Verdaccio, JFrog Artifactory,
Sonatype Nexus, GitHub Packages, GitLab Package Registry, CodeArtifact, etc.
Publish plugins there as scoped packages, e.g. `@acme/opencode-jira`.

Users point OpenCode at the registry the standard way, via `.npmrc` /
`bunfig.toml` / environment:

```toml
# ~/.bunfig.toml
[install.scopes]
"@acme" = "https://npm.corp.internal/"
```

Why this is the best fit:

- `Npm.add()` is already the install code path, so no OpenCode code changes
  required.
- Versioning, yanking, audit logs, SSO-gated publishing, SBOM, dependency
  scanning — all solved by the registry.
- Semver ranges in `opencode.jsonc` (`"@acme/opencode-jira@^1.2.0"`) Just Work.
- `engines.opencode` gives you a deprecation lever
  (`packages/opencode/src/plugin/shared.ts:194-205`).
- The compile-time `DEPRECATED_PLUGIN_PACKAGES` list
  (`packages/opencode/src/plugin/shared.ts:10`) gives OpenCode itself a way to
  retire plugins that have been absorbed into core.

### 4.2 Git-hosted tarballs / monorepo subpaths

`Npm.add()` ultimately delegates to Bun's resolver, which accepts
`npm-package-arg` inputs — including `github:acme/opencode-jira#v1.2.0` and
HTTPS tarballs. This works, but you lose the metadata layer (scanning,
signing, SBOM) and pin-by-commit hygiene becomes a policy problem. Good for a
bootstrap phase, not a steady state.

### 4.3 Shared filesystem / NFS / managed image

Drop the plugins into a path like `/opt/acme/opencode/plugins/jira` and list
`file:///opt/acme/opencode/plugins/jira` in a centrally-deployed config (§4.5).
This is the right answer in air-gapped environments and for CI images. The
downside is no per-user versioning — everyone on a given host runs the same
bytes.

### 4.4 Monorepo-local plugins

For plugins that only ever make sense for one repository, commit them to
`.opencode/plugins/foo/` inside the repo and reference them as
`"./.opencode/plugins/foo"`. This is the zero-ops option and should be
explicitly blessed in authoring guidelines — reserve the registry for plugins
with more than one consumer.

### 4.5 Central config push

None of the above distributes *configuration*. OpenCode supports two layers of
admin-controlled config that can carry `plugin` entries:

- **Managed system config** — `systemManagedConfigDir()` at
  `packages/opencode/src/config/config.ts:63-76`:
  - macOS: `/Library/Application Support/opencode`
  - Linux: `/etc/opencode`
  - Windows: `%ProgramData%\opencode`
- **macOS managed preferences** (`.mobileconfig` via Jamf/Kandji/Intune) —
  `readManagedPreferences()` at `packages/opencode/src/config/config.ts:110-131`,
  reading `/Library/Managed Preferences/<user>/ai.opencode.managed.plist`.
  These are root-owned and merged at the *highest* precedence. Arbitrary
  OpenCode config, including `plugin: [...]`, can be injected this way.

The combination — managed config pushes the plugin list, registry hosts the
bytes — is the cleanest enterprise-grade story available today and already
ships.

> Note: `packages/enterprise` is a separate SolidStart web app
> (`packages/enterprise/README.md`); it isn't a policy server and does *not*
> distribute plugins or config today. The only runtime `enterprise` config
> surface is `enterprise.url` at
> `packages/opencode/src/config/config.ts:1059-1063`.

### 4.6 Security & supply chain checklist

Because plugins run unsandboxed in the server process, an enterprise rollout
should couple §4.1 with:

- Publish-gated registry (SSO + CI-only publishing token).
- Required code review and signed commits for plugin repos.
- Dependency scanning (Snyk, Dependabot, GHAS, etc.) at publish time.
- `engines.opencode` enforcement across all plugins to prevent stale loads.
- A documented `OPENCODE_PURE=1` break-glass.
- Optional: a small "allowlist" internal plugin that ships in the managed
  config and uses the `config` hook to refuse to start if any *other*
  loaded hook owner is outside an approved set. This is the cheapest way to
  get a policy layer without modifying OpenCode.

---

## 5. "OpenCode plugin marketplace" — feasibility assessment

The user story: an IC browses a catalogue, picks plugins they want, and
installs them on their own workstation. No forced installs today, but the
design should not preclude forced installs later.

### 5.1 What's already in place

- **Installer that mutates `opencode.jsonc` safely.**
  `patchPluginConfig()` in `packages/opencode/src/plugin/install.ts:421-439`
  already does JSONC-preserving writes and understands both global
  (`~/.opencode/`) and local (`.opencode/`) scopes. A marketplace client only
  has to call this code path; it does not need to re-implement config editing.
- **Manifest-driven targets.** The install pipeline already reads the plugin's
  `package.json` to decide whether to patch the server config, the TUI config,
  or both (`install.ts:59-76`).
- **Per-plugin options.** `PluginSpec` accepts `[name, options]`
  (`config.ts:48`), so a marketplace UI can collect options during install and
  persist them without touching the plugin source.
- **Compatibility gating.** `engines.opencode` is already enforced
  (`shared.ts:194-205`).
- **Kill switch.** `OPENCODE_PURE=1` disables everything, cleanly.
- **Plugin origin tracking.** `PluginOrigin` (`config.ts:52-57`) records the
  source file and scope of every plugin entry, so a marketplace UI can *list
  what's installed* and *where* without guessing.
- **Typed hook surface.** Every extension point is a typed function in
  `Hooks`, which means a marketplace can render "this plugin extends:
  tool / auth / chat.params" from the plugin module's hook keys — purely from
  metadata, without executing anything.

### 5.2 What's missing

A marketplace needs roughly four things OpenCode does not currently provide:

1. **A catalogue.** OpenCode has no notion of a plugin registry beyond "an npm
   name you typed into config". There is zero `marketplace`/`registry`-aware
   code in the plugin path — I grepped. Concretely: no discovery endpoint, no
   "search plugins" SDK method, no catalogue cache.
2. **Rich manifest metadata.** `package.json` carries `name`, `version`,
   `description`, `engines.opencode`, and the custom `oc-themes` field
   (`shared.ts:238-262`). That's workable for a v1 marketplace but lean —
   there is no place for screenshots, author verification, category,
   declared permissions, changelog URL, or signed-author fingerprint. All of
   those want to live in a marketplace-defined metadata extension (see §5.4).
3. **A user-facing install UI.** The `install.ts` module exists, but it is
   invoked from the CLI; there is no TUI pane or web UI that presents a list,
   diffs versions, or asks for consent.
4. **A trust / policy model.** Because plugins run unsandboxed, "let ICs
   choose" implicitly trusts the catalogue's gatekeeping. A marketplace must
   decide what "listed" means (signed by which key? reviewed by whom?).

### 5.3 Feasibility: the verdict

**Feasible, and with significantly less work than a green-field design
would suggest.** The heavy lifting — dynamic loading, version resolution,
config mutation, compatibility checks, scoping — is already in the runtime.
The missing pieces are all *above* the runtime: a catalogue service, a
metadata convention, and some UI.

A minimum viable marketplace is roughly:

- **Backend:** an internal npm registry (§4.1) augmented with a thin
  read-only "catalogue" service. The catalogue is literally just a view over
  the registry that surfaces packages tagged with a marketplace keyword
  (conventional: `"keywords": ["opencode-plugin"]` in `package.json`, or a
  custom `"opencode": { "marketplace": true }` block). All actual bytes live
  in the registry; the catalogue is a search/metadata layer.
- **Client:** a small TUI or CLI pane — `opencode plugin search`,
  `opencode plugin install <name>` — that calls the catalogue for listings
  and the existing `install.ts` pipeline for writes. The CLI already knows
  how to edit JSONC safely; reuse it.
- **Trust:** require plugins to be published from an approved CI identity,
  and optionally sign tarballs (e.g. Sigstore / `npm sign`). Verification on
  install is a hook-free addition to `PluginLoader.resolve()`.

This is a weeks-scale effort, not a quarters-scale one, *if* you reuse the
existing registry and install pipeline.

### 5.4 A forward-looking manifest

To keep the door open for richer marketplace UX and a later forced-install
mode, bless a `package.json` extension block from day one:

```jsonc
{
  "name": "@acme/opencode-jira",
  "version": "1.2.0",
  "engines": { "opencode": ">=1.4.0" },
  "opencode": {
    "targets": ["server"],
    "marketplace": {
      "displayName": "Jira Tools",
      "summary": "Search and update Jira tickets from OpenCode",
      "category": "productivity",
      "homepage": "https://jira.corp.internal/opencode-plugin",
      "icon": "./assets/icon.svg",
      "permissions": ["network", "shell"],
      "maintainers": ["platform@acme.corp"],
      "signature": "sigstore://..."
    }
  }
}
```

The runtime happily ignores unknown keys. The marketplace backend is the only
thing that needs to know about them.

### 5.5 Path to forced installs (for later)

When the "force install" requirement lands, it's a tiny step: push the plugin
specs via the **managed config** channel (§4.5). The runtime already merges
managed config at the highest precedence, so any plugin listed in
`/Library/Managed Preferences/ai.opencode.managed.plist` (macOS) or
`/etc/opencode/opencode.jsonc` (Linux) will load unconditionally. The
marketplace then becomes:

- **Opt-in plugins** → written to the user's own `~/.opencode/opencode.jsonc`
  via the install pipeline.
- **Required plugins** → written to the system managed config by MDM/config
  management (Jamf, Ansible, Puppet, Chef, Intune), merged at runtime, not
  editable by the user.

Because both channels feed the same `PluginLoader`, there is no code-level
difference in how required vs optional plugins execute. The marketplace UI can
even read managed config to display "Required by IT — cannot uninstall" next
to the relevant entries.

### 5.6 Risks to flag up-front

- **Trust boundary.** Plugins are code that runs with the user's full
  privileges. A marketplace lowers the friction of installing code, which is
  precisely the thing a supply-chain attacker wants. Gate publishing hard.
- **Version skew across ICs.** If the catalogue shows "latest" but users pin
  versions in config, the UI needs to surface the mismatch. The install
  pipeline can help: write exact versions to config on install.
- **Offline / air-gapped operation.** An internal registry mirror is a hard
  requirement for offline environments. Don't assume a cloud catalogue.
- **Deprecation.** OpenCode's built-in deprecation list
  (`shared.ts:10`) is hard-coded. Any marketplace needs its own deprecation
  signal, because OpenCode will never know about internal plugin names. A
  `"deprecated": "..."` field in the marketplace manifest is the usual fix.
- **Hook precedence.** The dispatcher runs plugin hooks in load order. Two
  plugins that both set `chat.headers` will silently clash on overlapping
  keys; the last one wins. A marketplace description should mention declared
  hooks so ICs can eyeball conflicts.

---

## 6. TL;DR for the follow-up config-push work

When this document is stitched together with the separate configuration
research, the mental model is:

- **Plugin bytes** flow through `Npm.add()` (→ internal registry).
- **Plugin *selection*** flows through config: user config for opt-in,
  managed config for forced installs.
- **Provider settings** ride on the same config channel as plugin selection —
  anything pushed via the managed config path applies to OpenCode's *entire*
  config schema, not just `plugin`, which is exactly the hook the
  "push provider configuration automatically to endpoints" workstream needs.

So the marketplace, the managed-config push, and the provider auto-config
story all converge on one mechanism: the existing config loader's managed-
config merge, with the registry supplying any bytes that need to travel with
the config.

---

## Appendix A: Key source references

| Topic                          | File                                                                |
|--------------------------------|---------------------------------------------------------------------|
| Public plugin API & types      | `packages/plugin/src/index.ts`                                      |
| Tool builder                   | `packages/plugin/src/tool.ts`                                       |
| TUI plugin surface             | `packages/plugin/src/tui.ts`                                        |
| Plugin package manifest        | `packages/plugin/package.json`                                      |
| Plugin service (load + dispatch) | `packages/opencode/src/plugin/index.ts`                           |
| Resolve / load pipeline        | `packages/opencode/src/plugin/loader.ts`                            |
| Spec parsing & entrypoint pick | `packages/opencode/src/plugin/shared.ts`                            |
| JSONC config patching          | `packages/opencode/src/plugin/install.ts`                           |
| Config schema (`PluginSpec`)   | `packages/opencode/src/config/config.ts`                            |
| Managed config / MDM           | `packages/opencode/src/config/config.ts:63-131`                     |
| `OPENCODE_PURE` kill switch    | `packages/opencode/src/flag/flag.ts:128-134`                        |
| Built-in plugin examples       | `packages/opencode/src/plugin/codex.ts`, `.../github-copilot/copilot.ts`, `.../cloudflare.ts` |
