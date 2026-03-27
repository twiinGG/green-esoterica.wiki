# Project Esoterica (Virtual HQ v1.0)
*Comprehensive Architectural Documentation*

## 1. Overview
Project Esoterica is an interactive "Virtual Headquarters" designed for the Green Hat agency. Inspired by retro-RPG aesthetics, the digital Sanctuary maps Human Guild Masters alongside specialized AI construct clones in a gamified 2D web environment. 

The MVP demonstrates dynamic "Persona" management (using the De Bono Six Hats methodology for AI logic balance) driven entirely by a lightweight Node.js Express backend and a React/Framer-Motion frontend.

---

## 2. Technical Stack

### 2.1 Frontend (Sanctuary Interface)
- **Framework:** React + Vite
- **Styling:** Tailwind CSS, generating an esoteric "Breath of the Wild meets Cyberpunk" atmosphere using `bg-slate-950`, glowing neon greens (`hsl(142, 71%, 45%)`), cyans, ambers, and heavy glassmorphism constraints.
- **Animation:** `framer-motion` alongside native SVG SMIL animations for floating particles, twinkling stars, and data rivers.
- **State Management:** Zustand (`useGameStore.ts`) handles asynchronous fetching of the central Agent entity Roster, gamification mechanics (XP logic), and component visibility states.
- **Icons:** `lucide-react`

### 2.2 Backend (Intelligence Engine)
- **Framework:** Node.js + Express (TypeScript powered via `tsx`)
- **Persistence:** Local JSON file (`store.json`) wrapping entities in a `SanctuaryEntity` schema so they persist dynamically.
- **AI Integrations:** Directly interfaces with an overriding `ollama` service hosted locally via an Axios client, forwarding agent context profiles seamlessly.

---

## 3. Core Mechanics

### 3.1 The Persisted "Entity" Schema
Unified mapping of both AI (`type: 'ai'`) and Human (`type: 'human'`) entities via the following model schema:

```typescript
export interface SanctuaryEntity {
  id: string;
  name: string;
  title: string;
  type: 'ai' | 'human';
  xp: number;
  level: number;
  zone: 'library' | 'warroom' | 'forge';
  shape: string;             // Visually rendered in the SVG map Space
  lore: string;              // Contextual background injected into Ollama
  basePrompt?: string;       // Direct directives
  skills?: SkillDefinition[];// Actionable AI capabilities unlocked at Level breakpoints
  inventory?: string[];      // Data silos attached (Slack, Figma, M365, etc.)
  personality?: any;         // Reserved for Edward de Bono's 6 Thinking Hats Soul Profile
}
```

### 3.2 Dynamic Entity Map
On mount, the frontend queries `GET /api/agent/roster`. The frontend state manager automatically injects trigonometric layout positioning to spawn agents radially inside their designated coordinate zones (`library`, `warroom`, `forge`).

### 3.3 The RPG Summoning Ritual
The backend provides a `POST /api/agent/create` endpoint hooked into a frontend multi-step `<CharacterCreator />` wizard. 
Users can bind a new Human MVP or AI Construct entirely on the fly:
1. Specify Designation (Name and Title) and designate starting Power Levels (which auto-calculate starting XP).
2. Choose structural shape and location.
3. Establish active Inventory/Platform capabilities (M365, Claude, Hubspot, Figma, Ollama).
Submitting commits the new definition to the flat JSON database and immediately triggers a map refresh.

### 3.4 Ollama Persona Context Injection
When an interaction targets an AI entity, the backend maps their current Level and reads their `lore`. The orchestration layer scans the active entity, resolves any `Skills` their level permits, and injects their current mapped Inventory tools directly as a generated "System Message" context layer before proxying the call to the local Ollama LLM. 
*Example:* `You are The Alchemist. LORE: Transmutes raw Voice of Customer... TOOLS: Figma, Claude... CURRENT CAPABILITIES: Extract Pain Points.`

---

## 4. Current Environment Architecture
- **Root Repository Folder:** `/green-hat/projects/virtual-hq/`
- **Frontend App:** `/frontend/` running on port `8080`.
- **Backend App:** `/backend/` running on port `3001`.
- **Dependencies Structure:** Strict decoupling allows the Frontend (`twiinGG/green-hat-sanctuary`) to be deployed statically upon Vercel, and the Backend to be routed via an external public-facing VPS.

---

## 5. Development Roadmap Reference
1. **The Personality Soul Forge:** Implementation of dynamic radar-charts that expose Edward de Bono's 6-Thinking-Hat metrics for generating granular AI behaviors.
2. **Human Digital Twins:** Expanding the NLP architecture so selecting a Human Entity spins up their LLM-cloned "Digital Twin" mapped against their conversational historical contexts (e.g. MS365 Emails, Slack channels).
3. **Database Migration:** Deprecate `store.json` via Supabase RLS mapping for scalable enterprise deployment.
