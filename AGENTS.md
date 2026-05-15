# AI Agent Instructions

## Dev checklist

- [ ] `uv sync`
- [ ] `uv run ruff check .`
- [ ] `uv run pytest`
- [ ] `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`

## What this project is

FastAPI + Jinja2 + HTMX social bingo. Entrypoint: `app/main.py`; state and session logic: `app/game_service.py`.

## Workflow

- Use `uv sync` to install dependencies.
- Verify changes with `uv run pytest`.
- Preview in a real browser, not VS Code Simple Browser.

## Key files

- `app/main.py` — routes and template responses
- `app/game_service.py` — per-session game state
- `app/game_logic.py` — bingo rules and card generation
- `app/templates/` — Jinja2 views
- `app/static/` — CSS and HTMX
- `tests/` — API and game logic coverage

## Notes

- Keep UI and CSS changes aligned.
- Ignore `.solutions/` unless explicitly asked.
