# Contributing

Thanks for your interest in improving the Airport Operations Data Pipeline.
Contributions of all sizes are welcome — bug reports, documentation fixes,
new data-quality rules, and code improvements.

## Getting started

1. Fork the repository and clone your fork.
2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Run the pipeline once to verify your setup:

   ```bash
   python -m src.main
   ```

4. Run the test suite before and after your change:

   ```bash
   python -m unittest discover -s tests -v
   ```

## Making changes

- Create a topic branch from `main`, e.g. `fix/dq-rule-duplicates` or
  `feat/incremental-load`.
- Keep changes focused: one logical change per pull request.
- New validation rules belong in `src/transform.py` and should come with a
  unit test in `tests/` plus a row in the data-quality table in `README.md`.
- Match the existing code style (PEP 8, type hints where they help, logging
  via `src/logger_config.py` instead of `print`).
- Update `docs/data_dictionary.md` when you add or change output columns.

## Pull requests

- Describe **what** changed and **why**, and link any related issue.
- Make sure CI is green: compilation, unit tests, and the pipeline smoke
  test all run automatically on every pull request.
- If your change affects generated outputs, mention which files in
  `data/`, `reports/`, or `data/powerbi/` change.

## Reporting bugs

Please use the bug report template and include:

- the command you ran,
- the input file (or a minimal synthetic example),
- the full error output,
- your Python version and operating system.

## Good first issues

Issues labelled `good first issue` are scoped for newcomers. If you are
unsure where to start, open an issue and ask — questions are welcome.
