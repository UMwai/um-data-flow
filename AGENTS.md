# Repository guidance

This checkout currently contains planning documents, not an implemented Python
package. Start with the relevant README, `specs/`, or `docs/` entry. Do not create
scaffolding or install tools just to satisfy a documentation task.

## Implementation conventions

When implementation is requested, use `src/um_data_flow/` with ingestion and
transform subpackages; shared helpers belong in `utils/`. Put schemas in
`config/`, small examples in `data/sample/`, exploratory work in `notebooks/`,
and diagrams in `docs/architecture/`.

Use PEP 8, four spaces, public type hints, snake_case modules/functions,
PascalCase classes, and uppercase constants. Name pipeline entrypoints `*_flow`.
Keep Black and Ruff configuration authoritative when those tools are introduced.

## Validation and publication

For docs, verify changed links and factual commands. The proposed environment
is `.venv` with `requirements/dev.txt`; run installation only once that manifest
exists. For implemented code, use focused pytest tests, then applicable required
checks; Black and `ruff check src tests` are the intended formatting/lint tools.
Mirror modules under `tests/`, store fixtures in `tests/fixtures/`, mark integration
cases, and target at least 85% branch coverage. Preserve production datasets.

Use Conventional Commits with subjects under 72 characters. Keep PRs focused,
reference issues, and report changes, validation, and material gaps. Update the
owned branch from current `main` before review; preserve unrelated work. Stop
once the requested result and applicable checks are complete.
