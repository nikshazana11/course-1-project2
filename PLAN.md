# Implementation Plan

## Guiding constraints
- Keep the selected architecture: a browser front end that sends a local file to a local Python-backed analysis step.
- Keep dataset-specific logic in one replaceable profile rather than spreading it through the application.
- Implement the complete experience described in SPEC.md in small, reviewable increments.
- Keep the workshop start command and test command unchanged throughout the work.
- Do not replace the selected architecture with a different approach or assume unapproved dataset-specific fields or statistics.

## Core work

### Increment 1 — App shell, file selection, and status framing
Goal: create the first observable browser experience without claiming analysis is complete.

Scope
- Create the browser shell with a clear area for file selection, run status, and report output.
- Add a local file picker that accepts a CSV file from the device.
- Add a visible status state for “idle”, “selected”, and “in progress”.
- Add a placeholder report area that is empty until a run completes.

Observable browser behaviour
- The user can open the app and see a simple, clear interface.
- The user can choose a local file and see the selected file name in the UI.
- The UI shows that the app is ready to analyze the selected file.

Named checks
- Check 1: The app renders a visible file picker and status area.
- Check 2: Selecting a file updates the UI with the chosen file name.
- Check 3: The app does not present a report before analysis is complete.

Recoverable repository state
- The repository remains in a runnable checkpoint with the UI shell and file-selection flow in place.
- If the increment is interrupted, the work can be resumed from the shell-and-selection state without losing the earlier scaffold.

Dependencies
- None required for the core flow. The browser can use standard HTML/CSS/JavaScript and Python can use the standard library for initial file handling.
- Simpler alternative considered: a single-page script with inline logic only. Rejected because the selected architecture needs a clear separation between browser UI, Python analysis, and profile-driven rules.

### Increment 2 — Dataset profile contract and validation pipeline
Goal: introduce the replaceable dataset-profile boundary and the first validation pass.

Scope
- Define the dataset-profile contract as the single location for dataset-specific expectations.
- Add a first validation pass that checks the basic structure needed by the spec: file readability, required structure, and obvious invalid values.
- Keep validation rules inside the profile rather than hard-coding them into the UI or reporting logic.

Observable browser behaviour
- The user sees a clear “processing” state after selecting a file.
- When validation succeeds, the UI transitions to a success state.
- When validation fails, the UI shows a visible failure state with specific issues.

Named checks
- Check 1: A file that satisfies the profile produces a success transition.
- Check 2: A file that violates the profile produces a visible failure state with issue text.
- Check 3: The validation logic is driven by the profile rather than scattered conditionals in the UI.

Recoverable repository state
- The repository remains in a checkpoint where validation can be retried without losing the earlier UI shell.
- The profile can be replaced or adjusted without rewriting the surrounding flow.

Dependencies
- None beyond the standard Python runtime and the workshop’s existing test command.
- Simpler alternative considered: embedding validation rules directly in the browser layer. Rejected because it would violate the profile-boundary requirement and make dataset replacement harder.

### Increment 3 — Success report rendering with provenance and limitations
Goal: make the first successful report observable and complete.

Scope
- Render the first success report with the required high-level sections: record counts, missingness overview, useful summaries, and simple visual relationships.
- Include visible provenance and limitations blocks showing the source file, profile used, run context, and known limitations.
- Keep labels plain and explanatory.

Observable browser behaviour
- The user sees a completed report that clearly states the source file and the profile used.
- The report includes a visible limitations section and the current run context.
- The report distinguishes clearly between a successful analysis and a failed analysis.

Named checks
- Check 1: A successful report shows record counts and missingness information.
- Check 2: The report shows source, profile, run context, and limitations.
- Check 3: The report remains understandable to a non-programming user.

Recoverable repository state
- The repository remains in a checkpoint where the latest completed report can be reopened without re-running from scratch.
- The report rendering can be refined later without losing the earlier successful state.

Dependencies
- None required for the first report. The core report can be built with browser-native rendering and simple Python summaries.
- Simpler alternative considered: showing only raw numbers with no visible provenance. Rejected because the spec requires visible source and limitations.

### Increment 4 — Failure handling, recovery, and rerun flow
Goal: make failure visible and recoverable without hiding earlier successful output.

Scope
- Ensure failed runs do not appear as successful empty reports.
- Preserve the last completed result so it can be reopened after a failure or interruption.
- Allow the user to retry a run without losing the earlier successful output.

Observable browser behaviour
- If a run fails, the user sees a failure banner and the specific issues that caused the failure.
- If a previous successful result exists, it remains visible and accessible.
- A retry produces a new result without erasing the prior success state.

Named checks
- Check 1: A failed run shows a visible failure state instead of a success summary.
- Check 2: A previous successful result remains accessible after a failure.
- Check 3: Retry after failure produces a fresh run without losing the prior result history.

Recoverable repository state
- The repository remains in a checkpoint where success and failure states are both preserved and reviewable.
- The recovery path can be extended later without breaking the earlier behavior.

Dependencies
- No new dependency is required. The recovery behavior can be implemented using simple persisted result state in the local app workflow.
- Simpler alternative considered: overwriting the previous result on every run. Rejected because the spec explicitly requires preserving the last completed result.

## Extensions

### Extension A — Richer visual relationships and summary depth
Goal: extend the first report after the core experience is complete.

Scope
- Add more varied summary views and additional simple visual relationships only after the core path is working.
- Keep the same profile-driven boundary and visible provenance requirements.

Observable browser behaviour
- The user can see richer visual and summary content without losing the existing core report structure.

Named checks
- Check 1: The core report remains visible when richer visuals are added.
- Check 2: The existing provenance and failure behavior still work.

Recoverable repository state
- The repository remains in a stable checkpoint where the richer visuals can be toggled or removed without breaking the core experience.

Dependencies
- Optional only. If richer charting is approved later, a lightweight plotting library could help, but a browser-native SVG or canvas approach is the simpler alternative and should be preferred first.

### Extension B — Additional input support
Goal: add support for another file type only after the CSV-first core is complete and approved.

Scope
- Add support for an additional input format only if the project later approves it.
- Keep the same profile-driven validation and reporting model.

Observable browser behaviour
- The user can select an additional supported file type and receive the same report structure.

Named checks
- Check 1: The new format follows the same validation and reporting flow.
- Check 2: The original CSV path still works unchanged.

Recoverable repository state
- The repository remains in a checkpoint where the new input path can be turned off or reverted without breaking the existing flow.

Dependencies
- Optional only. Any new parser dependency would need approval; the simpler alternative is to keep the first release limited to CSV and use the standard library first.

## Recommended order
1. App shell and file selection.
2. Dataset profile and validation.
3. Success report rendering with provenance and limitations.
4. Failure handling and recovery.
5. Extensions only after the core flow is complete and accepted.
