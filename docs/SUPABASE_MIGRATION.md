# Supabase-only backend — issue, fix and verification

**Date:** 2026-11-04
**Branch:** `arena/8ef1ceb8-mtek-fire-safety-ltd`
**Owner directive:** "Supabase alone is for our backend … we are cutting off mongo", and "never issue a document without a server serial".

---

## 1. What was wrong

The screenshot showed:

> **Document NOT issued — Something went wrong on the server — `querySrv ENOTFOUND _mongodb._tcp.mfsl.w5ifd7x.mongodb.net`**

and the dashboard counters were all `00`.

Diagnosis (before any code change):

| Check | Result |
|---|---|
| `GET /health` | `ok:true`, `version:"2026-09-19-office-suite1"` — the deployed bundle really was this repo's `data-api` |
| `GET /api/bootstrap` (no token) | `{"error":"Missing bearer token"}` — Supabase Auth/JWT fine |
| `GET /health?deep=1&full=1` | `querySrv ENOTFOUND ...` — every DB route broken |
| Google DNS SRV / TXT / A / SOA for `mfsl.w5ifd7x.mongodb.net` and `w5ifd7x.mongodb.net` | `Status:3` NXDOMAIN |
| AliDNS SRV (independent resolver) | `Status:3` NXDOMAIN |
| `mongodb.net` SOA (parent zone) | `Status:0` — parent healthy, child zone gone |

`supabase/functions/data-api/index.ts` imported `npm:mongodb@6.3.0` and read
`MONGODB_URI` (Atlas SRV). The Atlas cluster's DNS zone no longer exists, so
`bootstrap`, `docs/issue`, products, customers, sales — every data route —
failed. The app then had nothing to count, hence the zeros.

Per the owner's decision, **no attempt was made to revive Atlas or to chase a
new `MONGODB_URI`**. MongoDB is removed entirely.

---

## 2. What changed

### Storage (Supabase Postgres, this same project)

`supabase/migrations/20260908160000_remove_auth_profile_trigger.sql` now
provisions, idempotently, before each deploy:

| Object | Purpose |
|---|---|
| `public.mtek_docs(collection text, id text, doc jsonb, written_at)` | All 20 logical collections in one table, keyed by `(collection, id)` |
| `public.mtek_next_serial(text)` | `INSERT … ON CONFLICT DO UPDATE … RETURNING` — one row lock, no duplicate paper-book serials |

RLS is enabled, `anon`/`authenticated` are revoked, and only `service_role`
(the key the Edge Runtime injects) can read or write. Serials live **inside
`mtek_docs`** under `collection='serials'`, so `/api/bootstrap`, Settings
reseed, `health?deep=1` and the allocator all use the *same* counter — there
is no second table to drift.

### Edge Function

`supabase/functions/data-api/index.ts`:

- `npm:mongodb` import and `MONGODB_URI` are **gone**.
- A small Mongo-compatible collection shim talks to PostgREST
  (`${SUPABASE_URL}/rest/v1`) with the service-role key. It implements
  `find / findOne / findOneAndUpdate / insertOne / updateOne / updateMany /
  deleteOne / deleteMany`, cursors (`sort/limit/skip/toArray`), and the
  operators actually used by the routes: `$eq $ne $in $nin $gt $gte $lt
  $lte $exists $regex $options $expr ($add, field refs) $set $setOnInsert
  $inc $max $unset $push ($each, $slice)`. A local `ObjectId` keeps 24-hex
  ids so the app still recognises server ids.
- `nextSerial()` calls the atomic RPC first (server-issued serial only) and
  falls back to the shim if the RPC is temporarily unavailable.
- `ensureCore()` is shared per isolate, so a polling app no longer re-runs
  ten upserts on every bootstrap.
- `/health` reports `"storage":"supabase-postgres"`, the real logical
  collections, and on deep checks `"serial_rpc":"ok"` plus
  `"storage_roundtrip":"ok"` — live proofs that the authoritative allocator
  and a full insert/read/update/filter/delete cycle work on real Postgres.

### Contract preservation — **no APK rebuild needed**

`git diff` comparison of route declarations:

```
before=45 after=45      (HTTP ROUTE SET IDENTICAL)
```

All 45 `/api/...` routes and their JSON shapes are unchanged. The completed
always-signed-in auth work is untouched; `static_checks.py` and
`session_checks.py` still pass.

### CI / deploy

`.github/workflows/deploy-edge.yml` now:

1. runs `tools/pg_shim_test.mjs` (**43 offline assertions**, Node 22's
   built-in TS stripping — no npm packages), and fails the deploy if
   `npm:mongodb` or `MONGODB_URI` reappears;
2. provisions Postgres and verifies `verified`, `auth_users_user_triggers:0`,
   `mtek_docs_ready:true`, `mtek_next_serial_ready:true`;
3. deploys with `--yes` (Supabase CLI 3.x requires non-interactive
   confirmation — see §4);
4. verifies `ok:true`, the bundle version, **`"storage":"supabase-postgres"`**,
   **`"serial_rpc":"ok"`** and **`"storage_roundtrip":"ok"`** — a stale Mongo
   bundle or a broken Postgres CRUD path can no longer pass.

### Docs / config

`supabase/README.md` rewritten for Supabase-only; `README.md`, `app/README.md`,
`docs/SPEC.md`, `backend/.env.example` and a new `backend/README.md` no
longer direct anyone to MongoDB/Atlas. `docs/ci/deploy-edge.yml` was a stale
partial copy that omitted the mandatory SQL bootstrap; it is now a faithful
snapshot of the live workflow, so copying it cannot produce a function with
no tables. `backend/` is
marked legacy ops tooling, not production.

---

## 3. Verification evidence

### CI

| Run | Result |
|---|---|
| `41795173870` — Deploy @ `bc9e2a4` (real Postgres CRUD gate) | **success**, all 9 steps |
| `41791552150`, `41791331876` — earlier Deploy runs | **success**, all steps |
| `41784100593` — Deploy Edge Function @ `2ef19d4` | **success**, all 9 steps (incl. shim test, SQL provisioning, deploy, bundle + serial RPC verification) |
| `41783875407` — Deploy Edge Function @ `a92ac0c` | **success**, all 9 steps |
| `41783658235` — Build MFSL Office @ `b7632f5` | **success**, Android 11m11s / Windows 6m37s, `flutter test` passed |
| `41783658230` — first Deploy @ `b7632f5` | failed *only* at the CLI deploy step (§4); SQL provisioning already succeeded |

SQL bootstrap response (from the rolling `ci` release deploy log):

```json
[{"auth_trigger_repair":{"auth_users_user_triggers":0,"verified":true,
  "storage":"supabase-postgres","mtek_docs_ready":true,
  "mtek_next_serial_ready":true}}]
```

### Live endpoints (2026-11-04)

| URL | Response |
|---|---|
| `/health` | `{"ok":true,"version":"2026-09-19-office-suite1","storage":"supabase-postgres","databases":[…7…]}` |
| `/health?deep=1` | `ok:true`, 20 real collections, all 8 serial books at `0`, `"serial_rpc":"ok"`, `"storage_roundtrip":"ok"` |
| `/health?deep=1&full=1` | `{"ok":true,…,"serial_rpc":"ok","storage_roundtrip":"ok","bootstrap_bytes":116}` — all 9 bootstrap collections read successfully |
| `/api/bootstrap` (no token) | `{"error":"Missing bearer token"}` — Auth gate intact |

`querySrv ENOTFOUND` no longer occurs. The `serial_rpc:"ok"` gate proves a
real `INSERT … ON CONFLICT` write through PostgREST with the service role;
`storage_roundtrip:"ok"` proves the shim's full CRUD cycle against the real
database (not just the mock used by the offline tests).

### Local gates

```
static checks passed: braces balanced, imports resolve, assets exist, no emojis, no placeholders
session checks passed: no background logout, dual-write restore, boot gate, guarded vault, single-flight refresh
43 checks passed   (tools/pg_shim_test.mjs)
```

---

## 4. One CI issue found and fixed

Supabase CLI **3.0.0** now asks for an interactive confirmation before
deploying functions:

```
Confirmation required: Deploy 1 Function … This run can't ask because stdout
is not a terminal. Nothing was changed. Re-run with --yes to confirm.
```

On the first push the SQL tables were created but the old Mongo bundle stayed
live. Adding `--yes` to `supabase functions deploy` fixed it; the next run was
fully green.

---

## 5. IMPORTANT — the new store is EMPTY

No historical MongoDB records were carried over (the Atlas cluster is gone and
the owner explicitly chose Supabase-only). `products`, `customers`, `sales`,
invoices etc. start empty, **by design**: the server has never seeded stock.

So after this fix:

- document issuance, serials, sign-in, sync and every data route **work**;
- dashboard counts will still read `00` until records exist in Supabase.

**Candidate data sources already in the repo (not imported — awaiting owner
confirmation):**

| Source | Contents |
|---|---|
| `seed/products_seed.txt` | 359 products with selling prices; cost / qty / reorder / unit columns are blank (template awaiting owner edits) |
| `STOCK/Fire.csv`, `safety.csv`, `solar.csv`, `Surveillanceandhomeautomation.csv` | Product names and website prices only; no quantities |
| Device local caches | Any records still on a signed-in phone/PC |

> **Do not sync a device that still holds local cached records until the
> import source is agreed.** `AppStore.refreshRemote()` replaces the in-memory
> lists with the server snapshot and then persists them, so an empty first
> bootstrap could overwrite that device's local cache. Nothing has been
> imported, overwritten or seeded by this change.

---

## 6. Follow-up — the cut is complete, and the empty store is safe

### Every MongoDB trace removed

The three legacy Atlas ops scripts (`seed-mongo.js`, `verify-connections.js`,
`verify-live.js`) and the `mongodb` npm dependency were **deleted**. They were
replaced with a dependency-free `backend/scripts/verify-supabase.js` that
checks `/health`, `/health?deep=1`, `/health?deep=1&full=1` and the Auth gate.
Stale MongoDB/Atlas references were removed from app comments,
`backend/.env.example`, `README.md` and `docs/SPEC.md`. The only remaining
mentions are **negative assertions** in the deploy workflow (which fail the
build if `npm:mongodb` or `MONGODB_URI` ever return) and historical notes in
this document.

The deploy workflow now also triggers on `supabase/migrations/**`; previously a
SQL-only change silently skipped deployment.

### Exact Supabase database inventory (from the deploy SQL verification)

`public.mtek_table_counts()` reports **actual row counts**:

| Table | Rows |
|---|---|
| `products`, `customers`, `sales`, `sale_items`, `invoices`, `invoice_items`, `invoice_payments`, `receipts`, `financial_transactions`, `issued_documents`, `stock_adjustments`, `mils_logs`, `mils_photos`, `notifications`, `notification_reads`, `audit_events` | **0** |
| `app_settings` | 1 |
| `profiles` | 1 |
| `serial_books` | 6 |
| `mtek_docs` | 10 (9 serial counters + 1 settings — created by this migration) |
| `auth.users` | 3 |

**Conclusion:** there is no business data anywhere in Supabase either. The
`00` counters are now accurate — they are no longer a symptom of a broken
backend. Data will appear as soon as records are entered in the app (or a
catalogue/export is imported). Nothing was imported or overwritten.

### Empty-cloud safety net (client)

`app/lib/data/store.dart` now refuses to persist an **empty successful
bootstrap** over a device that still holds cached records:

- `init()` falls back to `_loadLocal()` when local cache files have data but
  the cloud snapshot is empty;
- `refreshRemote()` rolls back to its in-memory snapshot and skips
  `_persistAll()` in the same situation, setting a clear `lastSyncError`;
- a fresh device with no cache still starts normally with an empty store.

No automatic logout, session, or auth behaviour was touched; both regression
gates still pass.

### Readiness checklist

| Item | Status |
|---|---|
| MongoDB / Atlas dependency anywhere in the repo | **removed** (CI asserts it stays gone) |
| Supabase Postgres schema + atomic serial function | **provisioned and verified** |
| All 45 `/api/...` routes + JSON shapes | **unchanged** |
| Real Postgres insert / read / update / filter / delete | **verified live** (`storage_roundtrip:"ok"`) |
| Server-issued document serials (no offline serials) | **verified live** (`serial_rpc:"ok"`) |
| Supabase Auth / JWT gate | **verified live** |
| Always-signed-in (no automatic logout) | **unchanged**, regression gates pass |
| APK / EXE built from current source | **yes**, rolling `ci` release refreshed 2026-11-04 |
| Empty cloud snapshot wiping device caches | **guarded** |
| Business records (products, customers, sales…) | **empty by design — nothing was imported** |
| Full authenticated in-app walkthrough (sign in → add product → sale → issue document) | **not run** — needs an owner login; CI cannot hold credentials |

### Still outstanding

1. **Business data.** The store is intentionally empty — an exact row-count
   audit confirmed no records exist in any Supabase table. Enter records in the
   app, or supply a completed `seed/products_seed.txt` / CSV export for a
   one-off idempotent import. Never overwrite existing rows without confirming.
2. A signed-in walkthrough on a real device: sign in, add a product, record a
   sale and issue a document. The server side of each of these is exercised by
   CI, but only the owner can supply a live JWT for the full client flow.
