<!-- Source: https://docs.openclaw.ai/automation/cron-jobs -->

[Skip to main content](https://docs.openclaw.ai/automation/cron-jobs#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Automation

Cron Jobs

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Cron jobs (Gateway scheduler)](https://docs.openclaw.ai/automation/cron-jobs#cron-jobs-gateway-scheduler)
- [TL;DR](https://docs.openclaw.ai/automation/cron-jobs#tldr)
- [Quick start (actionable)](https://docs.openclaw.ai/automation/cron-jobs#quick-start-actionable)
- [Tool-call equivalents (Gateway cron tool)](https://docs.openclaw.ai/automation/cron-jobs#tool-call-equivalents-gateway-cron-tool)
- [Where cron jobs are stored](https://docs.openclaw.ai/automation/cron-jobs#where-cron-jobs-are-stored)
- [Beginner-friendly overview](https://docs.openclaw.ai/automation/cron-jobs#beginner-friendly-overview)
- [Concepts](https://docs.openclaw.ai/automation/cron-jobs#concepts)
- [Jobs](https://docs.openclaw.ai/automation/cron-jobs#jobs)
- [Schedules](https://docs.openclaw.ai/automation/cron-jobs#schedules)
- [Main vs isolated execution](https://docs.openclaw.ai/automation/cron-jobs#main-vs-isolated-execution)
- [Main session jobs (system events)](https://docs.openclaw.ai/automation/cron-jobs#main-session-jobs-system-events)
- [Isolated jobs (dedicated cron sessions)](https://docs.openclaw.ai/automation/cron-jobs#isolated-jobs-dedicated-cron-sessions)
- [Payload shapes (what runs)](https://docs.openclaw.ai/automation/cron-jobs#payload-shapes-what-runs)
- [Model and thinking overrides](https://docs.openclaw.ai/automation/cron-jobs#model-and-thinking-overrides)
- [Delivery (channel + target)](https://docs.openclaw.ai/automation/cron-jobs#delivery-channel-%2B-target)
- [Telegram delivery targets (topics / forum threads)](https://docs.openclaw.ai/automation/cron-jobs#telegram-delivery-targets-topics-%2F-forum-threads)
- [JSON schema for tool calls](https://docs.openclaw.ai/automation/cron-jobs#json-schema-for-tool-calls)
- [cron.add params](https://docs.openclaw.ai/automation/cron-jobs#cron-add-params)
- [cron.update params](https://docs.openclaw.ai/automation/cron-jobs#cron-update-params)
- [cron.run and cron.remove params](https://docs.openclaw.ai/automation/cron-jobs#cron-run-and-cron-remove-params)
- [Storage & history](https://docs.openclaw.ai/automation/cron-jobs#storage-%26-history)
- [Configuration](https://docs.openclaw.ai/automation/cron-jobs#configuration)
- [CLI quickstart](https://docs.openclaw.ai/automation/cron-jobs#cli-quickstart)
- [Gateway API surface](https://docs.openclaw.ai/automation/cron-jobs#gateway-api-surface)
- [Troubleshooting](https://docs.openclaw.ai/automation/cron-jobs#troubleshooting)
- [“Nothing runs”](https://docs.openclaw.ai/automation/cron-jobs#%E2%80%9Cnothing-runs%E2%80%9D)
- [Telegram delivers to the wrong place](https://docs.openclaw.ai/automation/cron-jobs#telegram-delivers-to-the-wrong-place)

# [​](https://docs.openclaw.ai/automation/cron-jobs\#cron-jobs-gateway-scheduler)  Cron jobs (Gateway scheduler)

> **Cron vs Heartbeat?** See [Cron vs Heartbeat](https://docs.openclaw.ai/automation/cron-vs-heartbeat) for guidance on when to use each.

Cron is the Gateway’s built-in scheduler. It persists jobs, wakes the agent at
the right time, and can optionally deliver output back to a chat.If you want _“run this every morning”_ or _“poke the agent in 20 minutes”_,
cron is the mechanism.

## [​](https://docs.openclaw.ai/automation/cron-jobs\#tldr)  TL;DR

- Cron runs **inside the Gateway** (not inside the model).
- Jobs persist under `~/.openclaw/cron/` so restarts don’t lose schedules.
- Two execution styles:
  - **Main session**: enqueue a system event, then run on the next heartbeat.
  - **Isolated**: run a dedicated agent turn in `cron:<jobId>`, optionally deliver output.
- Wakeups are first-class: a job can request “wake now” vs “next heartbeat”.

## [​](https://docs.openclaw.ai/automation/cron-jobs\#quick-start-actionable)  Quick start (actionable)

Create a one-shot reminder, verify it exists, and run it immediately:

Copy

```
openclaw cron add \
  --name "Reminder" \
  --at "2026-02-01T16:00:00Z" \
  --session main \
  --system-event "Reminder: check the cron docs draft" \
  --wake now \
  --delete-after-run

openclaw cron list
openclaw cron run <job-id> --force
openclaw cron runs --id <job-id>
```

Schedule a recurring isolated job with delivery:

Copy

```
openclaw cron add \
  --name "Morning brief" \
  --cron "0 7 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize overnight updates." \
  --deliver \
  --channel slack \
  --to "channel:C1234567890"
```

## [​](https://docs.openclaw.ai/automation/cron-jobs\#tool-call-equivalents-gateway-cron-tool)  Tool-call equivalents (Gateway cron tool)

For the canonical JSON shapes and examples, see [JSON schema for tool calls](https://docs.openclaw.ai/automation/cron-jobs#json-schema-for-tool-calls).

## [​](https://docs.openclaw.ai/automation/cron-jobs\#where-cron-jobs-are-stored)  Where cron jobs are stored

Cron jobs are persisted on the Gateway host at `~/.openclaw/cron/jobs.json` by default.
The Gateway loads the file into memory and writes it back on changes, so manual edits
are only safe when the Gateway is stopped. Prefer `openclaw cron add/edit` or the cron
tool call API for changes.

## [​](https://docs.openclaw.ai/automation/cron-jobs\#beginner-friendly-overview)  Beginner-friendly overview

Think of a cron job as: **when** to run + **what** to do.

1. **Choose a schedule**   - One-shot reminder → `schedule.kind = "at"` (CLI: `--at`)
   - Repeating job → `schedule.kind = "every"` or `schedule.kind = "cron"`
   - If your ISO timestamp omits a timezone, it is treated as **UTC**.
2. **Choose where it runs**   - `sessionTarget: "main"` → run during the next heartbeat with main context.
   - `sessionTarget: "isolated"` → run a dedicated agent turn in `cron:<jobId>`.
3. **Choose the payload**   - Main session → `payload.kind = "systemEvent"`
   - Isolated session → `payload.kind = "agentTurn"`

Optional: `deleteAfterRun: true` removes successful one-shot jobs from the store.

## [​](https://docs.openclaw.ai/automation/cron-jobs\#concepts)  Concepts

### [​](https://docs.openclaw.ai/automation/cron-jobs\#jobs)  Jobs

A cron job is a stored record with:

- a **schedule** (when it should run),
- a **payload** (what it should do),
- optional **delivery** (where output should be sent).
- optional **agent binding** (`agentId`): run the job under a specific agent; if
missing or unknown, the gateway falls back to the default agent.

Jobs are identified by a stable `jobId` (used by CLI/Gateway APIs).
In agent tool calls, `jobId` is canonical; legacy `id` is accepted for compatibility.
Jobs can optionally auto-delete after a successful one-shot run via `deleteAfterRun: true`.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#schedules)  Schedules

Cron supports three schedule kinds:

- `at`: one-shot timestamp (ms since epoch). Gateway accepts ISO 8601 and coerces to UTC.
- `every`: fixed interval (ms).
- `cron`: 5-field cron expression with optional IANA timezone.

Cron expressions use `croner`. If a timezone is omitted, the Gateway host’s
local timezone is used.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#main-vs-isolated-execution)  Main vs isolated execution

#### [​](https://docs.openclaw.ai/automation/cron-jobs\#main-session-jobs-system-events)  Main session jobs (system events)

Main jobs enqueue a system event and optionally wake the heartbeat runner.
They must use `payload.kind = "systemEvent"`.

- `wakeMode: "next-heartbeat"` (default): event waits for the next scheduled heartbeat.
- `wakeMode: "now"`: event triggers an immediate heartbeat run.

This is the best fit when you want the normal heartbeat prompt + main-session context.
See [Heartbeat](https://docs.openclaw.ai/gateway/heartbeat).

#### [​](https://docs.openclaw.ai/automation/cron-jobs\#isolated-jobs-dedicated-cron-sessions)  Isolated jobs (dedicated cron sessions)

Isolated jobs run a dedicated agent turn in session `cron:<jobId>`.Key behaviors:

- Prompt is prefixed with `[cron:<jobId> <job name>]` for traceability.
- Each run starts a **fresh session id** (no prior conversation carry-over).
- A summary is posted to the main session (prefix `Cron`, configurable).
- `wakeMode: "now"` triggers an immediate heartbeat after posting the summary.
- If `payload.deliver: true`, output is delivered to a channel; otherwise it stays internal.

Use isolated jobs for noisy, frequent, or “background chores” that shouldn’t spam
your main chat history.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#payload-shapes-what-runs)  Payload shapes (what runs)

Two payload kinds are supported:

- `systemEvent`: main-session only, routed through the heartbeat prompt.
- `agentTurn`: isolated-session only, runs a dedicated agent turn.

Common `agentTurn` fields:

- `message`: required text prompt.
- `model` / `thinking`: optional overrides (see below).
- `timeoutSeconds`: optional timeout override.
- `deliver`: `true` to send output to a channel target.
- `channel`: `last` or a specific channel.
- `to`: channel-specific target (phone/chat/channel id).
- `bestEffortDeliver`: avoid failing the job if delivery fails.

Isolation options (only for `session=isolated`):

- `postToMainPrefix` (CLI: `--post-prefix`): prefix for the system event in main.
- `postToMainMode`: `summary` (default) or `full`.
- `postToMainMaxChars`: max chars when `postToMainMode=full` (default 8000).

### [​](https://docs.openclaw.ai/automation/cron-jobs\#model-and-thinking-overrides)  Model and thinking overrides

Isolated jobs (`agentTurn`) can override the model and thinking level:

- `model`: Provider/model string (e.g., `anthropic/claude-sonnet-4-20250514`) or alias (e.g., `opus`)
- `thinking`: Thinking level (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`; GPT-5.2 + Codex models only)

Note: You can set `model` on main-session jobs too, but it changes the shared main
session model. We recommend model overrides only for isolated jobs to avoid
unexpected context shifts.Resolution priority:

1. Job payload override (highest)
2. Hook-specific defaults (e.g., `hooks.gmail.model`)
3. Agent config default

### [​](https://docs.openclaw.ai/automation/cron-jobs\#delivery-channel-+-target)  Delivery (channel + target)

Isolated jobs can deliver output to a channel. The job payload can specify:

- `channel`: `whatsapp` / `telegram` / `discord` / `slack` / `mattermost` (plugin) / `signal` / `imessage` / `last`
- `to`: channel-specific recipient target

If `channel` or `to` is omitted, cron can fall back to the main session’s “last route”
(the last place the agent replied).Delivery notes:

- If `to` is set, cron auto-delivers the agent’s final output even if `deliver` is omitted.
- Use `deliver: true` when you want last-route delivery without an explicit `to`.
- Use `deliver: false` to keep output internal even if a `to` is present.

Target format reminders:

- Slack/Discord/Mattermost (plugin) targets should use explicit prefixes (e.g. `channel:<id>`, `user:<id>`) to avoid ambiguity.
- Telegram topics should use the `:topic:` form (see below).

#### [​](https://docs.openclaw.ai/automation/cron-jobs\#telegram-delivery-targets-topics-/-forum-threads)  Telegram delivery targets (topics / forum threads)

Telegram supports forum topics via `message_thread_id`. For cron delivery, you can encode
the topic/thread into the `to` field:

- `-1001234567890` (chat id only)
- `-1001234567890:topic:123` (preferred: explicit topic marker)
- `-1001234567890:123` (shorthand: numeric suffix)

Prefixed targets like `telegram:...` / `telegram:group:...` are also accepted:

- `telegram:group:-1001234567890:topic:123`

## [​](https://docs.openclaw.ai/automation/cron-jobs\#json-schema-for-tool-calls)  JSON schema for tool calls

Use these shapes when calling Gateway `cron.*` tools directly (agent tool calls or RPC).
CLI flags accept human durations like `20m`, but tool calls use epoch milliseconds for
`atMs` and `everyMs` (ISO timestamps are accepted for `at` times).

### [​](https://docs.openclaw.ai/automation/cron-jobs\#cron-add-params)  cron.add params

One-shot, main session job (system event):

Copy

```
{
  "name": "Reminder",
  "schedule": { "kind": "at", "atMs": 1738262400000 },
  "sessionTarget": "main",
  "wakeMode": "now",
  "payload": { "kind": "systemEvent", "text": "Reminder text" },
  "deleteAfterRun": true
}
```

Recurring, isolated job with delivery:

Copy

```
{
  "name": "Morning brief",
  "schedule": { "kind": "cron", "expr": "0 7 * * *", "tz": "America/Los_Angeles" },
  "sessionTarget": "isolated",
  "wakeMode": "next-heartbeat",
  "payload": {
    "kind": "agentTurn",
    "message": "Summarize overnight updates.",
    "deliver": true,
    "channel": "slack",
    "to": "channel:C1234567890",
    "bestEffortDeliver": true
  },
  "isolation": { "postToMainPrefix": "Cron", "postToMainMode": "summary" }
}
```

Notes:

- `schedule.kind`: `at` (`atMs`), `every` (`everyMs`), or `cron` (`expr`, optional `tz`).
- `atMs` and `everyMs` are epoch milliseconds.
- `sessionTarget` must be `"main"` or `"isolated"` and must match `payload.kind`.
- Optional fields: `agentId`, `description`, `enabled`, `deleteAfterRun`, `isolation`.
- `wakeMode` defaults to `"next-heartbeat"` when omitted.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#cron-update-params)  cron.update params

Copy

```
{
  "jobId": "job-123",
  "patch": {
    "enabled": false,
    "schedule": { "kind": "every", "everyMs": 3600000 }
  }
}
```

Notes:

- `jobId` is canonical; `id` is accepted for compatibility.
- Use `agentId: null` in the patch to clear an agent binding.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#cron-run-and-cron-remove-params)  cron.run and cron.remove params

Copy

```
{ "jobId": "job-123", "mode": "force" }
```

Copy

```
{ "jobId": "job-123" }
```

## [​](https://docs.openclaw.ai/automation/cron-jobs\#storage-&-history)  Storage & history

- Job store: `~/.openclaw/cron/jobs.json` (Gateway-managed JSON).
- Run history: `~/.openclaw/cron/runs/<jobId>.jsonl` (JSONL, auto-pruned).
- Override store path: `cron.store` in config.

## [​](https://docs.openclaw.ai/automation/cron-jobs\#configuration)  Configuration

Copy

```
{
  cron: {
    enabled: true, // default true
    store: "~/.openclaw/cron/jobs.json",
    maxConcurrentRuns: 1, // default 1
  },
}
```

Disable cron entirely:

- `cron.enabled: false` (config)
- `OPENCLAW_SKIP_CRON=1` (env)

## [​](https://docs.openclaw.ai/automation/cron-jobs\#cli-quickstart)  CLI quickstart

One-shot reminder (UTC ISO, auto-delete after success):

Copy

```
openclaw cron add \
  --name "Send reminder" \
  --at "2026-01-12T18:00:00Z" \
  --session main \
  --system-event "Reminder: submit expense report." \
  --wake now \
  --delete-after-run
```

One-shot reminder (main session, wake immediately):

Copy

```
openclaw cron add \
  --name "Calendar check" \
  --at "20m" \
  --session main \
  --system-event "Next heartbeat: check calendar." \
  --wake now
```

Recurring isolated job (deliver to WhatsApp):

Copy

```
openclaw cron add \
  --name "Morning status" \
  --cron "0 7 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize inbox + calendar for today." \
  --deliver \
  --channel whatsapp \
  --to "+15551234567"
```

Recurring isolated job (deliver to a Telegram topic):

Copy

```
openclaw cron add \
  --name "Nightly summary (topic)" \
  --cron "0 22 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize today; send to the nightly topic." \
  --deliver \
  --channel telegram \
  --to "-1001234567890:topic:123"
```

Isolated job with model and thinking override:

Copy

```
openclaw cron add \
  --name "Deep analysis" \
  --cron "0 6 * * 1" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Weekly deep analysis of project progress." \
  --model "opus" \
  --thinking high \
  --deliver \
  --channel whatsapp \
  --to "+15551234567"
```

Agent selection (multi-agent setups):

Copy

```
# Pin a job to agent "ops" (falls back to default if that agent is missing)
openclaw cron add --name "Ops sweep" --cron "0 6 * * *" --session isolated --message "Check ops queue" --agent ops

# Switch or clear the agent on an existing job
openclaw cron edit <jobId> --agent ops
openclaw cron edit <jobId> --clear-agent
```

Manual run (debug):

Copy

```
openclaw cron run <jobId> --force
```

Edit an existing job (patch fields):

Copy

```
openclaw cron edit <jobId> \
  --message "Updated prompt" \
  --model "opus" \
  --thinking low
```

Run history:

Copy

```
openclaw cron runs --id <jobId> --limit 50
```

Immediate system event without creating a job:

Copy

```
openclaw system event --mode now --text "Next heartbeat: check battery."
```

## [​](https://docs.openclaw.ai/automation/cron-jobs\#gateway-api-surface)  Gateway API surface

- `cron.list`, `cron.status`, `cron.add`, `cron.update`, `cron.remove`
- `cron.run` (force or due), `cron.runs`
For immediate system events without a job, use [`openclaw system event`](https://docs.openclaw.ai/cli/system).

## [​](https://docs.openclaw.ai/automation/cron-jobs\#troubleshooting)  Troubleshooting

### [​](https://docs.openclaw.ai/automation/cron-jobs\#%E2%80%9Cnothing-runs%E2%80%9D)  “Nothing runs”

- Check cron is enabled: `cron.enabled` and `OPENCLAW_SKIP_CRON`.
- Check the Gateway is running continuously (cron runs inside the Gateway process).
- For `cron` schedules: confirm timezone (`--tz`) vs the host timezone.

### [​](https://docs.openclaw.ai/automation/cron-jobs\#telegram-delivers-to-the-wrong-place)  Telegram delivers to the wrong place

- For forum topics, use `-100…:topic:<id>` so it’s explicit and unambiguous.
- If you see `telegram:...` prefixes in logs or stored “last route” targets, that’s normal;
cron delivery accepts them and still parses topic IDs correctly.

[SOUL Evil Hook](https://docs.openclaw.ai/hooks/soul-evil) [Cron vs Heartbeat](https://docs.openclaw.ai/automation/cron-vs-heartbeat)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.