# Repository Notes

- This Python/FastAPI service renders emoji and text into images. Keep rendering and HTTP contracts in `src/` and use the checked-in assets for tests.
- From the repository root, use Python 3.15.3 as in CI. Create a virtual environment with `python -m venv .venv`, activate it, then run `python -m pip install -r requirements-dev.txt`.
- Run `ruff check src/ tests/` and `pytest tests/ -v --cov=src --cov-report=term-missing`. The tests use local fixtures and the in-process FastAPI client; they do not require external credentials.
- Optionally run `lefthook install` in the activated environment to enable the pre-commit check.
