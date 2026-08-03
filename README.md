# Purpose

This project implements a local, browser-based exploratory data review tool for a researcher working with tabular datasets. The selected architecture is a browser front end that sends a local file to a local Python-backed analysis step. The tool is intended to let a user review a dataset without writing Python, while keeping the source file, analysis profile, and known limitations visible.

# Requirements

The application must:
- support a local browser experience for a researcher,
- accept a local CSV file from the device,
- validate the selected file against a replaceable dataset profile,
- show visible report sections for record counts, missingness, useful summaries, and simple visual relationships,
- keep visible provenance and limitations in successful reports,
- show a clearly visible failure state for invalid or unreadable input,
- preserve the last completed result so it can be reopened after failure or interruption,
- keep the experience plain and explanatory for a non-programming user.

The first release is intentionally limited to local CSV input and small-to-medium datasets. It does not aim to provide remote data support, advanced modelling, or automatic data repair beyond the configured validation rules.

# Setup

Use Python 3.12 or newer.

1. Create a project virtual environment named .venv.
2. Activate the virtual environment.
3. Install development dependencies from requirements-dev.txt.

Example commands:
- python -m venv .venv
- .venv\Scripts\Activate.ps1
- python -m pip install -r requirements-dev.txt

# Test

Run the test suite with:
- python -m pytest -q

Test output is Not yet observed. Browser evidence is Not yet observed.

# Run

Start the application with:
- python app.py

The application should bind to 127.0.0.1 and use port 5050 by default.

If the default port is already in use, use:
- python app.py --port 5051
