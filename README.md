<div align="center">

<img src="apps/web/public/rooftop/night.png" alt="Two people chatting on their phones from neighbouring rooftops at night" width="100%" />

# Let's-ConnectBD

### Anonymous Real-Time Random Chat Platform

**দুজন অচেনা। একটা হ্যালো।** · Two strangers. One hello.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-404040?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)

</div>

---

A text-only, no-sign-up chat platform for adults in Bangladesh, with a Bangla and English interface. Meet a random stranger, join a small group room, or post anonymously on the Wall. There are no bots or simulated users.

## Features

### 💬 1-to-1 random chat
- Pick up to 3 of 15 interests. If nobody matches within 15 seconds, the search widens to everyone.
- Typing indicator, delivery acknowledgement and heart reactions.
- **Next**, **Leave**, **Block** and **Report** controls.
- A 15-second reconnect window for short network drops.
- **Meet Again:** reconnect within 120 seconds, only if both people agree.
- **Memory card:** a chat summary you can download or share as a PNG (square or story size).

### 👥 Group rooms
- Up to 6 people per room.
- Create a public room or a private invite-only room, or join a random public one.
- Every member gets a random animal name and colour.

### 🧱 Anonymous Wall
- Posts in 10 categories, with comments, replies and reactions.
- **Latest** and **Trending** feeds.
- Private chat requests that start only when the other person accepts.
- Notifications, blocking and reporting. See the [Wall guide](WALL.md).

### 🎨 Personalisation
- Bangla / English toggle and light / dark theme.
- Chat wallpapers (Cozy Doodles, Dhaka Nights, Rainy Window, Peach Sunset) with brightness and blur controls.
- Sound effects with volume control.

### 🛡️ Safety and moderation
- Age (18+) and community-rules confirmation before chatting.
- Filtering for links, phone numbers, personal details and a small list of abusive words.
- Rate limiting, Zod validation, Helmet and strict origin checks.
- Admin dashboard to review reports, ban sessions temporarily and moderate the Wall.

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|Pages| W[Next.js web app]
    U <-->|Socket.IO| S[Express + Socket.IO server]
    W -->|Admin proxy| S
    S -->|Prisma| D[(PostgreSQL)]
```

The server runs as a **single persistent Node process**. The matching queue, active rooms and rate limits live in memory, so a restart ends live conversations.

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (App Router), React, Tailwind CSS, Zustand, Motion, Lucide |
| Backend | Node.js, Express, Socket.IO |
| Database | PostgreSQL, Prisma |
| Shared | TypeScript event contracts and Zod schemas |
| Testing | Node test runner, Playwright |
| Deployment | Vercel (web), Render (API), Supabase (database) |

## Getting started

### Prerequisites
- Node.js 24 with npm
- Git
- Docker Desktop (or a hosted PostgreSQL database, see [Deployment](DEPLOYMENT.md))

### Installation

```bash
git clone https://github.com/prethul/Anonymous-Real-Time-Random-Chat-Platform.git
cd Anonymous-Real-Time-Random-Chat-Platform

npm install
node scripts/configure.mjs   # creates both .env files with fresh secrets
docker compose up -d         # starts local PostgreSQL
npm run db:generate
npm run db:migrate
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in one normal and one private window to chat with yourself. The API health check is at [http://localhost:4000/health](http://localhost:4000/health).

> [!IMPORTANT]
> Use `localhost` exactly, or the origin check will reject the connection. For an existing hosted database, run `npm run db:deploy` instead of `db:migrate`, and never approve a reset on data you want to keep.

<details>
<summary><b>Create an admin account (optional, PowerShell)</b></summary>

<br>

Use a unique password of 14–128 characters.

```powershell
$env:ADMIN_EMAIL = Read-Host 'Administrator email'
$credential = Get-Credential -UserName $env:ADMIN_EMAIL -Message 'New administrator password'
$env:ADMIN_PASSWORD = $credential.GetNetworkCredential().Password
try { npm.cmd run admin:create } finally {
  Remove-Item Env:ADMIN_PASSWORD, Env:ADMIN_EMAIL
  $credential = $null
}
```

Then sign in at `/admin`.

</details>

<details>
<summary><b>Environment variables</b></summary>

<br>

Start from `apps/server/.env.example` and `apps/web/.env.example`.

| Variable | App | Purpose |
| --- | --- | --- |
| `DATABASE_URL`, `DIRECT_URL` | Server | Runtime and migration database connections |
| `CLIENT_URL` | Server | Exact web origin, without a trailing slash |
| `SESSION_SECRET`, `ADMIN_SESSION_SECRET` | Server | Separate secrets of at least 32 characters |
| `ADMIN_PROXY_SECRET` | Both | The same server-only key on both sides |
| `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL` | Web | Public backend origin |
| `ADMIN_API_URL` | Web | Backend origin for the admin proxy |
| `NEXT_PUBLIC_APP_NAME` | Web | App name shown in the UI |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Web | Support email |
| `TRUST_PROXY_HOPS` | Server | `0` locally, `1` in the Render blueprint |

Never put secrets in `NEXT_PUBLIC_*` variables.

</details>

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Run web and server in development |
| `npm run build` | Create production builds |
| `npm start` | Run the production builds |
| `npm run lint` | Lint with ESLint |
| `npm run typecheck` | Type-check both apps |
| `npm test` | Run server tests |
| `npm run test:browser` | Run Playwright browser tests |

Tests write data, so use a disposable local database. See [Testing](TESTING.md).

## Project structure

```text
├── apps/
│   ├── web/          # Next.js frontend: chat, groups, wall, admin
│   └── server/       # Express + Socket.IO backend
│       ├── prisma/   # Schema and migrations
│       ├── src/      # Matching, groups, wall, safety, admin
│       └── tests/    # Integration tests
├── packages/shared/  # Shared types and Zod schemas
├── browser/          # Playwright tests
├── scripts/          # Local environment setup
├── docker-compose.yml
└── render.yaml
```

## Privacy

"Anonymous" here means no account is needed, **not** that activity is untraceable. Messages are **not end-to-end encrypted**: the server processes them in plain text, and reports keep recent messages as evidence (7 days by default). Read the [Security and privacy notes](SECURITY.md) before serving real users.

## Roadmap

- [ ] Stronger abuse detection with native Bangla reviewers
- [ ] Multi-factor authentication for admins
- [ ] Load testing
- [ ] Accessibility testing on real devices
- [ ] Shared state for scaling beyond one server

## Author

**Dipto Howlader Prethul**

[![GitHub](https://img.shields.io/badge/GitHub-prethul-181717?logo=github)](https://github.com/prethul)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/dipto-howlader-prethul-603808333/)

---

<div align="center">

**কিছু গল্প শুরু হয় অচেনা কারো সাথে।**

⭐ If you like this project, consider giving it a star.

</div>
