# Green-Esoterica: Project Esoterica Documentation

> The comprehensive technical documentation for Project Esoterica, Green Hat's gamified Virtual Headquarters.

## Table of Contents

| Document | Description |
|----------|-------------|
| [Architecture Overview](./01-architecture.md) | System design, tech stack, and how frontend/backend/AI connect |
| [The Sanctuary Map](./02-sanctuary-map.md) | The 2D interactive environment: zones, navigation, SVG rendering |
| [Entity System](./03-entity-system.md) | Unified AI Agent and Human Guild Master data model and persistence |
| [The 14 AI Agents](./04-agent-roster.md) | Full lore, skill trees, and prompt architecture for every agent |
| [The Summoning Ritual](./05-summoning-ritual.md) | RPG character creation flow for spawning new entities |
| [Gamification Engine](./06-gamification.md) | XP, Resonance, leveling, skill unlocks, and constellation trees |
| [Personality Engine (Planned)](./07-personality-engine.md) | De Bono Six Thinking Hats soul system and Digital Twins |
| [Design System](./08-design-system.md) | Visual language, color palette, typography, and UI patterns |
| [API Reference](./09-api-reference.md) | All backend endpoints with request/response schemas |
| [Development Guide](./10-development-guide.md) | Setup, running locally, environment variables, and deployment |

## Quick Start

```bash
# Backend (port 3001)
cd backend && bun install && bun run src/index.ts

# Frontend (port 8080)
cd frontend && bun install && bun run dev --host --port 8080

# Ollama (must be running for AI chat)
ollama serve
```
