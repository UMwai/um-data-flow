# Repository Guidelines

## Project Structure & Module Organization
Create a Python package namespace under `src/um_data_flow/` and mirror each data flow as its own subpackage (for example `src/um_data_flow/ingestion/` or `.../transforms/`). Shared helpers should stay in `src/um_data_flow/utils/` to keep imports predictable. Place reusable configuration schemas in `config/` and version small reference datasets or fixtures in `data/sample/`. Keep notebooks or exploratory analyses in `notebooks/` and export any diagrams into `docs/architecture/` so the main package stays lightweight.

## Build, Test, and Development Commands
Use an isolated environment per machine: `python -m venv .venv && source .venv/bin/activate`. Install dependencies with `pip install -r requirements/dev.txt` once the dependency list is updated; prefer pinning versions for reproducibility. Run `pytest` from the repository root to execute the suite, and add `pytest -k <pattern>` for targeted checks. Format code with `black src tests` and lint with `ruff check src tests`; run both before opening a pull request.

## Coding Style & Naming Conventions
Follow PEP 8 with 4-space indentation and type hints on all public functions. Modules and packages should use `snake_case`, classes `PascalCase`, and constants `UPPER_SNAKE_CASE`. Keep function names verbs (`load_events`, `build_graph`) and ensure pipeline entrypoints end in `_flow` for quick discovery. Use `black` for formatting consistency and `ruff` to enforce import order, unused code rules, and docstring hygiene.

## Testing Guidelines
Tests belong in `tests/` with filenames that mirror the module under test (`tests/test_ingestion.py`). Use `pytest` fixtures for shared setup and place fixture data in `tests/fixtures/` so production datasets remain untouched. Aim for ≥85% branch coverage; add regression tests for every bug fix and document non-trivial scenarios in test docstrings. Group slow or integration tests with the `@pytest.mark.integration` marker so they can be skipped locally via `pytest -m "not integration"`.

## Commit & Pull Request Guidelines
Adopt Conventional Commits (`feat:`, `fix:`, `chore:`) and keep subject lines under 72 characters; include a short imperative summary and a focused body describing the change and validation steps. Reference GitHub issues with `Closes #<id>` when applicable. Pull requests should outline the motivation, screenshots or sample output for user-facing changes, and explicit test evidence (commands executed and results). Request review once checks pass and the branch is rebased onto the latest `main`.
