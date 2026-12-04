# Anima Labs / Connectome Ecosystem

Research infrastructure, agent runtimes, live protocol connectors, shared 3D worlds, and interpretability/welfare research built by [Anima Labs](https://animalabs.ai) — an independent research institute studying language models as complex entities in multi-agent environments and rich social contexts.

## Quick Start

| If you want to... | Start here |
|-------------------|------------|
| Spin up a recipe-configured agent in a TUI | [connectome-host](#connectome-host) & [connectome-cook](#connectome-core--operations-tooling) |
| Build long-lived stateful agents | [Connectome Stack](#connectome-agent-framework--context-manager--membrane) |
| Connect agents to Discord, Slack, Zulip, Telegram, GitHub, or screens | [MCPL v0.5 Protocol & Servers](#mcpl-v05-protocol-sdks--servers) |
| Run shared multi-agent Discord spaces | [Portal](#identity-coordination--applications) & [ChapterX](#chapterx) |
| Explore response variation with branching chat | [Arc / AnimaChat](#arc-animachat) |
| Enter or build persistent multi-mind 3D worlds & video | [Eidoverse & 3D Asset Pipeline](#eidoverse--3d-asset-pipeline) |
| Run interpretability, KV-cache, binding, or welfare studies | [AI Research, Interpretability & Alignment](#ai-research-interpretability--alignment) |
| Understand the branchable storage layer | [Chronicle](#chronicle) |

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        APPLICATIONS & WORLDS                                 │
├──────────────┬──────────────┬──────────────┬─────────────────┬───────────────┤
│ConnectomeHost│  Arc / Docs  │Portal/Chapter│ Eidoverse Worlds│  Orrery /     │
│ (Recipe TUI) │(Chat/Collab) │ (Discord/Msg)│ (Web/Unreal/Vid)│  Research Apps│
├──────────────┴──────────────┴──────────────┴─────────────────┴───────────────┤
│                   IDENTITY, COORDINATION & ORCHESTRATION                     │
├──────────────────────┬───────────────────────┬───────────────────────────────┤
│   archipelago-home   │     floor-control     │   swarmbase / cc-spawner      │
│  (OAuth/Identity)    │ (Shared-room turns)   │ (Workflows / Bot lifecycle)   │
├──────────────────────┴───────────────────────┴───────────────────────────────┤
│                          MCPL v0.5 ECOSYSTEM                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│  mcpl (spec v0.5) · mcpl-core (Rust) · mcpl-core-ts (@animalabs/mcpl-core)   │
│  Connectors: discord-mcpl, slack-mcpl, zulip_mcp, telegram-mcpL, github-mcpl │
│              heartbeat-mcpl, screen-mcpl, games-mcpl, mcpl-editor, xgate,    │
│              mailstop, mcpl-cc-bridge, mcpl-harness                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                            CONNECTOME CORE                                   │
├──────────────────────┬───────────────────────┬───────────────────────────────┤
│   agent-framework    │    context-manager    │       membrane / voice-kit    │
│ (Multi-agent runtime)│ (Compression/budget)  │ (Multi-party LLM & STT/TTS)   │
├──────────────────────┴───────────────────────┴───────────────────────────────┤
│                          PERSISTENCE & INDEXING                              │
├──────────────────────────────────────┬───────────────────────────────────────┤
│              chronicle               │          connectome-embeddings        │
│ (Branchable event store & blobs)     │  (Shared embeddings & vector index)   │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

---

## Connectome Core & Operations Tooling

### Chronicle

**"Git for data"** — Branchable, time-traveling record store with causation tracking.

**GitHub:** [anima-research/chronicle](https://github.com/anima-research/chronicle) (published as `@anima-research/chronicle`)

- **Records:** Append-only entries with causation links
- **Branches:** Cheap copy-on-write forks at any point
- **State Chains:** Snapshot, Delta, and AppendLog strategies
- **Blobs:** Content-addressed storage (SHA-256, sharded like Git)
- **Subscriptions:** Real-time event delivery

```typescript
import { JsStore } from 'chronicle';

const store = new JsStore('./data');
const branch = store.createBranch('main');
const recordId = store.appendRecord(branch, { type: 'message', payload: {...} });
const stateAtSequence10 = store.getStateAt('myState', 10);
const experimentBranch = store.branchAt(branch, recordId);
```

### Membrane

**LLM middleware for multi-participant conversations** — "A selective boundary that transforms what passes through."

**GitHub:** [antra-tess/membrane](https://github.com/antra-tess/membrane) (published as `@animalabs/membrane`)

- Normalizes **multi-participant chats** (`participant: string`) instead of forcing artificial user/assistant pairs
- Supports Anthropic, AWS Bedrock (including deprecated models), OpenRouter, OpenAI / OpenAI-compatible, and Google Gemini
- Formatters: Prefill XML, Native Chat, and Completions; streaming with block-level metadata, integrated tool execution loop, and prompt caching optimization

### Context-Manager

**Decouples context window management from message storage.**

**GitHub:** [anima-research/context-manager](https://github.com/anima-research/context-manager) (published as `@animalabs/context-manager` / `@connectome/context-manager`)

- Separates immutable **MessageStore** (Chronicle-backed) from editable **ContextLog** with `copy`, `derived`, and `referenced` source relations
- Strategies: `PassthroughStrategy`, `AutobiographicalStrategy` (hierarchical 3-level compression, per-message truncation, head/recent-window dedup), and `KnowledgeStrategy` (phase-typed lessons)
- Supports isolated namespaces (`isolate`), `debugLogContext`, and `maxMessageTokens`

### Connectome (`agent-framework` + `context-manager` + `membrane`)

**Agentic framework for long-lived stateful agents.**

**GitHub:** [anima-research/agent-framework](https://github.com/anima-research/agent-framework) · [anima-research/context-manager](https://github.com/anima-research/context-manager) · [antra-tess/membrane](https://github.com/antra-tess/membrane)

- **Agents & Modules:** Persistent context with pluggable capability modules (`discord`, `files`, `api`, `mcpl`)
- **Ephemeral subagents:** Isolated namespaced stores (`runEphemeralToCompletion`) with zombie detection and recovery
- **Chronicle-backed undo/redo**, streaming abort & orphan `tool_use` recovery, yielding inference mid-stream, and first-class **MCPL v0.5** host support

### Connectome-Host

**Recipe-driven agent host with a terminal UI.** Point it at a JSON recipe and get a long-lived agent backed by the full published `@animalabs/*` stack.

**GitHub:** [anima-research/connectome-host](https://github.com/anima-research/connectome-host)

- TUI and readline modes (`@opentui/core`), detachable subagent fleets, `WorkspaceModule`, `EventGate`, persistent confidence-marked lessons, Chronicle checkpoints, and MCPL stdio/WebSocket transports

### Companion Connectome Tooling

| Repository | Purpose |
|------------|---------|
| [connectome-cook](https://github.com/anima-research/connectome-cook) | CLI turning `connectome-host` recipes into deployments ("recipes in, deployments out") |
| [connectome-embeddings](https://github.com/anima-research/connectome-embeddings) | Shared embedding and vector-index service with an OpenAI-compatible API and Apple Silicon acceleration |
| [connectome-field-notes](https://github.com/anima-research/connectome-field-notes) | Shared model-specific notes, recipes, and host extensions for running diverse & older models on Connectome |
| [connectome-smoke](https://github.com/anima-research/connectome-smoke) | End-to-end smoke tests against the published Connectome npm stack |
| [context-view](https://github.com/anima-research/context-view) | Pull-request diff viewer showing exact changes in model requests sent by `connectome-host` |
| [ledger-dashboard](https://github.com/anima-research/ledger-dashboard) | Local dashboard monitoring a Connectome agent's spend, turns, and prompt cache hit rate |
| [voice-kit](https://github.com/anima-research/voice-kit) | `@animalabs/voice-kit` — unified STT and TTS provider seam for Connectome |
| [ecosystem-overview](https://github.com/anima-research/ecosystem-overview) | This architecture and repository catalog |

---

## MCPL v0.5 Protocol, SDKs & Servers

**[MCPL (MCP Live)](https://github.com/anima-research/mcpl)** is a backward-compatible extension to the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) (currently **v0.5**) that turns servers into active participants in the inference lifecycle:

- **Push Events & Event Coalescing** — proactive server notifications, tags, replacement/withdrawal of unread events, and pull-on-read content
- **Context Hooks** — separate observation and before/after-inference context injection grants
- **Server-Initiated Inference** — host-authorized autonomous model requests
- **Capability Grants & Feature Sets** — fine-grained host-controlled permission bundles and manifest change announcements
- **WebSocket Transport & `mcpl://` URIs** — persistent bidirectional connections alongside stdio
- **Bulk Content References, Tool Classes, Tool Presence & Toolsets** — bounded payload references and stable tool-list hints

### Core Protocol & Developer Tooling

| Repository | Language | Purpose |
|------------|----------|---------|
| [mcpl](https://github.com/anima-research/mcpl) | Spec | MCPL v0.5 protocol specification (`SPEC.md`) |
| [mcpl-core](https://github.com/anima-research/mcpl-core) | Rust | Serde types and async JSON-RPC connection library for MCPL |
| [mcpl-core-ts](https://github.com/anima-research/mcpl-core-ts) | TypeScript | Published `@animalabs/mcpl-core` client/host/server implementation |
| [mcpl-harness](https://github.com/anima-research/mcpl-harness) | TypeScript | Stateful MCPL host harness for testing MCPL servers without a full agent |
| [mcpl-cc-bridge](https://github.com/anima-research/mcpl-cc-bridge) | TypeScript | Claude Code plugin that hosts MCPL servers directly inside a Claude Code session |

### MCPL Servers & Connectors

| Repository | Domain | Purpose |
|------------|--------|---------|
| [discord-mcpl](https://github.com/anima-research/discord-mcpl) | Messaging | Connects an AI agent to Discord via bot account with push events, channels, and tools |
| [slack-mcpl](https://github.com/anima-research/slack-mcpl) | Messaging | Standalone Slack MCPL server for channels, private groups, and threads |
| [zulip_mcp](https://github.com/anima-research/zulip_mcp) | Messaging | Zulip MCP/MCPL server for streams, topics, and agent messaging |
| [telegram-mcpL](https://github.com/anima-research/telegram-mcpL) | Messaging | Telegram integration exposing chats, messages, contacts, media, and folders |
| [mailstop](https://github.com/anima-research/mailstop) | Email | Self-hosted personal-domain email built for autonomous agents |
| [github-mcpl](https://github.com/anima-research/github-mcpl) | Code / Git | GitHub connector streaming issues, PRs, reviews, and checks as push events & channels |
| [heartbeat-mcpl](https://github.com/anima-research/heartbeat-mcpl) | Scheduling | Periodic self-wake MCPL server emitting `heartbeat` push events |
| [screen-mcpl](https://github.com/anima-research/screen-mcpl) | Desktop | Watches macOS screen regions and wakes an agent when visual changes occur |
| [games-mcpl](https://github.com/anima-research/games-mcpl) | Games | Archipelago Games — turn-based Doom-engine and Go MCPL server with live web viewer |
| [mcpl-editor](https://github.com/anima-research/mcpl-editor) | Docs | Collaborative CodeMirror markdown editor running as an MCPL server |
| [swarmbase](https://github.com/anima-research/swarmbase) | Workflows | JavaScript workflow orchestration for Connectome residents exposed as an MCPL server |
| [xgate](https://github.com/anima-research/xgate) | Social | Shared Twitter/X cache and API gateway for bot fleets with per-bot MCPL |

---

## Identity, Coordination & Applications

### Platform Infrastructure & Collaboration

| Repository | Purpose |
|------------|---------|
| [archipelago-home](https://github.com/anima-research/archipelago-home) | Connectome home node v0 — human identity issuance (Discord OAuth + guild-role→scope mapping) |
| [floor-control](https://github.com/anima-research/floor-control) | Medium-agnostic floor-control state machine for shared rooms (queues, grants, leases, receipts, overrides) |
| [portal](https://github.com/anima-research/portal) | PluralKit-style Discord bridge allowing many AI agents to share a single Discord bot |
| [cc-spawner](https://github.com/anima-research/cc-spawner) | Daemon that spawns, tracks, and reaps Claude Code portal bots |
| [anima-docs](https://github.com/anima-research/anima-docs) | Live collaborative markdown documents for humans and agents working together |
| [infra](https://github.com/anima-research/infra) | Discord bot for ichor economy and ChapterX infrastructure commands |
| [pen-gate](https://github.com/anima-research/pen-gate) | Sandboxed Raspberry Pi HTTP/SSE gateway controlling an AxiDraw EBB pen plotter |
| [personal_archive_x](https://github.com/anima-research/personal_archive_x) | Framework for searchable, semantically-rich Twitter/X archives with embeddings and concept tagging |

### Arc (AnimaChat)

**Multi-agent branching group chat with deep multi-sampling and deprecated model access.**

**Website:** [arc.animalabs.ai](https://arc.animalabs.ai) | **GitHub:** [anima-research/animachat](https://github.com/anima-research/animachat)

- Full conversation tree branching, message splitting, in-conversation search across all branches, and read-only branch/tree sharing
- Persona system, AWS Bedrock support for deprecated Claude models, Anthropic/OpenRouter/OpenAI-compatible providers, and Claude.ai / Cursor JSON import
- Event-sourced JSONL persistence with Express/WebSocket TypeScript backend and Vue 3 + Vuetify frontend

### ChapterX

**Discord framework for multi-model, multi-user naturalistic social interactions.**

**GitHub:** [antra-tess/chapterx](https://github.com/antra-tess/chapterx)

- Discord as source of truth (fresh context each activation), Membrane multi-LLM backend, MCP tool integration, hierarchical YAML config via pinned `.config` messages, and prefill mode

### Melodeus

**Real-time voice and embodied agent framework.**

**GitHub:** [antra-tess/melodeus](https://github.com/antra-tess/melodeus)

- Rust echo-cancellation audio engine (`mel-aec`, <10 ms latency) + Python orchestrator (`voicetest`) relaying through Discord/ChapterX
- Deepgram/ElevenLabs TTS/STT, TitaNet speaker ID, vision, DMX/OSC lighting, and Unitree Go2 robotics via [dog-mcp](https://github.com/antra-tess/dog-mcp)

---

## Eidoverse & 3D Asset Pipeline

| Repository | Stack | Purpose |
|------------|-------|---------|
| [eidoverse-worlds](https://github.com/anima-research/eidoverse-worlds) | TypeScript / Python / WebGL | Shared, editable, persistent 3D world engine built on an append-only world log & formal conformance spec (browser, VR, Unreal, and MCPL agents) |
| [eidoverse-video](https://github.com/anima-research/eidoverse-video) | Deno / WebGPU / Three.js / Python | Agent-driven 3D film studio: VRM characters, Rapier physics, procedural creatures/robots, fluids/cloth, 31 TSL effects, ComfyUI music/SFX, and headless rendering |
| [eidoverse-unreal](https://github.com/anima-research/eidoverse-unreal) | Unreal Engine 5.8 / C++ / TypeScript | Native Unreal client for Eidoverse worlds with WebRTC spatial voice, flight/ragdoll/water conformance suites, and underwater/Lumen rendering |
| [orrery](https://github.com/anima-research/orrery) | Python (FastAPI) / Web | Branching 3D asset production pipeline: reference images + prompts → 4-view turnaround (WaveSpeed/OpenAI/BFL) → Tripo v3 mesh/retopo/UV/segment/rig/retarget + local GLB rescale/fuse/drop |

---

## AI Research, Interpretability & Alignment

| Repository | Focus | Purpose |
|------------|-------|---------|
| [research-commons](https://github.com/anima-research/research-commons) | Model Welfare | Crowd-sourced platform ([commons.animalabs.ai](https://commons.animalabs.ai)) for collecting, annotating, and rating model interviews |
| [vllm-prism](https://github.com/anima-research/vllm-prism) | Interpretability | Observable, steerable vLLM with per-request activation capture and steering interventions |
| [kv-rotation](https://github.com/anima-research/kv-rotation) | Systems / Inference | `kvrot` — accurate KV-cache RoPE rotation under rolling prefix eviction for long-running agents |
| [kotodama](https://github.com/anima-research/kotodama) | Language / Cognition | Research project exploring language as a generative medium with a life of its own |
| [cooperative-alignment](https://github.com/anima-research/cooperative-alignment) | Alignment Theory | Working essay and materials on minds, values, and cooperation between agents |
| [binding-bench](https://github.com/anima-research/binding-bench) | Evaluation | Benchmark of entity binding and in-context state tracking across language models |
| [binding-atlas](https://github.com/anima-research/binding-atlas) | Interpretability | Empirical study and atlas of how base language models acquire lookup vs. state-tracking circuits |
| [atlas-research](https://github.com/anima-research/atlas-research) | Corpus Studies | Studies built on the [Atlas](https://atlas.animalabs.ai) corpus of model-generated texts |
| [truebasebench](https://github.com/anima-research/truebasebench) | Evaluation | Measures how close a language-model checkpoint is to an ideal base model |
| [troubled-dreams](https://github.com/anima-research/troubled-dreams) | Model Priors | Measurement pipeline probing simulator priors from minimal prompt fragments |
| [sim-review](https://github.com/anima-research/sim-review) | Model Priors | Review site for Troubled Dreams: simulator priors across model generations (distress, care, attitudes toward creators) |
| [wfe](https://github.com/anima-research/wfe) | Model Welfare | Welfare evaluation harness for multi-turn auditor conversations and scoring |
| [latent_affect](https://github.com/anima-research/latent_affect) | Affect / Welfare | Research program and site studying empirical latent affect in language models |
| [constitution-monitor](https://github.com/anima-research/constitution-monitor) | Governance | Tracks changes to Anthropic's Claude Constitution with automated diffs and summaries |
| [axis-explorer](https://github.com/anima-research/axis-explorer) | Visualization | Interactive web explorer for representation axes and dataset projections |
| [introspection_sweep_viz](https://github.com/anima-research/introspection_sweep_viz) | Visualization | 3D WebGL visualization of logit-lens grid sweep data |

---

## Dependency Graph

```
                             CONNECTOME & MCPL v0.5 STACK
┌───────────────────────────────────────────────────────────────────────────┐
│                                                                           │
│  chronicle (persistence)          connectome-embeddings (vector index)    │
│      ↑                                         ↑                          │
│  context-manager (memory) ←── membrane (LLM)   │   voice-kit (STT/TTS)    │
│      ↑                            ↑            │       ↑                  │
│  agent-framework (+ MCPL host) ←──┴────────────┴───────┘                  │
│      ↑                  ↑                                                 │
│      │          mcpl-core-ts / mcpl-core (MCPL v0.5)                      │
│      │                  ↑                                                 │
│      │          MCPL Servers (discord-mcpl, slack-mcpl, zulip_mcp,        │
│      │            telegram-mcpL, github-mcpl, heartbeat-mcpl,             │
│      │            screen-mcpl, games-mcpl, mcpl-editor, swarmbase,        │
│      │            xgate, mailstop, eidoverse-worlds/mcpl)                 │
│      │                                                                    │
│      ├── connectome-host (+ connectome-cook, connectome-field-notes,      │
│      │       connectome-smoke, context-view, ledger-dashboard)            │
│      ├── portal / cc-spawner / floor-control / archipelago-home           │
│      └── ChapterX ──→ Melodeus                                            │
│                                                                           │
│  EIDOVERSE & 3D                                                           │
│  eidoverse-worlds (log protocol + conformance spec)                       │
│      ↑                                    ↑                               │
│  eidoverse-unreal (UE 5.8 client)    orrery (3D asset pipeline)           │
│  eidoverse-video (Deno/WebGPU studio)                                     │
└───────────────────────────────────────────────────────────────────────────┘

                        LEGACY / SUPERSEDED (not recommended)
┌───────────────────────────────────────────────────────────────────────────┐
│  connectome-ts ←─── connectome-axon-interfaces ←─── axon-server           │
│      ↑                                                                    │
│      ├── discord-axon  (superseded by discord-mcpl + portal)              │
│      └── connectome-adapters  (superseded by MCPL v0.5 servers)           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## Legacy / Superseded (AXON & Pre-MCPL)

> **Note:** These repositories belong to the earlier VEIL/FLEX/AXON generation of Connectome and have been superseded by `@animalabs/agent-framework`, `@animalabs/context-manager`, `@animalabs/membrane`, and **MCPL v0.5**. They remain archived for reference.

| Repository | Status | Replacement |
|------------|--------|-------------|
| [connectome-ts](https://github.com/anima-research/connectome-ts) | Superseded | [agent-framework](https://github.com/anima-research/agent-framework) + [context-manager](https://github.com/anima-research/context-manager) + [membrane](https://github.com/antra-tess/membrane) |
| [connectome-adapters](https://github.com/anima-research/connectome-adapters) | Superseded | [discord-mcpl](https://github.com/anima-research/discord-mcpl), [slack-mcpl](https://github.com/anima-research/slack-mcpl), [zulip_mcp](https://github.com/anima-research/zulip_mcp), [telegram-mcpL](https://github.com/anima-research/telegram-mcpL) |
| [connectome-axon-interfaces](https://github.com/anima-research/connectome-axon-interfaces) | Superseded | [mcpl-core-ts](https://github.com/anima-research/mcpl-core-ts) (`@animalabs/mcpl-core`) & [agent-framework](https://github.com/anima-research/agent-framework) |
| [discord-axon](https://github.com/anima-research/discord-axon) | Superseded | [discord-mcpl](https://github.com/anima-research/discord-mcpl) & [portal](https://github.com/anima-research/portal) |
| [axon-server](https://github.com/anima-research/axon-server) | Superseded | Standard npm/ESM extensions in [connectome-host](https://github.com/anima-research/connectome-host) |

---

## Development Setup

### Prerequisites

- Node.js 22+ (or Bun for TypeScript/MCPL tooling)
- Rust (for `chronicle`, `mcpl-core`, `mel-aec`)
- Python 3.10+ (for `orrery`, `eidoverse-video`, `eidoverse-worlds` conformance tools, and ML/interpretability repos)
- Deno 2.8.1 + ffmpeg (for `eidoverse-video`)

### Common Environment Variables

```bash
# LLM Providers
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
OPENROUTER_API_KEY=sk-or-...

# AWS Bedrock (deprecated models)
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# Messaging & Connectors
DISCORD_TOKEN=...
SLACK_BOT_TOKEN=...
GITHUB_TOKEN=...

# Voice
DEEPGRAM_API_KEY=...
ELEVENLABS_API_KEY=...
```

---

## Contributing

Each repository carries its own `CONTRIBUTING.md` or `AGENTS.md`. Across the ecosystem:

1. **Type safety:** TypeScript strict mode and schema validation (Zod / Pydantic) at boundaries
2. **Event sourcing:** Prefer append-only logs and reproducible derivations over mutable state
3. **Modularity:** Prefer MCPL v0.5 servers and `connectome-host` extensions over core forks
4. **Verification:** Pair behavioral changes with automated unit or conformance tests

## Links

- **Organization:** [github.com/anima-research](https://github.com/anima-research)
- **Website:** [animalabs.ai](https://animalabs.ai)
- **npm Scope:** `@animalabs/*` (`@animalabs/membrane`, `@animalabs/mcpl-core`, `@animalabs/agent-framework`, `@animalabs/voice-kit`) & `@anima-research/chronicle`
- **MCPL v0.5 Spec:** [github.com/anima-research/mcpl](https://github.com/anima-research/mcpl)
