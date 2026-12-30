# Data dictionary (design baseline)
DATABASE_SCHEMA.md is the initial table/field design. Generate the complete typed data dictionary from SQLAlchemy metadata and migrations after T01; do not hand-maintain conflicting definitions.

## Shared conventions
- `id`: stable primary key; `*_id`: foreign key unless polymorphic evidence reference.
- `*_at`: ISO UTC datetime for system events; deadlines preserve stated timezone and precision.
- `*_url`: absolute public official URL, validated; unknown = NULL.
- `*_json`: validated structured JSON, schema versioned.
- `*_text`: original wording or clearly marked interpretation, not invented facts.
- `status`: controlled enum; see task-specific specs. `NULL` is not false/zero.
- `source_id`: immutable source snapshot; evidence must include excerpt and applicability.
- `amount_decimal`: exact monetary amount with explicit currency and scope.
- `verified`: requires official evidence and scope validation; confidence alone is not verification.
