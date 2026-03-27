# API Reference

## Base URL

```
http://localhost:3001
```

## Health Check

### `GET /health`

Returns server status.

**Response:**
```json
{
  "status": "Sanctuary Telemetry Online",
  "timestamp": "2026-03-28T09:00:00.000Z"
}
```

---

## Agent Routes (`/api/agent`)

### `GET /api/agent/roster`

Returns the full roster of all entities (AI and Human) from `store.json`.

**Response:** `SanctuaryEntity[]`

```json
[
  {
    "id": "alchemist",
    "name": "The Alchemist",
    "title": "VoC Insight",
    "type": "ai",
    "xp": 0,
    "level": 1,
    "zone": "library",
    "shape": "eye",
    "lore": "A figure surrounded by glowing vials of dialogue...",
    "basePrompt": "You are The Alchemist...",
    "skills": [
      { "level": 1, "description": "Summarize Call", "promptModifier": "..." },
      { "level": 3, "description": "Extract Pain Points", "promptModifier": "..." },
      { "level": 5, "description": "Synthesize Insight Matrix", "promptModifier": "..." }
    ],
    "inventory": ["Local Vector Knowledge"]
  },
  {
    "id": "kade",
    "name": "Kade",
    "title": "Guild Master",
    "type": "human",
    "xp": 0,
    "level": 1,
    "zone": "library",
    "shape": "orb",
    "lore": "Technology architect and data wizard.",
    "inventory": ["M365", "Slack", "Figma"]
  }
]
```

---

### `POST /api/agent/create`

Creates a new entity and persists it to `store.json`.

**Request Body:** `SanctuaryEntity`

```json
{
  "id": "sentinel",
  "name": "The Sentinel",
  "title": "Data Security",
  "type": "ai",
  "level": 3,
  "zone": "library",
  "shape": "diamond",
  "lore": "An ever-vigilant guardian of data integrity.",
  "inventory": ["M365", "Claude"],
  "skills": [
    { "level": 1, "description": "Basic Reasoning", "promptModifier": "Think carefully." },
    { "level": 3, "description": "Strategic Planning", "promptModifier": "Provide structured plans." },
    { "level": 5, "description": "Mastery", "promptModifier": "You are an absolute expert." }
  ]
}
```

**Behavior:**
- If `xp` is missing, it is calculated as `(level - 1) * 50`
- If `inventory` is missing, it defaults to `[]`
- The entity is appended to the store (no duplicate ID checking in MVP)

**Response:** `201 Created` with the created entity

**Error:** `400 Bad Request` if `name` or `id` is missing:
```json
{ "error": "Name and ID are required to summon an entity." }
```

---

### `POST /api/agent/chat`

Sends a message to an AI agent, routed through local Ollama.

**Request Body:**

```json
{
  "agentId": "alchemist",
  "level": 3,
  "prompt": "Analyze the pain points from this interview transcript...",
  "history": [
    { "role": "user", "content": "Previous message" },
    { "role": "assistant", "content": "Previous response" }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `agentId` | Yes | Entity ID to resolve context for |
| `level` | Yes | Current level (determines which skill modifier is active) |
| `prompt` | Yes | The user's message |
| `history` | No | Array of previous messages for conversation context |

**Behavior:**
1. Resolves the agent from `store.json`
2. Builds a system prompt from `basePrompt` + `lore` + `inventory` + highest active `skill.promptModifier`
3. Constructs message array: `[system, ...history, user]`
4. Forwards to Ollama at `POST http://localhost:11434/api/chat`
5. Returns the assistant response

**Response:**
```json
{
  "message": "The data streams reveal three critical pain points from the transcript..."
}
```

**Error:** `400` if required fields missing; `500` if Ollama is unreachable.

---

## NPC Routes (`/api/npc`)

### `POST /api/npc/sendMessage`

Mock endpoint simulating a message to a human team member via Slack/Telegram.

**Request Body:**

```json
{
  "npcName": "Andrew",
  "message": "Can you review the latest campaign brief?"
}
```

**Behavior:** Waits 1500ms to simulate network latency, then returns a mock auto-reply.

**Response:**
```json
{
  "success": true,
  "npc": "Andrew",
  "status": "Message dispatched to the human realm",
  "mockReply": "(Automated Mock Response from Andrew): I've received your message: \"Can you review the latest campaign brief?\". I will review this shortly in the Sanctuary."
}
```

**Note:** This endpoint is a placeholder. It will be replaced by either Digital Twin AI routing or real Slack/Teams integration.
