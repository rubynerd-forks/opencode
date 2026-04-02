# OpenCode Configuration System

This document describes how OpenCode loads, merges, and applies configuration from multiple sources.

## Sources and Merge Order

Configuration is assembled at startup by `loadInstanceState()` in `packages/opencode/src/config/config.ts`. Sources are applied in the order listed below; later sources win on conflicts. Arrays (`plugin`, `instructions`) are concatenated rather than replaced.

| Priority | Source | Details |
|---|---|---|
| 1 (lowest) | Well-known remote config | Fetched from authenticated provider URLs (see below) |
| 2 | Global config | `~/.opencode/config.json` or `~/.opencode/opencode.jsonc`; cached with infinite TTL |
| 3 | `OPENCODE_CONFIG` env var | Path to an arbitrary config file |
| 4 | Project config | Files found by `ConfigPaths.projectFiles()` walking up from the working directory |
| 5 | `.opencode/` directory | `opencode.jsonc` / `opencode.json` inside any `.opencode` directory on the config path |
| 6 | `OPENCODE_CONFIG_CONTENT` env var | Raw JSON string injected directly |
| 7 | Account/console config | Fetched from the active Opencode Console org (`{url}/api/config`) if logged in |
| 8 (highest) | Managed/system config | Admin-controlled file in a system directory (see below) |

After merging, several flags can further override specific fields: `OPENCODE_PERMISSION` (overrides `permission`), `OPENCODE_DISABLE_AUTOCOMPACT`, `OPENCODE_DISABLE_PRUNE`.

## Well-Known Remote Configuration

### Purpose

Allows a provider or employer to distribute configuration (models, MCP servers, instructions, plugins, etc.) to all authenticated users without them needing to manage it manually.

### Login flow

```sh
opencode providers login --url https://example.com
```

1. Fetches `https://example.com/.well-known/opencode`
2. Reads `auth.command` from the response and runs it as a subprocess, capturing its stdout as a token
3. Stores the result in `~/.opencode/data/auth.json` (mode `0o600`) as a `wellknown` entry:

```json
{
  "https://example.com": {
    "type": "wellknown",
    "key": "MY_PROVIDER_TOKEN",
    "token": "<captured token>"
  }
}
```

### Startup fetch

On each startup, for every `wellknown` entry in `auth.json`:

1. The stored token is set as an environment variable (`process.env[key] = token`)
2. The `.well-known/opencode` endpoint is fetched again
3. `response.config` is extracted and merged into the running config

### Expected endpoint response format

```json
{
  "config": {
    "$schema": "https://opencode.ai/config.json",
    "provider": {},
    "plugin": [],
    "instructions": []
  },
  "auth": {
    "command": ["my-auth-cli", "token"],
    "env": "MY_PROVIDER_TOKEN"
  }
}
```

The `config` object accepts the same schema as a local `opencode.json`. If `$schema` is absent, OpenCode injects the default schema URL automatically.

### Error handling

If the fetch fails at startup, an error is thrown and propagated (it does not silently continue). Failed account/console config fetches are caught and logged at debug level, then skipped.

## Managed / System Configuration

Intended for enterprise deployments where an administrator needs to enforce settings that users cannot override.

### File locations

| Platform | Path |
|---|---|
| macOS | `/Library/Application Support/opencode/` |
| Windows | `%ProgramData%\opencode\` (defaults to `C:\ProgramData\opencode\`) |
| Linux | `/etc/opencode/` |

The env var `OPENCODE_TEST_MANAGED_CONFIG_DIR` overrides the path for testing purposes.

### Behaviour

If the managed directory exists, OpenCode reads `opencode.jsonc` then `opencode.json` from it and merges them in last — after all user, project, and account config. This means managed settings unconditionally override anything a user or project configures.

The files use the same schema as any other `opencode.json`. There is no signing, encryption, or remote fetch involved; it is a plain config file placed in a privileged system location by an administrator.

## Remote Skills

### Purpose

Allows a team or organisation to publish reusable skills to an HTTP endpoint and have OpenCode fetch and cache them automatically.

### Configuration

```json
{
  "skills": {
    "urls": ["https://example.com/.well-known/skills/"]
  }
}
```

### Fetch and cache flow (`Discovery.pull()`)

Source: `packages/opencode/src/skill/discovery.ts`

1. Fetches `{url}/index.json`, which must match this schema:

   ```json
   {
     "skills": [
       { "name": "skill-name", "files": ["SKILL.md", "utils.ts"] }
     ]
   }
   ```

   Skills missing a `SKILL.md` entry are warned and skipped.

2. For each skill, downloads all listed files from `{url}/{skill-name}/{file}`.
   - Concurrency: 8 files per skill, 4 skills in parallel.
   - Files already present on disk are not re-downloaded (no TTL; permanent until manually cleared).

3. Caches files under `~/.cache/opencode/skills/{skill-name}/`.

4. Returns the local directory paths, which are then scanned for `SKILL.md` files in the normal skill loading pipeline.

If the index fetch fails, the error is logged and an empty list is returned; startup continues.

## Config Merge Semantics

The merge function `mergeConfigConcatArrays()` wraps a deep merge with special handling for two fields:

- `plugin` — concatenated and deduplicated across sources
- `instructions` — concatenated and deduplicated across sources

All other fields follow last-wins deep merge semantics.
