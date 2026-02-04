<!-- Source: https://docs.openclaw.ai/automation/auth-monitoring -->

[Skip to main content](https://docs.openclaw.ai/automation/auth-monitoring#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Automation

Auth Monitoring

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Auth monitoring](https://docs.openclaw.ai/automation/auth-monitoring#auth-monitoring)
- [Preferred: CLI check (portable)](https://docs.openclaw.ai/automation/auth-monitoring#preferred-cli-check-portable)
- [Optional scripts (ops / phone workflows)](https://docs.openclaw.ai/automation/auth-monitoring#optional-scripts-ops-%2F-phone-workflows)

# [​](https://docs.openclaw.ai/automation/auth-monitoring\#auth-monitoring)  Auth monitoring

OpenClaw exposes OAuth expiry health via `openclaw models status`. Use that for
automation and alerting; scripts are optional extras for phone workflows.

## [​](https://docs.openclaw.ai/automation/auth-monitoring\#preferred-cli-check-portable)  Preferred: CLI check (portable)

Copy

```
openclaw models status --check
```

Exit codes:

- `0`: OK
- `1`: expired or missing credentials
- `2`: expiring soon (within 24h)

This works in cron/systemd and requires no extra scripts.

## [​](https://docs.openclaw.ai/automation/auth-monitoring\#optional-scripts-ops-/-phone-workflows)  Optional scripts (ops / phone workflows)

These live under `scripts/` and are **optional**. They assume SSH access to the
gateway host and are tuned for systemd + Termux.

- `scripts/claude-auth-status.sh` now uses `openclaw models status --json` as the
source of truth (falling back to direct file reads if the CLI is unavailable),
so keep `openclaw` on `PATH` for timers.
- `scripts/auth-monitor.sh`: cron/systemd timer target; sends alerts (ntfy or phone).
- `scripts/systemd/openclaw-auth-monitor.{service,timer}`: systemd user timer.
- `scripts/claude-auth-status.sh`: Claude Code + OpenClaw auth checker (full/json/simple).
- `scripts/mobile-reauth.sh`: guided re‑auth flow over SSH.
- `scripts/termux-quick-auth.sh`: one‑tap widget status + open auth URL.
- `scripts/termux-auth-widget.sh`: full guided widget flow.
- `scripts/termux-sync-widget.sh`: sync Claude Code creds → OpenClaw.

If you don’t need phone automation or systemd timers, skip these scripts.

[Polls](https://docs.openclaw.ai/automation/poll) [Nodes](https://docs.openclaw.ai/nodes)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.