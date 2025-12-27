# Zoom Workflow MVP (Local Test App)

This is a runnable MVP web-app to test your workflow pages, gating rules, attachments, and role permissions.

## Prerequisites
- Node.js 20+
- pnpm (recommended) or npm
- Docker (for Postgres) OR any Postgres 14+

## Start the database
```bash
docker compose up -d
```

## Configure environment
```bash
cp .env.example .env
# Edit NEXTAUTH_SECRET (required). Example:
# openssl rand -base64 32
```

## Install, migrate, seed
```bash
pnpm install
pnpm prisma:migrate
pnpm prisma:seed
```

## Run
```bash
pnpm dev
```
Open http://localhost:3000

## Demo Users (seeded)
Password for all: `Password123!`
- intake@zoom.test (IntakeUser)
- am@zoom.test (AccountManager)
- accountant@zoom.test (Accountant)
- finance@zoom.test (Finance)
- gm@zoom.test (GM)
- admin@zoom.test (Admin)

## Key business choices implemented
- Quotation stage is external: upload Quote PDF + approval screenshot.
- Products/Items are added at PI stage (Proforma step) to build a database only for confirmed orders.
- Attachments are required as gates exactly as configured on each step.
