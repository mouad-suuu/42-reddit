# 42-reddit

A community, knowledge-sharing, and peer-discovery platform built for students of the **42 Network** (1337 and partner campuses).

---

## Problem & Motivation

42 Network projects are intentionally open-ended, which often leads to scattered notes, unclear edge cases, and difficulty finding peers on your campus who have already completed a project. **42-reddit** centralizes project discussions, peer-written guides, and real-time campus peer discovery in one place.

---

## Key Features

- **42 Intra OAuth:** Authenticate directly with your 42 Network account.
- **Project-Scoped Discussions:** Dedicated threads, Markdown guides, and upvote/downvote ranking per 42 project.
- **Campus Peer Discovery:** Find peers who have already validated the project you are working on, filterable by campus and online status.
- **Redis Caching Layer:** Caches 42 Intra API responses via `ioredis` for low-latency lookups and rate-limit protection.
- **Cursus & Circle Tracking:** Browse projects by cursus, circle, and completion status alongside user profiles and activity history.

---

## Tech Stack

- **Frontend & API:** Next.js (App Router), React, TypeScript, Tailwind CSS, Radix UI
- **Runtime:** Bun
- **Database & ORM:** PostgreSQL (Supabase), Prisma
- **Caching:** Redis (`ioredis`)
- **Deployment:** Docker, Docker Compose, Railway

---

## Local Setup

### Prerequisites
- [Bun](https://bun.sh/)
- PostgreSQL database & Redis instance (or Docker)
- A 42 Intra OAuth application (`FORTYTWO_CLIENT_ID` / `FORTYTWO_CLIENT_SECRET`)

### 1. Configure Environment Variables
Create a `.env` file in the repository root:

```ini
FORTYTWO_CLIENT_ID="your_client_id"
FORTYTWO_CLIENT_SECRET="your_client_secret"
Redirect_URL="http://localhost:3000/api/auth/callback/"

SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_ANON_KEY="your_anon_key"
SUPABASE_SERVICE_ROLE_KEY="your_service_role_key"

DATABASE_URL="postgresql://postgres.[ref]:[password]@[host]:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.[ref]:[password]@[host]:5432/postgres"

JWT_SECRET="your_jwt_secret"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
REDIS_URL="redis://localhost:6379"
```

### 2. Install & Run

```bash
git clone git@github.com:mouad-suuu/42-reddit.git
cd 42-reddit
bun install
bunx prisma generate
bun run dev
```

Or run the full stack (App + Redis) with Docker:

```bash
docker compose up --build
```
