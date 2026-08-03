# Candidate Solution Proposal

Based on the project brief, a strong candidate solution is a local, browser-based exploratory data review tool that lets a researcher load a tabular file, validate it, and receive a clear report without writing Python.

## What the solution would provide
- A simple way to load a local dataset, starting with CSV files.
- Validation of required columns, expected data types, and obvious data issues.
- A report that shows:
  - record counts
  - missing values
  - basic descriptive statistics
  - simple visual comparisons
  - visible source information and limitations
- A clearly visible failure state when validation does not pass.

## Why this fits the brief
- It supports a local, no-code experience for a researcher.
- It keeps the analysis logic centered on Python while making the output accessible through the browser.
- It respects the requirement that dataset-specific rules stay in one replaceable profile rather than being spread through the app.

## Recommended scope for the first version
- Focus on one input type first: local CSV.
- Validate a small set of required fields and basic data quality rules.
- Present a compact set of high-value summaries and a few straightforward charts.
- Keep the experience plain, explanatory, and reliable.

## Open points still to confirm
- Which dataset fields and rules are required for the first dataset
- Which summaries and visuals matter most
- How much recovery is needed after interruption
- What size of data should be supported first
