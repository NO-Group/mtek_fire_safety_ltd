# Legacy ops scripts — NOT the production backend

Everything in this folder is **historical MongoDB tooling** and is not used by
the shipped apps or by CI. As of 2026-11-04 the production backend is
[`supabase/functions/data-api/index.ts`](../supabase/functions/data-api/index.ts),
which stores all records in **Supabase Postgres** (`public.mtek_docs`). The
Atlas SRV host these scripts expected no longer resolves in public DNS.

| Script | Status |
|---|---|
| `scripts/seed-mongo.js` | Obsolete — seeds a MongoDB database that is no longer used. Stock is entered through the app itself. |
| `scripts/verify-connections.js` | Obsolete — its MongoDB check will always fail. |
| `scripts/verify-live.js` | Obsolete — its MongoDB checks will always fail. |
| `.env.example` | Kept for reference only; the Mongo variables are commented out. |

Do **not** run these against the live project and do not reintroduce
`MONGODB_URI` into the Edge Function. See [`supabase/README.md`](../supabase/README.md)
for the current deployment process and `health` checks.
