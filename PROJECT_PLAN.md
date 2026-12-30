# Implementation plan
Commands are proposed target interfaces; implement them before running. Work in order unless independent work is useful. Each task reads only listed specs plus applicable schema/rules. Update state and test before marking done.

## T00 — Bootstrap
- Inputs: docs/spec/platform.md; current database/fixtures if relevant.
- Objective and instructions: Inspect OS/Python/Git/workspace without secrets. Create package, venv setup, dependency metadata, basic CLI, tests.
- Files / outputs: pyproject.toml; src/admissions/__main__.py; tests/test_smoke.py
- Tests / commands: `python -m admissions --help; python -m pytest -q`
- Acceptance: CLI help works; one smoke test passes; setup reproducible.
- Failure handling: Document missing Python/network/dependency and continue planning only if blocked.
- Next: T01.

## T01 — Schema and migrations
- Inputs: docs/spec/platform.md; current database/fixtures if relevant.
- Objective and instructions: Implement normalized SQLAlchemy tables, enums, indexes, constraints and migrations. Generate dictionary; create backup/restore.
- Files / outputs: src/admissions/db/; migrations/; tests/test_db.py
- Tests / commands: `alembic upgrade head; python -m pytest tests/test_db.py -q`
- Acceptance: Fresh DB, migration, FK/unique checks, history and backup round-trip pass.
- Failure handling: Do not destroy existing DB; create temporary test DB and preserve errors.
- Next: T02.

## T02 — Acquisition and queue
- Inputs: docs/spec/acquisition.md; current database/fixtures if relevant.
- Objective and instructions: Build safe public URL validation, robots/terms policy, HTTP fetch, cache, source snapshot, bounded retries, lease/recovery and PDF/HTML/manual import. Optional browser adapter only for permitted pages.
- Files / outputs: src/admissions/crawl/; tests/test_crawl.py
- Tests / commands: `python -m pytest tests/test_crawl.py -q`
- Acceptance: Local fixtures prove throttling, Retry-After, denial handling, private URL rejection, resume and immutable snapshots.
- Failure handling: No real network tests without permission; flag unsupported pages.
- Next: T03.

## T03 — Institution registry
- Inputs: docs/spec/acquisition.md, docs/spec/scope.md; current database/fixtures if relevant.
- Objective and instructions: Create source adapters for authoritative directories, normalized registry, aliases/campuses, degree authority and discrepancy reports; import workbook as unverified seed only.
- Files / outputs: src/admissions/discover/registry.py; tests/test_registry.py
- Tests / commands: `python -m pytest tests/test_registry.py -q; admissions audit-registry`
- Acceptance: Fixture merge and ambiguity tests pass; live records only with actual source; unresolved retained.
- Failure handling: Queue inaccessible directories; do not invent entries or claim national coverage.
- Next: T04.

## T04 — Program enumeration
- Inputs: docs/spec/scope.md, docs/spec/acquisition.md; current database/fixtures if relevant.
- Objective and instructions: Implement directory discovery, pagination, academic calendars, faculty/PDF enumerators, program aliases, directory reconciliation. No economics prefilter.
- Files / outputs: src/admissions/discover/programs.py; tests/test_programs.py
- Tests / commands: `python -m pytest tests/test_programs.py -q`
- Acceptance: Fixture directory with pagination, unrelated programs and duplicate streams enumerated correctly.
- Failure handling: If counts differ, flag unresolved; no VERIFIED status.
- Next: T05.

## T05 — Evidence and extraction
- Inputs: docs/spec/quality.md, docs/spec/platform.md; current database/fixtures if relevant.
- Objective and instructions: Implement passage selector, deterministic extraction, task schemas, field evidence validator, optional LLM provider/cache/usage gates and manual review.
- Files / outputs: src/admissions/extract/; tests/test_evidence.py; tests/test_cost.py
- Tests / commands: `python -m pytest tests/test_evidence.py tests/test_cost.py -q`
- Acceptance: Unsupported excerpts rejected; zero budget prevents paid requests; selector misses flagged; private input not transmitted.
- Failure handling: Return UNKNOWN and queue review; do not substitute guesses.
- Next: T06.

## T06 — Eligibility and Direct PhD
- Inputs: docs/spec/admissions.md; current database/fixtures if relevant.
- Objective and instructions: Implement precedence and separate academic background flags, requirements, general vs personal eligibility, direct-entry vs transfer.
- Files / outputs: src/admissions/eligibility/; tests/test_eligibility.py
- Tests / commands: `python -m pytest tests/test_eligibility.py -q`
- Acceptance: Tests cover named economics+prerequisites, any discipline, ambiguity, ineligibility, transfer, exceptional direct entry.
- Failure handling: Preserve ambiguous cases for review.
- Next: T07.

## T07 — Dates, money and contacts
- Inputs: docs/spec/money-dates-contacts.md, docs/spec/quality.md; current database/fixtures if relevant.
- Objective and instructions: Implement intake/deadline separation, fee and waiver scopes, public contacts, funding extraction and validation; earliest deadline ranking.
- Files / outputs: src/admissions/extract/deadlines.py; fees.py; contacts.py; funding.py; tests/test_fields.py
- Tests / commands: `python -m pytest tests/test_fields.py -q`
- Acceptance: Historical dates never confirmed as future; no invented emails; absent waiver policy not refusal; conflicts retained.
- Failure handling: Unknown values retained with provenance/review flags.
- Next: T08.

## T08 — Excel and five-school pilot
- Inputs: docs/spec/interface.md, docs/spec/process.md; current database/fixtures if relevant.
- Objective and instructions: Build Excel/CSV exporter; obtain pilot authorization; run five schools with 3000 attempt cap each and zero paid budget. Enumerate before eligibility; prioritize urgent deadlines.
- Files / outputs: src/admissions/export/; tests/test_export.py; exports/pilot.xlsx (actual data only)
- Tests / commands: `python -m pytest tests/test_export.py -q; admissions pilot --budget-usd 0 (after approval); admissions export`
- Acceptance: Workbook opens, formula injection blocked, evidence links work; actual pilot counts and pending queues reported.
- Failure handling: If network denied or cap reached, retain partial records and unresolved queue; export partial verified results.
- Next: T09.

## T09 — Pilot validation gate
- Inputs: docs/spec/quality.md, docs/spec/process.md; current database/fixtures if relevant.
- Objective and instructions: Run database checks; review all affirmative direct PhD and waiver claims plus stratified samples per school; fix critical issues and regressions; estimate national scale/cost.
- Files / outputs: docs/pilot_report.md; regression tests; COVERAGE.md
- Tests / commands: `admissions validate; admissions coverage; python -m pytest -q`
- Acceptance: No known critical unsupported verified claim; all discovered programs accounted for; unresolved gaps and costs disclosed. Stop for user approval.
- Failure handling: Do not launch national run if failed or approval absent.
- Next: T10.

## T10 — Approved nationwide crawl
- Inputs: docs/spec/acquisition.md, docs/spec/process.md; current database/fixtures if relevant.
- Objective and instructions: Require explicit scope/budget approval; process entire registry with checkpoints and deterministic-first mode.
- Files / outputs: research_runs records; actual database; logs
- Tests / commands: `admissions crawl --nationwide --budget-usd 0 --approval-ref <actual-reference> (example interface)`
- Acceptance: Every registry entry receives status; interrupted jobs resume; cost/access constraints enforced.
- Failure handling: Preserve blocked jobs and verified data; request expanded budget/cap only if needed.
- Next: T11.

## T11 — Coverage and final exports
- Inputs: docs/spec/quality.md, docs/spec/interface.md; current database/fixtures if relevant.
- Objective and instructions: Reconcile registry against authoritative sources and program directories; resolve conflicts where permitted; validate data and generate Excel/CSV.
- Files / outputs: exports/final.xlsx; exports/csv/; COVERAGE.md; docs/unresolved.md
- Tests / commands: `admissions validate; admissions coverage; admissions export; python -m pytest -q`
- Acceptance: Actual counts, coverage denominators, unresolved gaps, evidence and export date included. No unsupported completeness claim.
- Failure handling: Export current verified subset and report gaps.
- Next: T12.

## T12 — Dashboard and outreach
- Inputs: docs/spec/interface.md; current database/fixtures if relevant.
- Objective and instructions: Implement Streamlit controls with approval gates, evidence inspection, filters, manual corrections and individual waiver drafts; no sending.
- Files / outputs: src/admissions/dashboard/; outreach/; tests/test_outreach.py
- Tests / commands: `python -m pytest tests/test_outreach.py -q; admissions dashboard`
- Acceptance: UI opens with actual DB; draft export works; no invented hardship; no auto-send.
- Failure handling: Provide CLI/export alternative if dashboard unavailable.
- Next: final handoff and limitations report.
