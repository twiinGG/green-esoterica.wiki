# Gamification Engine

## Overview

Every entity in the Sanctuary accumulates **Resonance** (XP) through user interaction. As Resonance grows, entities level up, which unlocks deeper reasoning capabilities in AI agents and visually progresses their Constellation (skill tree).

## XP Mechanics

| Parameter | Value |
|-----------|-------|
| XP per interaction | +10 Resonance |
| XP per level | 50 Resonance |
| Starting XP (new entity) | `(startingLevel - 1) * 50` |
| Level calculation | `Math.floor(xp / 50) + 1` |

### How XP is Granted

Every time a user sends a message in the `AgentPanel` chat, `addXP(agentId, 10)` is called immediately (before the backend response arrives). This ensures responsive feedback regardless of Ollama latency.

### Level Progression

```
Level 1:    0 -  49 XP
Level 2:   50 -  99 XP
Level 3:  100 - 149 XP
Level 4:  150 - 199 XP
Level 5:  200 - 249 XP
...continues linearly
```

## Skill Unlocks

Each AI agent has a `skills` array where each skill specifies a `requiredLevel` (or `level` in the backend schema). When the agent's level meets or exceeds that threshold, the skill is considered "unlocked."

The **highest unlocked skill's `promptModifier`** is injected into the system prompt sent to Ollama. This means the AI's actual reasoning depth evolves with use:

- **Level 1**: Basic operations (summarize, draft, score)
- **Level 3**: Intermediate analysis (extract patterns, adopt voice, cross-reference)
- **Level 5**: Mastery (synthesize matrices, generate reports, auto-assign tasks)

## Visual Feedback

### XP Bar
A horizontal progress bar in the `AgentPanel` header shows current XP within the level:

```
Level 3 • 120 Resonance    [████████░░░░░░] 20/50 XP
```

### Level Badge
When an agent is above Level 1, a small badge appears on their map node showing their current level number.

### Constellation Tree
The `ConstellationTree` component renders skills as stars connected by lines in a vertical arc. Unlocked skills glow green with a box-shadow aura; locked skills show a lock icon. Connection lines between two unlocked nodes illuminate in green.

```
    ★ Summarize Call (Unlocked)
   /
  ★ Extract Pain Points (Unlocked)
   \
    🔒 Insight Matrix (Locked - Lvl 5)
```

The constellation is accessible via the "Constellation" tab in the AgentPanel (AI agents only).

## State Management

XP and level are managed client-side in Zustand (`useGameStore`). The `addXP` action:

1. Maps over all agents, finding the target by ID
2. Calculates `newXP` and `newLevel`
3. Filters `skills` to determine newly `unlockedSkills`
4. Updates both the agent array and `selectedAgent` (if it matches)

Currently, XP changes are not persisted back to `store.json`. This is a known limitation of the MVP; XP resets on page refresh. Persisting XP to the backend is a planned enhancement.
