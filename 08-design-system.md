# Design System

## Visual Philosophy

Project Esoterica's aesthetic is "Breath of the Wild meets cyberpunk data visualization." The environment is a magical sanctuary that cannot exist in the real world: glowing rivers of data, floating platforms, ancient-technology ruins processing market telemetry, and magical AI entities roaming free.

## Color Palette

### Primary Colors

| Token | Value | Usage |
|-------|-------|-------|
| Primary Magic | `hsl(142, 71%, 45%)` | Neon green: glowing borders, active states, AI entity accents |
| Abyss | `hsl(222, 47%, 11%)` / `bg-slate-950` | Deep twilight: backgrounds, panels, void |
| Aura | `hsl(180, 100%, 50%)` | Cyan: data streams, War Room accents, interactive highlights |
| Amber | `hsl(40, 90%, 50%)` | Warm gold: Forge zone, spark effects, human entity accents |
| Purple | `hsl(270, 60%, 55%)` | Mystical violet: ambient ruins, stepping stones, void decorations |

### Functional Colors

| Token | Usage |
|-------|-------|
| `text-foreground` | `hsl(0, 0%, 98%)` crisp white for body text |
| `text-muted-foreground` | Subdued gray for secondary labels |
| `border-primary/30` | Semi-transparent green for panel borders |
| `bg-primary/10` | Subtle green tint for hover states and active selections |

## Typography

| Role | Font | Usage |
|------|------|-------|
| Headings | `Cormorant Garamond` (serif) | Zone labels, modal titles, entity names. Mystical, expansive feel. |
| Body / Data | `Inter` or `Outfit` (sans-serif) | Chat text, descriptions, data readouts. Clean and legible. |
| Monospace | System mono | XP counters, level indicators, step counters |

Font classes: `font-heading` for serif, `font-body` for sans-serif.

## UI Patterns

### Glassmorphism Panels
All floating UI panels use a glass effect:
```css
.glass-panel {
  background: rgba(15, 23, 42, 0.6);    /* slate-900 at 60% */
  backdrop-filter: blur(12px);
  border: 1px solid rgba(34, 197, 94, 0.2); /* green at 20% */
  border-radius: 8px;
}
```

### Agent Shapes
AI entities on the map use CSS-transformed `div` elements:

| Shape | CSS Class |
|-------|-----------|
| Eye | `rounded-full` |
| Octahedron | `rotate-45 rounded-sm` |
| Spiral | `rounded-full` |
| Cube | `rounded-sm` |
| Prism | `rounded-tl-2xl rounded-br-2xl` |
| Orb | `rounded-full` (used for humans) |
| Star | `rounded-full` |
| Hex | `rounded-md rotate-[30deg]` |
| Diamond | `rotate-45 rounded-sm` |
| Flame | `rounded-tl-full rounded-tr-full rounded-bl-sm rounded-br-sm` |

Each shape has an inner pulsing dot (AI) or User icon (human), surrounded by a radial gradient aura on hover.

### Glow Effects
```css
/* AI entity glow */
box-shadow: 0 0 15px hsl(142, 71%, 45%, 0.3),
            inset 0 0 8px hsl(142, 71%, 45%, 0.1);

/* Human entity glow */
box-shadow: 0 0 12px hsl(180, 100%, 50%, 0.2);
```

### Animation Patterns

| Element | Animation | Duration |
|---------|-----------|----------|
| Agent aura pulse | `scale: [1, 1.3, 1]` | 2s, infinite |
| Inner core pulse | `scale: [1, 0.7, 1], opacity: [1, 0.5, 1]` | 2-3s, infinite |
| Floating tomes | `translateY: [0, -4, 0]` | 3-4s, infinite |
| Forge sparks | `cy: [0, -20, 0]` | 1.5-3s, infinite |
| Data river particles | `animateMotion` along path | 6-10s, infinite |
| Ruin pillar runes | `fillOpacity: [0.5, 0.15, 0.5]` | 4s, infinite |
| Tree particles | `cy: [-32, -40, -32]` | 3s, infinite |
| Chat typing dots | `scale: [1, 0.5, 1]` staggered | 0.8s, infinite |

### Modal Transitions (Character Creator)
- **Backdrop**: `opacity: 0 -> 1` with `backdrop-blur-md`
- **Panel**: `y: 50, scale: 0.95 -> y: 0, scale: 1` (spring)
- **Step transitions**: `opacity: 0, x: 20 -> opacity: 1, x: 0` (slide left on advance)

### Panel Slide-In (Agent Panel)
- **Entry**: `x: 460, opacity: 0 -> x: 0, opacity: 1`
- **Spring config**: `damping: 25, stiffness: 200`
