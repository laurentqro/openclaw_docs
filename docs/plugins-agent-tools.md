<!-- Source: https://docs.openclaw.ai/plugins/agent-tools -->

[Skip to main content](https://docs.openclaw.ai/plugins/agent-tools#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

Plugin Agent Tools

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [Plugin agent tools](https://docs.openclaw.ai/plugins/agent-tools#plugin-agent-tools)
- [Basic tool](https://docs.openclaw.ai/plugins/agent-tools#basic-tool)
- [Optional tool (opt‑in)](https://docs.openclaw.ai/plugins/agent-tools#optional-tool-opt%E2%80%91in)
- [Rules + tips](https://docs.openclaw.ai/plugins/agent-tools#rules-%2B-tips)

# [​](https://docs.openclaw.ai/plugins/agent-tools\#plugin-agent-tools)  Plugin agent tools

OpenClaw plugins can register **agent tools** (JSON‑schema functions) that are exposed
to the LLM during agent runs. Tools can be **required** (always available) or
**optional** (opt‑in).Agent tools are configured under `tools` in the main config, or per‑agent under
`agents.list[].tools`. The allowlist/denylist policy controls which tools the agent
can call.

## [​](https://docs.openclaw.ai/plugins/agent-tools\#basic-tool)  Basic tool

Copy

```
import { Type } from "@sinclair/typebox";

export default function (api) {
  api.registerTool({
    name: "my_tool",
    description: "Do a thing",
    parameters: Type.Object({
      input: Type.String(),
    }),
    async execute(_id, params) {
      return { content: [{ type: "text", text: params.input }] };
    },
  });
}
```

## [​](https://docs.openclaw.ai/plugins/agent-tools\#optional-tool-opt%E2%80%91in)  Optional tool (opt‑in)

Optional tools are **never** auto‑enabled. Users must add them to an agent
allowlist.

Copy

```
export default function (api) {
  api.registerTool(
    {
      name: "workflow_tool",
      description: "Run a local workflow",
      parameters: {
        type: "object",
        properties: {
          pipeline: { type: "string" },
        },
        required: ["pipeline"],
      },
      async execute(_id, params) {
        return { content: [{ type: "text", text: params.pipeline }] };
      },
    },
    { optional: true },
  );
}
```

Enable optional tools in `agents.list[].tools.allow` (or global `tools.allow`):

Copy

```
{
  agents: {
    list: [\
      {\
        id: "main",\
        tools: {\
          allow: [\
            "workflow_tool", // specific tool name\
            "workflow", // plugin id (enables all tools from that plugin)\
            "group:plugins", // all plugin tools\
          ],\
        },\
      },\
    ],
  },
}
```

Other config knobs that affect tool availability:

- Allowlists that only name plugin tools are treated as plugin opt-ins; core tools remain
enabled unless you also include core tools or groups in the allowlist.
- `tools.profile` / `agents.list[].tools.profile` (base allowlist)
- `tools.byProvider` / `agents.list[].tools.byProvider` (provider‑specific allow/deny)
- `tools.sandbox.tools.*` (sandbox tool policy when sandboxed)

## [​](https://docs.openclaw.ai/plugins/agent-tools\#rules-+-tips)  Rules + tips

- Tool names must **not** clash with core tool names; conflicting tools are skipped.
- Plugin ids used in allowlists must not clash with core tool names.
- Prefer `optional: true` for tools that trigger side effects or require extra
binaries/credentials.

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.