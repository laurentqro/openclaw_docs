<!-- Source: https://docs.openclaw.ai/debugging -->

[Skip to main content](https://docs.openclaw.ai/debugging#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Environment and debugging

Debugging

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Debugging](https://docs.openclaw.ai/debugging#debugging)
- [Runtime debug overrides](https://docs.openclaw.ai/debugging#runtime-debug-overrides)
- [Gateway watch mode](https://docs.openclaw.ai/debugging#gateway-watch-mode)
- [Dev profile + dev gateway (—dev)](https://docs.openclaw.ai/debugging#dev-profile-%2B-dev-gateway-%E2%80%94dev)
- [Raw stream logging (OpenClaw)](https://docs.openclaw.ai/debugging#raw-stream-logging-openclaw)
- [Raw chunk logging (pi-mono)](https://docs.openclaw.ai/debugging#raw-chunk-logging-pi-mono)
- [Safety notes](https://docs.openclaw.ai/debugging#safety-notes)

# [​](https://docs.openclaw.ai/debugging\#debugging)  Debugging

This page covers debugging helpers for streaming output, especially when a
provider mixes reasoning into normal text.

## [​](https://docs.openclaw.ai/debugging\#runtime-debug-overrides)  Runtime debug overrides

Use `/debug` in chat to set **runtime-only** config overrides (memory, not disk).
`/debug` is disabled by default; enable with `commands.debug: true`.
This is handy when you need to toggle obscure settings without editing `openclaw.json`.Examples:

Copy

```
/debug show
/debug set messages.responsePrefix="[openclaw]"
/debug unset messages.responsePrefix
/debug reset
```

`/debug reset` clears all overrides and returns to the on-disk config.

## [​](https://docs.openclaw.ai/debugging\#gateway-watch-mode)  Gateway watch mode

For fast iteration, run the gateway under the file watcher:

Copy

```
pnpm gateway:watch --force
```

This maps to:

Copy

```
tsx watch src/entry.ts gateway --force
```

Add any gateway CLI flags after `gateway:watch` and they will be passed through
on each restart.

## [​](https://docs.openclaw.ai/debugging\#dev-profile-+-dev-gateway-%E2%80%94dev)  Dev profile + dev gateway (—dev)

Use the dev profile to isolate state and spin up a safe, disposable setup for
debugging. There are **two**`--dev` flags:

- **Global `--dev` (profile):** isolates state under `~/.openclaw-dev` and
defaults the gateway port to `19001` (derived ports shift with it).
- **`gateway --dev`: tells the Gateway to auto-create a default config +**
**workspace** when missing (and skip BOOTSTRAP.md).

Recommended flow (dev profile + dev bootstrap):

Copy

```
pnpm gateway:dev
OPENCLAW_PROFILE=dev openclaw tui
```

If you don’t have a global install yet, run the CLI via `pnpm openclaw ...`.What this does:

1. **Profile isolation** (global `--dev`)   - `OPENCLAW_PROFILE=dev`
   - `OPENCLAW_STATE_DIR=~/.openclaw-dev`
   - `OPENCLAW_CONFIG_PATH=~/.openclaw-dev/openclaw.json`
   - `OPENCLAW_GATEWAY_PORT=19001` (browser/canvas shift accordingly)
2. **Dev bootstrap** (`gateway --dev`)   - Writes a minimal config if missing (`gateway.mode=local`, bind loopback).
   - Sets `agent.workspace` to the dev workspace.
   - Sets `agent.skipBootstrap=true` (no BOOTSTRAP.md).
   - Seeds the workspace files if missing:
     `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`.
   - Default identity: **C3‑PO** (protocol droid).
   - Skips channel providers in dev mode (`OPENCLAW_SKIP_CHANNELS=1`).

Reset flow (fresh start):

Copy

```
pnpm gateway:dev:reset
```

Note: `--dev` is a **global** profile flag and gets eaten by some runners.
If you need to spell it out, use the env var form:

Copy

```
OPENCLAW_PROFILE=dev openclaw gateway --dev --reset
```

`--reset` wipes config, credentials, sessions, and the dev workspace (using
`trash`, not `rm`), then recreates the default dev setup.Tip: if a non‑dev gateway is already running (launchd/systemd), stop it first:

Copy

```
openclaw gateway stop
```

## [​](https://docs.openclaw.ai/debugging\#raw-stream-logging-openclaw)  Raw stream logging (OpenClaw)

OpenClaw can log the **raw assistant stream** before any filtering/formatting.
This is the best way to see whether reasoning is arriving as plain text deltas
(or as separate thinking blocks).Enable it via CLI:

Copy

```
pnpm gateway:watch --force --raw-stream
```

Optional path override:

Copy

```
pnpm gateway:watch --force --raw-stream --raw-stream-path ~/.openclaw/logs/raw-stream.jsonl
```

Equivalent env vars:

Copy

```
OPENCLAW_RAW_STREAM=1
OPENCLAW_RAW_STREAM_PATH=~/.openclaw/logs/raw-stream.jsonl
```

Default file:`~/.openclaw/logs/raw-stream.jsonl`

## [​](https://docs.openclaw.ai/debugging\#raw-chunk-logging-pi-mono)  Raw chunk logging (pi-mono)

To capture **raw OpenAI-compat chunks** before they are parsed into blocks,
pi-mono exposes a separate logger:

Copy

```
PI_RAW_STREAM=1
```

Optional path:

Copy

```
PI_RAW_STREAM_PATH=~/.pi-mono/logs/raw-openai-completions.jsonl
```

Default file:`~/.pi-mono/logs/raw-openai-completions.jsonl`

> Note: this is only emitted by processes using pi-mono’s
> `openai-completions` provider.

## [​](https://docs.openclaw.ai/debugging\#safety-notes)  Safety notes

- Raw stream logs can include full prompts, tool output, and user data.
- Keep logs local and delete them after debugging.
- If you share logs, scrub secrets and PII first.

[Environment Variables](https://docs.openclaw.ai/environment) [Testing](https://docs.openclaw.ai/testing)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.