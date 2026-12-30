# Requirement traceability — design only
| Original section | Destination | Task |
|---|---|---|
| 1 Objective | CLAUDE.md | all |
| 2 Scope | scope.md | T03–07 |
| 3 Applicant | scope.md, config/Applicant_Profile.yaml | T06 |
| 4 Registry | acquisition.md | T03 |
| 5 All-program discovery | scope.md | T04 |
| 6 Acquisition | acquisition.md | T02 |
| 7 Eligibility | admissions.md | T06 |
| 8 Direct PhD | admissions.md | T06 |
| 9 Deadlines | money-dates-contacts.md | T07 |
| 10 Fees/waivers | money-dates-contacts.md | T07 |
| 11 Contacts | money-dates-contacts.md | T07 |
| 12 Funding | money-dates-contacts.md | T07 |
| 13 Evidence | quality.md | T05,T09 |
| 14 Database | DATABASE_SCHEMA.md, platform.md | T01 |
| 15 LLM/cost | platform.md, config | T05 |
| 16 Coverage | quality.md | T03,T09,T11 |
| 17 QA | quality.md | all |
| 18 Dashboard | interface.md | T12 |
| 19 Excel | interface.md | T08,T11 |
| 20 Outreach | interface.md | T12 |
| 21 Stack | platform.md | T00 |
| 22 Persistent state | CLAUDE.md, platform.md | all |
| 23 CLI | platform.md | all |
| 24 Phases | process.md, PROJECT_PLAN.md | T00–12 |
| 25 Agent rules | CLAUDE.md, .claude/ | all |
| 26 Done | ACCEPTANCE_CRITERIA.md | T09,T11,T12 |
| 27 Start | START_HERE.txt, FIRST_TASK.md | T00 |

## Audit findings 1–13
1. Intake definition: scope.md; retain closed/unpublished.
2. Separate date quality/open state/rolling: money-dates-contacts.md, schema.
3. Eligibility precedence/flags: admissions.md.
4. Field-specific source priority: quality.md.
5. Pilot cap: config, acquisition.md; explicit user approval retained (not presumed).
6. Privacy: config, settings deny, CLAUDE.md; shell restrictions not guaranteed.
7. On-demand spec loading: CLAUDE.md, master index.
8. Two optional agents: .claude/agents/.
9. Generated coverage/dictionary: platform.md, quality.md.
10. Concise progress, open TODO, append changelog: CLAUDE.md.
11. No raw pages/full logs in context: acquisition.md, platform.md.
12. Targeted second pass plus pilot sample: quality.md.
13. Concise goal: CLAUDE.md.

Status: mapped in documentation, not implemented or independently verified for semantic equivalence. The coding agent must check the actual implementation against this matrix. No runtime tests have been executed.
