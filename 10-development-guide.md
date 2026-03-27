# Development Guide

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 18+ | Runtime |
| Bun | Latest | Package manager and TS runner |
| Ollama | Latest | Local LLM inference |
| Git | Latest | Version control |

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/twiinGG/green-hat-sanctuary.git frontend
```

### 2. Install Dependencies

```bash
# Backend
cd backend
bun install

# Frontend
cd ../frontend
bun install
```

### 3. Start Ollama

```bash
ollama serve

# In a separate terminal, pull the default model
ollama pull llama3.1
```

### 4. Start the Backend

```bash
cd backend
bun run src/index.ts
```

The server starts on `http://localhost:3001`. On first run, `store.json` is seeded with the default 14 AI Agents and 9 Human Guild Masters.

### 5. Start the Frontend

```bash
cd frontend
bun run dev --host --port 8080
```

The app is available at `http://localhost:8080`.

## Environment Variables

### Backend (`backend/.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3001` | Express server port |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama API base URL |
| `OLLAMA_MODEL` | `llama3.1` | Default model for AI chat |

## Key Commands

| Command | Location | Purpose |
|---------|----------|---------|
| `bun run src/index.ts` | `backend/` | Start the intelligence engine |
| `bun run dev` | `frontend/` | Start Vite dev server with HMR |
| `bun run build` | `frontend/` | Production build |
| `bun run dev --host --port 8080` | `frontend/` | Dev server on specific port |

## Resetting the Entity Store

To reset all entities to their seed defaults, delete the store file and restart the backend:

```bash
rm backend/src/data/store.json
bun run src/index.ts   # Re-seeds automatically
```

## Adding a New AI Agent via Seed

To add a new agent to the default roster:

1. Add the agent definition to the `agentsData` array in `backend/src/data/agents.ts`
2. Add the seed entry to `SEED_AI` in `backend/src/data/seed.ts`
3. Delete `store.json` and restart to re-seed

## Deployment Considerations

### Frontend
The React app can be deployed to any static host (Vercel, Netlify, Cloudflare Pages). Update the API base URL in `useGameStore.ts` and `AgentPanel.tsx` from `http://localhost:3001` to the production backend URL.

### Backend
The Express server can run on any Node.js host (VPS, Railway, Render). Ensure:
- Ollama is accessible (either colocated or via a remote URL set in `OLLAMA_URL`)
- `store.json` has write permissions in the deployment directory
- CORS is configured for the frontend domain

### Known MVP Limitations

| Limitation | Impact | Resolution Path |
|-----------|--------|-----------------|
| XP not persisted to backend | XP resets on page refresh | Add `PATCH /api/agent/:id/xp` endpoint |
| No authentication | Anyone can create/modify entities | Add JWT or session-based auth |
| Single-user JSON store | Concurrent writes may conflict | Migrate to Supabase or SQLite |
| Hardcoded localhost URLs | Frontend/backend must be colocated | Use env-based API URL configuration |
| No entity deletion | Store grows indefinitely | Add `DELETE /api/agent/:id` endpoint |
| Mock NPC messaging | Humans don't actually receive messages | Integrate Slack/Teams API or Digital Twin routing |
