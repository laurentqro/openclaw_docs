<!-- Source: https://docs.openclaw.ai/start/wizard -->

[Skip to main content](https://docs.openclaw.ai/start/wizard#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Setup

Onboarding Wizard

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Onboarding Wizard (CLI)](https://docs.openclaw.ai/start/wizard#onboarding-wizard-cli)
- [QuickStart vs Advanced](https://docs.openclaw.ai/start/wizard#quickstart-vs-advanced)
- [What the wizard does](https://docs.openclaw.ai/start/wizard#what-the-wizard-does)
- [Flow details (local)](https://docs.openclaw.ai/start/wizard#flow-details-local)
- [Remote mode](https://docs.openclaw.ai/start/wizard#remote-mode)
- [Add another agent](https://docs.openclaw.ai/start/wizard#add-another-agent)
- [Non‑interactive mode](https://docs.openclaw.ai/start/wizard#non%E2%80%91interactive-mode)
- [Gateway wizard RPC](https://docs.openclaw.ai/start/wizard#gateway-wizard-rpc)
- [Signal setup (signal-cli)](https://docs.openclaw.ai/start/wizard#signal-setup-signal-cli)
- [What the wizard writes](https://docs.openclaw.ai/start/wizard#what-the-wizard-writes)
- [Related docs](https://docs.openclaw.ai/start/wizard#related-docs)

# [​](https://docs.openclaw.ai/start/wizard\#onboarding-wizard-cli)  Onboarding Wizard (CLI)

The onboarding wizard is the **recommended** way to set up OpenClaw on macOS,
Linux, or Windows (via WSL2; strongly recommended).
It configures a local Gateway or a remote Gateway connection, plus channels, skills,
and workspace defaults in one guided flow.Primary entrypoint:

Copy

```
openclaw onboard
```

Fastest first chat: open the Control UI (no channel setup needed). Run
`openclaw dashboard` and chat in the browser. Docs: [Dashboard](https://docs.openclaw.ai/web/dashboard).Follow‑up reconfiguration:

Copy

```
openclaw configure
```

Recommended: set up a Brave Search API key so the agent can use `web_search`
(`web_fetch` works without a key). Easiest path: `openclaw configure --section web`
which stores `tools.web.search.apiKey`. Docs: [Web tools](https://docs.openclaw.ai/tools/web).

## [​](https://docs.openclaw.ai/start/wizard\#quickstart-vs-advanced)  QuickStart vs Advanced

The wizard starts with **QuickStart** (defaults) vs **Advanced** (full control).**QuickStart** keeps the defaults:

- Local gateway (loopback)
- Workspace default (or existing workspace)
- Gateway port **18789**
- Gateway auth **Token** (auto‑generated, even on loopback)
- Tailscale exposure **Off**
- Telegram + WhatsApp DMs default to **allowlist** (you’ll be prompted for your phone number)

**Advanced** exposes every step (mode, workspace, gateway, channels, daemon, skills).

## [​](https://docs.openclaw.ai/start/wizard\#what-the-wizard-does)  What the wizard does

**Local mode (default)** walks you through:

- Model/auth (OpenAI Code (Codex) subscription OAuth, Anthropic API key (recommended) or setup-token (paste), plus MiniMax/GLM/Moonshot/AI Gateway options)
- Workspace location + bootstrap files
- Gateway settings (port/bind/auth/tailscale)
- Providers (Telegram, WhatsApp, Discord, Google Chat, Mattermost (plugin), Signal)
- Daemon install (LaunchAgent / systemd user unit)
- Health check
- Skills (recommended)

**Remote mode** only configures the local client to connect to a Gateway elsewhere.
It does **not** install or change anything on the remote host.To add more isolated agents (separate workspace + sessions + auth), use:

Copy

```
openclaw agents add <name>
```

Tip: `--json` does **not** imply non-interactive mode. Use `--non-interactive` (and `--workspace`) for scripts.

## [​](https://docs.openclaw.ai/start/wizard\#flow-details-local)  Flow details (local)

1. **Existing config detection**   - If `~/.openclaw/openclaw.json` exists, choose **Keep / Modify / Reset**.
   - Re-running the wizard does **not** wipe anything unless you explicitly choose **Reset**
     (or pass `--reset`).
   - If the config is invalid or contains legacy keys, the wizard stops and asks
     you to run `openclaw doctor` before continuing.
   - Reset uses `trash` (never `rm`) and offers scopes:

     - Config only
     - Config + credentials + sessions
     - Full reset (also removes workspace)
2. **Model/Auth**   - **Anthropic API key (recommended)**: uses `ANTHROPIC_API_KEY` if present or prompts for a key, then saves it for daemon use.
   - **Anthropic OAuth (Claude Code CLI)**: on macOS the wizard checks Keychain item “Claude Code-credentials” (choose “Always Allow” so launchd starts don’t block); on Linux/Windows it reuses `~/.claude/.credentials.json` if present.
   - **Anthropic token (paste setup-token)**: run `claude setup-token` on any machine, then paste the token (you can name it; blank = default).
   - **OpenAI Code (Codex) subscription (Codex CLI)**: if `~/.codex/auth.json` exists, the wizard can reuse it.
   - **OpenAI Code (Codex) subscription (OAuth)**: browser flow; paste the `code#state`.

     - Sets `agents.defaults.model` to `openai-codex/gpt-5.2` when model is unset or `openai/*`.
   - **OpenAI API key**: uses `OPENAI_API_KEY` if present or prompts for a key, then saves it to `~/.openclaw/.env` so launchd can read it.
   - **OpenCode Zen (multi-model proxy)**: prompts for `OPENCODE_API_KEY` (or `OPENCODE_ZEN_API_KEY`, get it at [https://opencode.ai/auth](https://opencode.ai/auth)).
   - **API key**: stores the key for you.
   - **Vercel AI Gateway (multi-model proxy)**: prompts for `AI_GATEWAY_API_KEY`.
   - More detail: [Vercel AI Gateway](https://docs.openclaw.ai/providers/vercel-ai-gateway)
   - **MiniMax M2.1**: config is auto-written.
   - More detail: [MiniMax](https://docs.openclaw.ai/providers/minimax)
   - **Synthetic (Anthropic-compatible)**: prompts for `SYNTHETIC_API_KEY`.
   - More detail: [Synthetic](https://docs.openclaw.ai/providers/synthetic)
   - **Moonshot (Kimi K2)**: config is auto-written.
   - **Kimi Coding**: config is auto-written.
   - More detail: [Moonshot AI (Kimi + Kimi Coding)](https://docs.openclaw.ai/providers/moonshot)
   - **Skip**: no auth configured yet.
   - Pick a default model from detected options (or enter provider/model manually).
   - Wizard runs a model check and warns if the configured model is unknown or missing auth.

- OAuth credentials live in `~/.openclaw/credentials/oauth.json`; auth profiles live in `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` (API keys + OAuth).
- More detail: [/concepts/oauth](https://docs.openclaw.ai/concepts/oauth)

3. **Workspace**   - Default `~/.openclaw/workspace` (configurable).
   - Seeds the workspace files needed for the agent bootstrap ritual.
   - Full workspace layout + backup guide: [Agent workspace](https://docs.openclaw.ai/concepts/agent-workspace)
4. **Gateway**   - Port, bind, auth mode, tailscale exposure.
   - Auth recommendation: keep **Token** even for loopback so local WS clients must authenticate.
   - Disable auth only if you fully trust every local process.
   - Non‑loopback binds still require auth.
5. **Channels**   - [WhatsApp](https://docs.openclaw.ai/channels/whatsapp): optional QR login.
   - [Telegram](https://docs.openclaw.ai/channels/telegram): bot token.
   - [Discord](https://docs.openclaw.ai/channels/discord): bot token.
   - [Google Chat](https://docs.openclaw.ai/channels/googlechat): service account JSON + webhook audience.
   - [Mattermost](https://docs.openclaw.ai/channels/mattermost) (plugin): bot token + base URL.
   - [Signal](https://docs.openclaw.ai/channels/signal): optional `signal-cli` install + account config.
   - [BlueBubbles](https://docs.openclaw.ai/channels/bluebubbles): **recommended for iMessage**; server URL + password + webhook.
   - [iMessage](https://docs.openclaw.ai/channels/imessage): legacy `imsg` CLI path + DB access.
   - DM security: default is pairing. First DM sends a code; approve via `openclaw pairing approve <channel> <code>` or use allowlists.
6. **Daemon install**   - macOS: LaunchAgent
     - Requires a logged-in user session; for headless, use a custom LaunchDaemon (not shipped).
   - Linux (and Windows via WSL2): systemd user unit
     - Wizard attempts to enable lingering via `loginctl enable-linger <user>` so the Gateway stays up after logout.
     - May prompt for sudo (writes `/var/lib/systemd/linger`); it tries without sudo first.
   - **Runtime selection:** Node (recommended; required for WhatsApp/Telegram). Bun is **not recommended**.
7. **Health check**   - Starts the Gateway (if needed) and runs `openclaw health`.
   - Tip: `openclaw status --deep` adds gateway health probes to status output (requires a reachable gateway).
8. **Skills (recommended)**   - Reads the available skills and checks requirements.
   - Lets you choose a node manager: **npm / pnpm** (bun not recommended).
   - Installs optional dependencies (some use Homebrew on macOS).
9. **Finish**   - Summary + next steps, including iOS/Android/macOS apps for extra features.

- If no GUI is detected, the wizard prints SSH port-forward instructions for the Control UI instead of opening a browser.
- If the Control UI assets are missing, the wizard attempts to build them; fallback is `pnpm ui:build` (auto-installs UI deps).

## [​](https://docs.openclaw.ai/start/wizard\#remote-mode)  Remote mode

Remote mode configures a local client to connect to a Gateway elsewhere.What you’ll set:

- Remote Gateway URL (`ws://...`)
- Token if the remote Gateway requires auth (recommended)

Notes:

- No remote installs or daemon changes are performed.
- If the Gateway is loopback‑only, use SSH tunneling or a tailnet.
- Discovery hints:
  - macOS: Bonjour (`dns-sd`)
  - Linux: Avahi (`avahi-browse`)

## [​](https://docs.openclaw.ai/start/wizard\#add-another-agent)  Add another agent

Use `openclaw agents add <name>` to create a separate agent with its own workspace,
sessions, and auth profiles. Running without `--workspace` launches the wizard.What it sets:

- `agents.list[].name`
- `agents.list[].workspace`
- `agents.list[].agentDir`

Notes:

- Default workspaces follow `~/.openclaw/workspace-<agentId>`.
- Add `bindings` to route inbound messages (the wizard can do this).
- Non-interactive flags: `--model`, `--agent-dir`, `--bind`, `--non-interactive`.

## [​](https://docs.openclaw.ai/start/wizard\#non%E2%80%91interactive-mode)  Non‑interactive mode

Use `--non-interactive` to automate or script onboarding:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice apiKey \
  --anthropic-api-key "$ANTHROPIC_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback \
  --install-daemon \
  --daemon-runtime node \
  --skip-skills
```

Add `--json` for a machine‑readable summary.Gemini example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice gemini-api-key \
  --gemini-api-key "$GEMINI_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

Z.AI example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice zai-api-key \
  --zai-api-key "$ZAI_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

Vercel AI Gateway example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice ai-gateway-api-key \
  --ai-gateway-api-key "$AI_GATEWAY_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

Moonshot example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice moonshot-api-key \
  --moonshot-api-key "$MOONSHOT_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

Synthetic example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice synthetic-api-key \
  --synthetic-api-key "$SYNTHETIC_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

OpenCode Zen example:

Copy

```
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice opencode-zen \
  --opencode-zen-api-key "$OPENCODE_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

Add agent (non‑interactive) example:

Copy

```
openclaw agents add work \
  --workspace ~/.openclaw/workspace-work \
  --model openai/gpt-5.2 \
  --bind whatsapp:biz \
  --non-interactive \
  --json
```

## [​](https://docs.openclaw.ai/start/wizard\#gateway-wizard-rpc)  Gateway wizard RPC

The Gateway exposes the wizard flow over RPC (`wizard.start`, `wizard.next`, `wizard.cancel`, `wizard.status`).
Clients (macOS app, Control UI) can render steps without re‑implementing onboarding logic.

## [​](https://docs.openclaw.ai/start/wizard\#signal-setup-signal-cli)  Signal setup (signal-cli)

The wizard can install `signal-cli` from GitHub releases:

- Downloads the appropriate release asset.
- Stores it under `~/.openclaw/tools/signal-cli/<version>/`.
- Writes `channels.signal.cliPath` to your config.

Notes:

- JVM builds require **Java 21**.
- Native builds are used when available.
- Windows uses WSL2; signal-cli install follows the Linux flow inside WSL.

## [​](https://docs.openclaw.ai/start/wizard\#what-the-wizard-writes)  What the wizard writes

Typical fields in `~/.openclaw/openclaw.json`:

- `agents.defaults.workspace`
- `agents.defaults.model` / `models.providers` (if Minimax chosen)
- `gateway.*` (mode, bind, auth, tailscale)
- `channels.telegram.botToken`, `channels.discord.token`, `channels.signal.*`, `channels.imessage.*`
- Channel allowlists (Slack/Discord/Matrix/Microsoft Teams) when you opt in during the prompts (names resolve to IDs when possible).
- `skills.install.nodeManager`
- `wizard.lastRunAt`
- `wizard.lastRunVersion`
- `wizard.lastRunCommit`
- `wizard.lastRunCommand`
- `wizard.lastRunMode`

`openclaw agents add` writes `agents.list[]` and optional `bindings`.WhatsApp credentials go under `~/.openclaw/credentials/whatsapp/<accountId>/`.
Sessions are stored under `~/.openclaw/agents/<agentId>/sessions/`.Some channels are delivered as plugins. When you pick one during onboarding, the wizard
will prompt to install it (npm or a local path) before it can be configured.

## [​](https://docs.openclaw.ai/start/wizard\#related-docs)  Related docs

- macOS app onboarding: [Onboarding](https://docs.openclaw.ai/start/onboarding)
- Config reference: [Gateway configuration](https://docs.openclaw.ai/gateway/configuration)
- Providers: [WhatsApp](https://docs.openclaw.ai/channels/whatsapp), [Telegram](https://docs.openclaw.ai/channels/telegram), [Discord](https://docs.openclaw.ai/channels/discord), [Google Chat](https://docs.openclaw.ai/channels/googlechat), [Signal](https://docs.openclaw.ai/channels/signal), [BlueBubbles](https://docs.openclaw.ai/channels/bluebubbles) (iMessage), [iMessage](https://docs.openclaw.ai/channels/imessage) (legacy)
- Skills: [Skills](https://docs.openclaw.ai/tools/skills), [Skills config](https://docs.openclaw.ai/tools/skills-config)

[Getting Started](https://docs.openclaw.ai/start/getting-started) [Setup](https://docs.openclaw.ai/start/setup)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.