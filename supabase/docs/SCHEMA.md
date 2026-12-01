# Schema reference — live catalog checked 2026-12-01

This document describes the hosted schema after migrations 0001–0034 and live reconciliation. Historical migrations retain older transition details; do not treat historical definitions as the current schema.

## Enums

| Type | Current hosted values |
|---|---|
| `app_role` | `platform_owner`, `director`, `admin`, `coach` |
| `membership_status` | `pending`, `active`, `rejected` |
| `invitation_status` | `sent`, `accepted`, `expired`, `cancelled`, `revoked` |
| `year_status` | `planning`, `active`, `closed`, `archived` |
| `result_status` | `pending`, `performed`, `exempt` |
| `attendance_status` | `present`, `absent`, `late` |
| `absence_reason` | `ordinary`, `permission`, `exempt`, `duty` |
| `hooper_classification` | `excellent`, `good`, `moderate`, `poor`, `very_poor` |
| `gender` | `male`, `female` |

## Platform identity

- `institutions`: multilingual institution names, unique code, logo path, creator attribution.
- `profiles`: Auth identity, account status and exact Platform Owner role; no institution ID.
- `institution_memberships`: institution-scoped role/status and approval history.
- `invitations`: hashed token only, seven-day expiry, one live invitation per email/institution.
- `invitation_events`: append-only invitation lifecycle and membership decision events.

There is no active Supervisor grant table or explicit Platform Owner institution-access table in the hosted schema.

## Institution configuration and student records

- `sections`, `training_years`, `test_definitions`, `sur20_barmes`, `legacy_barmes`, `students`, `student_notes`, `test_cancellations`.
- `results` stores raw value, score/mark, exact BARÈME version and snapshot, status/exclusion and attribution.
- `result_status_history` is append-only.
- `attendance` stores attendance state, absence reason and note; lateness is distinct from absence.
- `sessions`, `rehab_handled`, `hooper`, `measurements` store session, five-absence follow-up, daily wellness and body measurements.

## Communication, files and retention

- `conversations`, `conversation_participants`, `messages`, `message_reads` provide same-institution participant communication.
- `coach_notebook` is private to its owner.
- `programs`, `institution_logo_history`, `audit_log`, `program_deletion_archive`, `year_deletion_archive`, `barme_cleanup_log` preserve files and history.
- `storage.buckets` contains two private buckets: institution logos and training programs.

## Internal schema

`app` exposes secured RPCs. `app_private` contains role permissions and authorization helpers; its permission catalog is not directly exposed to clients.
