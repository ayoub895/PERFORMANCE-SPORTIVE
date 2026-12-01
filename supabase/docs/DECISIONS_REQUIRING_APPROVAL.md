# Decisions requiring owner approval

This list is updated after the 2026-12-01 live reconciliation. Items already completed are recorded as resolved rather than left as blockers.

| # | Item | Why it is open | What is needed from the owner |
|---|---|---|---|
| 1 | OBER test | No authoritative scientific protocol or source was found in the code, reports or references available locally. Several similarly named versions may exist. | Provide the approved protocol/source, or confirm that OBER stays out of scope. No protocol was invented or attributed. |
| 2 | Supabase live connection | Resolved for schema/migration reconciliation: migrations 0033–0034 were applied additively; no app data was deleted. | No further approval needed for the completed read-only verification. |
| 3 | Invitation email delivery | Implemented locally with Supabase Auth `inviteUserByEmail()`; no Resend/Brevo or external SMTP provider is configured or added. Delivery depends on the existing Supabase Auth email settings and limits. | Authorise deployment, set `APP_URL`/`ALLOWED_ORIGINS` secrets and verify one real Supabase Auth invite within current delivery limits. |
| 4 | Invitation expiry scheduler | Resolved: one canonical hourly `pg_cron` job remains active after migration 0033; the duplicate job was removed. | Monitor job execution logs. |
| 5 | Searchable PDF text layer | Implemented locally with embedded Cairo TTFs, bidi/Arabic shaping and ToUnicode maps; no raster XObjects. | Verify rendering/search on desktop and mobile after deployment. |
| 6 | Storage byte deletion after permanent program deletion | Metadata retention is implemented; deleting private bytes is destructive. | Decide whether byte deletion is required and under what approval. |
| 7 | Restore workflow for permanently deleted years/programs | Metadata archives exist, no restore RPC/UI. | Approve a restore contract before implementation. |
| 8 | Frontend persistence switch to Supabase | Source and production bundle were aligned locally to the live Platform Owner scope and invitation behavior. | Deploy and complete a browser login/E2E test. |
| 9 | Server-side export RPC | Exports currently use scoped SELECT plus client builders with `assertExport()`. | Approve an export contract if server-side generation is required. |
| 10 | Production readiness sign-off | Live integration, RLS/Auth/Storage tests and deployment checks were not performed. | Review this package and authorise the remaining validation/deployment steps. |

The remaining deployment and browser-verification limitations are listed in `OPENING_AND_DEPLOYMENT_REPAIR_2026-12-01.md`. OBER remains out of scope until an authoritative protocol is provided.
