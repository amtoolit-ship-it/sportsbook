# Sportsbook platform

Mobile-first sportsbook with Customer, Admin, and Agent apps on one Laravel API.

Sandbox / mock money only until licensing, payments, and compliance are independently approved.

## Apps

| App | Path | Local port |
|---|---|---|
| Customer | `apps/customer` | 3000 |
| Admin | `apps/admin` | 3001 |
| Agent | `apps/agent` | 3002 |
| API | `apps/api` | 8081 (Docker host) |

## Stack

Laravel · PostgreSQL · Redis · Next.js · React · TypeScript · Tailwind CSS · Docker · pnpm

## Local frontends

```bash
pnpm install
pnpm dev
```

## Local API

```bash
docker compose -f infrastructure/docker-compose.yml up --build -d
# Health: http://localhost:8081/api/v1/health
```

## VPS install

On the server (Ubuntu recommended), with Docker available:

```bash
export REPO_URL="https://github.com/amtoolit-ship-it/sportsbook.git"
git clone "$REPO_URL" && cd YOUR_REPO
bash scripts/install-vps.sh
```

Or from an existing clone:

```bash
bash scripts/vps-up.sh
```

Optional wizard:

```bash
bash scripts/setup-wizard.sh
```

Copy `infrastructure/env.vps.example` to `.env.vps` and set secrets before production use.

## Image registry (optional)

Prebuilt image pushes use `IMAGE_PREFIX` (default `ghcr.io/amtoolit-ship-it`). Override when building:

```bash
IMAGE_PREFIX=ghcr.io/amtoolit-ship-it bash scripts/build-and-push-images.sh
```

## Demo seed accounts (local / sandbox)

After API seed: admin `admin@nextgen.local` / `Password1!`  
Customer phone `0241111111` / `Password1!` · PIN `123456`
