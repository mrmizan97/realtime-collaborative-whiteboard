# Canvasly

A real-time collaborative whiteboard: several people draw on one infinite canvas, their edits merge without conflicts, and the board keeps working offline.

Canvasly is a TypeScript monorepo with three parts: a Next.js app (UI, auth, room API), a small Node WebSocket server that syncs Yjs documents, and a shared package with the database schema, validation and JWT helpers. The hard part is distributed state. Many clients edit the same document over unreliable connections, so the app uses a CRDT (Yjs) instead of last-write-wins. It also gives each user an undo stack that never touches other people's edits, and it enforces read-only access inside the binary sync protocol, not just in the UI.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Yjs](https://img.shields.io/badge/Yjs-CRDT-F0DB4F)
![Node.js](https://img.shields.io/badge/Node.js-20-5FA04E?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

## Highlights

- **CRDT document model.** Each shape is a nested `Y.Map` inside a top-level `shapes` map, and z-order lives in a separate `Y.Array`. If one person moves a shape while another recolors it, both changes survive. See [`apps/web/src/lib/yjs/doc.ts`](apps/web/src/lib/yjs/doc.ts).
- **A sync server I wrote myself, about 450 lines.** [`apps/realtime`](apps/realtime/src) speaks the y-websocket binary protocol using `ws` and `y-protocols`. It keeps active rooms in memory, rate-limits presence messages to 60 per second per connection, and writes a full-state snapshot to Postgres (`bytea`) after 50 updates or 2 seconds, whichever comes first.
- **Access control at the socket.** The web app checks the room ACL in Postgres and signs a room-scoped HS256 JWT (`sub`, `room`, `role`) with `jose`. The realtime server verifies it during the HTTP upgrade and answers `401` before the WebSocket handshake completes. For viewers it drops every sync-step-2 and update message, so read-only access holds even against a modified client. See [`server.ts`](apps/realtime/src/server.ts) and [`room.ts`](apps/realtime/src/room.ts).
- **Per-user undo.** Local edits are tagged with a `LOCAL_ORIGIN` symbol, and the `Y.UndoManager` only tracks that origin, so Ctrl+Z never reverts a teammate's work. See [`undo.ts`](apps/web/src/lib/yjs/undo.ts).
- **Offline-first.** `y-indexeddb` loads the local copy before the socket connects. Edits made offline sync through the Yjs state-vector handshake on reconnect. A banner shows the reconnecting and offline states, and signing out clears the local room caches. See [`provider.ts`](apps/web/src/lib/yjs/provider.ts) and [`lib/offline`](apps/web/src/lib/offline).
- **Custom Canvas 2D renderer.** A `requestAnimationFrame` loop runs outside React and redraws only when the document or viewport changes. It culls off-screen shapes with a quadtree and scales for `devicePixelRatio`. Hit-testing is rotation-aware, and each shape module provides both `draw` and `toSvg`. See [`lib/canvas`](apps/web/src/lib/canvas) and [`lib/shapes`](apps/web/src/lib/shapes).
- **WebRTC calls without a signaling server.** Audio and video calls use a peer-to-peer mesh. Offers, answers and ICE candidates travel in Yjs awareness state over the existing socket. See [`lib/webrtc`](apps/web/src/lib/webrtc).

## Architecture

```mermaid
flowchart LR
  subgraph browser["Browser"]
    ui["React UI + Zustand"]
    doc["Y.Doc"]
    idb[("IndexedDB")]
    canvas["Canvas 2D renderer"]
    ui --> doc
    doc --> canvas
    doc <--> idb
  end

  subgraph web["apps/web (Next.js)"]
    api["NextAuth + /api/rooms/*"]
  end

  subgraph rt["apps/realtime (Node + ws)"]
    room["Room: in-memory Y.Doc + awareness"]
  end

  pg[("PostgreSQL")]

  ui -->|"1. GET /api/rooms/:slug/token"| api
  api -->|"ACL check"| pg
  doc <-->|"2. WebSocket: Yjs sync + awareness"| room
  room -->|"snapshots, update_log"| pg
```

Opening a room takes two steps. First the browser asks the Next.js app for a token: the app checks the room ACL and returns a JWT scoped to that room and role. Then the browser opens a WebSocket to the realtime server. The server verifies the token, loads the room's latest snapshot into memory if it isn't already there, and relays Yjs updates and presence between peers. Both apps import the Drizzle schema and JWT helpers from `packages/shared`, so the token format and table definitions exist in one place.

| Endpoint | What it does |
|---|---|
| `POST /api/rooms` | Create a room, optionally from a template |
| `GET /api/rooms/mine` | Rooms you own or belong to |
| `PATCH` / `DELETE /api/rooms/:slug` | Rename, change visibility, delete (owner) |
| `GET /api/rooms/:slug/members` | List members |
| `POST` / `PATCH` / `DELETE /api/rooms/:slug/members` | Invite by email, change role, remove (owner) |
| `GET /api/rooms/:slug/snapshots` | Latest 50 snapshots |
| `POST /api/rooms/:slug/snapshots/:id/restore` | Restore a snapshot (owner or editor) |
| `GET /api/rooms/:slug/token` | Room-scoped JWT for the socket, valid 4 hours |
| `ws://<realtime>/<roomId>?token=…&room=…` | Yjs sync and awareness (binary) |
| `GET /healthz`, `GET /metrics` (realtime) | Liveness and Prometheus text metrics |

## Tech stack

| Layer | Tech |
|---|---|
| Web app | Next.js 15 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 3, Radix UI Dialog, lucide-react |
| Client state | Zustand 5 |
| Collaboration | Yjs, y-websocket, y-indexeddb, y-protocols |
| Rendering | HTML Canvas 2D, custom renderer (no canvas library) |
| Calls | WebRTC mesh (browser APIs, STUN only) |
| Auth | NextAuth v5 beta, JWT sessions; optional Google OAuth; dev-only email + password (bcryptjs) |
| Realtime server | Node.js, ws, y-protocols, lib0, Pino |
| Database | PostgreSQL 16 (Docker Compose), Drizzle ORM + drizzle-kit migrations |
| Validation and tokens | Zod, jose |
| Tooling | pnpm workspaces, tsx |

## Features

**Canvas**
- 12 tools, each with a one-key shortcut: select `V`, pan `H`, rectangle `R`, ellipse `O`, line `L`, arrow `A`, connector `C`, pen `P`, text `T`, sticky note `S`, frame `F`, image `I`.
- Click, Shift-click or drag a marquee to select. Move, resize and rotate (Shift snaps to 15°), with snap guides to other shapes' edges and centers.
- Connectors attach to shapes and follow them when they move. Dragging a frame moves the shapes inside it.
- Group, duplicate, bring to front and send to back from the context menu, plus a layers panel.
- Text and sticky notes render inline `**bold**` and `*italic*`.
- Ctrl/Cmd + scroll zooms around the cursor (10% to 400%). Also: fit to content, a minimap you can click to jump, a command palette (Ctrl/Cmd+K) and a shortcut sheet (`?`).
- Undo with Ctrl/Cmd+Z, redo with Ctrl/Cmd+Shift+Z.

**Collaboration**
- Live cursors with names and a stable color per user. Cursor updates are throttled to 30 per second in the browser.
- Presence avatars. Click one to follow that person's viewport.
- Comments on a shape, stored in the shared Yjs document.
- Emoji reactions that float up on everyone's screen.
- Audio and video calls.

**Rooms and access**
- Sign-in is required. Roles are owner, editor and viewer. Rooms are private, unlisted or public, and signed-in non-members can view unlisted and public rooms.
- New rooms can start from 8 templates (blank, retro, mind map, flowchart, kanban, user journey, SWOT, empathy map).
- Owners can rename a room, change its visibility, invite by email, change roles, remove members and delete the room.
- Version history lists recent snapshots and can restore one.

**Export**
- PNG (1x, 2x or 3x, optional transparent background) or SVG, for the whole canvas or the selection. Export runs in the browser.

## Getting started

**Prerequisites:** Node.js 20.6 or newer (the dev scripts use `--env-file`), pnpm 9, and Docker for the local Postgres.

```bash
git clone https://github.com/mrmizan97/realtime-collaborative-whiteboard.git
cd realtime-collaborative-whiteboard
cp .env.example .env                   # defaults match docker-compose.yml
pnpm run setup                         # install, start Postgres, generate + run migrations, seed
pnpm --filter @canvasly/shared build   # the apps import this package from its dist/ output
```

Use `pnpm run setup`, not `pnpm setup`. Plain `pnpm setup` is pnpm's own command for configuring `PNPM_HOME`.

On Windows, `cmd.exe` needs `copy .env.example .env` instead of `cp`. The `setup` script also calls `sleep`, which `cmd.exe` doesn't have, so run the steps one at a time. Give Postgres a few seconds after `db:up`:

```bash
pnpm install
pnpm db:up
pnpm db:generate
pnpm db:migrate
pnpm db:seed
```

Start both servers in separate terminals (or run `pnpm dev` to start both in one):

```bash
pnpm dev:realtime   # ws://localhost:4000
pnpm dev:web        # http://localhost:3000
```

Check that it worked: `curl http://localhost:4000/healthz` prints `ok`. Then open <http://localhost:3000/sign-in>.

### Environment

Both apps read the root `.env`.

| Variable | Used by | Purpose |
|---|---|---|
| `DATABASE_URL` | web, realtime, db scripts | Postgres connection (port 5432 in `docker-compose.yml`) |
| `JWT_SECRET` | web, realtime | Signs and verifies room tokens. Must be the same for both apps |
| `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, `AUTH_TRUST_HOST` | web | NextAuth settings |
| `DEV_CREDENTIALS_LOGIN` | web | `true` turns on email + password login for the seeded users. Use it for local dev only |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | web | Optional. Turns on Google sign-in |
| `NEXT_PUBLIC_REALTIME_URL` | web | Socket URL (default `ws://localhost:4000`) |
| `REALTIME_PORT` | realtime | Listen port (default `4000`) |

`.env.example` also lists `EMAIL_SERVER`, `EMAIL_FROM` and `REALTIME_ORIGIN`, but no code reads them yet.

### Seeded data (local dev only)

| Account | Password |
|---|---|
| `admin@canvasly.dev` (admin) | `admin123` |
| `alice@canvasly.dev`, `bob@canvasly.dev`, `carol@canvasly.dev` | `user123` |

To change these defaults, set `SEED_ADMIN_PASSWORD` and `SEED_USER_PASSWORD` before you run `pnpm db:seed`.

| Room | Visibility | Owner | Members |
|---|---|---|---|
| `/r/team-retro` | unlisted | admin | alice (editor), bob (editor), carol (viewer) |
| `/r/design-sprint` | private | alice | admin (editor), bob (viewer) |
| `/r/public-demo` | public | admin | none, so other signed-in users get viewer access |

**Try it:**
1. Sign in as admin in one browser and as alice in another (or a private window). Open `/r/team-retro` in both.
2. Draw in one window and watch the other update.
3. Stop `pnpm dev:realtime` and keep drawing in both windows. The banner switches to "Reconnecting…".
4. Start the server again. Both windows sync and end up with the same board.
5. Sign in as carol (viewer). The toolbar locks the drawing tools, and the server drops any write she sends.

### Useful scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Run the web and realtime dev servers together |
| `pnpm build` | Build every workspace |
| `pnpm db:up` / `pnpm db:down` | Start or stop the Postgres container |
| `pnpm db:migrate` | Apply Drizzle migrations |
| `pnpm db:seed` | Insert or refresh the seed users and rooms |
| `pnpm db:reset` | Delete all rows from every table |
| `pnpm db:studio` | Open Drizzle Studio |

## Tests

There is no automated test suite yet. Playwright end-to-end tests are planned (see the milestones in [`BRD.md`](BRD.md)). For now, the type check covers every workspace:

```bash
pnpm typecheck
```

## Project structure

```
.
├── apps/
│   ├── web/            # Next.js app: pages, room API, auth, canvas, Yjs client, WebRTC
│   └── realtime/       # Node ws server: Yjs sync, presence, snapshots, metrics
├── packages/
│   └── shared/         # Drizzle schema + migrations, Zod schemas, JWT helpers, seed scripts
├── context/            # per-domain design notes (backend/, frontend/)
├── BRD.md              # requirements, non-functional targets, milestones
├── docker-compose.yml  # local Postgres 16
└── .env.example
```

## Design decisions and trade-offs

- **Yjs instead of OT or a hosted sync service.** Yjs handles the merge logic. Using `y-protocols` directly keeps the server small, and it can inspect every message. That is how viewer writes get dropped.
- **A separate socket server.** Next.js route handlers are request/response. Long-lived sockets and in-memory documents run in their own Node process, so the web app stays stateless.
- **A signed token instead of database lookups on connect.** The realtime server never queries users or members. It trusts the JWT. The trade-off: a role change takes effect the next time the user opens the room, and the 4-hour token isn't refreshed while the page stays open.
- **Full-state snapshots in `bytea`.** A snapshot is just `Y.encodeStateAsUpdate(doc)`, and history is the list of snapshot rows. The trade-off: every snapshot stores the whole document, and old rows aren't pruned yet. Images are stored inline as data URLs, which makes snapshots bigger.
- **Canvas 2D over DOM/SVG or WebGL.** One draw function per shape type serves both the live canvas and PNG export.
- **Known gaps:**
  - Every update is appended to `update_log`, but a cold start loads only the latest snapshot. The log isn't replayed.
  - Restore writes an old snapshot as the newest row. Yjs merges instead of overwriting, so a client that still has newer state in IndexedDB will bring that state back when it reconnects.
  - The realtime server runs as a single node.

### What I'd do next

These come from the plans in the repo:

- Replay `update_log` when a room loads, and do the snapshot write and log cleanup in one transaction ([`context/backend/persistence.md`](context/backend/persistence.md)).
- Scale the realtime server past one node with Redis pub/sub fan-out and sticky routing ([`context/backend/realtime.md`](context/backend/realtime.md)).
- Add Playwright end-to-end tests, error tracking and a performance pass against the targets in [`BRD.md`](BRD.md) (milestone M6).

The per-domain notes in [`context/`](context/README.md) were written while planning. Where they differ from the code, the code is current.

## Author

Built by [@mrmizan97](https://github.com/mrmizan97).
