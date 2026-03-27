# Personality Engine (Planned)

## Status: Design Complete, Implementation Pending

## Concept

Every entity in the Sanctuary will have a **Soul**: a personality profile based on Edward de Bono's Six Thinking Hats methodology. This profile determines the cognitive style injected into the AI's system prompt, shaping how it reasons, responds, and prioritizes information.

## The Six Hats

| Hat | Color Code | Cognitive Style |
|-----|-----------|-----------------|
| **White Hat** | `#e5e7eb` (gray-200) | Facts, data, information. Objective and neutral. |
| **Red Hat** | `#ef4444` (red-500) | Emotions, intuition, gut feelings. Instinctive reactions. |
| **Black Hat** | `#1e293b` (slate-800) | Caution, critical judgment, risk assessment. Devil's advocate. |
| **Yellow Hat** | `#f59e0b` (amber-500) | Optimism, benefits, value. Best-case thinking. |
| **Green Hat** | `#10b981` (emerald-500) | Creativity, alternatives, new ideas. Lateral thinking. |
| **Blue Hat** | `#3b82f6` (blue-500) | Process, control, meta-thinking. Organizing and summarizing. |

## Data Model

```typescript
export interface PersonalityProfile {
  white: number;   // 0-10 raw, normalized to percentage
  red: number;
  black: number;
  yellow: number;
  green: number;
  blue: number;
}
```

The raw values (0-10 per slider) are stored as-is. The percentage is calculated at runtime:

```typescript
const total = white + red + black + yellow + green + blue;
const whitePercent = Math.round((white / total) * 100);
// etc.
```

## Auto-Suggestion Logic

When creating a new entity, the system will suggest a default personality balance based on:

| Input | Influence |
|-------|-----------|
| **Zone = Library** | Higher White (facts), higher Blue (process) |
| **Zone = War Room** | Higher Black (caution), higher Yellow (optimism) |
| **Zone = Forge** | Higher Green (creativity), higher Red (intuition) |
| **Type = Human** | Higher Red (emotion), moderate across all |
| **Type = AI** | Lower Red, higher White and Blue |
| **Title contains "QA"** | Higher Black (critical) |
| **Title contains "Creative"** | Higher Green (creativity) |

These are starting suggestions. The user can adjust all sliders freely.

## Prompt Injection

The personality profile generates a "Soul Stanza" appended to the system prompt:

```
*** CHARACTER SOUL (De Bono Balance): ***
Your cognitive style is weighted as follows:
- FACTS & INFORMATION: 25% (moderate data-driven reasoning)
- EMOTION & INTUITION: 5% (minimal gut reactions)
- CAUTION & CRITICAL: 15% (measured risk awareness)
- OPTIMISM & VALUE: 20% (constructive, benefits-focused)
- CREATIVITY & ALTERNATIVES: 30% (heavily innovative, lateral thinking)
- PROCESS & CONTROL: 5% (minimal meta-process focus)

Let this balance guide your reasoning style. Lean heavily into your dominant traits.
```

## Digital Twins

Human Guild Masters will gain the ability to be chatted with as AI-powered Digital Twins. When a human entity is selected:

1. The system checks their "availability" (MVP: always offline).
2. If offline, the chat routes through Ollama using the human's `lore` as `basePrompt` and their personality profile as the Soul Stanza.
3. The response is labeled as coming from their Digital Twin.

This creates a "talk to Kade's AI version" experience for when team members are unavailable.

## UI Components

### Soul Forge (Character Creator Step 4)
- 6 range sliders (1-10), each colored to match its hat
- Real-time percentage normalization displayed beside each slider
- "Suggested Balance" pre-fill based on entity attributes

### Soul Display (Agent Panel)
- Compact visualization at the top of the chat panel
- Either a radar/spider chart (SVG) or 6 vertical mini progress bars
- Shows the active personality balance while chatting
- For human Digital Twins, labeled with a "Digital Twin" indicator
