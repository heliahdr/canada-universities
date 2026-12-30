# Architecture
CLI orchestrator → persistent research run/job queue → registry and program discovery → acquisition (HTTP, permitted browser, PDF/manual import) → immutable source cache → passage selection/deterministic extraction → optional approved LLM adapter → schema/evidence validation → normalized SQLite repository → eligibility and coverage audit → Excel/CSV, dashboard, outreach drafts.

## Modules
- `src/admissions/db`: models, repository, migration helpers, backup.
- `discover`: directory adapters, canonical identity, program enumeration and reconciliation.
- `crawl`: URL safety, policy, fetch/render, queue, snapshot and parsing.
- `extract`: passage selection, field parsers, optional provider, cache and evidence checks.
- `eligibility`: pure classification logic and optional local applicant comparison.
- `export`: safe spreadsheet/CSV output.
- `dashboard`, `outreach`: read verified data, authorized controls, editable drafts.
- `cli`: commands, config validation, approval/spending gates, concise status.

Use pure functions and fixtures for parsers. Store raw content on disk, stable hashes and paths in DB. Use atomic transactions and job leases. Network access is separate from LLM calls; no paid services by default. Keep private data local and separate. See DATABASE_SCHEMA.md and docs/spec/platform.md. Do not introduce distributed services until demonstrated need.
