# Architecture decisions
- SQLite + SQLAlchemy + Alembic first; portable to PostgreSQL later. Single writer or transaction-safe serialized writes.
- Python deterministic extraction first, optional configurable LLM (default none); no stronger model dependency. Escalation to manual review if ambiguity remains.
- HTTPX + HTML parser first, Playwright only for permitted JS pages, PDF parser for official documents. Avoid overlapping crawlers unless justified.
- Separate evidence quality from open state and rolling flag. Store exact date precision; never infer missing years or timezones as facts.
- Pilot cap 3,000 attempts/institution (includes failed fetches; report unresolved queue); conservative concurrency 1/domain, minimum delay 2s or stricter site policy. Proposed settings, confirm pilot before execution.
- Applicant background flags separate from eligibility classification and applicant-specific prerequisites. Source priority depends on field.
- Short CLAUDE.md, on-demand specs, two optional read-only agents, targeted second pass; all 13 audit findings addressed. UI after evidence pipeline; early Excel for urgent opportunities.
