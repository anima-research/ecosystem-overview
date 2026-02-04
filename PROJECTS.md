# Project Quick Reference

Research infrastructure for [Anima Labs](https://animalabs.ai).

## Directory Structure

```
/Users/olena/
├── connectome-local/
│   ├── ecosystem-overview/      # THIS REPO - documentation
│   │
│   │   CONNECTOME STACK (long-lived stateful agents)
│   ├── agent-framework/         # Multi-agent orchestration
│   ├── context-manager/         # Memory scaffolding
│   ├── membrane/                # Multi-participant LLM middleware
│   ├── record-store/            # Chronicle (persistence)
│   │
│   │   APPLICATIONS
│   ├── chatperx/                # ChapterX - multi-model Discord
│   ├── animaui2/
│   │   └── deprecated-claude-app/  # Arc - multi-sampling research
│   ├── research-commons/        # Crowd-sourced model interviews
│   │
│   │   PROTOCOLS
│   ├── mcpl/                    # MCP Live specification
│   │
│   │   LEGACY
│   ├── connectome-ts/           # (superseded by Connectome stack)
│   ├── discord-axon/            # Legacy AXON module
│   ├── space-game-axon/         # Legacy AXON module
│   └── connectome-axon-interfaces/  # Legacy shared contracts
│
└── melodeus/                    # Voice/embodiment integration
    ├── mel-aec/                 # Rust audio engine
    └── voicetest/               # Python orchestrator
```

---

## Quick Commands

### Connectome Stack

**Chronicle** (persistence layer)
```bash
cd record-store
npm install && npm run build    # Build Rust → Node bindings
npm test
```

**Membrane** (LLM middleware)
```bash
cd membrane
npm install && npm run build
npm test
```

**Context-Manager** (memory scaffolding)
```bash
cd context-manager
npm install && npm run build
npm test
```

**Agent-Framework** (orchestration)
```bash
cd agent-framework
npm install && npm run build
npm run example                 # Run example host
```

---

### Applications

**ChapterX** (multi-model Discord)
```bash
cd chatperx
npm install
cp config/shared.example.yaml config/shared.yaml
# Edit config with tokens
npm run dev
```

**Arc** (multi-sampling research)
```bash
cd animaui2/deprecated-claude-app
npm install

# Backend
cd backend && npm run dev

# Frontend (new terminal)
cd frontend && npm run dev
```

**Melodeus** (voice/embodiment)
```bash
cd ../melodeus/voicetest
pip install -r requirements.txt
python main.py
```

**Research Commons** (model interviews)
```bash
cd research-commons
npm install
npm run migrate                 # Setup database
npm run dev                     # Backend

# Frontend (new terminal)
cd frontend && npm run dev
```

---

### Legacy

**Connectome-TS** (superseded by Connectome stack)
```bash
cd connectome-ts
npm install && npm run build
npm run example:console         # Interactive console
```

---

## Package Names

| Project | npm Package | Version |
|---------|-------------|---------|
| Chronicle | `@anima-research/chronicle` | 0.1.0 |
| Membrane | `@animalabs/membrane` | 0.5.10 |
| Context-Manager | `@connectome/context-manager` | - |
| Agent-Framework | - | 0.1.0 |

---

## Key Files Per Project

### Chronicle
- `src/lib.rs` - Core Rust implementation
- `src/napi.rs` - Node.js bindings
- `docs/loom-of-looms.md` - Full specification

### Membrane
- `src/membrane.ts` - Main class (~1200 lines)
- `src/providers/` - Provider adapters
- `src/formatters/` - Message formatters
- `docs/formatters.md` - Formatter guide

### Context-Manager
- `src/context-manager.ts` - Main entry (~527 lines)
- `src/message-store.ts` - Immutable storage
- `src/context-log.ts` - Editable context
- `src/strategies/autobiographical.ts` - Compression

### Agent-Framework
- `src/framework.ts` - Main class (~1112 lines)
- `src/agent.ts` - Agent wrapper
- `src/module-registry.ts` - Module lifecycle
- `REQUIREMENTS.md` - Full design doc

### Connectome-TS
- `src/veil/` - VEIL state system
- `src/spaces/space.ts` - Space orchestrator
- `src/agent/basic-agent.ts` - Agent implementation
- `docs/connectome-ts-reqs.md` - Architecture guide

### ChapterX
- `src/main.ts` - Entry point
- `src/agent/agent-loop.ts` - Main orchestration
- `src/llm/membrane/` - Membrane integration
- `docs/` - Architecture docs

### Arc
- `backend/src/index.ts` - Server entry
- `backend/src/services/inference.ts` - LLM orchestration
- `backend/src/database/index.ts` - Event-sourced store
- `frontend/src/` - Vue 3 app

### Melodeus
- `mel-aec/src/lib.rs` - Rust audio engine
- `voicetest/main.py` - Python entry
- `voicetest/async_stt_module.py` - Speech-to-text
- `voicetest/character_manager.py` - Multi-character

### Research Commons
- `src/index.ts` - Server entry
- `src/storage/` - Event store + SQLite
- `src/routes/` - API endpoints
- `REQUIREMENTS.md` - Full design

### MCPL
- `SPEC.md` - Full protocol specification (~1471 lines)

---

## Environment Variables

### Common (all projects)
```bash
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
OPENROUTER_API_KEY=sk-or-...
```

### Discord Projects
```bash
DISCORD_TOKEN=...
DISCORD_CLIENT_ID=...
```

### AWS Bedrock
```bash
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1
```

### Melodeus
```bash
DEEPGRAM_API_KEY=...
ELEVENLABS_API_KEY=...
```

### Research Commons
```bash
RESEND_API_KEY=...
FROM_EMAIL=...
APP_URL=...
```

---

## Ports

| Project | Port | Purpose |
|---------|------|---------|
| Arc Backend | 3000 | API server |
| Arc Frontend | 5173 | Vite dev server |
| Research Commons Backend | 3020 | API server |
| Research Commons Frontend | 5174 | Vite dev server |
| ChapterX Trace Viewer | 3847 | Debug UI |
| Melodeus Web UI | 8795 | WebSocket UI |
| Melodeus DMX Dashboard | 8090 | Lighting control |
| Agent-Framework API | 8080 | WebSocket API |

---

## GitHub Repositories

| Project | Repository |
|---------|-----------|
| Chronicle | github.com/anima-research/chronicle |
| MCPL | github.com/anima-research/mcpl |
| Arc (fork) | github.com/KradThed/animachat |
| Agent-Framework | github.com/antra-tess/agent-framework |

---

## Technology Stack Summary

| Layer | Technologies |
|-------|-------------|
| **Languages** | TypeScript, Rust, Python |
| **Runtimes** | Node.js 20+, Python 3.8+ |
| **Databases** | Chronicle (custom), SQLite, JSONL |
| **LLM APIs** | Anthropic, OpenAI, Bedrock, OpenRouter, Gemini |
| **Frontend** | Vue 3, Vuetify, Tailwind |
| **Audio** | CPAL, WebRTC AEC, Deepgram, ElevenLabs |
| **Protocols** | MCP, MCPL, WebSocket, HTTP |
