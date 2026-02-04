<!-- Source: https://docs.openclaw.ai/multi-agent-sandbox-tools -->

[Skip to main content](https://docs.openclaw.ai/multi-agent-sandbox-tools#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Agent coordination

Multi-Agent Sandbox & Tools

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Multi-Agent Sandbox & Tools Configuration](https://docs.openclaw.ai/multi-agent-sandbox-tools#multi-agent-sandbox-%26-tools-configuration)
- [Overview](https://docs.openclaw.ai/multi-agent-sandbox-tools#overview)
- [Configuration Examples](https://docs.openclaw.ai/multi-agent-sandbox-tools#configuration-examples)
- [Example 1: Personal + Restricted Family Agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#example-1-personal-%2B-restricted-family-agent)
- [Example 2: Work Agent with Shared Sandbox](https://docs.openclaw.ai/multi-agent-sandbox-tools#example-2-work-agent-with-shared-sandbox)
- [Example 2b: Global coding profile + messaging-only agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#example-2b-global-coding-profile-%2B-messaging-only-agent)
- [Example 3: Different Sandbox Modes per Agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#example-3-different-sandbox-modes-per-agent)
- [Configuration Precedence](https://docs.openclaw.ai/multi-agent-sandbox-tools#configuration-precedence)
- [Sandbox Config](https://docs.openclaw.ai/multi-agent-sandbox-tools#sandbox-config)
- [Tool Restrictions](https://docs.openclaw.ai/multi-agent-sandbox-tools#tool-restrictions)
- [Tool groups (shorthands)](https://docs.openclaw.ai/multi-agent-sandbox-tools#tool-groups-shorthands)
- [Elevated Mode](https://docs.openclaw.ai/multi-agent-sandbox-tools#elevated-mode)
- [Migration from Single Agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#migration-from-single-agent)
- [Tool Restriction Examples](https://docs.openclaw.ai/multi-agent-sandbox-tools#tool-restriction-examples)
- [Read-only Agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#read-only-agent)
- [Safe Execution Agent (no file modifications)](https://docs.openclaw.ai/multi-agent-sandbox-tools#safe-execution-agent-no-file-modifications)
- [Communication-only Agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#communication-only-agent)
- [Common Pitfall: “non-main”](https://docs.openclaw.ai/multi-agent-sandbox-tools#common-pitfall-%E2%80%9Cnon-main%E2%80%9D)
- [Testing](https://docs.openclaw.ai/multi-agent-sandbox-tools#testing)
- [Troubleshooting](https://docs.openclaw.ai/multi-agent-sandbox-tools#troubleshooting)
- [Agent not sandboxed despite mode: "all"](https://docs.openclaw.ai/multi-agent-sandbox-tools#agent-not-sandboxed-despite-mode-all)
- [Tools still available despite deny list](https://docs.openclaw.ai/multi-agent-sandbox-tools#tools-still-available-despite-deny-list)
- [Container not isolated per agent](https://docs.openclaw.ai/multi-agent-sandbox-tools#container-not-isolated-per-agent)
- [See Also](https://docs.openclaw.ai/multi-agent-sandbox-tools#see-also)

# [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#multi-agent-sandbox-&-tools-configuration)  Multi-Agent Sandbox & Tools Configuration

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#overview)  Overview

Each agent in a multi-agent setup can now have its own:

- **Sandbox configuration** (`agents.list[].sandbox` overrides `agents.defaults.sandbox`)
- **Tool restrictions** (`tools.allow` / `tools.deny`, plus `agents.list[].tools`)

This allows you to run multiple agents with different security profiles:

- Personal assistant with full access
- Family/work agents with restricted tools
- Public-facing agents in sandboxes

`setupCommand` belongs under `sandbox.docker` (global or per-agent) and runs once
when the container is created.Auth is per-agent: each agent reads from its own `agentDir` auth store at:

Copy

```
~/.openclaw/agents/<agentId>/agent/auth-profiles.json
```

Credentials are **not** shared between agents. Never reuse `agentDir` across agents.
If you want to share creds, copy `auth-profiles.json` into the other agent’s `agentDir`.For how sandboxing behaves at runtime, see [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing).
For debugging “why is this blocked?”, see [Sandbox vs Tool Policy vs Elevated](https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated) and `openclaw sandbox explain`.

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#configuration-examples)  Configuration Examples

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#example-1-personal-+-restricted-family-agent)  Example 1: Personal + Restricted Family Agent

Copy

```
{
  "agents": {
    "list": [\
      {\
        "id": "main",\
        "default": true,\
        "name": "Personal Assistant",\
        "workspace": "~/.openclaw/workspace",\
        "sandbox": { "mode": "off" }\
      },\
      {\
        "id": "family",\
        "name": "Family Bot",\
        "workspace": "~/.openclaw/workspace-family",\
        "sandbox": {\
          "mode": "all",\
          "scope": "agent"\
        },\
        "tools": {\
          "allow": ["read"],\
          "deny": ["exec", "write", "edit", "apply_patch", "process", "browser"]\
        }\
      }\
    ]
  },
  "bindings": [\
    {\
      "agentId": "family",\
      "match": {\
        "provider": "whatsapp",\
        "accountId": "*",\
        "peer": {\
          "kind": "group",\
          "id": "120363424282127706@g.us"\
        }\
      }\
    }\
  ]
}
```

**Result:**

- `main` agent: Runs on host, full tool access
- `family` agent: Runs in Docker (one container per agent), only `read` tool

* * *

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#example-2-work-agent-with-shared-sandbox)  Example 2: Work Agent with Shared Sandbox

Copy

```
{
  "agents": {
    "list": [\
      {\
        "id": "personal",\
        "workspace": "~/.openclaw/workspace-personal",\
        "sandbox": { "mode": "off" }\
      },\
      {\
        "id": "work",\
        "workspace": "~/.openclaw/workspace-work",\
        "sandbox": {\
          "mode": "all",\
          "scope": "shared",\
          "workspaceRoot": "/tmp/work-sandboxes"\
        },\
        "tools": {\
          "allow": ["read", "write", "apply_patch", "exec"],\
          "deny": ["browser", "gateway", "discord"]\
        }\
      }\
    ]
  }
}
```

* * *

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#example-2b-global-coding-profile-+-messaging-only-agent)  Example 2b: Global coding profile + messaging-only agent

Copy

```
{
  "tools": { "profile": "coding" },
  "agents": {
    "list": [\
      {\
        "id": "support",\
        "tools": { "profile": "messaging", "allow": ["slack"] }\
      }\
    ]
  }
}
```

**Result:**

- default agents get coding tools
- `support` agent is messaging-only (+ Slack tool)

* * *

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#example-3-different-sandbox-modes-per-agent)  Example 3: Different Sandbox Modes per Agent

Copy

```
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main", // Global default
        "scope": "session"
      }
    },
    "list": [\
      {\
        "id": "main",\
        "workspace": "~/.openclaw/workspace",\
        "sandbox": {\
          "mode": "off" // Override: main never sandboxed\
        }\
      },\
      {\
        "id": "public",\
        "workspace": "~/.openclaw/workspace-public",\
        "sandbox": {\
          "mode": "all", // Override: public always sandboxed\
          "scope": "agent"\
        },\
        "tools": {\
          "allow": ["read"],\
          "deny": ["exec", "write", "edit", "apply_patch"]\
        }\
      }\
    ]
  }
}
```

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#configuration-precedence)  Configuration Precedence

When both global (`agents.defaults.*`) and agent-specific (`agents.list[].*`) configs exist:

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#sandbox-config)  Sandbox Config

Agent-specific settings override global:

Copy

```
agents.list[].sandbox.mode > agents.defaults.sandbox.mode
agents.list[].sandbox.scope > agents.defaults.sandbox.scope
agents.list[].sandbox.workspaceRoot > agents.defaults.sandbox.workspaceRoot
agents.list[].sandbox.workspaceAccess > agents.defaults.sandbox.workspaceAccess
agents.list[].sandbox.docker.* > agents.defaults.sandbox.docker.*
agents.list[].sandbox.browser.* > agents.defaults.sandbox.browser.*
agents.list[].sandbox.prune.* > agents.defaults.sandbox.prune.*
```

**Notes:**

- `agents.list[].sandbox.{docker,browser,prune}.*` overrides `agents.defaults.sandbox.{docker,browser,prune}.*` for that agent (ignored when sandbox scope resolves to `"shared"`).

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#tool-restrictions)  Tool Restrictions

The filtering order is:

1. **Tool profile** (`tools.profile` or `agents.list[].tools.profile`)
2. **Provider tool profile** (`tools.byProvider[provider].profile` or `agents.list[].tools.byProvider[provider].profile`)
3. **Global tool policy** (`tools.allow` / `tools.deny`)
4. **Provider tool policy** (`tools.byProvider[provider].allow/deny`)
5. **Agent-specific tool policy** (`agents.list[].tools.allow/deny`)
6. **Agent provider policy** (`agents.list[].tools.byProvider[provider].allow/deny`)
7. **Sandbox tool policy** (`tools.sandbox.tools` or `agents.list[].tools.sandbox.tools`)
8. **Subagent tool policy** (`tools.subagents.tools`, if applicable)

Each level can further restrict tools, but cannot grant back denied tools from earlier levels.
If `agents.list[].tools.sandbox.tools` is set, it replaces `tools.sandbox.tools` for that agent.
If `agents.list[].tools.profile` is set, it overrides `tools.profile` for that agent.
Provider tool keys accept either `provider` (e.g. `google-antigravity`) or `provider/model` (e.g. `openai/gpt-5.2`).

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#tool-groups-shorthands)  Tool groups (shorthands)

Tool policies (global, agent, sandbox) support `group:*` entries that expand to multiple concrete tools:

- `group:runtime`: `exec`, `bash`, `process`
- `group:fs`: `read`, `write`, `edit`, `apply_patch`
- `group:sessions`: `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status`
- `group:memory`: `memory_search`, `memory_get`
- `group:ui`: `browser`, `canvas`
- `group:automation`: `cron`, `gateway`
- `group:messaging`: `message`
- `group:nodes`: `nodes`
- `group:openclaw`: all built-in OpenClaw tools (excludes provider plugins)

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#elevated-mode)  Elevated Mode

`tools.elevated` is the global baseline (sender-based allowlist). `agents.list[].tools.elevated` can further restrict elevated for specific agents (both must allow).Mitigation patterns:

- Deny `exec` for untrusted agents (`agents.list[].tools.deny: ["exec"]`)
- Avoid allowlisting senders that route to restricted agents
- Disable elevated globally (`tools.elevated.enabled: false`) if you only want sandboxed execution
- Disable elevated per agent (`agents.list[].tools.elevated.enabled: false`) for sensitive profiles

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#migration-from-single-agent)  Migration from Single Agent

**Before (single agent):**

Copy

```
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "sandbox": {
        "mode": "non-main"
      }
    }
  },
  "tools": {
    "sandbox": {
      "tools": {
        "allow": ["read", "write", "apply_patch", "exec"],
        "deny": []
      }
    }
  }
}
```

**After (multi-agent with different profiles):**

Copy

```
{
  "agents": {
    "list": [\
      {\
        "id": "main",\
        "default": true,\
        "workspace": "~/.openclaw/workspace",\
        "sandbox": { "mode": "off" }\
      }\
    ]
  }
}
```

Legacy `agent.*` configs are migrated by `openclaw doctor`; prefer `agents.defaults` \+ `agents.list` going forward.

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#tool-restriction-examples)  Tool Restriction Examples

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#read-only-agent)  Read-only Agent

Copy

```
{
  "tools": {
    "allow": ["read"],
    "deny": ["exec", "write", "edit", "apply_patch", "process"]
  }
}
```

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#safe-execution-agent-no-file-modifications)  Safe Execution Agent (no file modifications)

Copy

```
{
  "tools": {
    "allow": ["read", "exec", "process"],
    "deny": ["write", "edit", "apply_patch", "browser", "gateway"]
  }
}
```

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#communication-only-agent)  Communication-only Agent

Copy

```
{
  "tools": {
    "allow": ["sessions_list", "sessions_send", "sessions_history", "session_status"],
    "deny": ["exec", "write", "edit", "apply_patch", "read", "browser"]
  }
}
```

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#common-pitfall-%E2%80%9Cnon-main%E2%80%9D)  Common Pitfall: “non-main”

`agents.defaults.sandbox.mode: "non-main"` is based on `session.mainKey` (default `"main"`),
not the agent id. Group/channel sessions always get their own keys, so they
are treated as non-main and will be sandboxed. If you want an agent to never
sandbox, set `agents.list[].sandbox.mode: "off"`.

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#testing)  Testing

After configuring multi-agent sandbox and tools:

1. **Check agent resolution:**






Copy











```
openclaw agents list --bindings
```

2. **Verify sandbox containers:**






Copy











```
docker ps --filter "name=openclaw-sbx-"
```

3. **Test tool restrictions:**   - Send a message requiring restricted tools
   - Verify the agent cannot use denied tools
4. **Monitor logs:**






Copy











```
tail -f "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/logs/gateway.log" | grep -E "routing|sandbox|tools"
```


* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#troubleshooting)  Troubleshooting

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#agent-not-sandboxed-despite-mode-all)  Agent not sandboxed despite `mode: "all"`

- Check if there’s a global `agents.defaults.sandbox.mode` that overrides it
- Agent-specific config takes precedence, so set `agents.list[].sandbox.mode: "all"`

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#tools-still-available-despite-deny-list)  Tools still available despite deny list

- Check tool filtering order: global → agent → sandbox → subagent
- Each level can only further restrict, not grant back
- Verify with logs: `[tools] filtering tools for agent:${agentId}`

### [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#container-not-isolated-per-agent)  Container not isolated per agent

- Set `scope: "agent"` in agent-specific sandbox config
- Default is `"session"` which creates one container per session

* * *

## [​](https://docs.openclaw.ai/multi-agent-sandbox-tools\#see-also)  See Also

- [Multi-Agent Routing](https://docs.openclaw.ai/concepts/multi-agent)
- [Sandbox Configuration](https://docs.openclaw.ai/gateway/configuration#agentsdefaults-sandbox)
- [Session Management](https://docs.openclaw.ai/concepts/session)

[Sub-Agents](https://docs.openclaw.ai/tools/subagents) [Slash Commands](https://docs.openclaw.ai/tools/slash-commands)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.