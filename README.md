# Canada Admissions Research — starter package
Extract the ZIP, open this folder in the coding agent and paste START_HERE.txt. No need to install every suggested library upfront. This package contains requirements, architecture, schemas, task definitions, extraction prompt templates and an optional seed workbook. It does not contain a running application. Python 3.11+ is a proposed baseline; verify local availability and dependency compatibility. Use a virtual environment. Commands in the plan are target interfaces to implement, not existing commands.

## Target workflow
Initialize → discover institutions → enumerate programs → fetch permitted official sources → extract/validate → evaluate eligibility → audit → Excel → outreach drafts. Use SQLite initially and preserve source snapshots. See PROJECT_PLAN.md and docs/spec/.

## Privacy
Keep private inputs and credentials out of Git and model context. No personal files required for general eligibility. Review the agent permissions and network costs before executing crawls. Do not assume a deny rule blocks shell access. No secrets included.
