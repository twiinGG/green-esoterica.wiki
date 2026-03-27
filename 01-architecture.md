# Architecture Overview

## System Design

Project Esoterica is a full-stack application split into two independently deployable units connected by a REST API. A local Ollama instance provides the AI backbone.

```
                ┌─────────────────────────────┐
                │      THE SANCTUARY          │
                │  React + Vite + Tailwind    │
                │       (port 8080)           │
                └──────────┬──────────────────┘
                           │  HTTP / JSON
                           ▼
                ┌─────────────────────────────┐
                │   INTELLIGENCE ENGINE       │
                │  Node.js + Express + TS     │
                │       (port 3001)           │
                │                             │
                │  ┌───────────────────────┐  │
                │  │   store.json          │  │
                │  │   (Flat-file DB)      │  │
                │  └───────────────────────┘  │
                └──────────┬──────────────────┘
                           │  HTTP / JSON
                           ▼
                ┌─────────────────────────────┐
                │        OLLAMA               │
                │   Local LLM Runtime         │
                │       (port 11434)          │
                └─────────────────────────────┘
```

## Technology Stack

### Frontend (The Sanctuary Interface)

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Framework | React 18 + Vite 5 | SPA rendering and HMR |
| Styling | Tailwind CSS 3 | Utility-first CSS with custom esoteric theme |
| Animation | Framer Motion 12 | Spring-based transitions, chat bubbles, modal reveals |
| State | Zustand 5 | Lightweight store for agents, chat, XP, and UI state |
| Icons | Lucide React | Minimalist line-art icons |
| UI Primitives | Radix UI | Accessible dialog, slider, tooltip components |

### Backend (The Intelligence Engine)

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Runtime | Node.js + TypeScript | Server-side logic |
| Framework | Express 4 | REST API routing |
| Execution | tsx / Bun | Direct TS execution without build step |
| Persistence | Flat JSON file (`store.json`) | Portable, zero-dependency entity storage |
| AI Client | Axios | HTTP proxy to local Ollama |

### AI Layer

| Layer | Technology | Purpose |
|-------|-----------|---------|
| LLM Runtime | Ollama | Local, privacy-first model hosting |
| Default Model | `llama3.1` | Configurable via `OLLAMA_MODEL` env var |
| Prompt Strategy | Dynamic system prompts | Constructed per-agent from lore + level + inventory |

## Data Flow: A Chat Interaction

1. User types a message in the `AgentPanel` chat input.
2. Frontend sends `POST /api/agent/chat` with `{ agentId, level, prompt, history }`.
3. Backend resolves the agent from `store.json` via `getAgentContext()`.
4. A system prompt is dynamically assembled from the agent's `basePrompt`, `lore`, active `skills` (filtered by level), and `inventory` connections.
5. The full message array (`[system, ...history, user]`) is forwarded to `POST http://localhost:11434/api/chat` (Ollama).
6. Ollama returns the assistant response; backend relays it to the frontend.
7. Frontend renders the response, grants +10 XP, and updates the local Zustand store.

## File Structure

```
virtual-hq/
├── 1_brief/
│   ├── PRD.md                    # Product requirements
│   ├── DESIGN-SYSTEM.md          # Visual language spec
│   └── LOVABLE-PROMPT.md         # Frontend generation prompt
├── backend/
│   ├── src/
│   │   ├── index.ts              # Express server entry
│   │   ├── data/
│   │   │   ├── agents.ts         # 14 agent definitions + getAgentContext()
│   │   │   ├── persistence.ts    # SanctuaryEntity interface + JSON read/write
│   │   │   ├── seed.ts           # First-run seeding logic
│   │   │   └── store.json        # Persisted entity database (generated)
│   │   ├── routes/
│   │   │   ├── ai.routes.ts      # /api/agent/* endpoints
│   │   │   └── npc.routes.ts     # /api/npc/* mock messaging
│   │   └── services/
│   │       └── ollama.service.ts  # Ollama HTTP client
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── store/
│   │   │   └── useGameStore.ts   # Zustand state (agents, chat, XP, fetch)
│   │   └── components/
│   │       ├── SanctuaryMap.tsx   # Full interactive SVG map
│   │       ├── AgentNode.tsx      # Individual entity marker on map
│   │       ├── AgentPanel.tsx     # Right-side chat/constellation panel
│   │       ├── CharacterCreator.tsx # RPG entity creation wizard
│   │       ├── ConstellationTree.tsx # Skill tree visualizer
│   │       ├── LoadingScreen.tsx  # "Awakening" loading animation
│   │       └── TitleScreen.tsx    # "Enter the Twin" gateway
│   ├── package.json
│   └── vite.config.ts
└── docs/
    └── (this documentation)
```
