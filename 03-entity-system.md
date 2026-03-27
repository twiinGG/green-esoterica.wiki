# Entity System

## Overview

Every character in the Sanctuary (whether AI construct or human team member) is stored as a unified `SanctuaryEntity` in a single flat JSON file (`store.json`) on the backend. This model supports dynamic creation, persistent state, and future extensibility (personality profiles, digital twins).

## The SanctuaryEntity Interface

```typescript
export interface SkillDefinition {
  level: number;        // Required agent level to unlock
  description: string;  // Human-readable skill name
  promptModifier: string; // Injected into the system prompt when active
}

export interface SanctuaryEntity {
  id: string;                    // URL-safe slug (e.g. "alchemist", "kade")
  name: string;                  // Display name (e.g. "The Alchemist", "Kade")
  title: string;                 // Role archetype (e.g. "VoC Insight Extractor")
  type: 'ai' | 'human';         // Entity class
  xp: number;                   // Accumulated Resonance points
  level: number;                 // Current power level (1-10+)
  zone: 'library' | 'warroom' | 'forge';  // Map spawn location
  shape: string;                 // Visual geometry for map rendering
  lore: string;                  // Backstory (AI) or bio (Human)
  basePrompt?: string;           // Core system prompt directive (AI only)
  skills?: SkillDefinition[];    // Level-gated capabilities (AI only)
  inventory?: string[];          // Connected tools/platforms
}
```

## Entity Types

### AI Agents (`type: 'ai'`)
- Have a `basePrompt` that defines their persona voice
- Have a `skills` array with level-gated prompt modifiers
- Rendered on the map with geometric shapes (eye, cube, prism, etc.)
- Chat interactions are routed through Ollama for dynamic AI responses

### Human Guild Masters (`type: 'human'`)
- Use `lore` as a biographical description
- Currently rendered as `orb` shapes with a User icon overlay
- Chat interactions are currently routed to a mock NPC endpoint
- **Planned**: Digital Twin mode will route human chats through Ollama using their lore as the persona

## Persistence Layer

The persistence layer (`persistence.ts`) provides three operations:

| Function | Description |
|----------|-------------|
| `getStore()` | Reads and parses `store.json`, returns `SanctuaryEntity[]` |
| `saveStore(entities)` | Overwrites `store.json` with the full entity array |
| `createEntity(entity)` | Appends a new entity, applying defaults (XP calculation from level, empty inventory fallback) |

### XP Calculation on Creation

When an entity is created at a level above 1, base XP is auto-calculated:

```typescript
entity.xp = (entity.level - 1) * 50;
```

This ensures consistent state between the level display and the XP progress bar.

## Seeding

On server startup, `seedStore()` checks whether `store.json` is empty. If it is, it populates it with:
- **14 AI Agents**: Pulling lore, base prompts, and skill trees from the hardcoded `agentsData` array in `agents.ts`
- **9 Human Guild Masters**: Andrew, Kade, Jacob, Megan, Stu, Emma, Kate, Cordelia, Joel; each assigned a zone and default inventory of `['M365', 'Slack', 'Figma']`

The seed only runs once. Subsequent server restarts preserve whatever state exists in `store.json`, including any entities created through the Summoning Ritual.

## Frontend Representation

On the frontend, entities are mapped to the `Agent` interface in `useGameStore.ts`:

```typescript
export interface Agent {
  id: string;
  name: string;
  title: string;
  type: 'ai' | 'human';
  xp: number;
  level: number;
  unlockedSkills: string[];
  shape: 'eye' | 'octahedron' | 'spiral' | 'cube' | 'prism' | 'orb' | /* ... */;
  description: string;
  skills: { name: string; requiredLevel: number; prompt: string }[];
  position: { x: number; y: number };  // Calculated client-side
  zone: 'library' | 'warroom' | 'forge';
}
```

The `position` field does not exist in the backend schema. It is computed dynamically by `positionEntities()` when the roster is fetched, based on the entity's `zone` assignment.
