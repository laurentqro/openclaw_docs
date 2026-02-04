# OpenClaw Architecture Diagram

This document provides visual architecture diagrams for OpenClaw, an AI agent gateway that bridges multiple messaging platforms to coding agents.

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph Channels["Messaging Channels"]
        WA[WhatsApp<br/>Baileys]
        TG[Telegram<br/>grammY]
        DC[Discord<br/>discord.js]
        IM[iMessage<br/>imsg CLI]
        MM[Mattermost<br/>Plugin]
    end

    subgraph Gateway["Gateway Process (port 18789)"]
        direction TB
        WS[WebSocket Server<br/>ws://127.0.0.1:18789]
        Router[Message Router<br/>& Bindings]
        Queue[Lane-Aware<br/>FIFO Queue]
        Scheduler[Cron<br/>Scheduler]
    end

    subgraph Agents["Agent Runtime Layer"]
        direction TB
        A1[Agent 1<br/>Workspace + Sessions]
        A2[Agent 2<br/>Workspace + Sessions]
        AN[Agent N<br/>Workspace + Sessions]
    end

    subgraph Tools["Tool System"]
        direction LR
        Core[Core Tools<br/>exec, read, write, edit]
        Web[Web Tools<br/>browser, web_search, web_fetch]
        Msg[Messaging Tools<br/>message, cron, sessions_*]
        Canvas[Canvas<br/>UI Surface]
    end

    subgraph Providers["LLM Providers"]
        Anthropic[Anthropic<br/>Claude]
        OpenAI[OpenAI<br/>GPT]
        Google[Google<br/>Gemini]
        Other[Other<br/>Qwen, SiliconFlow, etc.]
    end

    subgraph Storage["Storage Layer"]
        Config[openclaw.json<br/>Configuration]
        Sessions[JSONL Sessions<br/>~/.openclaw/agents/*/sessions]
        Cron[Cron Jobs<br/>~/.openclaw/cron]
        Creds[Credentials<br/>~/.openclaw/credentials]
    end

    subgraph Clients["Client Interfaces"]
        CLI[CLI<br/>openclaw]
        CtrlUI[Control UI<br/>Browser Dashboard]
        MacOS[macOS App<br/>Menu Bar]
        iOS[iOS Node<br/>Canvas Surface]
        Android[Android Node<br/>Canvas + Chat + Camera]
    end

    %% Channel connections
    WA --> Gateway
    TG --> Gateway
    DC --> Gateway
    IM --> Gateway
    MM --> Gateway

    %% Gateway to Agents
    WS --> Router
    Router --> Queue
    Queue --> Agents
    Scheduler --> Queue

    %% Agents to Tools and Providers
    Agents --> Tools
    Agents --> Providers

    %% Storage connections
    Gateway --> Storage
    Agents --> Storage

    %% Client connections
    Clients --> WS
```

## Message Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant Channel as Channel<br/>(WhatsApp/Telegram/etc.)
    participant Gateway
    participant Router as Message Router
    participant Queue as Lane Queue
    participant Agent as Agent Runtime
    participant LLM as LLM Provider
    participant Tools
    participant Session as Session Store

    User->>Channel: Send message
    Channel->>Gateway: Receive event
    Gateway->>Router: Normalize message
    Router->>Router: Evaluate bindings<br/>(peer → agentId)
    Router->>Queue: Enqueue by session key
    Queue->>Agent: Dequeue (FIFO)

    Agent->>Session: Load history (JSONL)
    Agent->>Agent: Build system prompt<br/>(AGENTS.md, SOUL.md, etc.)
    Agent->>LLM: API call with prompt
    LLM->>Agent: Response + tool calls

    loop Tool Execution
        Agent->>Tools: Execute tool
        Tools->>Agent: Tool result
        Agent->>LLM: Continue with results
        LLM->>Agent: Next response
    end

    Agent->>Session: Persist (JSONL append)
    Agent->>Gateway: Format response
    Gateway->>Channel: Send message
    Channel->>User: Receive response
```

## Component Architecture

```mermaid
flowchart LR
    subgraph Gateway["Gateway (Single Process)"]
        direction TB

        subgraph Network["Network Layer"]
            WSServer[WebSocket Server<br/>:18789]
            CanvasHTTP[Canvas HTTP<br/>:18793]
        end

        subgraph Channels["Channel Connections"]
            WhatsApp[WhatsApp<br/>Baileys Socket]
            Telegram[Telegram<br/>Bot API]
            Discord[Discord<br/>Gateway]
            iMessage[iMessage<br/>imsg CLI]
        end

        subgraph Core["Core Services"]
            MsgHandler[Message Handler]
            Bindings[Binding Resolver]
            QueueMgr[Queue Manager]
            CronSvc[Cron Service]
            ConfigMgr[Config Manager]
        end
    end

    subgraph AgentSystem["Agent System"]
        direction TB

        subgraph Runtime["Agent Runtime"]
            Bootstrap[Bootstrap Injector<br/>AGENTS.md, SOUL.md]
            ToolExec[Tool Executor]
            SandboxMgr[Sandbox Manager]
        end

        subgraph Workspace["Agent Workspace"]
            AGENTS[AGENTS.md]
            SOUL[SOUL.md]
            TOOLS[TOOLS.md]
            IDENTITY[IDENTITY.md]
            Skills[Skills Directory]
        end
    end

    Network --> Core
    Channels --> MsgHandler
    MsgHandler --> Bindings
    Bindings --> QueueMgr
    QueueMgr --> AgentSystem
    CronSvc --> QueueMgr

    Bootstrap --> Workspace
    ToolExec --> SandboxMgr
```

## Multi-Agent Routing

```mermaid
flowchart TB
    subgraph Input["Incoming Message"]
        Msg[Message with metadata:<br/>channel, accountId, peerId, guildId]
    end

    subgraph Bindings["Binding Resolution (Most Specific Wins)"]
        direction TB
        B1[1. Peer Match<br/>exact DM/group/channel ID]
        B2[2. Guild/Team ID<br/>server-level match]
        B3[3. Account ID<br/>bot account match]
        B4[4. Channel Match<br/>channel-wide match]
        B5[5. Default Agent<br/>fallback]

        B1 --> B2 --> B3 --> B4 --> B5
    end

    subgraph Agents["Isolated Agent Contexts"]
        Agent1[Agent: assistant<br/>Workspace: ~/.openclaw/workspace-assistant<br/>Sessions: ~/.openclaw/agents/assistant/sessions]
        Agent2[Agent: coder<br/>Workspace: ~/.openclaw/workspace-coder<br/>Sessions: ~/.openclaw/agents/coder/sessions]
        Agent3[Agent: support<br/>Workspace: ~/.openclaw/workspace-support<br/>Sessions: ~/.openclaw/agents/support/sessions]
    end

    Input --> Bindings
    Bindings --> Agents
```

## Tool System Architecture

```mermaid
flowchart TB
    subgraph Profiles["Tool Profiles"]
        Minimal[minimal<br/>read, write, edit]
        Coding[coding<br/>+ exec, process, apply_patch]
        Messaging[messaging<br/>+ message, cron]
        Full[full<br/>All tools enabled]
    end

    subgraph CoreTools["Core Tools"]
        exec[exec<br/>Shell execution]
        process[process<br/>Process management]
        read[read<br/>File reading]
        write[write<br/>File writing]
        edit[edit<br/>File editing]
        apply_patch[apply_patch<br/>Patch application]
    end

    subgraph WebTools["Web Tools"]
        web_search[web_search<br/>Brave Search API]
        web_fetch[web_fetch<br/>HTTP fetching]
        browser[browser<br/>Puppeteer automation]
    end

    subgraph MsgTools["Messaging Tools"]
        message[message<br/>Send messages]
        cron[cron<br/>Job scheduling]
        gateway[gateway<br/>Gateway control]
        sessions[sessions_*<br/>Session management]
    end

    subgraph UITools["UI Tools"]
        canvas[canvas<br/>Canvas surface]
        nodes[nodes<br/>Node management]
        image[image<br/>Image handling]
    end

    subgraph Plugins["Plugin Tools"]
        voice[voice_call<br/>VoIP integration]
        custom[custom_*<br/>User plugins]
    end

    subgraph Policy["Tool Policy Layer"]
        Allow[Allow List]
        Deny[Deny List]
        Sandbox[Sandbox Config]
    end

    Profiles --> Policy
    Policy --> CoreTools
    Policy --> WebTools
    Policy --> MsgTools
    Policy --> UITools
    Policy --> Plugins
```

## Session & Storage Architecture

```mermaid
flowchart TB
    subgraph SessionTypes["Session Types"]
        MainSession[Main Session<br/>agent:agentId:main<br/>DM chats collapse here]
        GroupSession[Group Session<br/>agent:agentId:group-jid<br/>Isolated per group]
        CronSession[Cron Session<br/>cron:jobId<br/>Dedicated per job]
    end

    subgraph Storage["Storage Structure (~/.openclaw/)"]
        direction TB

        subgraph Config["Configuration"]
            OpClawJson[openclaw.json<br/>Main config file]
        end

        subgraph AgentDirs["agents/<agentId>/"]
            SessionDir[sessions/<br/>JSONL files]
            StateDir[state/<br/>Auth profiles, model registry]
        end

        subgraph WorkspaceDirs["workspace-<agentId>/"]
            AgentsMD[AGENTS.md]
            SoulMD[SOUL.md]
            ToolsMD[TOOLS.md]
            SkillsDir[skills/]
        end

        subgraph CronDir["cron/"]
            JobsJson[jobs.json]
            RunsDir[runs/<br/>jobId.jsonl]
        end

        subgraph CredsDir["credentials/"]
            WAAuth[whatsapp/]
            TGAuth[telegram/]
            DCAuth[discord/]
        end
    end

    SessionTypes --> SessionDir
    Config --> OpClawJson
```

## Network & Deployment Model

```mermaid
flowchart TB
    subgraph LocalHost["Local Host"]
        Gateway[Gateway Process<br/>ws://127.0.0.1:18789<br/>http://127.0.0.1:18793]
        ControlUI[Control UI<br/>Browser Dashboard]
        CLI[openclaw CLI]
        MacApp[macOS App<br/>Menu Bar]
    end

    subgraph RemoteAccess["Remote Access Options"]
        SSH[SSH Tunnel<br/>Port forwarding]
        Tailscale[Tailscale VPN<br/>--bind tailnet]
        LAN[LAN Access<br/>Local network]
    end

    subgraph MobileNodes["Mobile Nodes"]
        iOS[iOS Node<br/>Canvas Surface]
        Android[Android Node<br/>Canvas + Chat + Camera]
    end

    subgraph CloudChannels["Cloud Channel APIs"]
        WAAPI[WhatsApp Web<br/>Baileys Protocol]
        TGAPI[Telegram Bot API<br/>HTTPS]
        DCAPI[Discord Gateway<br/>WebSocket]
        MMAPI[Mattermost API<br/>WebSocket]
    end

    LocalHost <--> RemoteAccess
    RemoteAccess <--> MobileNodes
    Gateway <--> CloudChannels

    ControlUI --> Gateway
    CLI --> Gateway
    MacApp --> Gateway
```

## Data Flow Summary

```
User Message Journey:
====================

1. CAPTURE     User sends message via WhatsApp/Telegram/Discord/iMessage
                              │
2. RECEIVE     Channel adapter receives and normalizes message
                              │
3. ROUTE       Bindings evaluated → most specific match selects agent
                              │
4. QUEUE       Message enqueued by session key (lane-based FIFO)
                              │
5. LOAD        Session history loaded from JSONL
                              │
6. BOOTSTRAP   System prompt assembled (AGENTS.md, SOUL.md, tools, etc.)
                              │
7. CALL        LLM provider API invoked with full context
                              │
8. EXECUTE     Tools called as needed (browser, exec, web_search, etc.)
                              │
9. PERSIST     Response + tool results appended to session JSONL
                              │
10. DELIVER    Formatted response sent back through channel
                              │
11. RECEIVE    User receives agent response on their device
```

## Key Architectural Principles

| Principle | Description |
|-----------|-------------|
| **Single Gateway** | One long-running process owns all channel connections |
| **Loopback-First** | Default binding to 127.0.0.1 for security |
| **Agent Isolation** | Each agent has separate workspace, sessions, and state |
| **Lane Serialization** | FIFO queue prevents concurrent session conflicts |
| **Workspace-Centric** | Agent workspace is the default context for all tools |
| **Configuration as Code** | Single JSON5 file defines all runtime behavior |
| **Plugin Extensibility** | Channels and tools can be extended via plugins |
