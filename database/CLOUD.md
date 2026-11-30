# DarkTrace — cloud databases (live 2026-11-30)

Railway was tried first (per the team brief) but the existing Railway account's
free trial expired 10 Jul 2026, so the databases live on the free tiers of
Neon (PostgreSQL) and MongoDB Atlas (MongoDB) instead. No payment card was
entered anywhere.

> **Connection strings are NOT in this repo.** Copy them from the consoles
> linked below (they contain passwords). The backend reads them from
> `backend/.env` as `DATABASE_URL` and `MONGO_URL` — see
> `backend/.env.example`.

## PostgreSQL — Neon (free plan)

- Console: https://console.neon.tech/app/projects/tiny-morning-58540878
- Project: `darktrace` · Region: AWS Singapore (ap-southeast-1)
- Postgres 18 · Database: `darktrace` · Role: `darktrace_owner`
- Use the **pooled** connection string from Connection Details
  (`sslmode=require`). Free plan includes 1 GB storage.
- Verified 2026-11-30 via the Neon SQL Editor: `SELECT version()` →
  PostgreSQL 18.7; test table created, one row inserted and read back
  (`count = 1`), table dropped. Database left clean (0 tables).

## MongoDB — Atlas (M0, free forever)

- Console: https://cloud.mongodb.com/v2/6b0d0b5fa5de7d669f9ec0e3#/overview
- Org: "Eeshan's Org - 2026-11-30" · Project: `darktrace`
- Cluster: `darktrace` · Region: AWS Mumbai (ap-south-1) · MongoDB 8.0.39
- Database: `darktrace` · User: `darktrace` (read/write)
- Network access: `0.0.0.0/0` (allow from anywhere)
- Use the connection string from Connect → Drivers
  (`mongodb+srv://darktrace:<password>@darktrace.tdlwe0f.mongodb.net/darktrace`).
- Verification: verified 2026-11-30 via the Atlas Data Explorer — one
  document inserted into `darktrace._verify` (read back, count = 1), then
  deleted and the collection dropped. Cluster left empty (no databases),
  as the backend has not run against it yet.

## Verification status (2026-11-30)

- Neon: verified storing data (SQL Editor test above).
- Atlas: verified storing data (Data Explorer test above).
- End-to-end backend run against the cloud databases: **not run from this
  machine** — this sandbox's network proxy intercepts outbound database
  ports (5432/27017), so the backend cannot reach Neon/Atlas from here.
  The backend code is unchanged and was proven end-to-end against local
  PostgreSQL 16 + MongoDB 7 on 2026-11-20 (75 tests pass). Run it from any
  normal network with `DATABASE_URL` + `MONGO_URL` set and it will
  `init_schema()` on Postgres and seed/use the Mongo collections as before.

## Running the backend against the cloud DBs

```bash
cd backend
cp .env.example .env   # then fill DATABASE_URL (Neon) and MONGO_URL (Atlas)
pip install -r requirements-dev.txt
uvicorn dev_server:app --reload   # or: python dev_server.py
```

First run creates the Postgres tables (`users`, `source`, `crawl_job`,
`refresh_tokens`, `cases`) via `init_schema()`; Mongo collections
(`threats`, `indicators`, `alerts`, `crawled_documents`, `activity_events`,
`siem_events`, `crawl_logs`) are created on first write. To load the 124
seed documents into Atlas: `python database/noSQL/seed.py` with `MONGO_URL`
set (see `database/README.md`).
