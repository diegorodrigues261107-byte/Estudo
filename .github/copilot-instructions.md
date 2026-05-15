# Copilot Instructions

## Dev checklist

- [ ] `uv sync`
- [ ] `uv run ruff check .`
- [ ] `uv run pytest`
- [ ] `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`

## Project summary

This is a FastAPI app with Jinja2 templates and HTMX interactions for a social bingo experience.
The main logic lives in `app/game_service.py` and `app/game_logic.py`; templates are in `app/templates`.

## Design guide

- Use the Cruzeiro Esporte Clube color palette and brand-inspired styling consistently.
- Keep UI changes in templates and CSS together.
- Favor clear, bold layouts with strong contrast and star-themed accents.
- Preserve the existing HTMX post-swap flow when updating screens or components.

## Notes

- Do not preview the app in VS Code Simple Browser; use a full browser instead.
- Ignore `.solutions/` unless explicitly asked.
