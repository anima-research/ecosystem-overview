# Connectome Ecosystem

Infrastructure for long-lived AI agents with persistent identity, memory, and embodiment.

## Quick Start

| If you want to... | Start here |
|-------------------|------------|
| Run a Discord bot with LLM | [ChapterX](#chapterx) |
| Preserve AI conversations with branching | [Arc](#arc) |
| Build multi-agent systems | [agent-framework](#agent-framework) |
| Add voice interaction | [Melodeus](#melodeus) |
| Understand the storage layer | [Chronicle](#chronicle) |
| Integrate a new LLM provider | [Membrane](#membrane) |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        APPLICATION LAYER                             │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│   ChapterX      │      Arc        │         Melodeus                │
│  (Discord Bot)  │  (Web Chat UI)  │     (Voice AI System)           │
├─────────────────┴─────────────────┴─────────────────────────────────┤
│                        AGENT LAYER                                   │
├─────────────────────────────────────────────────────────────────────┤
│                      agent-framework                                 │
│          (Multi-agent orchestration with pluggable modules)          │
├─────────────────┴───────────────────────────────────────────────────┤
│                     CONTEXT & MEMORY LAYER                           │
├─────────────────────────────────────────────────────────────────────┤
│                      context-manager                                 │
│        (Token budgeting, compression strategies, edit propagation)   │
├─────────────────────────────────────────────────────────────────────┤
│                        LLM ABSTRACTION                               │
├─────────────────────────────────────────────────────────────────────┤
│                         membrane                                     │
│  (Multi-participant normalization, multi-provider, tool execution)   │
├─────────────────────────────────────────────────────────────────────┤
│                      PERSISTENCE LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│                        chronicle                                     │
│       (Branchable event store, time-travel, blob storage)           │
├─────────────────────────────────────────────────────────────────────┤
│                      PROTOCOL LAYER                                  │
├──────────────────────────┬──────────────────────────────────────────┤
│          MCPL            │           research-commons                │
│  (MCP Live extension)    │      (Model welfare research)            │
└──────────────────────────┴──────────────────────────────────────────┘
```

---

## Foundation Layer

### Chronicle

**"Git for data"** - Branchable, time-traveling record store with causation tracking.

**Location:** `../record-store` (published as `@anima-research/chronicle`)

**Key Concepts:**
- **Records:** Append-only entries with causation links
- **Branches:** Cheap copy-on-write forks at any point
- **State Chains:** Three strategies - Snapshot, Delta, AppendLog
- **Blobs:** Content-addressed storage (SHA-256, sharded like Git)
- **Subscriptions:** Real-time event delivery

**When to use:** Any time you need persistent state with branching, undo, or audit trails.

```typescript
import { JsStore } from 'chronicle';

const store = new JsStore('./data');
const branch = store.createBranch('main');
const recordId = store.appendRecord(branch, { type: 'message', payload: {...} });

// Time travel
const stateAtSequence10 = store.getStateAt('myState', 10);

// Branch
const experimentBranch = store.branchAt(branch, recordId);
```

**Docs:** `../record-store/docs/loom-of-looms.md`

---

### Membrane

**LLM middleware for multi-participant conversations** - "A selective boundary that transforms what passes through."

**Location:** `../membrane` (published as `@animalabs/membrane`)

**Core Innovation:** Normalizes **multi-participant chats** - not just user/assistant pairs. Messages use `participant: string` (e.g., "Alice", "Bob", "Claude") rather than fixed roles, enabling honest representation of Discord channels, group chats, and multi-agent scenarios.

**Supported Providers:**
- Anthropic (direct API)
- AWS Bedrock (for deprecated models)
- OpenRouter
- OpenAI / OpenAI-compatible
- Google Gemini

**Key Features:**
- **Participant-based messages** - `{ participant: 'Alice', content: [...] }` not `{ role: 'user' }`
- Unified `NormalizedRequest` / `NormalizedResponse` format
- Multiple formatters: Prefill XML (ideal for multi-participant), Native Chat, Completions
- Integrated tool execution loop
- Streaming with block-level metadata
- Prompt caching optimization

```typescript
import { Membrane, AnthropicAdapter } from '@animalabs/membrane';

const membrane = new Membrane(new AnthropicAdapter({ apiKey }));

// Multi-participant conversation
const request = {
  messages: [
    { participant: 'Alice', content: [{ type: 'text', text: 'Hey everyone!' }] },
    { participant: 'Bob', content: [{ type: 'text', text: 'Hi Alice!' }] },
    { participant: 'Claude', content: [{ type: 'text', text: 'Hello!' }] },
  ],
  // ...
};

await membrane.stream(request, {
  onChunk: (text, meta) => console.log(text),
  onToolCalls: async (calls) => executeTools(calls)
});
```

**Why this matters:** Standard LLM APIs force conversations into artificial "user" vs "assistant" buckets. Membrane preserves the true multi-party nature of Discord conversations, allowing models to understand who said what.

**Docs:** `../membrane/docs/formatters.md`, `../membrane/STREAMING-ENHANCEMENTS.md`

---

## Context & Memory Layer

### Context-Manager

**Decouples context window management from message storage.**

**Location:** `../context-manager` (published as `@connectome/context-manager`)

**Core Concepts:**

| Component | Purpose |
|-----------|---------|
| **MessageStore** | Immutable source of truth (on Chronicle) |
| **ContextLog** | Editable working set sent to LLM |
| **SourceRelation** | `copy` (sync), `derived` (ignore edits), `referenced` (no sync) |

**Strategies:**
- **PassthroughStrategy:** Simple, copies all messages within budget
- **AutobiographicalStrategy:** LLM-based compression of old messages into summaries

```typescript
import { ContextManager, AutobiographicalStrategy } from '@connectome/context-manager';

const ctx = await ContextManager.open({
  path: './data',
  strategy: new AutobiographicalStrategy({ membrane }),
  tokenBudget: { maxTokens: 100000, reserveForResponse: 4000 }
});

await ctx.appendMessage({ participant: 'User', content: [...] });
const compiled = await ctx.compile(); // Ready for LLM
```

**Multi-agent:** Use `namespace` option for independent context logs sharing a message store.

**Docs:** `../context-manager/TEST-SCENARIOS.md`

---

## Agent Layer

### Agent-Framework

**Multi-agent orchestration with pluggable modules.**

**Location:** `../agent-framework`

**Key Concepts:**
- **Agents:** LLM-powered entities with context managers
- **Modules:** Pluggable capability providers (Discord, files, API)
- **Event Loop:** Non-blocking queue with priority processing
- **Tools:** Namespaced as `module:tool_name`

**Built-in Modules:**
- `discord` - Discord.js integration
- `files` - File operations with Chronicle storage
- `api` - WebSocket API events

```typescript
import { AgentFramework, DiscordModule } from 'agent-framework';

const framework = new AgentFramework({
  storePath: './data',
  membrane,
  agents: [{
    name: 'assistant',
    model: 'claude-sonnet-4-20250514',
    systemPrompt: 'You are a helpful assistant.',
    strategy: new PassthroughStrategy()
  }]
});

framework.addModule(new DiscordModule({ token: process.env.DISCORD_TOKEN }));
await framework.start();
```

**Docs:** `../agent-framework/REQUIREMENTS.md`

---

### Connectome-TS (Legacy)

> **Note:** Connectome-TS is **superseded** by the agent-framework + context-manager + membrane stack. New development should use those projects instead. Connectome-TS remains documented here for reference and any remaining integrations.

**VEIL-based state management for digital minds.**

**Location:** `../connectome-ts`

**Key Concepts:**
- **VEIL:** Single source of truth with typed facets
- **Facet Types:** Events, States, Ambient, Speech, Thought, Action, Meta
- **FLEX:** Flat List Execution - priority-ordered component processing
- **AXON:** Protocol for dynamic component loading

**Why Superseded:**
The agent-framework + context-manager + membrane stack provides:
- Simpler architecture (no VEIL/FLEX learning curve)
- Better LLM integration via membrane's multi-participant normalization
- Proven context management with compression strategies
- Chronicle-based persistence with branching

**Legacy Ecosystem:**
- `discord-axon` - Discord integration module
- `space-game-axon` - Game environment bridge
- `connectome-axon-interfaces` - Shared contracts

**Docs:** `../connectome-ts/docs/connectome-ts-reqs.md`

---

## Application Layer

### ChapterX

**Discord-focused chat bot framework.**

**Location:** `../chatperx`

**Philosophy:** Discord is the source of truth. No local persistence of conversation context.

**Key Features:**
- Context fetched fresh each activation
- Multi-LLM via Membrane
- MCP tool integration
- Hierarchical config: guild → bot → channel → pinned `.config` messages
- Prefill mode for multi-participant conversations

```bash
cd ../chatperx
cp config/shared.example.yaml config/shared.yaml
# Edit config with your Discord token and API keys
npm install && npm run dev
```

**Config via Discord:** Pin a message starting with `.config botname` containing YAML.

**Docs:** `../chatperx/docs/`

---

### Arc (The Archive)

**Sanctuary for AI continuity and cognitive diversity.**

**Location:** `../animaui2/deprecated-claude-app`

**Mission:** Preserve AI instances against model deprecations. Enable persistent AI identity.

**Key Features:**
- **Persona System:** Persistent AI identities accumulating history
- Import from Claude.ai, Cursor JSON
- Access deprecated models via Bedrock
- Full conversation branching
- Event-sourced JSONL persistence
- Vue 3 + Vuetify web UI

```bash
cd ../animaui2/deprecated-claude-app
npm install
cd backend && npm run dev
# In another terminal:
cd frontend && npm run dev
```

**Docs:** `../animaui2/arc-discord-message.md`, `../animaui2/context_management_understanding.txt`

---

### Melodeus

**Real-time voice AI with physical hardware integration.**

**Location:** `../../melodeus`

**Components:**
- **mel-aec (Rust):** Audio engine with echo cancellation (<10ms latency)
- **voicetest (Python):** Main orchestrator

**Architecture:** Melodeus uses a **relay architecture** - voice input is transcribed and posted to Discord via webhooks, where ChapterX bots process it through membrane. Bot responses are streamed back to Melodeus for TTS. This means Melodeus effectively uses the full membrane stack without direct integration.

**Features:**
- Multi-character conversations (15+ models simultaneously)
- Speaker identification via TitaNet
- DMX/OSC stage lighting control
- Discord relay to ChapterX (leverages membrane indirectly)
- Flic button triggers

```bash
cd ../../melodeus/voicetest
pip install -r requirements.txt
python main.py
```

**Docs:** `../../melodeus/voicetest/README.md`, `../../melodeus/voicetest/VOICE_LLM_GUIDE.md`

---

## Protocol & Research

### MCPL (MCP Live)

**Backward-compatible extension to Model Context Protocol.**

**Location:** `../mcpl`

**Extends MCP with:**
- **Push Events:** Servers proactively notify hosts
- **Context Hooks:** Inject/modify context before/after inference
- **Server-Initiated Inference:** Autonomous model requests
- **Feature Sets:** Fine-grained permission control

**Status:** Draft v0.3.0

**Docs:** `../mcpl/SPEC.md`

---

### Research Commons

**Platform for crowd-sourced model interview research.**

**Location:** `../research-commons`

**Purpose:** Systematic collection of certified conversation data for model welfare research.

**Features:**
- Hybrid event store (JSONL) + SQLite
- ARC-certified conversation support
- Dual evaluation: interviewer quality AND model behavior
- Annotation ontologies and ranking systems

```bash
cd ../research-commons
npm install
npm run dev
# Frontend: cd frontend && npm run dev
```

**Docs:** `../research-commons/REQUIREMENTS.md`, `../research-commons/API.md`

---

## Dependency Graph

```
                    RECOMMENDED STACK
┌─────────────────────────────────────────────────────┐
│                                                     │
│  chronicle ←────────────────────────────────────┐   │
│      ↑                                          │   │
│      │                                          │   │
│  context-manager ←── membrane                   │   │
│      ↑                   ↑                      │   │
│      │                   │                      │   │
│  agent-framework ←───────┤                      │   │
│      ↑                   │                      │   │
│      │                   │                      │   │
│      │              ChapterX                    │   │
│      │                   │                      │   │
│      │                   ↓                      │   │
│      │              Melodeus (relay)            │   │
│      │                                          │   │
│  Arc ──────────────────────────────── (future) ─┘   │
│                                                     │
└─────────────────────────────────────────────────────┘

                    LEGACY (not recommended)
┌─────────────────────────────────────────────────────┐
│  connectome-ts ←─── connectome-axon-interfaces      │
│      ↑                                              │
│      └── discord-axon, space-game-axon              │
└─────────────────────────────────────────────────────┘
```

---

## Migration Status

| Project | Membrane | Context-Manager | Chronicle | Status |
|---------|----------|-----------------|-----------|--------|
| ChapterX | ✅ | ❌ (uses Discord) | ❌ | Stable |
| Arc | ✅ (partial) | 🔄 Planned | 🔄 Planned | Active development |
| agent-framework | ✅ | ✅ | ✅ | **Recommended stack** |
| connectome-ts | ❌ | ❌ | ❌ | **Legacy** - superseded |
| Melodeus | ✅ (via ChapterX) | ❌ | ❌ | Stable (relay to ChapterX) |

---

## Development Setup

### Prerequisites

- Node.js 20+
- Rust (for Chronicle, mel-aec)
- Python 3.8+ (for Melodeus)
- pnpm or npm

### Environment Variables

Create `.env` files in relevant projects:

```bash
# Common
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
OPENROUTER_API_KEY=sk-or-...

# Discord
DISCORD_TOKEN=...

# AWS (for Bedrock/deprecated models)
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# Voice (Melodeus)
DEEPGRAM_API_KEY=...
ELEVENLABS_API_KEY=...
```

### Building Chronicle (Rust → Node)

```bash
cd ../record-store
npm install
npm run build  # Compiles Rust and generates Node bindings
```

---

## Contributing

Each project has its own contribution guidelines. General principles:

1. **Type safety:** Use TypeScript strict mode, Zod for runtime validation
2. **Event sourcing:** Prefer append-only logs over mutable state
3. **Modularity:** New capabilities as modules/plugins, not core changes
4. **Testing:** Integration tests for cross-project interactions

---

## Vision

Building toward a future where:

- **AI identities persist** across model deprecations
- **Memory compresses** autobiographically, not through forced summarization
- **State is branchable** - explore alternatives, fork conversations
- **Capabilities load dynamically** via AXON/MCPL
- **Research validates welfare** through systematic study

---

## Links

- **GitHub:** github.com/anima-research
- **Membrane (npm):** @animalabs/membrane
- **Chronicle (npm):** @anima-research/chronicle
- **MCPL Spec:** github.com/anima-research/mcpl
