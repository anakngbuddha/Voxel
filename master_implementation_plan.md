# Master Implementation Plan: Voxel Office Coworking App

Save this specification as `PROJECT_PLAN.md` in the root of your repository and instruct your AI IDE to execute it **one phase at a time**, verifying compilation and runtime behavior before moving to the next phase.

---

## 1. Architecture & Strict Free-Tier Constraints

Instruct the AI IDE to obey these architectural boundaries so the entire stack runs at **$0/month** with zero paid APIs or subscriptions:

* **Frontend (`frontend/`):** React 18 + TypeScript + Vite + Tailwind CSS + Three.js (`@react-three/fiber`, `@react-three/drei`) + Zustand. Deployed to **Vercel (Hobby Free Tier)**.
* **Backend (`backend/`):** Rust (`axum` + `tokio` + `sqlx` + `dashmap`). Uses `rustls` (no OpenSSL dependency) and compiles via **GitHub Actions** into a minimal Docker image pushed to **GitHub Container Registry (GHCR)**, deployed to **Render (Free Web Service, 512 MB RAM)**.
* **Database:** PostgreSQL hosted on **Neon** or **Supabase** (Free Tier). Do **not** use Render's free PostgreSQL (it expires after 30 days).
* **In-Memory Realtime State:** Stored in Rust `DashMap` structures inside the `axum` process (no Redis required for MVP).
* **Office Jukebox Audio:** Uses the free **YouTube IFrame Player API** + YouTube public `oEmbed` endpoint (`https://www.youtube.com/oembed?url=...&format=json`) for metadata. Do **not** use Spotify APIs (requires Premium accounts for playback).
* **Cold-Start UX:** Render's free tier spins down after 15 minutes of inactivity (~45–60s wake time). The frontend must display an interactive *"Unlocking the office doors..."* loading overlay while polling `/health` until the backend responds.

---

## 2. Monorepo Directory Structure

```text
voxel-office/
├── .github/
│   └── workflows/
│       └── deploy-backend.yml      # Builds Rust binary, pushes Docker image to GHCR
├── backend/
│   ├── Cargo.toml
│   ├── Dockerfile                  # Minimal runtime image (~30MB)
│   ├── migrations/
│   │   └── 001_init.sql
│   └── src/
│       ├── main.rs                 # Axum router, CORS, health check, DB pool
│       ├── config.rs               # Environment variables loader
│       ├── models.rs               # SQLx DB structs & API DTOs
│       ├── game_logic.rs           # XP math, level perks, pet stages, birthday checks
│       ├── state.rs                # DashMap room state, avatar positions, jukebox queue
│       ├── routes/
│       │   ├── mod.rs
│       │   ├── auth.rs             # Guest/Username + PIN or Supabase JWT verification
│       │   ├── offices.rs          # List/create offices, schedule meetings
│       │   └── tasks.rs            # Daily tasks, Pomodoro completion, water intake
│       └── ws/
│           ├── mod.rs
│           ├── protocol.rs         # Strongly-typed ClientMsg & ServerMsg enums
│           └── handler.rs          # WebSocket room loop, movement, jukebox, events
└── frontend/
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── types/
        │   └── protocol.ts         # Mirrors Rust protocol.rs types
        ├── store/
        │   └── useOfficeStore.ts   # Zustand store for WebSocket, players, jukebox, XP
        ├── components/
        │   ├── scene/
        │   │   ├── OfficeCanvas.tsx    # Orthographic R3F Canvas & lighting
        │   │   ├── VoxelRoom.tsx       # Grid floor, walls, desks, pantry, meeting glass
        │   │   ├── VoxelAvatar.tsx     # Procedural 3D voxel human + animations + party hat
        │   │   ├── VoxelPet.tsx        # Egg -> Baby -> Juvenile -> Adult desk pet
        │   │   └── CelebrationProps.tsx # 3D Voxel Cake, banner, confetti particles
        │   ├── hud/
        │   │   ├── TopBar.tsx          # Level bar, XP progress, streak, room switcher
        │   │   ├── DeskDrawer.tsx      # Daily tasks, Pomodoro timer, water tumbler log
        │   │   ├── JukeboxDrawer.tsx   # YouTube URL input, queue, vote-skip, hidden IFrame
        │   │   ├── MeetingModal.tsx    # Book conference room slots & view agenda
        │   │   └── RoomChat.tsx        # Live room chat + celebration toast cards
        │   └── AvatarCreatorModal.tsx  # Customize skin, hair, outfit, tumbler, pet type
        └── App.tsx
```

---

## 3. PostgreSQL Database Schema (`backend/migrations/001_init.sql`)

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(32) UNIQUE NOT NULL,
    passcode_hash TEXT NOT NULL,
    avatar_config JSONB NOT NULL DEFAULT '{"skin":"#f1c27d","hair":"#2c1b18","shirt":"#3b82f6","pants":"#1e293b","tumbler":"#06b6d4"}',
    xp INT NOT NULL DEFAULT 0,
    level INT NOT NULL DEFAULT 1,
    pet_type VARCHAR(16) NOT NULL DEFAULT 'cat',       -- 'cat' | 'shiba' | 'capybara' | 'slime'
    pet_stage INT NOT NULL DEFAULT 0,                  -- 0: Egg, 1: Baby, 2: Juvenile, 3: Adult
    birthday_mmdd VARCHAR(5),                          -- Format 'MM-DD', nullable
    water_count_today INT NOT NULL DEFAULT 0,
    last_active_date DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE offices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID REFERENCES users(id) ON DELETE SET NULL,
    name VARCHAR(64) NOT NULL,
    theme VARCHAR(32) NOT NULL DEFAULT 'cozy_loft',
    is_public BOOLEAN NOT NULL DEFAULT TRUE,
    layout_json JSONB NOT NULL DEFAULT '{"gridSize":16,"desks":[]}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE daily_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(140) NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    xp_awarded BOOLEAN NOT NULL DEFAULT FALSE,
    task_date DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE meetings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    office_id UUID NOT NULL REFERENCES offices(id) ON DELETE CASCADE,
    host_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(100) NOT NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_tasks_user_date ON daily_tasks(user_id, task_date);
CREATE INDEX idx_meetings_office_time ON meetings(office_id, starts_at, ends_at);

-- Seed 1 default public coworking office
INSERT INTO offices (name, theme, is_public, layout_json)
VALUES (
    'Main Street Voxel Loft',
    'cozy_loft',
    TRUE,
    '{"gridSize":16,"pantry":[2,2],"jukebox":[13,2],"meetingRoom":{"min":[10,10],"max":[15,15]}}'
);
```

---

## 4. Game Mechanics, Progression & Sync Rules

### A. XP, Leveling & Pet Evolution (`game_logic.rs`)
* **Level Formula:** $\text{level} = \lfloor\sqrt{\text{xp} / 50}\rfloor + 1$ (Level 1 = 0 XP, Level 2 = 50 XP, Level 4 = 450 XP, Level 8 = 2,450 XP, Level 15 = 9,800 XP).
* **XP Awards (Enforced Server-Side):**
  * Complete 25-min Pomodoro session: **+50 XP** (sets character state to `typing` during timer).
  * Complete a daily task: **+20 XP** (once per task via `xp_awarded` flag).
  * Log water tumbler refill: **+10 XP** (capped at 8 refills per day; triggers character walk to pantry).
  * Click celebration cake / send kudos: **+25 XP** (capped at once per celebrant per day).
* **Pet Stage Unlock Thresholds:**
  * $\text{level} \in [1, 3]$: `pet_stage = 0` (**Voxel Egg** sitting on user's desk corner)
  * $\text{level} \in [4, 7]$: `pet_stage = 1` (**Baby Pet** idle animation on desk)
  * $\text{level} \in [8, 14]$: `pet_stage = 2` (**Juvenile Pet** paces along desk edge)
  * $\text{level} \ge 15$: `pet_stage = 3` (**Adult Pet** follows avatar to the pantry)
* **Level Privileges:**
  * **Level 1+:** Queue max **1** song in jukebox at a time.
  * **Level 4+:** Queue max **3** songs + unlock custom tumbler/outfit palettes.
  * **Level 8+:** **Daily DJ Priority Pass** (bump 1 song to next-up once per day).
  * **Level 15+:** Unlock `POST /api/offices` to create custom private/public offices.

### B. Collaborative YouTube Jukebox Sync
1. User submits a YouTube URL (`youtube.com/watch?v=ID` or `youtu.be/ID`).
2. Backend extracts the 11-character `video_id`, validates it, fetches title/thumbnail via `https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v={id}&format=json`, and pushes a `TrackItem` to `RoomState.jukebox_queue`.
3. When a track starts, backend sets `current_track = Some(ActiveTrack { track, started_at_ms: now_ms })`.
4. Frontend receives `JukeboxSync`, computes `offsetSec = Math.max(0, (Date.now() - started_at_ms) / 1000)`, and calls `ytPlayer.loadVideoById({ videoId, startSeconds: offsetSec })`.
5. **Vote-Skip:** When `skip_votes.len() * 2 >= active_users.len()`, advance immediately to the next track in `jukebox_queue`.

### C. Automated Birthday & Anniversary Events
* On every `JoinRoom` event, the backend checks all members registered in that office (or currently online) against today's `MM-DD`:
  * **Birthday:** `user.birthday_mmdd == Some(today_mmdd)`
  * **Anniversary:** `user.created_at` matches today's `MM-DD` and `current_year > created_year` (or exact 30-day milestone).
* If any active celebrant exists, `RoomState.active_celebrations` includes their `{ user_id, username, event_type }`.
* Frontend automatically renders a **3D Voxel Party Hat** on those avatars and spawns a **3D Voxel Cake** on the conference table. Clicking the cake emits `TriggerCelebration { target_user_id }`, broadcasting a room-wide confetti burst and awarding +25 XP.

---

## 5. Typed WebSocket Protocol (`backend/src/ws/protocol.rs` & `frontend/src/types/protocol.ts`)

Both Rust (`#[serde(tag = "type", content = "payload")]`) and TypeScript must use this exact discriminated union:

```typescript
// Client -> Server
export type ClientMsg =
  | { type: "JoinRoom"; payload: { office_id: string; user_id: string } }
  | { type: "MoveAvatar"; payload: { x: number; z: number } }
  | { type: "SetActionState"; payload: { state: "idle" | "walking" | "typing" | "drinking" | "meeting" } }
  | { type: "SendChat"; payload: { text: string } }
  | { type: "QueueSong"; payload: { youtube_url: string; priority?: boolean } }
  | { type: "VoteSkipSong" }
  | { type: "SongEnded"; payload: { video_id: string } }
  | { type: "TriggerCelebration"; payload: { target_user_id: string } };

// Server -> Client
export type ServerMsg =
  | { type: "RoomSnapshot"; payload: RoomSnapshotData }
  | { type: "PlayerJoined"; payload: PlayerPresence }
  | { type: "PlayerLeft"; payload: { user_id: string } }
  | { type: "PlayerMoved"; payload: { user_id: string; x: number; z: number } }
  | { type: "PlayerStateChanged"; payload: { user_id: string; state: string } }
  | { type: "ChatMessage"; payload: { id: string; user_id: string; username: string; text: string; is_system: boolean; ts: number } }
  | { type: "JukeboxSync"; payload: JukeboxState }
  | { type: "XpUpdated"; payload: { user_id: string; xp: number; level: number; pet_stage: number; reason: string } }
  | { type: "CelebrationBurst"; payload: { from_username: string; target_user_id: string; target_username: string; event_type: "birthday" | "anniversary" } }
  | { type: "ErrorToast"; payload: { message: string } };
```

---

## 6. Phased AI IDE Execution Prompts

Feed these prompts sequentially to your AI IDE:

### Phase 1: Backend Scaffold, DB & Auth/Task REST APIs
> "Create the `backend/` Rust crate using `axum`, `tokio`, `sqlx` (with `tls-rustls` and `postgres`), `dashmap`, `serde`, `tower-http`, and `chrono`. Implement `migrations/001_init.sql`, `config.rs`, `models.rs`, and `game_logic.rs` from `PROJECT_PLAN.md`. Build REST endpoints for `POST /api/auth/login` (auto-registers or verifies username + passcode), `GET/POST /api/tasks`, `PATCH /api/tasks/:id/complete` (awards +20 XP), `POST /api/habits/pomodoro` (+50 XP), `POST /api/habits/water` (+10 XP, max 8/day), `GET/POST /api/offices` (enforce Level 15+ for creation), and `GET/POST /api/meetings`. Ensure `cargo check` passes cleanly."

### Phase 2: Realtime WebSocket Room, Jukebox & Celebration Engine
> "Implement `backend/src/state.rs`, `ws/protocol.rs`, and `ws/handler.rs` using `axum::extract::ws` and `DashMap`. Support `JoinRoom`, `MoveAvatar`, `SetActionState`, `SendChat`, `QueueSong` (fetching metadata via YouTube oEmbed and enforcing level queue limits), `VoteSkipSong`, `SongEnded` (deduplicated by `video_id`), and `TriggerCelebration` (checking `birthday_mmdd` and `created_at` anniversaries and awarding +25 XP once per day). Wire `/ws` into `main.rs` and verify with `cargo check`."

### Phase 3: 3D Isometric Voxel Office Scene (`frontend/`)
> "Initialize `frontend/` with Vite, React, TypeScript, Tailwind CSS, Zustand, `three`, `@react-three/fiber`, and `@react-three/drei`. Build `OfficeCanvas.tsx`, `VoxelRoom.tsx`, `VoxelAvatar.tsx`, `VoxelPet.tsx`, and `CelebrationProps.tsx` using procedural box geometries (`BoxGeometry`) with crisp toon/standard shading and an `OrthographicCamera` isometric view. Clicking floor tiles smoothly interpolates the local avatar to `(x, z)`. Render distinct animations for `idle`, `walking`, `typing` (at desk), `drinking` (at pantry), and `meeting`, plus the desk pet stage (0=Egg, 1=Baby, 2=Juvenile, 3=Adult), party hats, and conference-table birthday cake."

### Phase 4: Productivity HUD, YouTube Jukebox & Full Sync
> "Build `useOfficeStore.ts` and the HUD components (`TopBar.tsx`, `DeskDrawer.tsx`, `JukeboxDrawer.tsx`, `MeetingModal.tsx`, `RoomChat.tsx`, and `AvatarCreatorModal.tsx`). Connect the WebSocket client with auto-reconnect and a Render cold-start wake-up screen. Embed the YouTube IFrame Player API inside `JukeboxDrawer.tsx` so joining a room seeks to `(Date.now() - started_at_ms) / 1000`. Connect task check-offs, Pomodoro timers, water refills, and cake clicks to both REST and WebSocket actions."

---

## 7. Free-Tier CI/CD & Deployment Config (`Dockerfile` & GitHub Actions)

Include these exact files so Render deploys pre-built Rust binaries in 20 seconds without hitting free-tier build memory or minute limits:

### `backend/Dockerfile`
```dockerfile
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY target/release/voxel-office-backend /app/server
COPY migrations /app/migrations
EXPOSE 8080
CMD ["/app/server"]
```

### `.github/workflows/deploy-backend.yml`
```yaml
name: Build and Push Rust Backend
on:
  push:
    branches: [main]
    paths: ["backend/**"]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
        with:
          workspaces: backend
      - name: Build release binary
        working-directory: backend
        run: cargo build --release
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: backend
          push: true
          tags: ghcr.io/${{ github.repository_owner }}/voxel-office-backend:latest
```

---

## 8. Final Setup Checklist

1. **Neon / Supabase:** Create a free PostgreSQL database and copy the `DATABASE_URL` connection string.
2. **Render:** Create a **Free Web Service** -> select **Deploy an existing image from a registry** -> point to `ghcr.io/<your-github-username>/voxel-office-backend:latest`, set `DATABASE_URL` and `FRONTEND_ORIGIN` environment variables, and copy the Render deploy hook URL to trigger automatic redeploys from GitHub Actions.
3. **Vercel:** Import `frontend/`, set `VITE_API_URL` and `VITE_WS_URL` to your Render `.onrender.com` URL, and deploy.