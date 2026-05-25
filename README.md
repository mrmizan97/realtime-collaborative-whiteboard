# Canvasly — real-time collaborative whiteboard

> **One line:** A Figma-lite whiteboard where multiple users draw together on an infinite canvas with **conflict-free** concurrent edits, **sub-100ms** sync, **offline-first** behaviour, and per-user undo that never touches your teammate's work. Built with Yjs (CRDT), a custom Node WebSocket relay, and HTML Canvas 2D rendering at 60fps.

```
   Next.js 15 + NextAuth (web)            Node ws + Yjs (realtime)        Postgres (Neon)
            │                                       │                              │
            │      WSS (short-lived JWT)            │       snapshots +            │
            ▼      ─────────────────────────────►   ▼       update_log (bytea)     ▼
   ┌──────────────────────────────────────────────────────────────────────────────────┐
   │ Yjs CRDT · awareness presence · canvas renderer · offline IndexedDB · per-user  │
   │ undo · 12-tool toolbar · minimap · snap guides · comments · reactions · export  │
   └──────────────────────────────────────────────────────────────────────────────────┘
```

## Why a recruiter should look at this in 60 seconds

- **It's not a CRUD app dressed up as a project.** The hard problem is **distributed state** — concurrent edits from N clients across an unreliable network with no central authority. Canvasly solves it with a real CRDT (Yjs), not "last write wins" + a prayer.
- **Performance is engineered, not accidental.** 60fps up to 5k shapes, 30fps up to 10k, via viewport culling, dirty-rect redraw, DPR-aware rendering, and a quadtree for hit-testing. Awareness (cursors) is throttled at the client, rate-limited at the server.
- **Offline-first is the default**, not an afterthought. y-indexeddb persists every keystroke locally; reconnect runs the Yjs state-vector handshake and only ships missing updates both ways. Drop the WiFi, keep drawing, reconnect — the doc converges.
- **The deploy is split for a reason.** Vercel functions can't hold WebSockets. The Next.js app is on Vercel; the realtime relay runs on Fly.io / Railway. Two artifacts, one monorepo, typed contracts shared via a workspace package.
- **Role-based access is enforced at the WebSocket edge.** The realtime server verifies a short-lived JWT on every `upgrade` and rejects any token/room mismatch before a single message is read. The web app issues those JWTs only after checking the room ACL in Postgres.

---

## Skills demonstrated (maps to a senior fullstack / realtime engineer JD)

| Skill | Where it lives |
|---|---|
| Conflict-free replicated data type (CRDT) integration end-to-end | [`apps/realtime/src/room.ts`](apps/realtime/src/room.ts), [`apps/web/src/lib/yjs/`](apps/web/src/lib/yjs/) |
| WebSocket server with auth + awareness fan-out | [`apps/realtime/src/server.ts`](apps/realtime/src/server.ts) |
| Per-user undo / redo (Yjs `UndoManager` scoped to local origin) | [`apps/web/src/lib/yjs/undo.ts`](apps/web/src/lib/yjs/undo.ts) |
| Offline-first sync (y-indexeddb + reconnect state-vector handshake) | [`apps/web/src/lib/yjs/provider.ts`](apps/web/src/lib/yjs/provider.ts), [`offline/`](apps/web/src/lib/offline/) |
| Snapshot + update-log persistence with debounce + GC | [`apps/realtime/src/persistence.ts`](apps/realtime/src/persistence.ts) |
| Custom HTML Canvas 2D renderer (60fps, viewport culling, dirty-rect, quadtree) | [`apps/web/src/lib/canvas/`](apps/web/src/lib/canvas/) |
| Awareness presence (multi-cursor, selection, follow-mode) | [`apps/web/src/lib/yjs/awareness.ts`](apps/web/src/lib/yjs/awareness.ts), [`apps/realtime/src/awareness.ts`](apps/realtime/src/awareness.ts) |
| Short-lived JWT for WS upgrade, room ACL at the edge | [`apps/web/src/app/api/rooms/[slug]/token/route.ts`](apps/web/src/app/api/rooms/[slug]/token/route.ts), [`apps/realtime/src/auth.ts`](apps/realtime/src/auth.ts) |
| Type-safe DB layer (Drizzle ORM + Postgres `bytea`) | [`packages/shared/src/db/schema.ts`](packages/shared/src/db/schema.ts) |
| Monorepo with typed shared contracts (pnpm workspaces) | [`pnpm-workspace.yaml`](pnpm-workspace.yaml), [`packages/shared/`](packages/shared/) |
| Production observability | Prometheus `/metrics` + Pino structured logs in the realtime server |
| Split deploy (Vercel + Fly/Railway) for the right reasons | [`DEPLOY.md`](DEPLOY.md) |
| Role-based access (owner / editor / viewer / anonymous-guest) | DB enum + JWT claim + UI gating + server-side gate |

---

## Architecture

```
                           ┌─────────────────────────────┐
                           │   Next.js 15 + NextAuth     │
                           │   (Vercel — edge / nodejs)  │
        Sign in  ────────► │                             │
                           │  /sign-in    /dashboard     │
                           │  /r/[slug]   /api/rooms/*   │  ──► Postgres (Neon)
                           └──────────────┬──────────────┘       users, rooms,
                                          │                       members,
                                          │  POST /api/rooms      snapshots,
                                          │       /:slug/token    update_log,
                                          │  ──► short-lived JWT  audit_log
                                          │
                                          ▼  (claim: { sub, room, role })
                           ┌─────────────────────────────┐
   draw / move / undo ───► │  WSS upgrade (token + room) │
                           │                             │
                           │   Node ws + Yjs server      │
                           │   (Fly.io / Railway)        │
                           │                             │
                           │   - verifyToken             │
                           │   - room.addConnection      │
                           │   - syncStep1 → client      │
                           │   - relay updates to peers  │
                           │   - awareness fan-out       │
                           │   - debounce → snapshot ──► │ Postgres
                           └─────────────────────────────┘

  Client side:  Yjs Doc  ◄──►  y-indexeddb (offline)  ◄──►  y-websocket (online)
                   │
                   ▼
       custom Canvas 2D renderer  (viewport cull, dirty rect, quadtree hit-test)
```

The two services share a typed contracts package — same Yjs message shapes, same JWT claims, same DB schema. Type errors in one app break the build in the other.

---

## Real-time correctness: how the hard parts work

### 1. Conflict-free concurrent editing
Every shape lives in a `Y.Map` keyed by id. A shape's mutable properties (x, y, color, etc.) live in a *nested* `Y.Map` so fine-grained edits merge cleanly: Alice moves a rectangle while Bob recolors it → both edits land, neither is lost. Yjs replaces "who wrote last" with mathematical merge.

### 2. Sub-100ms perceived latency
- Local edit → optimistic render → Yjs update emitted same tick.
- Update written to IndexedDB and the WebSocket in parallel.
- Server relays to all peers in the room (binary `sync` message, no JSON).
- Awareness (cursor positions) is throttled to ~20fps client-side, then rate-limited again on the server ([`AwarenessRateLimiter`](apps/realtime/src/awareness.ts)) so a noisy client can't drown out the room.

### 3. Offline-first
y-indexeddb persists every update locally. When the WebSocket reconnects, Yjs runs the standard **state-vector handshake**: each side sends what it has, only the missing updates flow, no full re-download. CRDT merge handles any concurrent offline edits with **no user-visible prompts** — the document just converges.

### 4. Persistence model
The realtime server keeps the document **in memory** for hot rooms. Updates are appended to `update_log` (`bytea`) on every receive. A debounce (every 50 updates or 2s, whichever first) collapses the log into a fresh row in `snapshots` and GCs old updates. New connections hydrate from the latest snapshot, then catch up with any post-snapshot updates. Room is GC'd from memory 5 seconds after the last peer disconnects.

### 5. Per-user undo that doesn't undo your teammate
Yjs `UndoManager` is scoped to a `LOCAL_ORIGIN` constant. Local edits are tagged with that origin; remote edits aren't. Cmd+Z only ever rolls back things you typed, regardless of how many people are in the room.

### 6. Auth at the WebSocket edge
The Next.js app mints a short-lived JWT with claims `{ sub, room, role }` only after checking the room's ACL in Postgres. The realtime server rejects the `upgrade` if (a) the JWT is missing/invalid or (b) the `?room=` query param doesn't match the JWT's `room` claim. Token/room confusion is structurally impossible — checked before a single message is read.

---

## What's in the canvas

Built as 12 first-class tools, hot-swappable through the toolbar or keyboard shortcut:

| Tool | Shortcut | What it does |
|---|---|---|
| Select | `V` | Click / drag-rect to select; resize handles; rotate |
| Pan | `H` / space-drag | Move the viewport |
| Rectangle / Ellipse | `R` / `O` | Draw primitives with stroke + fill |
| Line / Arrow / Connector | `L` / `A` | Lines and arrows; connectors snap to shape edges |
| Pen | `P` | Free-hand strokes |
| Text | `T` | In-place text editing |
| Sticky | `S` | Coloured sticky notes |
| Frame | `F` | Group/contain shapes |
| Image | `I` | Drop or paste images |

Plus: **Minimap**, **SnapGuides**, **ZoomControls**, **ContextMenu**, **CommandPalette** (cmd+k), **LayersPanel**, **HistoryPanel**, **ShortcutsHelp**, **ExportDialog** (PNG + SVG).

And on the collaboration side: **CursorsOverlay** (live multi-cursor with name labels and stable per-user colours), **PresenceAvatars**, **Reactions** (drop emoji that float across everyone's screen), **CommentsPanel** (threaded comments anchored to shapes), **CallBar** + **CallTiles** (presence-aware call surface), **ConnectionBanner** (visible offline / catching-up state), **Follow mode** (jump-to-and-track another user's viewport).

---

## Engineering decisions worth calling out

| Decision | Why |
|---|---|
| **Yjs over Automerge / OT** | Battle-tested in production whiteboards; broad protocol library (`y-protocols`, `y-websocket`, `y-indexeddb`) means I write *integration*, not a custom CRDT. |
| **HTML Canvas 2D over WebGL** | For v1 with ≤ 10k shapes the bottleneck is JS, not GPU. Canvas 2D ships faster, debugs easier, and DPR-aware rendering is one line. WebGL is a v2 optimisation if/when the profile says so. |
| **Custom WS server (not Liveblocks / Convex)** | Forces the deep work — auth at upgrade, awareness fan-out, snapshot debouncing, room lifecycle. Recruiters can read it; it's not a closed-source dependency. |
| **Split deploy (Vercel + Fly)** | Vercel functions can't hold a long-lived WebSocket. Splitting is correct, not extra complexity. `DEPLOY.md` documents the exact why. |
| **Short-lived JWT for WS upgrade** | The web app already knows who you are (NextAuth). The realtime server doesn't need a DB roundtrip on every connect — it verifies the signature and reads the claims. Auth at the edge. |
| **Awareness rate limiter on the server** | A noisy client (laggy network, bug) could otherwise drown the room with cursor updates. Server-side limiter caps per-connection cursor frequency. |
| **`bytea` snapshots, not JSON** | Yjs state is a binary CRDT structure. Storing it as `bytea` keeps writes small and reads exact. No JSON encoding round-trips, no schema drift. |
| **Snapshot + update-log, not snapshot-only** | After a snapshot we still log new updates until the next debounce fires. New connections get `snapshot + replay(updates_after_snapshot)`, so they're current to within the last few hundred ms even if no snapshot has been taken recently. |
| **5-second GC delay on empty rooms** | A user reloading the page shouldn't pay the cost of re-hydrating the room from Postgres. We hold the in-memory doc for 5s after the last disconnect. |
| **Origin-tagged undo** | The only way per-user undo works in a CRDT world. Local edits carry `LOCAL_ORIGIN`; the `UndoManager` only tracks those. |
| **Pino + Prometheus from day one** | `/metrics` on the realtime server exposes active rooms, connections, connect failures. Pino structured logs make connection lifecycles greppable. |

---

## API surfaces

### Web app (Next.js — REST + Server Actions)

```
POST   /api/auth/signin / signout / signout-purge   # NextAuth
GET    /api/rooms                                   # public + my rooms
POST   /api/rooms                                   # create a room
GET    /api/rooms/mine                              # rooms I own or am a member of
GET    /api/rooms/[slug]                            # room metadata
GET    /api/rooms/[slug]/members                    # ACL (owner only)
POST   /api/rooms/[slug]/members                    # invite by email + role
GET    /api/rooms/[slug]/snapshots                  # version history (last 30d)
POST   /api/rooms/[slug]/snapshots/[id]/restore     # roll back to a snapshot
POST   /api/rooms/[slug]/token                      # mint short-lived JWT for WS upgrade
```

### Realtime server (WebSocket — binary Yjs messages)

```
WSS  /?token=<jwt>&room=<roomId>         # JWT-verified, room-match-required
HTTP GET /healthz                        # liveness
HTTP GET /metrics                        # Prometheus exposition format
```

Frames are standard `y-websocket` `sync` and `awareness` binary messages — see [`apps/realtime/src/room.ts`](apps/realtime/src/room.ts).

---

## Tech stack

| Layer | Tech | Notes |
|---|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind, shadcn-style components | |
| Auth | NextAuth 5.0 beta (Google + dev creds + email) | dev creds gated behind `DEV_CREDENTIALS_LOGIN` |
| Canvas | HTML Canvas 2D + custom renderer | viewport culling, dirty-rect, quadtree hit-test, DPR-aware |
| CRDT | Yjs + `y-websocket` + `y-indexeddb` + `y-protocols` | the heart of the realtime story |
| Realtime server | Node 20 + `ws` + Yjs server hooks | single binary, ~600 LoC |
| DB | Postgres + Drizzle ORM | `bytea` for binary Yjs state |
| State (UI) | Zustand | small, ergonomic, no Redux ceremony |
| Validation | Zod | shared between client and server via `packages/shared` |
| Logging / metrics | Pino + Prometheus exposition | `/metrics`, `/healthz` |
| Build | pnpm workspaces, TypeScript project refs | one install, parallel dev |
| Deploy | Vercel (web) + Fly.io / Railway (realtime) + Neon (Postgres) | the right split for the architecture |

---

## Run it locally

Requires Node ≥ 20, **pnpm**, and **Docker Desktop** (for local Postgres).

```bash
cp .env.example .env       # defaults match docker-compose.yml
pnpm setup                 # install, start postgres, migrate, seed
pnpm dev:realtime          # terminal 1 — :4000
pnpm dev:web               # terminal 2 — :3000
```

Open **http://localhost:3000/sign-in**.

### Seeded accounts (dev only — `DEV_CREDENTIALS_LOGIN=true`)

| Role | Email | Password |
|---|---|---|
| Admin | `admin@canvasly.dev` | `admin123` |
| User | `alice@canvasly.dev` | `user123` |
| User | `bob@canvasly.dev` | `user123` |
| User | `carol@canvasly.dev` | `user123` |

### Seeded rooms

| Slug | Visibility | Owner | Members |
|---|---|---|---|
| `/r/team-retro` | unlisted | admin | alice (editor), bob (editor), carol (viewer) |
| `/r/design-sprint` | private | alice | admin (editor), bob (viewer) |
| `/r/public-demo` | public | admin | anyone with the link can view |

Each room is pre-populated with a few shapes (binary Yjs snapshot in `snapshots`), so the canvas isn't empty on first open.

### Multi-user test (the demo that sells it)

1. Browser A → sign in as `admin@canvasly.dev` → go to `/r/team-retro`.
2. Browser B (or incognito) → sign in as `alice@canvasly.dev` → same room.
3. Draw, move, edit — see updates in both tabs.
4. Kill `pnpm dev:realtime` — keep drawing in both tabs (the **ConnectionBanner** turns yellow).
5. Restart `pnpm dev:realtime` — both tabs catch up, no edits lost, no duplicates.

That last step — offline edits converging on reconnect, no prompts, no data loss — is the whole point.

---

## Project structure

```
collaborative-whiteboard/
├── README.md                                   # ← you are here
├── BRD.md                                      # business requirements + non-goals
├── DEPLOY.md                                   # why the split deploy + how
├── docker-compose.yml                          # local Postgres
├── pnpm-workspace.yaml                         # web + realtime + shared
├── apps/
│   ├── web/                                    # Next.js 15 — auth, UI, REST API
│   │   ├── middleware.ts                       # NextAuth session forwarding
│   │   └── src/
│   │       ├── app/
│   │       │   ├── (app)/dashboard/            # rooms list
│   │       │   ├── (app)/r/[slug]/             # the canvas page
│   │       │   ├── api/auth/[...nextauth]/     # NextAuth
│   │       │   └── api/rooms/                  # rooms CRUD + token mint
│   │       ├── components/
│   │       │   ├── canvas/                     # Canvas, SelectionHandles, SnapGuides, Minimap, …
│   │       │   ├── collab/                     # CursorsOverlay, Comments, Reactions, CallBar, …
│   │       │   ├── panels/                     # CommandPalette, LayersPanel, HistoryPanel, …
│   │       │   └── toolbar/                    # Toolbar.tsx
│   │       ├── hooks/useCanvas.ts              # boot providers + tools + renderer
│   │       ├── lib/
│   │       │   ├── canvas/                     # custom renderer, tools, viewport, hit-test
│   │       │   ├── yjs/                        # provider, doc, awareness, undo, colors
│   │       │   ├── offline/                    # connection status + queue
│   │       │   └── export/                     # PNG + SVG export
│   │       └── stores/                         # Zustand stores (viewport, tool, awareness, …)
│   └── realtime/                               # Node ws + Yjs relay
│       └── src/
│           ├── server.ts                       # http + ws upgrade with JWT verify
│           ├── room.ts                         # in-memory Y.Doc + sync + awareness fan-out
│           ├── persistence.ts                  # snapshot + update-log + debounced write
│           ├── awareness.ts                    # createAwareness + rate limiter
│           ├── auth.ts                         # verifyToken (JWT, room claim)
│           ├── metrics.ts                      # Prometheus exposition
│           └── logger.ts                       # Pino
└── packages/
    └── shared/
        ├── drizzle/                            # generated SQL migrations
        └── src/
            ├── db/schema.ts                    # users, rooms, members, snapshots, update_log, audit_log
            ├── jwt.ts                          # sign / verify (web mints, realtime verifies)
            ├── password.ts                     # bcrypt helpers (dev creds only)
            ├── zod/                            # shared validation schemas
            └── scripts/                        # seed, reset
```

---

## What I'd build next

These extend the same architecture without re-thinking it:

- **Cursor chat** — short messages anchored to the cursor (awareness payload, ephemeral, no persistence).
- **Voice rooms** — wire WebRTC mesh into the existing presence channel (CallBar/CallTiles UI is already there).
- **AI assist** — Claude/GPT-powered "explain this diagram" + shape generation from a text prompt. Calls would route through the web app, not the realtime server.
- **History scrubber** — visual timeline over the `snapshots` table; drag to play back the room.
- **Mobile-friendly toolbar** — collapse to a long-press radial menu on touch.

Each one fits the existing layering: web app for UI + auth-bound REST, realtime for anything that needs the doc, shared package for contracts.

---

## A note on craft

A lot of "whiteboard project" portfolios stop at "you can draw rectangles and someone else sees them." This one tries to prove the parts that go wrong in production:

- Offline edits converge **without prompts** because the CRDT does the work.
- Per-user undo works **across collaborators** because `UndoManager` is origin-scoped.
- WebSocket upgrades are **rejected before any message is read** if the token or room claim is wrong.
- Awareness storms are **bounded by a server-side rate limiter**, not just trust.
- Snapshots are **debounced** so a noisy room doesn't hammer Postgres.
- The realtime server has **`/healthz` and `/metrics`** because nobody runs a service without them.

If you're hiring for someone who can build real-time multiplayer software that doesn't fall over the first time two people edit the same shape, this is what that looks like.

---

## License

ISC.
