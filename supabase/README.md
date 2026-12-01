# PERFORMANCE SPORTIVE — final Supabase preparation package

Status: **LIVE RECONCILIATION 2026-12-01; hosted schema/role state inspected; Edge Functions observed active; app and deployment source repairs prepared locally; Cloudflare not deployed**

Target reference: `dnauaplmyccplqxfjzur`
Target URL: `https://dnauaplmyccplqxfjzur.supabase.co`

The obsolete project reference recorded in the historical analysis is excluded
from this package.
The target Supabase project was inspected live on 2026-12-01. Additive migrations `0030`–`0034` were applied and verified, including the final Platform Owner/Supervisor cleanup and duplicate cron removal. No tables, accounts, institutions, students, results, attendance rows, invitations or historical records were deleted. The original uploaded ZIP remains unchanged. The user confirms a separate backup was extracted; its contents were not independently validated by this runtime.

## Layout

```text
supabase/
  MASTER_SETUP.sql          self-contained SQL Editor file (generated, ordered)
  .env.example             placeholder-only environment variables
  config.toml              local preparation skeleton (no credentials)
  migrations/              0001–0034 plus two historical no-op ledger markers
  functions/               secured Edge Function source; compare with deployed versions before redeploying
  patches/                 additive patches for the existing hosted project
  docs/                    architecture, schema, security, setup, recovery, decisions
  tests/run-static-checks.mjs  dependency-free static validator
```

## Start here

1. `docs/EXECUTION_GUIDE.md` — how to run the SQL and what each migration creates.
2. `docs/SETUP_GUIDE.md` — Auth, Storage, Edge and frontend steps outside SQL.
3. `docs/VALIDATION.md` — checks already run and the live checks still required.
4. `docs/SECURITY_GUIDE.md` — RLS/privilege model and secret handling.
5. `docs/RECOVERY_GUIDE.md` — data protection and backup/recovery limits.
6. `docs/DEPENDENCY_CONFLICT_REPORT.md` — source-of-truth and conflict review.
7. `patches/README.md` — applied hosted patch history and safe order.
8. `docs/DECISIONS_REQUIRING_APPROVAL.md` — items deliberately left open (including OBER).

## Implemented in SQL

- The live role catalog contains exactly `platform_owner`, `director`, `admin`, `coach`. The fixed Platform Owner identity is `ayoubmalleh772@gmail.com` / `beb2a281-9927-4de3-a791-5d734efe84c4`; no Supervisor enum label, table, view, function, trigger or policy remains in the live database. `manager` normalises to `director`.
- Institution isolation through RLS predicates and SECURITY DEFINER helpers; the active Platform Owner receives all institution IDs, while other users require active institution memberships.
- Hashed email invitations, pending membership, Platform Owner-only approval, fail-closed access.
- BARÈME/result snapshots, result status history, append-only audit, retention archives.
- Private Storage buckets with seven object policies and no client program DELETE.
- Hooper 1–7, adult-only BMI, five-absence rehabilitation marker rules.
- Coaches retain their private notebook and can use shared conversations within their own institution; participant membership and tenant RLS remain mandatory.

## Implemented in the application (locally)

- `AppContext.jsx` now boots from Supabase when configured, uses real Auth and
  RLS-scoped repositories for persistence, and stays in explicit local-demo
  mode otherwise. No localStorage writes occur in Supabase mode.
- All `app` functions are invoked from the browser and Edge Functions as
  `client.schema('app').rpc('<name>', args)`; `.from()` reads stay on `public`.
  The `app` schema must be in the Data API's exposed schemas — declared for
  local CLI in `config.toml`, but **not verified** on the hosted project.
- Invitation e-mail uses Supabase Auth built-in `inviteUserByEmail()` for new Auth users and `signInWithOtp()` with `shouldCreateUser: false` for existing Auth users. Failed create/resend delivery cancels the newly created/rotated invitation token. No external SMTP provider is configured or added.
- PDF reports now use embedded Cairo fonts with ToUnicode maps, so text is
  selectable, searchable and copyable in French and Arabic, with pagination,
  repeated headers, footers and optional institution logo.

## Live actions and boundaries

- Hosted migrations 0030–0034 are applied and verified. Migration 0033 removed the duplicate expiry cron; 0034 removed the Supervisor compatibility objects and aligned authorization. The database was not reset and no application data rows were deleted.
- No Edge Function was redeployed in this repair pass. The four deployed versions were read and observed active; the local invitation-email/shared helper source was aligned with deployed behavior. Redeployment remains pending.
- No external SMTP provider was configured.
- Auth leaked-password protection remains disabled and requires a separate Auth dashboard setting change.
- Full production readiness is not certified: the fresh dependency install and Vite build timed out, full runtime/browser E2E was not run, and GitHub writes / Cloudflare deployment remain outstanding.

## Validation entry points

From `PERFORMANCE-SPORTIVE-FULL-AUDIT-REPAIR/PERFORMANCE-SPORTIVE/`:

```bash
npm ci
npm test
npm run verify:static
npm run test:supabase
npm run build
node supabase/tests/run-static-checks.mjs
node scripts/build-supabase-package.mjs
```

The static commands are read-only. `build-supabase-package.mjs` regenerates `MASTER_SETUP.sql` from the numbered migrations; it performs no network or database access. The generated `MASTER_SETUP.sql` embeds the local migration chain 0001–0034 plus two historical no-op ledger markers for a NEW, EMPTY test project only. The original hosted SQL bodies for 0021, 0022 and the two auto-activation markers are not available from Supabase migration metadata; see `docs/MIGRATION_ORDER.md`. Never run the clean-install master file on the existing hosted project.


## Historical hosted project sync — 2026-11-25 (recorded; superseded by live verification below)

The existing hosted project is recorded as upgraded additively with migrations 0013–0016. Edge Functions are recorded as deployed as `invitation-email` v5, `invitation-expiry` v2, `membership-decision` v2 and `account-management` v1. Do not rerun `MASTER_SETUP.sql` or the `0001`–`0012` bootstrap chain on that existing project. See `docs/PRODUCTION_SYNC_2026-11-25.md` for the recorded changes and verification limits.

The 2026-11-25 notes above are historical only. See `../LIVE_RECONCILIATION_2026-12-01.md` for the live checks and current deployment boundaries.


## Live hosted reconciliation — 2026-12-01

- The existing database is populated and must not be reset: 4 institutions, 5 Auth users, 2 profiles, 1 membership, 1 invitation and 41 audit events were observed. Application tables also contain 16 test definitions and 8 SUR20 BARÈME rows.
- Migration 0030 added nullable `public.attendance.note`; verified present.
- Migration 0031 was recorded; Coach already had `conversations.write`, and that permission remains present.
- Migration 0032 created the restricted `postgres`-owned hourly expiry job. Migration 0033 removed the duplicate legacy job, leaving exactly one active canonical job `performance-sportive-expire-invitations`. A manual expiry execution returned `0`; the current invitation was not expired.
- Migration 0034 removed Supervisor-named compatibility objects, aligned Platform Owner helper functions to the live authorization model, and verified the active role enum has only four values. No application rows were deleted.
- Four Edge Functions were observed active: `invitation-email` v8, `invitation-expiry` v4, `membership-decision` v4 and `account-management` v3. Local invitation-email/shared source was reconciled to the deployed behavior; no redeployment occurred.
- No external SMTP provider was configured.
- Cloudflare was not changed, as the owner reserved that step. The confirmed Cloudflare Workers Production origin is `https://performance-sportive.ayoubmalleh772.workers.dev`. The Edge Function fallback and CORS documentation use this same origin. Cloudflare deployment itself must target the Worker named `performance-sportive`, not Pages, Preview, or the historical `sport-performance` name.
- The Supabase advisor reports leaked-password protection disabled; review and enable it in Auth settings when ready. The private `app_private.role_permissions` table has RLS enabled with no policies, which is expected for a server-private table.
