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
| `public.mtek_cas_update(text,text,jsonb,jsonb)` | Compare-and-swap: an update lands only if the row still holds the document the caller read. Restores MongoDB's atomic `$inc` semantics |
| `public.mtek_doc_get(text,text)` / `mtek_doc_delete(text,text)` | Point reads/deletes by JSON body, so no user-supplied id is ever interpolated into a PostgREST URL filter |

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
case  routes: before=45 after=45   IDENTICAL
if(route ===) routes: before=5  after=5    IDENTICAL
total HTTP /api routes: 50 before, 50 after
```

The 45 `switch` routes plus the 5 public-auth `if (route === …)` routes —
50 `/api/...` routes in total — and their JSON shapes are unchanged. The
completed always-signed-in auth work is untouched; `static_checks.py` and
`session_checks.py` still pass.

### CI / deploy

`.github/workflows/deploy-edge.yml` now:

1. runs `tools/pg_shim_test.mjs` (**51 offline assertions**, Node 22's
   built-in TS stripping — no npm packages), and fails the deploy if
   `npm:mongodb` or `MONGODB_URI` reappears;
2. provisions Postgres and verifies `verified`, `auth_users_user_triggers:0`,
   `mtek_docs_ready:true`, `mtek_next_serial_ready:true`,
   `mtek_cas_ready:true`, `mtek_rpc_ready:true` (four exact
   `to_regprocedure(...)` signature checks);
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
| `41884279119` — Deploy @ `19a6459` (final, with live pagination proof) | **success**, all 10 steps |
| `41883792270` — Deploy @ `c3b4047` (first fully green E2E smoke test) | **success**, all 10 steps |
| `41883215374` — Deploy @ `e626225` | failed at the SQL step (§7, PostgreSQL 42P13) |
| `41882755406` — Deploy @ `980f0d1` | failed at the SQL gate (§7, `mtek_rpc_ready:false`) |
| `41882120046` — Deploy @ `08be0ae` | failed at the live health gate (§7, quoted filters rejected by real PostgREST) |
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
  "mtek_next_serial_ready":true,"mtek_cas_ready":true,
  "mtek_rpc_ready":true}}]
```

The final run also reports `mtek_rpc_list`, which exposed a second
`mtek_next_serial(p_book_type text, p_actor uuid)` overload — the reason a
naive `count(*) = 4` readiness check was wrong (§7).

### Live endpoints (2026-11-04)

| URL | Response |
|---|---|
| `/health` | `{"ok":true,"version":"2026-09-19-office-suite1","storage":"supabase-postgres","collections":[…20…]}` |
| `/health?deep=1` | `ok:true`, 20 real collections, all 8 serial books at `0`, `"serial_rpc":"ok"`, `"storage_roundtrip":"ok"` |
| `/health?deep=1&full=1` | `{"ok":true,…,"serial_rpc":"ok","storage_roundtrip":"ok","bootstrap_bytes":116}` — all 9 bootstrap collections read successfully |
| `/api/bootstrap` (no token) | `{"error":"Missing bearer token"}` — Auth gate intact |

`querySrv ENOTFOUND` no longer occurs. The `serial_rpc:"ok"` gate proves a
real `INSERT … ON CONFLICT` write through PostgREST with the service role;
`storage_roundtrip:"ok"` proves the shim's full CRUD cycle against the real
database (not just the mock used by the offline tests) — including a
deliberately hostile id and a five-row / three-page PostgREST read (§7).

### Authenticated end-to-end (run `41884279119`, rolling `ci` deploy log)

```
=== authenticated E2E smoke test CI-SMOKE-41884279119 ===
receipt serial before: 0
signup OK uid=d8129758-b4d1-4ebf-a27e-ec4da7f6cf09
GET /api/bootstrap OK
GET /api/me OK (role admin)
POST /api/products/upsert + GET /api/products OK
POST /api/docs/issue OK -> server serial 1
repeat issue is idempotent (no second serial consumed)
history / changes / notifications OK
cleanup: []
=== authenticated E2E smoke test PASSED ===
```

This is a **real Supabase JWT**, a real product write/read, and a real
server-issued document serial — the exact path that produced the owner's
original "Document NOT issued" error. The throwaway account, its rows, and
the consumed serial were removed afterwards: `auth_users:3`,
`mtek_docs:10` (9 serials + 1 settings), `mtek_docs_by_collection` contains
no `__health__` or smoke rows, and all 8 serial books are back at `0`.

### Local gates

```
static checks passed: braces balanced, imports resolve, assets exist, no emojis, no placeholders
session checks passed: no background logout, dual-write restore, boot gate, guarded vault, single-flight refresh
51 checks passed   (tools/pg_shim_test.mjs)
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
| All 50 `/api/...` routes + JSON shapes (45 switch + 5 public auth) | **unchanged** |
| Real Postgres insert / read / update / filter / delete | **verified live** (`storage_roundtrip:"ok"`) |
| Server-issued document serials (no offline serials) | **verified live** (`serial_rpc:"ok"`) |
| Supabase Auth / JWT gate | **verified live** |
| Always-signed-in (no automatic logout) | **unchanged**, regression gates pass |
| APK / EXE built from current source | **yes**, rolling `ci` release refreshed 2026-11-04 |
| Empty cloud snapshot wiping device caches | **guarded** |
| Business records (products, customers, sales…) | **empty by design — nothing was imported** |
| Authenticated server flow (signup → bootstrap → product write/read → document issue → history) | **verified in CI** with a real JWT, `41884279119` — self-cleaning |
| Full signed-in walkthrough on an owner device (Flutter UI → sale → PDF) | **not run** — needs the owner's own login and a physical device |

### Still outstanding

1. **Business data.** The store is intentionally empty — an exact row-count
   audit confirmed no records exist in any Supabase table. Enter records in the
   app, or supply a completed `seed/products_seed.txt` / CSV export for a
   one-off idempotent import. Never overwrite existing rows without confirming.
2. A signed-in walkthrough on a real device: sign in, add a product, record a
   sale and issue a document. The server side is now exercised by CI with a
   real JWT, but only the owner can validate the Flutter UI on their device.
3. Optional cleanup: the rolling `ci` release still carries three stale
   September assets (`MFSL-Inventory-portable.zip`, `probe-mongo.txt`,
   `probe.txt`). Use `MFSL-Office-portable.zip` (2026-11-04).

---

## 7. Critical scrutiny — defects found in my own work (2026-11-04)

The owner asked for a genuine line-by-line review and lifted the data-loss
constraint so real write tests were allowed. That review found **four real
bugs** in the storage layer I had previously called "ready", and the new live
checks then caught **two mistakes in my own fixes**. All are fixed; none was
cosmetic.

### Defects in the original Supabase shim

| # | Defect | Impact | Fix |
|---|---|---|---|
| 1 | `pgRows()` issued one GET. Supabase PostgREST caps a response at `db-max-rows` (default 1000). | `GET /api/products` (`.limit(5000)`), `/api/bootstrap` and `updateMany({})` **silently truncated** past 1000 rows — no error. | Page with `Prefer: count=exact`, `limit`/`offset` and `Content-Range`; stop on a short page. |
| 2 | `eq.<encodeURIComponent(id)>` left PostgREST reserved characters unescaped (offline keys contain `:`; ids can contain `, . ( ) " \`). | Point reads/deletes could match the wrong row or none at all. | No user-controlled URL filter remains (see below). |
| 3 | `updateOne` / `updateMany` / `findOneAndUpdate` were read → JS modify → write. | Two devices selling the same item could both decrement stock from the same quantity — a **regression from MongoDB's atomic `$inc`**. | SQL `mtek_cas_update` compare-and-swap in one `UPDATE … WHERE doc = p_expected`, with up to 4 re-read/retry attempts. |
| 4 | `compareValues` compared numeric strings lexicographically. | `'10'` sorted before `'9'`. | Numeric-aware comparison; ISO timestamps stay lexicographic. |

Also fixed: `updateOne` previously returned `modifiedCount:1` even when nothing
changed, and writes/deletes were needlessly sequential in places. The shim
harness went from 43 to **51** assertions, now covering pagination, CAS retry
with a simulated concurrent writer, hostile ids, numeric-string sorting and the
invariant that **zero** ids ever enter a PostgREST URL filter.

### Mistakes the new live checks caught (this is why they were added)

1. **`41882120046` — `storage_roundtrip:"insert/read failed"`.** My first fix
   quoted filter values (`eq."…"`, escaping `\` before `"`). Real PostgREST
   did not accept it. Rather than guess at its grammar again, I removed the
   whole class of bug: `mtek_doc_get` / `mtek_doc_delete` SQL functions take
   `collection` + `id` as a **JSON body**, and the only remaining `eq.` filter
   is on `collection`, which is always a fixed internal `[A-Za-z0-9_]+` name.
   The live health probe now uses a deliberately hostile id
   (`__roundtrip__,filter.(probe)"q\z`) on every deploy, so this cannot
   regress silently.
2. **`41882755406` — `mtek_rpc_ready:false`.** A `count(*) = 4` readiness
   check was wrong because the project already has **two**
   `mtek_next_serial` overloads (`p_type text` and
   `p_book_type text, p_actor uuid`). Replaced with four exact
   `to_regprocedure(...)` signature checks and added `mtek_rpc_list` to the
   deploy log.
3. **`41883215374` — PostgreSQL `42P13`.** I changed
   `mtek_doc_delete(text,text)` from `RETURNS void` to `RETURNS integer`;
   `CREATE OR REPLACE` cannot change a return type. Restored `void` (the
   Edge Function ignores the result anyway).

### What is now proven live, and what is not

Proven on real Supabase Postgres, with a real JWT: signup, bootstrap, `/api/me`,
product upsert + read-back, **`POST /api/docs/issue` returning server serial
1**, idempotent re-issue (`duplicate:true`, no second serial), document
history, changes and notifications; plus hostile-id CRUD, five-row/three-page
pagination, `serial_rpc:"ok"`, `storage_roundtrip:"ok"`, and exact cleanup back
to `auth_users:3` / `mtek_docs:10`.

Not proven: a real Flutter UI walkthrough on the owner's device; a sale with
stock decrement under genuine multi-device concurrency (the CAS path is proven
against a simulated concurrent writer in the harness, not two phones); and the
`SUPABASE_SERVICE_ROLE_KEY` secret's presence in the dashboard (it is injected
by the runtime and every live read/write succeeded, so it is working).

Residual limitation, stated plainly: **`upsert` is still last-writer-wins**.
`updateOne(..., {upsert:true})` and `findOneAndUpdate(..., {upsert:true})` use a
PostgREST upsert, not CAS. That affects `$setOnInsert` / `$max` in the legacy
offline-replay path (`/api/sync/import`), which the owner's `offline_docs=no`
decision de-emphasises; authoritative document serials come from the atomic
`mtek_next_serial` RPC, so they are unaffected.
