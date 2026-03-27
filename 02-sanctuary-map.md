# The Sanctuary Map

## Overview

The Sanctuary is a 1800x1400px SVG-based interactive 2D map rendered inside a draggable container. It is the primary visual surface of the application, where all AI Agents and Human Guild Masters are positioned as clickable nodes.

## Zones

The map is divided into three thematic zones, each with its own color palette, architecture, and purpose:

| Zone | Center Coordinates | Color | Purpose |
|------|-------------------|-------|---------|
| The Grand Library | (350, 300) | `hsl(142, 71%, 45%)` (Green) | Knowledge, research, VoC data, historical campaigns |
| The War Room | (1200, 450) | `hsl(180, 100%, 50%)` (Cyan) | Strategy, ABM, forecasting, outreach |
| The Forge | (700, 950) | `hsl(40, 90%, 50%)` (Amber) | Content creation, design, QA, personalization |

Each zone renders:
- **Floating Platform**: An `<ellipse>` with dashed stroke suggesting levitation
- **Isometric Buildings**: Polygonal structures with front/top/right faces and animated window lights
- **Ruin Pillars**: Decorative columns with pulsing rune lights
- **Glow Trees**: Organic vegetation with floating particle animations

## Environmental Details

### Data Rivers
Three animated SVG paths connect the zones, with glowing particles traveling along them via `<animateMotion>`. They represent the flow of data between knowledge, strategy, and creation.

| River | Path | Color |
|-------|------|-------|
| Library to War Room | `M 500 320 C 600 280, 800 300, 950 400` | Green |
| Library to Forge | `M 380 380 C 420 550, 500 700, 600 850` | Amber |
| War Room to Forge | `M 1100 540 C 1000 650, 900 780, 800 870` | Cyan |

### Additional Elements
- **Bridge fragments** between Library and War Room (partially destroyed walkways)
- **Stepping stones** between Library and Forge (floating ellipses in purple)
- **Scattered ruins** and glow trees in the void between zones
- **Floating particles** (15 ambient dots with gentle vertical oscillation)
- **80 twinkling stars** in the background layer

## Navigation

- **Drag to pan**: Mouse down on the map background starts a drag. The entire map container translates based on mouse delta.
- **Agent click**: Clicking an `AgentNode` opens the right-side `AgentPanel`. The drag handler ignores clicks that originate from inside `.agent-panel`.

## HUD Elements

The top bar contains three glassmorphic panels:
1. **Title + Summon Button**: "The Sanctuary" label alongside a `✦ SUMMON ENTITY` button that opens the Character Creator.
2. **Navigation Hint**: "Drag to explore" with a compass icon.
3. **Version Label**: "Project Esoterica v1.0"

## Entity Positioning Algorithm

Agents are not manually placed. When the roster is fetched from the backend, `positionEntities()` distributes them radially around their zone center:

```typescript
const angle = (idx * Math.PI * 2) / 6 + idx * 0.3;
const radius = 100 + (idx % 3) * 40;
position = {
  x: zoneCenter.x + Math.cos(angle) * radius,
  y: zoneCenter.y + Math.sin(angle) * radius,
};
```

AI agents use a divisor of 6 for angular spread; humans use 5 with a phase offset of 1 radian. This creates a natural orbital clustering around each zone.
