# Contributing

Thank you for contributing to **Deribit History Client**.

This project provides a lightweight and structured Python client for accessing Deribit’s public historical market data, with a strong focus on:

- Simplicity and transparency
- Stable API interaction
- Explicit schema validation
- Ease of integration into research and analytics pipelines

Contributions should prioritize clarity, correctness, and long-term maintainability over excessive abstraction or feature bloat.

The goal is a small, reliable library that makes historical data access predictable and safe.

---

## Design Principles

All changes should align with the following principles:

- Minimal dependencies and simple architecture
- Clear separation between HTTP transport, client logic, and schema validation
- Explicit error handling and predictable failure modes
- No hidden retries, silent fallbacks, or implicit API behavior
- Backwards compatibility whenever reasonably possible

Avoid introducing complex frameworks, heavy abstractions, or opaque magic that obscures how data is fetched or validated.

---

## Contribution Workflow

1. Fork the repository
2. Create a focused feature or fix branch
3. Keep commits small and logically scoped
4. Open a Pull Request with a clear technical description

The Pull Request should clearly explain:

- The problem being solved or improvement introduced
- Any changes to API behavior or schemas
- Impact on existing users or integrations

---

## Commit Conventions

Use concise and descriptive commit messages:

```
feat: add support for new historical endpoint
fix: handle empty trade responses correctly
docs: clarify timestamp limitations
test: improve schema validation coverage
refactor: simplify request layer
```

---

## Development Setup

Install the project in editable mode with development dependencies:

```bash
pip install -e .[dev]
```

Run linting:

```bash
ruff check .
```

Run tests:

```bash
pytest
```

Run integration tests against the live Deribit API:

```bash
pytest -m external
```

---

## Schema Updates

If the Deribit API response format changes:

```bash
python scripts/generate_schemas.py
```

Before committing updated schemas:

- Verify that changes reflect real API updates
- Ensure existing client logic still behaves correctly
- Document any breaking structural changes in the PR

Schema regeneration should be intentional and not part of unrelated changes.

---

## Testing & Validation

Before submitting a Pull Request:

- All unit tests must pass
- Linting must be clean
- Schema validation must remain consistent

If new endpoints or data structures are introduced:

- Add schema coverage
- Add tests
- Update documentation accordingly
