# Repository Agent Instructions

## Mission
This repository is implementing a local, browser-based exploratory data review tool for a researcher working with tabular datasets. The selected direction is a Python-backed, no-code experience that validates data, reports record counts, missingness, useful summaries, and simple visual relationships, and keeps the source and limitations visible.

## Scope and priorities
- Start with local CSV data files and keep dataset-specific rules in one replaceable profile.
- Validation failures must be visible and must not be presented as a successful empty report.
- Keep the data source and known limitations visible in the output.
- Prefer clarity and reliability over handling very large datasets in the first version.
- Keep the experience plain and explanatory for a non-programming user.

## Required workflow
1. Read the project brief, plan options, [PLAN.md](PLAN.md), and DECISIONS before making changes.
2. Work on one approved plan item at a time. Do not begin a second item until the current one is complete and accepted.
3. Before editing code or documentation, explain what is changing, why it is needed, and how it fits the approved plan.
4. Report commands truthfully. Do not claim a command was run, a check passed, or a file changed unless that actually happened.
5. Before declaring work accepted, complete the agreed checks listed below and record the outcome in [PLAN.md](PLAN.md) and DECISIONS.
6. Update [PLAN.md](PLAN.md) and DECISIONS whenever the plan changes, a decision is made, or a check result is recorded.

## Approval guardrails
- Do not add or change dependencies without approval.
- Do not change architecture, public interfaces, source data, or expected test values without approval.
- Do not introduce secrets, credentials, or other sensitive data.
- Do not use destructive commands or unrestricted execution commands.
- Do not weaken tests or remove a failure just to make the suite pass.
- If a request would change scope beyond the approved plan, stop and ask for approval.

## Agreed checks before acceptance
- The relevant tests pass.
- Validation behavior is verified for both valid and invalid inputs.
- The report clearly distinguishes success from failure.
- Dataset-specific logic remains in a single replaceable profile.
- [PLAN.md](PLAN.md) and DECISIONS are updated with the current status and evidence.
- No sensitive data or secrets are introduced.

## Implementation notes
- Prefer small, verifiable changes over large speculative rewrites.
- Keep user-facing labels plain and explanatory.
- Preserve the visibility of the source and limitations in outputs.
- When in doubt, ask for clarification rather than assuming intent.
