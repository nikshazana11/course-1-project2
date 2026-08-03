# Test Plan

This plan defines expected evidence before implementation for the application described in [SPEC.md](SPEC.md), guided by [PLAN.md](PLAN.md) and [PROJECT_BRIEF.md](PROJECT_BRIEF.md). Every check below is marked as Not yet observed. No implementation claims are made here, and no commands are assumed to have passed.

## 1. Scope and approach
The tests below are intended to confirm the expected observable behaviour of the completed application before implementation is considered complete. They focus on independently checkable evidence rather than internal implementation details.

## 2. Independently checkable fixtures

### Fixture A — Valid CSV fixture
- Purpose: exercise the success path.
- Input shape: a local CSV file that contains at least one identifier column, one numeric column, and one categorical or date column, with no obvious invalid values.
- Expected evidence: the app reaches a successful report state and shows the expected report sections.
- Spec connection: [SPEC.md](SPEC.md) sections 2, 3, 4, and 8.
- Status: Not yet observed.

### Fixture B — Invalid structure fixture
- Purpose: exercise a visible failure caused by missing required structure.
- Input shape: a local CSV file that is missing a required column or otherwise fails the profile-defined structure expectations.
- Expected evidence: the app shows a visible failure state with a specific issue list.
- Spec connection: [SPEC.md](SPEC.md) sections 2, 5, and 8.
- Status: Not yet observed.

### Fixture C — Invalid value fixture
- Purpose: exercise a visible failure caused by invalid values.
- Input shape: a local CSV file that contains an obvious invalid value such as text in a numeric field or an impossible date.
- Expected evidence: the app shows a visible failure state and names the invalid value issue clearly.
- Spec connection: [SPEC.md](SPEC.md) sections 5 and 8.
- Status: Not yet observed.

### Fixture D — Unreadable or malformed fixture
- Purpose: exercise a visible failure caused by input readability or parsing problems.
- Input shape: a malformed or unreadable local file.
- Expected evidence: the app shows a visible failure state rather than a successful empty report.
- Spec connection: [SPEC.md](SPEC.md) sections 5 and 8.
- Status: Not yet observed.

### Fixture E — Alternate valid fixture
- Purpose: detect hard-coded or fixture-specific results.
- Input shape: a second valid CSV file that differs in content from Fixture A while still satisfying the same general profile expectations.
- Expected evidence: the visible summary content changes in response to the new input rather than staying fixed.
- Spec connection: [SPEC.md](SPEC.md) sections 3, 6, and 8.
- Status: Not yet observed.

### Fixture F — Clean-start fixture
- Purpose: confirm the initial empty state.
- Input shape: no prior loaded file and no prior completed result state.
- Expected evidence: the app opens in a clean initial state without presenting stale content.
- Spec connection: [SPEC.md](SPEC.md) sections 2, 3, and 8.
- Status: Not yet observed.

## 3. Expected evidence checks

### Check 1 — Clean-start run
- Objective: verify the initial browser experience.
- Procedure: launch the app in a fresh state with no prior run history.
- Expected evidence: the app shows a clear file picker, a visible status state for the initial state, and an empty report area that does not imply a previous result.
- Spec connection: [SPEC.md](SPEC.md) sections 2 and 3.
- Status: Not yet observed.

### Check 2 — Valid input success path
- Objective: verify the browser-to-Python success route.
- Procedure: use Fixture A from the browser.
- Expected evidence: the browser shows the selected file, transitions through a visible in-progress status, and then renders a success report with visible report sections for counts, missingness, summaries, and visual relationships.
- Spec connection: [SPEC.md](SPEC.md) sections 2, 3, and 8.
- Status: Not yet observed.

### Check 3 — Invalid input failure path
- Objective: verify that failures are visibly distinct from success.
- Procedure: use Fixture B or Fixture C from the browser.
- Expected evidence: the app shows a clearly visible failure state, lists the specific issue or issues, and does not present a successful summary as if it had completed.
- Spec connection: [SPEC.md](SPEC.md) sections 3 and 5.
- Status: Not yet observed.

### Check 4 — Provenance and limitations are visible on success
- Objective: verify the required visible provenance and limitations.
- Procedure: complete a successful run with Fixture A.
- Expected evidence: the rendered report visibly shows the source file, the analysis profile used, the run context, and the known limitations of the current implementation.
- Spec connection: [SPEC.md](SPEC.md) section 4.
- Status: Not yet observed.

### Check 5 — Browser-to-Python boundary is preserved
- Objective: verify the selected architecture boundary.
- Procedure: use the browser to select a file and review the resulting report.
- Expected evidence: the browser remains responsible for file selection, status display, and report rendering, while the resulting analysis outcome is produced through a local Python-backed step; the same browser flow remains intact when the dataset profile changes.
- Spec connection: [SPEC.md](SPEC.md) sections 2 and 6.
- Status: Not yet observed.

### Check 6 — Hard-coded results are not used
- Objective: detect hard-coded or fixture-specific results.
- Procedure: run Fixture A and then Fixture E.
- Expected evidence: the visible summary content changes when the input data changes, rather than remaining fixed or identical across different valid inputs.
- Spec connection: [SPEC.md](SPEC.md) sections 3, 6, and 8.
- Status: Not yet observed.

### Check 7 — Keyboard accessibility of primary actions
- Objective: verify that the main workflow can be completed without a mouse.
- Procedure: use only keyboard input to select a file, start analysis, and review the resulting state.
- Expected evidence: the primary controls can receive focus, keyboard activation works, and the visible state changes are understandable without a pointer.
- Spec connection: [SPEC.md](SPEC.md) sections 2 and 3.
- Status: Not yet observed.

### Check 8 — Narrow-screen usability
- Objective: verify the interface remains usable on a narrow viewport.
- Procedure: view the app at a narrow width such as a phone-sized viewport while using a valid fixture.
- Expected evidence: the main controls, status messages, and report sections remain readable and accessible without layout breakage or hidden critical content.
- Spec connection: [SPEC.md](SPEC.md) sections 3 and 8.
- Status: Not yet observed.

### Check 9 — Recovery after failure and retry
- Objective: verify that earlier completed output is preserved.
- Procedure: run Fixture A successfully, then run Fixture B or Fixture C to create a failure, then retry with Fixture A again.
- Expected evidence: the failure is displayed clearly, the earlier successful report remains available for review, and the retry does not erase the earlier successful output.
- Spec connection: [SPEC.md](SPEC.md) sections 2 and 5.
- Status: Not yet observed.

## 4. Notes on expected values
- No dataset counts are prescribed here.
- No exact statistical values are prescribed here.
- The expected evidence is limited to visible behaviours, presence of required sections, and behaviour that is directly defined by [SPEC.md](SPEC.md).
