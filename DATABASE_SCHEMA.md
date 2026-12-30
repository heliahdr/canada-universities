# Proposed relational schema
Use Alembic migrations; integer or UUID primary keys consistently, UTC timestamps, foreign keys enabled, indexes on foreign keys and search/status fields. NULL = unknown, not zero/false. All mutable research claims link to field_evidence. SQLite WAL where supported; serialize writes. Define SQLAlchemy models and migrations in T01; this is a design, not an implemented schema.

| Table | Core columns and constraints |
|---|---|
| institutions | id, canonical_name, website, province, city, type, degree_authorization_status, dli_number, dli_status, status; unique stable identity, not name alone |
| institution_aliases | institution_id, alias, source_id; unique institution+alias |
| institutional_sources | institution_id, source_id, directory_name, external_id, discovered_at |
| campuses | institution_id, name, city, province, url; unique institution+campus |
| departments | institution_id, campus_id nullable, name, url |
| programs | institution_id, campus_id, department_id, canonical_name, degree_type, discipline, language, modality, duration_text, canonical_url, status; stable identity incl degree/campus, do not collapse distinct streams |
| program_aliases | program_id, alias, source_id |
| program_requirements | program_id, requirement_type, original_text, normalized_value_json, scope, status |
| program_eligibility | program_id, class, economics_named nullable, any_discipline nullable, related_discipline nullable, rationale, assessed_at, current flag |
| applicant_profiles | id, authorized fields only, local privacy boundary |
| applicant_courses | applicant_id, course, credits, grade, scale; local only |
| applicant_eligibility | applicant_id, program_id, requirement_id, met/unmet/unknown, explanation; local only |
| direct_phd_policies | program_id, classification, pathway_type, degree/gpa/research/supervisor requirements, exception_text, funding_text |
| intakes | program_id, year, term, start_date nullable, start_precision, original_label; unique program+year+term+variant |
| deadlines | intake_id, kind, applicant_category, date_iso nullable, precision, timezone nullable, original_text, evidence_status, open_state, is_rolling nullable |
| application_fees | institution_id, program_id nullable, intake_id nullable, applicant_category, amount_decimal nullable, currency, refundable nullable, scope |
| fee_waiver_policies | institution_id, program_id/intake_id nullable, status, criteria, process, public_code nullable, documents, deadline_text, policy_url, payment_url, contact_id nullable |
| contacts | institution_id, program_id nullable, department_id nullable, name, role, email nullable, contact_form_url nullable, relevance, verified_at |
| funding | program_id, intake_id nullable, type, guaranteed nullable, international_eligible nullable, amount_decimal, currency, amount_period, duration, deadline, separate_application, supervisor_dependence, conditions |
| source_documents | url, final_url, title, mime, source_type, official_status, retrieved_at, content_hash, raw_path, text_path, http_status, scope; immutable snapshots |
| field_evidence | entity_type, entity_id, field_name, value_json, source_id, exact_excerpt, page/offset nullable, applicability_json, extraction_method, verification_status, created_at; append-only; application validates polymorphic refs |
| crawl_jobs | institution_id, url, kind, canonical_key, priority, state, attempt_count, next_retry_at, lease_until, last_error, checkpoint_json; unique crawl scope+canonical key |
| crawl_attempts | job_id, started_at, ended_at, status, http_status, error, source_id nullable |
| coverage_audits | institution_id, run_id, directory_count, advertised_count nullable, discovered_count, evaluated_count, eligible_count, ineligible_count, unresolved_count, restricted_count, conflict_count, status, scope_json, audited_at |
| research_errors | job_id nullable, entity_type/id nullable, severity, code, message, created_at |
| review_queue | entity_type/id, field_name nullable, reason, priority, status, resolution, reviewer, resolved_at |
| change_history | entity_type/id, field, old_json, new_json, reason, evidence_id, changed_at |
| outreach_records | program_id, intake_id, contact_id, draft_path, status, sent_at nullable, followup_at, reply_summary, waiver_outcome |
| research_runs | id, scope, approval_ref nullable, budget, state, started_at, finished_at, config_hash |
| llm_usage | run_id, provider, model, input/output_tokens, cost, currency, cache_key, status, timestamp |
| extraction_cache | cache_key unique, schema_version, prompt_version, provider, model, content_hash, response_path, created_at |

## Invariants
- Separate general eligibility from personal eligibility. Evidence of academic background is not a guarantee of admission.
- Evidence and canonical claims must agree; unsupported new claims stay NULL/UNKNOWN or review-only. Conflicts preserve both sources; verified historical values remain available.
- Separate deadline evidence status, open state, rolling flag. Confirmed date must have intake/applicant scope; date without year stays original text until verified.
- Institution and program coverage are never inferred from successful fetch count. Keep independent directory reconciliation.
- Contact institutional ownership must be evidenced. Do not send verification email.
- Store public data separately from private applicant records; no personal fields in general export.
- Use decimal or integer minor units for money, not floating-point. Use UTC for retrieval, preserve local deadline timezone only where supplied.
