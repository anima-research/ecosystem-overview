# Glossary

## Core Concepts

### VEIL (Virtual Embodiment Interface Language)
Single source of truth for agent state in connectome-ts. Consists of typed **facets** representing different aspects of an agent's experience: Events, States, Ambient, Speech, Thought, Action, Meta.

### Facet
Atomic unit of state in VEIL. Each facet has a type, aspects (capabilities), and payload. Three operations: addFacet, changeFacet, removeFacet.

### FLEX (Flat List Execution)
Component architecture in connectome-ts where components execute sequentially in priority order within a single frame, each seeing changes from earlier components.

### AXON (Asynchronous eXecution On Network)
Protocol for dynamically loading components at runtime from HTTP/WebSocket sources. Enables hot-reloading and plugin architecture.

### Loom
Chronicle's branching event-sourced structure. Supports nested looms (looms within looms) for complex hierarchical state.

### Persona
In Arc: a persistent AI identity that accumulates history across multiple conversations. Maintains continuity even as models are deprecated.

---

## Architecture Terms

### Membrane
LLM middleware that normalizes **multi-participant conversations** across providers. "A selective boundary that transforms what passes through."

### Participant-Based Messages
Membrane's message format using `participant: string` instead of fixed `role: 'user' | 'assistant'`. This enables honest representation of multi-party conversations (Discord channels, group chats, multi-agent systems) where multiple humans and AIs interact. Standard LLM APIs force artificial user/assistant buckets; membrane preserves who actually said what.

### Chronicle
Branchable, time-traveling record store. "Git for data" with causation tracking and content-addressed blob storage.

### Context-Manager
Layer that decouples context window management from message storage. Separates immutable MessageStore from editable ContextLog.

### Source Relation
In context-manager: relationship between a context entry and its source message.
- **copy**: Direct copy, edits MUST propagate
- **derived**: Summary/compression, edits MAY be ignored
- **referenced**: Just mentions source, edits DON'T propagate

---

## Storage Concepts

### Event Sourcing
Pattern where state is derived from an append-only log of events. All changes are recorded, enabling full audit trails and time travel.

### State Chain
Chronicle's per-state operation log. Three strategies:
- **Snapshot**: Store full value on each change
- **Delta**: Store deltas with periodic snapshots
- **AppendLog**: Append operations with multi-level snapshots

### Blob
Content-addressed binary storage (images, files). Stored by SHA-256 hash in sharded directories like Git objects.

---

## Protocol Terms

### MCP (Model Context Protocol)
Anthropic's protocol for extending LLM capabilities with external tools and resources.

### MCPL (MCP Live)
Extension to MCP making servers active participants. Adds push events, context hooks, server-initiated inference, and feature sets.

### Feature Set
MCPL's access control mechanism. Hierarchical, dot-separated names (e.g., `memory.retrieval`) controlling which capabilities a server can use.

---

## Message Formats

### Prefill Mode
Message format where conversation appears as labeled text: `"Alice: Hello\n\nClaude: Hi"`. Natural for multi-participant conversations.

### Native Mode
Standard role-based messages (user/assistant) with native tool calling via API.

### Completions Mode
Single-prompt format for base models with EOT tokens.

---

## Agent Terms

### Module
In agent-framework: pluggable capability provider. Has lifecycle (start/stop), provides tools, handles events, can process agent speech.

### Tool Namespacing
Convention where tools are prefixed by their providing module: `discord:send_message`, `files:read`.

### Inference Policy
Strategy controlling when agents run inference. Can implement rate limiting, sleep/wake cycles, priority queuing.

---

## Research Terms

### ARC Certification
Cryptographic verification that a conversation was conducted with an unmodified model, not fabricated or edited.

### Annotation Ontology
Structured tagging system for labeling conversation segments. Types include model-behavior, interviewer-quality, custom.

### Source Relation
See Architecture Terms above - also used in research-commons for tracking how annotations relate to original content.

---

## Voice Terms (Melodeus)

### AEC (Acoustic Echo Cancellation)
Audio processing that removes speaker output from microphone input, preventing feedback loops.

### TitaNet
NVIDIA neural network for speaker identification via voice fingerprinting.

### DMX/OSC
Protocols for controlling stage lighting (DMX/Art-Net) and audio equipment (Open Sound Control).

---

## Development Terms

### Zod
TypeScript-first schema validation library used throughout the ecosystem for runtime type checking.

### NAPI
Node.js Native API for building native addons. Chronicle uses NAPI to expose its Rust core to JavaScript.

### Event-Sourced Store
Storage pattern where all changes are recorded as immutable events. Used by Chronicle and research-commons.
