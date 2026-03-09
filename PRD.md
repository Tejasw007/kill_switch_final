# Product Requirements Document

## KILL_SWITCH → kill_switch_final Migration

| Field        | Value                                     |
| ------------ | ----------------------------------------- |
| **Project**  | KILL_SWITCH → kill_switch_final Migration |
| **Date**     | March 9, 2026                             |
| **Status**   | Draft v0.1                                |
| **Audience** | Stakeholders, Club Leadership             |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Goals](#2-goals)
3. [Stakeholder Map](#3-stakeholder-map)
4. [Architecture Decision](#4-architecture-decision)
5. [Feature Requirements](#5-feature-requirements)
6. [Migration Phases & Milestones](#6-migration-phases--milestones)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Development Workflow](#8-development-workflow)
9. [Risk Register](#9-risk-register)
10. [Out of Scope](#10-out-of-scope)
11. [Definition of Done](#11-definition-of-done)

---

## 1. Executive Summary

KILL_SWITCH is a fully-functional multiplayer cyber-security escape room game built on a Vite/React SPA with a Node/Express backend and real-time Socket.IO infrastructure. `kill_switch_final` is a freshly scaffolded Next.js 16 App Router project intended to be the production-ready successor.

This migration is a **greenfield rebuild** inside the new framework. Zero application logic currently exists in the target. The goal is to deliver every feature of the original game — 30+ UI components, a real-time multiplayer backend, TiDB persistence, in-browser Python execution, and a full 3D environment — inside a clean, TypeScript-strict, Next.js architecture while preserving complete gameplay parity.

---

## 2. Goals

| Goal                                 | Metric                                                                      |
| ------------------------------------ | --------------------------------------------------------------------------- |
| Full feature parity with KILL_SWITCH | All 7 scoring rooms playable; admin controls functional                     |
| Zero regression on multiplayer       | Multiple teams compete simultaneously in isolated rooms                     |
| Modernized, maintainable codebase    | 100% TypeScript; no legacy JSX files                                        |
| Stable production deployment         | Uptime ≥ 99.5% during active game sessions                                  |
| Styling consistency                  | Cyber aesthetic preserved; Orbitron/JetBrains Mono fonts; neon glow palette |

---

## 3. Stakeholder Map

| Role                    | Concern                                                                        |
| ----------------------- | ------------------------------------------------------------------------------ |
| Club Organizers (Admin) | Game management: start/pause/stop, team upload, credential config, leaderboard |
| Participants (Teams)    | Smooth gameplay: login, room navigation, puzzle solving, score submission      |
| Developers              | Maintainable TypeScript codebase, fast local dev, reliable CI/CD               |
| Infrastructure          | Stable deployments: Next.js frontend on Vercel, backend on Koyeb               |

---

## 4. Architecture Decision

### 4.1 Hybrid Deployment Model

```
┌────────────────────────────────────────────────────────────────┐
│  Vercel  (kill_switch_final — Next.js 16)                      │
│                                                                 │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────────────┐ │
│  │  /  (public) │  │  /admin       │  │  /game  (SPA shell)  │ │
│  │  landing /   │  │  dashboard    │  │  all in-game views   │ │
│  │  redirect    │  │  JWT-gated    │  │  managed in state    │ │
│  └──────────────┘  └───────────────┘  └──────────────────────┘ │
└───────────────────────────┬────────────────────────────────────┘
                            │  REST + WebSocket
                            ▼
┌───────────────────────────────────────────────────────────────┐
│  Koyeb  (KILL_SWITCH/cyber-office — Express 5 + Socket.IO 4)  │
│  Unchanged from source — no backend rewrite in this migration │
└───────────────────────────┬───────────────────────────────────┘
                            │
                            ▼
           ┌────────────────────────────────┐
           │  TiDB Cloud  (MySQL-compatible) │
           │  tables: teams, players,        │
           │  admins, violations,            │
           │  credentials, game_config       │
           └────────────────────────────────┘
```

### 4.2 Routing Model

| URL            | Type                            | Description                                              |
| -------------- | ------------------------------- | -------------------------------------------------------- |
| `/`            | Next.js Server Page             | Public landing; redirects authenticated users to `/game` |
| `/login`       | Next.js Client Page             | MatrixLogin screen; team and admin auth                  |
| `/admin`       | Next.js Client Page             | AdminDashboard (JWT-admin-gated)                         |
| `/game`        | Next.js Client Page — SPA shell | All in-game views driven by React state (`currentView`)  |
| `/game/solved` | Next.js Client Page             | CaseSolvedScreen with rank and time stats                |

### 4.3 Environment Variables

| Variable                                   | Scope                       | Value                                   |
| ------------------------------------------ | --------------------------- | --------------------------------------- |
| `NEXT_PUBLIC_BACKEND_URL`                  | Frontend (all environments) | Koyeb production or staging URL         |
| `JWT_SECRET`                               | Backend only                | Secret string — never exposed to client |
| `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` | Backend only                | TiDB Cloud connection credentials       |
| `ADMIN_PASSWORD`                           | Backend only                | Initial admin seed password             |

---

## 5. Feature Requirements

### 5.1 Authentication

- **Team login:** team name + USN validated against `POST /api/login/team`; JWT stored in `localStorage`
- **Admin login:** username + password against `POST /api/login/admin`; admin-role JWT stored in `localStorage`
- **Auth guard:** `/game` and `/admin` redirect to `/login` if no valid JWT present
- **SSR safety:** all `localStorage` reads inside `useEffect`; `typeof window !== 'undefined'` guards at module scope
- **Session recovery:** on page reload, JWT re-validates and game state is restored from `GET /api/gamestate` + socket reconnect

### 5.2 Game Administration (Admin Dashboard)

| Tab                   | Features                                                                                                                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Game Controls**     | Start countdown (configurable N minutes), Start Immediate, Pause, Resume, Stop, Reset All Progress                                                                                                                                                      |
| **Leaderboard**       | Live sortable table — team name, score, completion time, rank; updates via socket `leaderboard:update` event                                                                                                                                            |
| **Team Management**   | Upload teams via `.xlsx` (server-side parsing); manual register team + 4 members; add single member; reset/delete all teams                                                                                                                             |
| **Credential Config** | Live edit all 11 game credentials: `pc_room_access`, `security_lab_pin`, `server_room_pin`, `network_uplink_ip`, `pc_login_handle`, `hidden_intruder_name`, `intruder_encoded_code`, `lab_target_rmse`, dataset file references; broadcast sync on save |
| **Security Logs**     | View last 100 violation events — team name, action, endpoint, IP, timestamp                                                                                                                                                                             |

### 5.3 Story & Onboarding

- **StoryIntro:** typewriter-animated mission briefing displayed once per session immediately after first login
- **MatrixLogin:** full animated boot sequence — canvas Matrix rain background, geo-locate simulation, network trace animation, team/admin auth forms, countdown display if game is in `COUNTDOWN` state before `LIVE`

### 5.4 2D Game World

Component: `CyberSecurityOffice`

- Top-down interactive office map (~968 lines of logic)
- 5 interactive hotspot zones with Framer Motion animated affordances
- Room-unlock gating: doors only open after correct PIN or credential is submitted
- Artifact pickup and inventory tracking (`collectArtifact`, `hasArtifact`)
- In-game notifications overlay: progress events, team sync events, door state changes
- Real-time teammate progress: rooms visually update as teammates solve them via `team:sync` socket events

### 5.5 3D Game World

Component: `OfficeSimulation3D` — loaded via `next/dynamic` with `ssr: false`

**Environment:**

- React Three Fiber canvas with procedural textures and animated point lights
- Holographic floor plane, Digital Rain (600 instanced falling particles), room partitions, animated door meshes
- `OfficeLayout`, `OfficeWorkstations`, `CyberLighting`, `HolographicFloor`, `FloatingLabel`

**Character & Movement (`CharacterController`):**

- WASD + arrow key movement, mouse-drag camera, Q/E rotation
- Sprinting, jumping, gravity simulation
- Collision bounds (19-unit radius)
- Proximity detection for all 5 stations; triggers puzzle overlays on close approach
- Door interaction triggers tied to room unlock state

**Multiplayer Avatars (`OtherPlayers`):**

- Full humanoid mesh per remote player (body, head, arms, legs)
- Smooth interpolated position/rotation from volatile socket packets
- Deterministic color palette assigned by socket ID hash
- Floating name tags

**HUD & Effects:**

- `CyberHUD`: mini radar, crosshair reticle, mission status overlay, decoding text animation
- `ThreatEffects`: camera shake + red ambient light driven by ThreatLevel (from `useThreatStore`)
- `MobileControls`: virtual joystick (left) + camera swipe area (right), visible only in 3D mode on touch devices
- Quality toggle: low / medium / high post-processing (`@react-three/postprocessing`)

**Transition:**

- `ModeTransition`: 550ms cinematic wipe overlay when switching 2D ↔ 3D

### 5.6 Puzzles & Rooms

| Room                   | Puzzle Mechanic                                                                                                                              | Points  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Network Hub (door)     | `PinEntryOverlay` — 6-digit PIN code derived by solving 4+ pathway devices                                                                   | 10      |
| PC Room (door)         | `PinEntryOverlay` — PIN from `pc_room_access` credential                                                                                     | 10      |
| PC Room (login)        | `PCLoginScreen` — username + password against `pc_login_handle`; `HackerBackground` canvas animation                                         | 20      |
| Security Lab (door)    | `PinEntryOverlay` — PIN from `security_lab_pin` credential                                                                                   | 10      |
| Security Lab (Python)  | `SecurityDeskScreen` — CodeMirror 6 editor with Python syntax; Pyodide in-browser execution; RMSE of cleaned CSV must meet `lab_target_rmse` | 20      |
| Server Room (door)     | `PinEntryOverlay` — PIN from `server_room_pin` credential                                                                                    | 10      |
| Server Room (intruder) | `ServerRackScreen` — decode float array from `intruder_encoded_code`; submit the correct hidden intruder name                                | 20      |
| **Total**              |                                                                                                                                              | **100** |

**Common PIN Keypad behaviour (`PinEntryOverlay`):**

- On-screen keypad + keyboard input; caps/shift display
- Exponential lockout on consecutive failures (per-room attempt count + cooldown timer)

**Data Archive / Bookshelf:**

- `DataArchive` + `Bookshelf`: in-universe cyber security reference library
- 5 books with Markdown-style content containing puzzle hints
- Available from the library room; no scoring attached

**Pathway Devices:**

- 6 interactive devices scattered through the 2D and 3D maps
- Solving ≥ 4 devices unlocks the `networkHubAccessible` flag and opens the Network Hub door sequence

**Scoring tiebreaker:**

1. Earlier `completionTime` (team hit 100 points first)
2. Earlier `lastActive` (last room solved first if simultaneous)

### 5.7 Multiplayer & Real-Time

**Architecture:**

- Socket.IO 4.x, single namespace `/`, team-isolated rooms named by `room_id`
- Transports: HTTP long-poll fallback → WebSocket upgrade

**Position sync:**

- `player:move` emits use `socket.volatile` — stale packets dropped rather than buffered
- Remote avatars interpolate smoothly between received positions

**Team sync events** (`team:sync`):

- `roomUnlocked` — door opened
- `door` — door mesh state
- `artifactId` — artifact collected
- All broadcasts relayed only to the team's Socket.IO room

**Late joiner recovery:**

- On `player:join`, server sends `team:initialProgress` (DB-persisted `completedRooms`) and `team:syncState` (in-memory accumulated state) so a reconnecting player fully recovers without a page reload

**Game state sync:**

- `gameState` event broadcast on every status change: `STOPPED`, `COUNTDOWN`, `LIVE`, `PAUSED`
- Pause/resume: `gameState.activeStartTime` shifted forward by pause duration; timer accurate for all clients

**Connection indicator:**

- `MultiplayerStatus` fixed HUD: connection dot, player count, display name, room name

### 5.8 Security & Anti-Cheat

- JWT expiry enforced server-side on all mutating endpoints
- Rate limiting: 500 req / 15 min (general), 20 req / min (strict — `/api/progress`, `/api/submit-score`)
- Violation events logged to `violations` table: `ID_MISMATCH_PROGRESS`, `IMPOSSIBLE_SPEED_PC_LOGIN`, etc.
- Admin-only endpoints protected by role assertion inside JWT payload
- Admin dashboard streams live violation events via `admin:suspicious_activity` socket event

---

## 6. Migration Phases & Milestones

### Phase 1 — Foundation (Week 1–2)

**Goal:** Working Next.js project with backend connectivity, Tailwind theme, and authentication

| Task                             | Detail                                                                                                                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `next.config.ts` setup           | COOP/COEP security headers (required for Pyodide `SharedArrayBuffer`); DiceBear `api.dicebear.com` in `images.remotePatterns`; webpack GLSL rule (`raw-loader`)                                         |
| Tailwind v3 → v4 theme port      | Migrate entire `tailwind.config.js` custom theme to CSS `@theme` block in `globals.css`: color palette (`neon-cyan`, `neon-green`, `cyber-*`), glow box-shadows, `pulse-glow` + `matrix-fall` keyframes |
| Custom CSS port                  | Port `src/index.css` (765 lines) and `ui-enhancements.css` into `app/globals.css`; verify `@layer` behaviour under Tailwind v4                                                                          |
| Fonts                            | Add Orbitron, JetBrains Mono, Silkscreen, Rubik Glitch to `app/layout.tsx` via `next/font/google`                                                                                                       |
| `SimulationContext` (TypeScript) | Define `SimulationContextValue` interface (~50 properties); implement `SimulationProvider` with socket integration pointing to `NEXT_PUBLIC_BACKEND_URL`; all `localStorage` reads in `useEffect`       |
| Engine files                     | Copy `engine/missionEngine.ts`, `engine/threatEngine.ts`, `store/useThreatStore.ts` — already TypeScript                                                                                                |
| `/login` route                   | Port `MatrixLogin` to TSX; wire team login and admin login to backend; on success store JWT and redirect                                                                                                |
| Env config                       | `.env.local` template with `NEXT_PUBLIC_BACKEND_URL=http://localhost:3005`                                                                                                                              |

**Milestone:** Team and admin can log in; JWT stored; `GET /api/gamestate` response visible in browser

---

### Phase 2 — Core Game Loop (Week 2–4)

**Goal:** `/game` route fully playable in 2D mode; all 7 rooms scoreable

| Task               | Detail                                                                                                               |
| ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `/game` SPA shell  | Scaffold route with `SimulationContext` provider; `currentView` state drives all view rendering                      |
| Onboarding screens | Port `StoryIntro`, `MultiplayerStatus`, `ModeTransition`                                                             |
| 2D office map      | Port `CyberSecurityOffice` — hotspots, door gating, artifact interactions, notifications overlay                     |
| PIN keypad         | Port `PinEntryOverlay` — on-screen keypad, exponential lockout, cooldown display                                     |
| Network Hub        | Port `NetworkHubOverlay`, `NetworkHubScreen`                                                                         |
| PC Room            | Port `PCLoginScreen`, `HackerBackground`                                                                             |
| Library            | Port `DataArchive`, `Bookshelf` — 5-book viewer                                                                      |
| Server Room        | Port `ServerRackScreen` — float array display, intruder name input                                                   |
| Security Lab       | Port `SecurityDeskScreen`: CodeMirror 6 + Pyodide (`dynamic` import, `'use client'`, `ssr: false`); CSV upload flows |
| Victory screen     | Port `CaseSolvedScreen`                                                                                              |
| Socket wiring      | All `team:sync`, `player:progress`, `leaderboard:update` events fully functional                                     |

**Milestone:** Full game playable in 2D mode; multiple teams compete; all 100 points awardable

---

### Phase 3 — 3D Mode (Week 4–6)

**Goal:** 3D office environment fully functional with feature parity to source

| Task            | Detail                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Dependencies    | Add `@react-three/fiber`, `@react-three/drei`, `three`, `@react-three/postprocessing`, `postprocessing` to `package.json` |
| SSR safety      | All 3D components get `'use client'`; `OfficeSimulation3D` loaded via `next/dynamic({ ssr: false })`                      |
| Scene geometry  | Port `OfficeLayout`, `OfficeWorkstations`, `Workstation`, `CyberLighting`, `HolographicFloor`, `FloatingLabel`            |
| Particles       | Port `DigitalRain` (600-instance falling particle system)                                                                 |
| GLSL shader     | Port `matrixRainShader.js` — processed via webpack `raw-loader` rule added in Phase 1                                     |
| Character       | Port `CharacterController` — WASD, mouse camera, collision, proximity triggers, door interactions, mobile input           |
| Remote avatars  | Port `OtherPlayers` — humanoid mesh, interpolated movement, name tags, socket-ID color hashing                            |
| HUD             | Port `CyberHUD` — radar, reticle, mission overlay                                                                         |
| Threat effects  | Port `ThreatEffects.tsx` — already TypeScript; wire to `useThreatStore`                                                   |
| Mobile controls | Port `MobileControls` — virtual joystick + swipe area                                                                     |
| Quality toggle  | Low / medium / high post-processing tiers; UI toggle in HUD                                                               |

**Milestone:** Full 3D office navigable; all 5 puzzle stations reachable by walking; teammate avatars visible; threat effects active

---

### Phase 4 — Admin & Operations (Week 6–7)

**Goal:** Admin can run a complete game event from the UI without touching the server directly

| Task                  | Detail                                                                                                                                               |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/admin` route        | Scaffold admin route with JWT admin-role guard; redirect to `/login` if not admin                                                                    |
| Admin Dashboard       | Port all 5 tabs of `AdminDashboard`                                                                                                                  |
| Excel team upload     | Move SheetJS parsing to a Next.js API Route (`/api/admin/upload-teams`) — server-side only to avoid client bundle bloat                              |
| CSV + Python upload   | Wire dirty dataset, ground truth, and Python cleaner upload flows through Next.js API Routes proxied to backend                                      |
| Socket admin controls | `admin:startCountdown`, `admin:startImmediate`, `admin:pauseGame`, `admin:resumeGame`, `admin:stopGame`, `admin:resetProgress` all emittable from UI |
| Live leaderboard      | Subscribe to `leaderboard:update` socket event in Admin Dashboard                                                                                    |
| Security Logs tab     | Poll `GET /api/violations` + stream `admin:suspicious_activity` socket event                                                                         |

**Milestone:** Organizer can upload teams, configure credentials, start/pause/stop game, and monitor leaderboard without any CLI access

---

### Phase 5 — Hardening & Launch (Week 7–8)

**Goal:** Production-ready; first live event successfully run from `kill_switch_final`

| Task                   | Detail                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Env variable audit     | Confirm all `VITE_*` references removed; all public vars use `NEXT_PUBLIC_*`         |
| Concurrent load test   | End-to-end test with ≥ 5 simultaneous teams                                          |
| Bundle analysis        | Run `@next/bundle-analyzer`; verify SheetJS, Pyodide, Three.js not in initial bundle |
| Mobile QA              | iOS Safari 17, Android Chrome 120 — both 2D and 3D modes                             |
| Security headers audit | COOP/COEP correct for Pyodide; CSP scoped to known origins                           |
| Metadata               | Update `app/layout.tsx` title, description, OG tags                                  |
| Firebase removal       | Remove `firebase` package and `src/utils/seedFirebase.js` (unused at runtime)        |
| Smoke test backend     | Confirm Koyeb deployment unchanged; `GET /` health check passes; TiDB pool connects  |
| Tag release            | `git tag v1.0.0` on `kill_switch_final` main                                         |
| Decommission           | Take `KILL_SWITCH/cyber-office` Koyeb deployment offline                             |

**Milestone:** Live game event completed with zero critical bugs; KILL_SWITCH retired

---

## 7. CI/CD Pipeline

```
Developer Push / PR
       │
       ▼
┌────────────────────────────────────────────┐
│  GitHub Actions — CI                       │
│                                            │
│  1. npm ci                                 │
│  2. tsc --noEmit     (strict type check)   │
│  3. eslint           (eslint.config.mjs)   │
│  4. next build       (production build)    │
└────────────────────────────────────────────┘
       │ Pass
       ▼
┌────────────────────────────────────────────┐
│  Vercel Preview Deploy                     │
│                                            │
│  • Auto-deploys on every PR                │
│  • Unique preview URL per branch           │
│  • NEXT_PUBLIC_BACKEND_URL →               │
│    Koyeb staging endpoint                  │
└────────────────────────────────────────────┘
       │ PR approved + merged to main
       ▼
┌────────────────────────────────────────────┐
│  Vercel Production Deploy                  │
│                                            │
│  • Auto-triggered on merge to main         │
│  • NEXT_PUBLIC_BACKEND_URL →               │
│    Koyeb production endpoint               │
│  • Instant rollback via Vercel dashboard   │
└────────────────────────────────────────────┘


Backend (KILL_SWITCH/cyber-office — unchanged):

       │ Push to backend branch
       ▼
┌────────────────────────────────────────────┐
│  Koyeb CI (Docker)                         │
│                                            │
│  • Dockerfile builds on push               │
│  • Health check: GET /  → 200 OK           │
│  • TiDB connection validated before        │
│    routing traffic to new instance         │
└────────────────────────────────────────────┘
```

### GitHub Actions Workflow (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: kill_switch_final

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: kill_switch_final/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Type check
        run: npx tsc --noEmit

      - name: Lint
        run: npx eslint .

      - name: Build
        run: npx next build
        env:
          NEXT_PUBLIC_BACKEND_URL: ${{ secrets.NEXT_PUBLIC_BACKEND_URL }}
```

---

## 8. Development Workflow

```
                  ┌────────────────────────┐
                  │   Feature Branch        │
                  │   git checkout -b       │
                  │   feat/<name>  off main │
                  └────────────┬───────────┘
                               │
          ┌────────────────────▼────────────────────┐
          │  Local Development                       │
          │                                          │
          │  Terminal A — Frontend                   │
          │  cd kill_switch_final                    │
          │  npm run dev          → :3000            │
          │                                          │
          │  Terminal B — Backend (unchanged)        │
          │  cd KILL_SWITCH/cyber-office             │
          │  node server.js       → :3005            │
          │                                          │
          │  kill_switch_final/.env.local:           │
          │  NEXT_PUBLIC_BACKEND_URL=                │
          │  http://localhost:3005                   │
          └────────────────────┬────────────────────┘
                               │
                    Component built & tested locally
                               │
                               ▼
                  ┌────────────────────────┐
                  │  Pull Request          │
                  │  → CI runs (type,      │
                  │    lint, build)        │
                  │  → Vercel Preview      │
                  │    deploy auto-fires   │
                  │  → Manual QA on        │
                  │    preview URL         │
                  └────────────┬───────────┘
                               │ Approved
                               ▼
                  ┌────────────────────────┐
                  │  Merge to main         │
                  │  → Vercel Production   │
                  │    auto-deploys        │
                  └────────────────────────┘
```

### Branch Naming Convention

| Prefix   | Use Case                    | Example                   |
| -------- | --------------------------- | ------------------------- |
| `feat/`  | New component or feature    | `feat/matrix-login`       |
| `fix/`   | Bug fix                     | `fix/pin-lockout-timer`   |
| `chore/` | Config, deps, tooling       | `chore/tailwind-v4-theme` |
| `phase/` | Phase-level tracking branch | `phase/2-game-loop`       |

---

## 9. Risk Register

| Risk                                                         | Severity          | Mitigation Strategy                                                                                                              |
| ------------------------------------------------------------ | ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Socket.IO incompatible with Vercel serverless functions      | 🔴 Critical       | Backend stays on Koyeb as a persistent Express process — no serverless sockets                                                   |
| React Three Fiber crashes on SSR                             | 🔴 Critical       | All 3D components marked `'use client'`; `OfficeSimulation3D` loaded via `next/dynamic({ ssr: false })`                          |
| Pyodide requires `SharedArrayBuffer` (COOP/COEP headers)     | 🔴 Critical       | Set `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` in `next.config.ts` headers block |
| Tailwind v3 → v4 breaking changes in theme and `@layer`      | 🟠 High           | Port entire custom theme in Phase 1 before any component work begins; test utilities in isolation                                |
| 30 JSX components → strict TypeScript (no inferred types)    | 🟠 High           | Define `SimulationContextValue` interface first; all components typed against it; treat TS errors as blocking                    |
| `localStorage` reads during SSR throw `ReferenceError`       | 🟠 High           | All JWT reads inside `useEffect`; add `typeof window !== 'undefined'` guard at module scope                                      |
| React 18 → React 19 behavioral differences                   | 🟠 High           | Test `startTransition`, `Suspense`, and context mutation patterns explicitly after migration; check React 19 migration guide     |
| GLSL shader not processed by Next.js bundler                 | 🟡 Medium         | Add `raw-loader` webpack rule in `next.config.ts`; ensure rule applies before other loaders                                      |
| SheetJS (~1 MB) inflates client bundle                       | 🟡 Medium         | Move Excel parsing to a Next.js API Route (server-side); never import SheetJS in client components                               |
| DiceBear avatar images blocked by Next.js image optimization | 🟡 Medium         | Add `{ protocol: 'https', hostname: 'api.dicebear.com' }` to `images.remotePatterns` in `next.config.ts`                         |
| Firebase package dependency (unused at runtime)              | 🟢 Low            | Remove `firebase` from `package.json` and delete `src/utils/seedFirebase.js` in Phase 5 cleanup                                  |
| Framer Motion import path changed in v11+                    | 🟢 Low            | Verify import from `motion/react` vs `framer-motion` after installing the package                                                |
| Dual ORM pattern (Sequelize + raw mysql2) on backend         | 🟢 Low / Deferred | Out of scope for this migration; document as tech debt for a future backend refactor                                             |

---

## 10. Out of Scope

The following items are explicitly **not** part of this migration:

| Item                                  | Reason                                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Firebase integration                  | Package exists in source but is unused at runtime; no Firebase features in the game                    |
| `scripts/seed_firestore.js`           | Firebase seeder — no Firebase target                                                                   |
| Backend refactor or ORM consolidation | The Sequelize + mysql2 dual-ORM pattern on Koyeb stays as-is; deferred to a future backend-only sprint |
| New gameplay features or new rooms    | Scope is parity, not expansion                                                                         |
| Native mobile application             | Web responsive is sufficient; no React Native work planned                                             |
| Multi-region database replication     | Single TiDB Cloud instance is sufficient for event scale                                               |

---

## 11. Definition of Done

### Per-Phase Completion Criteria

A phase is complete when **all** of the following are true:

1. All tasks listed for that phase are implemented in `kill_switch_final`
2. `npx tsc --noEmit` passes with **zero** type errors
3. `npx eslint .` passes with **zero** errors
4. `npx next build` succeeds and produces a valid production build
5. A manual QA session confirms feature parity with the equivalent feature in `KILL_SWITCH/cyber-office`
6. The feature is verified on the Vercel Preview deploy pointing at the live Koyeb backend

### Migration Completion Criteria

The migration is considered **complete** when:

1. All 5 phases are done per the criteria above
2. A live game event has been run end-to-end from `kill_switch_final` (teams upload → credential config → countdown → gameplay → scoring → results) with no critical bugs
3. `kill_switch_final` is tagged `v1.0.0` on the `main` branch
4. The `KILL_SWITCH/cyber-office` deployment on Koyeb is decommissioned
5. The migration is documented in the project `README.md`

---

## Appendix A — Component Inventory

| Component             | Source File                              | Migration Phase | Complexity |
| --------------------- | ---------------------------------------- | --------------- | ---------- |
| `MatrixLogin`         | `src/components/MatrixLogin.jsx`         | Phase 1         | High       |
| `SimulationContext`   | `src/context/SimulationContext.jsx`      | Phase 1         | Very High  |
| `StoryIntro`          | `src/components/StoryIntro.jsx`          | Phase 2         | Low        |
| `MultiplayerStatus`   | `src/components/MultiplayerStatus.jsx`   | Phase 2         | Low        |
| `ModeTransition`      | `src/components/ModeTransition.jsx`      | Phase 2         | Low        |
| `CyberSecurityOffice` | `src/components/CyberSecurityOffice.jsx` | Phase 2         | High       |
| `PinEntryOverlay`     | `src/components/PinEntryOverlay.jsx`     | Phase 2         | Medium     |
| `NetworkHubOverlay`   | `src/components/NetworkHubOverlay.jsx`   | Phase 2         | Low        |
| `NetworkHubScreen`    | `src/components/NetworkHubScreen.jsx`    | Phase 2         | Low        |
| `PCLoginScreen`       | `src/components/PCLoginScreen.jsx`       | Phase 2         | Medium     |
| `HackerBackground`    | `src/components/HackerBackground.jsx`    | Phase 2         | Medium     |
| `DataArchive`         | `src/components/DataArchive.jsx`         | Phase 2         | Medium     |
| `Bookshelf`           | `src/components/Bookshelf.jsx`           | Phase 2         | Medium     |
| `ServerRackScreen`    | `src/components/ServerRackScreen.jsx`    | Phase 2         | Medium     |
| `SecurityDeskScreen`  | `src/components/SecurityDeskScreen.jsx`  | Phase 2         | Very High  |
| `CaseSolvedScreen`    | `src/components/CaseSolvedScreen.jsx`    | Phase 2         | Low        |
| `OfficeSimulation3D`  | `src/components/OfficeSimulation3D.jsx`  | Phase 3         | Very High  |
| `CharacterController` | `src/components/CharacterController.jsx` | Phase 3         | Very High  |
| `OtherPlayers`        | `src/components/OtherPlayers.jsx`        | Phase 3         | High       |
| `CyberHUD`            | `src/components/CyberHUD.jsx`            | Phase 3         | Medium     |
| `MobileControls`      | `src/components/MobileControls.jsx`      | Phase 3         | Medium     |
| `OfficeLayout`        | `src/components/OfficeLayout.jsx`        | Phase 3         | High       |
| `OfficeWorkstations`  | `src/components/OfficeWorkstations.jsx`  | Phase 3         | Medium     |
| `Workstation`         | `src/components/Workstation.jsx`         | Phase 3         | Medium     |
| `CyberLighting`       | `src/components/CyberLighting.jsx`       | Phase 3         | Medium     |
| `HolographicFloor`    | `src/components/HolographicFloor.jsx`    | Phase 3         | Medium     |
| `FloatingLabel`       | `src/components/FloatingLabel.jsx`       | Phase 3         | Low        |
| `DigitalRain`         | `src/components/DigitalRain.jsx`         | Phase 3         | Medium     |
| `ThreatEffects`       | `src/components/3d/ThreatEffects.tsx`    | Phase 3         | Low        |
| `AdminDashboard`      | `src/components/AdminDashboard.jsx`      | Phase 4         | High       |

---

## Appendix B — API & Socket Reference

### REST Endpoints (Backend — unchanged on Koyeb)

| Method | Path                        | Auth        | Description                        |
| ------ | --------------------------- | ----------- | ---------------------------------- |
| GET    | `/api/gamestate`            | —           | Current game status object         |
| POST   | `/api/login/admin`          | —           | Admin credentials → JWT            |
| POST   | `/api/login/team`           | —           | Team name + USN → JWT              |
| GET    | `/api/credential/:key`      | —           | Single credential lookup           |
| GET    | `/api/credentials/all`      | —           | All credentials as flat object     |
| POST   | `/api/credential/update`    | JWT (admin) | Bulk upsert credentials            |
| POST   | `/api/progress`             | JWT         | Record room completion             |
| POST   | `/api/submit-score`         | JWT         | Submit final score, compute rank   |
| GET    | `/api/teams`                | —           | All teams with scores (sorted)     |
| POST   | `/api/teams/upload`         | —           | Bulk upload teams from parsed data |
| POST   | `/api/teams/register`       | —           | Register team + 4 members          |
| POST   | `/api/teams/add`            | —           | Add single member to a team        |
| DELETE | `/api/teams/reset`          | JWT (admin) | Delete all teams                   |
| POST   | `/api/teams/reset-progress` | JWT (admin) | Reset all progress + game state    |
| POST   | `/api/upload-dirty`         | JWT         | Upload dirty CSV dataset           |
| POST   | `/api/upload-truth`         | JWT         | Upload ground truth CSV            |
| POST   | `/api/upload-cleaner`       | JWT         | Upload Python cleaner script       |
| POST   | `/api/run-cleaner`          | JWT         | Execute Python cleaner → RMSE      |
| GET    | `/api/violations`           | —           | Last 100 security violation logs   |

### Socket.IO Events

**Server → Client:**

| Event                       | Payload                                                              | Description                             |
| --------------------------- | -------------------------------------------------------------------- | --------------------------------------- |
| `gameState`                 | `{status, countdownEndTime, activeStartTime, …}`                     | Game state on every change + on connect |
| `player:joined`             | Player data object                                                   | New player joined the room              |
| `player:moved`              | `{id, p, r, m, s, t}`                                                | Remote player position (volatile)       |
| `players:existing`          | Map of player objects                                                | Current room occupants on join          |
| `player:left`               | socket ID                                                            | Player disconnected                     |
| `player:progress`           | `{roomKey, levelId}`                                                 | Teammate completed a room               |
| `team:sync`                 | `{type, roomKey/door/artifactId}`                                    | Door, unlock, artifact state change     |
| `team:initialProgress`      | Array of room key strings                                            | Restored completed keys from DB on join |
| `team:syncState`            | `{networkHubStarted, roomUnlocked, doors, artifacts, completedKeys}` | Full in-memory state on join            |
| `leaderboard:update`        | `{id, teamName, score, lastRoom, timestamp}`                         | Score changed                           |
| `admin:credentials_synced`  | Full credentials object                                              | Admin saved credential update           |
| `admin:rmse_updated`        | `{rmse}`                                                             | Python cleaner execution result         |
| `admin:suspicious_activity` | `{teamName, userId, action, endpoint, timestamp}`                    | Violation logged                        |
| `admin:game_reset`          | —                                                                    | Admin reset all progress                |

**Client → Server:**

| Event                  | Sender | Action                                                 |
| ---------------------- | ------ | ------------------------------------------------------ |
| `admin:startCountdown` | Admin  | Start N-minute countdown then auto-LIVE                |
| `admin:startImmediate` | Admin  | Force-start game immediately                           |
| `admin:pauseGame`      | Admin  | Pause game; freeze timer                               |
| `admin:resumeGame`     | Admin  | Resume; adjust start time by pause duration            |
| `admin:stopGame`       | Admin  | Stop game entirely                                     |
| `admin:resetProgress`  | Admin  | Reset DB + in-memory + game state                      |
| `player:join`          | Player | Join room; receive existing players + initial progress |
| `player:move`          | Player | Position update (volatile)                             |
| `player:progress`      | Player | Persist + broadcast room completion                    |
| `team:sync`            | Player | Relay state change to teammates                        |

---

## Appendix C — Database Schema Reference

```sql
-- Admins
CREATE TABLE admins (
  id        INT AUTO_INCREMENT PRIMARY KEY,
  username  VARCHAR(255) UNIQUE NOT NULL,
  password  VARCHAR(255) NOT NULL,
  role      VARCHAR(50) DEFAULT 'admin'
);

-- Teams
CREATE TABLE teams (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  teamName       VARCHAR(255) UNIQUE NOT NULL,
  room_id        VARCHAR(255) UNIQUE NOT NULL,   -- e.g. "ROOM_TEAM_01"
  is_locked      BOOLEAN DEFAULT FALSE,
  avatar         VARCHAR(50),                     -- "hacker_1" through "hacker_12"
  members        JSON,                            -- [{playerName, usn}, ...]
  completedRooms JSON,                            -- ["HUB_PIN","PC_DOOR",...]
  roomTimestamps JSON,                            -- {roomKey: ISOString, ...}
  completionTime DATETIME,
  createdAt      DATETIME DEFAULT CURRENT_TIMESTAMP,
  lastActive     DATETIME DEFAULT CURRENT_TIMESTAMP,
  usn            VARCHAR(255)
);

-- Players (legacy — superseded by teams.members JSON)
CREATE TABLE players (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  team_id    INT REFERENCES teams(id) ON DELETE CASCADE,
  usn        VARCHAR(255) NOT NULL DEFAULT 'UNKNOWN',
  playerName VARCHAR(255),
  joined_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Security violations
CREATE TABLE violations (
  id        INT AUTO_INCREMENT PRIMARY KEY,
  teamName  VARCHAR(255),
  userId    VARCHAR(255),
  action    VARCHAR(255),
  endpoint  VARCHAR(255),
  ipAddress VARCHAR(255),
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Game state and secrets
CREATE TABLE game_config (
  config_key   VARCHAR(255) PRIMARY KEY,
  config_value JSON
);

-- Dynamic credentials (managed via Admin Dashboard)
CREATE TABLE credentials (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  key_name   VARCHAR(255) UNIQUE NOT NULL,
  key_value  TEXT,
  created_at DATETIME,
  updated_at DATETIME
);
```

**Active credential keys:** `pc_room_access`, `security_lab_pin`, `server_room_pin`, `network_uplink_ip`, `pc_login_handle`, `hidden_intruder_name`, `intruder_encoded_code`, `lab_target_rmse`, `dirty_dataset_file`, `truth_dataset_file`, `cleaning_script_file`
