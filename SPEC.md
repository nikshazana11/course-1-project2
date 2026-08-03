# Specification: Local Exploratory Data Review Tool

## 1. Purpose
Provide a local, browser-based experience for a researcher to review a tabular dataset without writing Python. The tool must allow the user to load a local file, validate it against a declared dataset profile, and receive a plain-language report that shows record counts, missingness, useful summaries, and simple visual relationships. The report must keep the data source and known limitations visible at all times.

## 2. Browser-to-Python user route
1. The user opens the application in a browser.
2. The user selects a local data file from the device.
3. The browser passes the selected file to a local Python-backed analysis step.
4. The Python layer validates the file against the selected dataset profile and prepares a report structure.
5. The browser receives the analysis result and renders either:
   - a successful report, or
   - a clearly visible failure state.
6. The user can reopen the last completed result without re-running from scratch when the previous run completed successfully.

## 3. Required observable behaviour
The application must make the following observable to the user:
- An explicit indication of the current source file and whether it has been loaded.
- A visible status for the run, including whether it is in progress, completed successfully, or failed.
- A report that includes:
  - record counts,
  - an overview of missing values,
  - useful descriptive summaries,
  - simple visual relationships,
  - visible provenance and limitations.
- A clear distinction between a successful report and a failed analysis.
- Plain-language labels and short explanations rather than technical jargon.

## 4. Visible provenance and limitations
Every successful report must make the following visible:
- Source: the data file that was analyzed, including its local origin.
- Analysis profile: the dataset profile used for validation and reporting.
- Run context: the time the analysis was performed and whether the result is the latest completed run.
- Known limitations: the scope and constraints of the current version, such as initial support for local CSV files, small-to-medium file expectations, and the fact that validation is rule-based rather than perfect data cleaning.

The report should not hide the fact that the analysis is based on a specific profile and a specific local file.

## 5. Failure behaviour
Validation and analysis failures must be visible and must not be presented as a successful empty report.

When a run fails, the application must:
- show a clearly visible failure state,
- list the specific validation or processing issues that caused the failure,
- avoid presenting a completed summary as if it were successful,
- preserve any earlier completed result that is still valid for review,
- allow the user to retry the analysis without losing the previous successful output.

Failure may occur because of invalid values, missing required structure, unreadable input, or an interrupted processing step.

## 6. Dataset-replacement boundary
Dataset-specific logic must remain in a single replaceable profile rather than being embedded throughout the application.

The boundary is as follows:
- The core application handles the general flow of loading, validating, summarizing, rendering, and reporting.
- The dataset profile holds the dataset-specific rules, including what constitutes required structure, allowed values, and any dataset-specific validation expectations.
- Replacing one dataset with another should require changing the profile and input file, not a rewrite of the core reporting flow.
- The application must not hard-code dataset-specific assumptions into the general reporting logic.

## 7. Explicit non-goals
This first version does not aim to provide:
- support for remote or cloud-hosted datasets,
- support for very large datasets or high-volume streaming workflows,
- a programming environment for the user,
- advanced predictive modelling or custom analytic workflows,
- a claim that the tool can fully repair or infer missing data beyond the configured validation rules.

## 8. Acceptance criteria
The implementation is acceptable when:
- a valid local dataset produces a complete report,
- an invalid dataset produces a visible failure state with specific issues,
- a successful report clearly shows its source, profile, and limitations,
- dataset replacement is possible by changing the dataset profile and input data without changing the core application flow.
