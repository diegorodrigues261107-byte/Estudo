🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

**Social Bingo for real-world mixers.** Meet new people, spot shared fun facts, and race to complete a bingo row.

> Built with FastAPI, Jinja2, and HTMX for a fast, interactive, server-rendered experience.

---

## ✨ Why it matters

- Turn icebreaker events into a playful game.
- Keep the experience hands-on with live card updates and instant feedback.
- Make small groups feel more connected through shared questions.

## 🚀 What you can do

- Start a new bingo game instantly.
- Click squares as you meet people or discover matching answers.
- Watch the board update without a full page reload.
- Reset anytime and play again.

## 🛠️ Tech stack

- `FastAPI` for backend routes and session handling
- `Jinja2` for HTML templates
- `HTMX` for server-driven interactivity
- `Ruff` for linting and `pytest` for tests

## ▶️ Quick start

```bash
cd /workspaces/Estudo
uv sync
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open http://localhost:8000 in your browser and start playing.

## 📁 Key files

- `app/main.py` — app routes and session setup
- `app/game_service.py` — game session / state management
- `app/game_logic.py` — bingo card generation and win rules
- `app/templates/` — UI templates and HTMX fragments
- `app/static/` — CSS and client assets
- `tests/` — API and logic coverage

## 📚 Workshop guide

The workshop content is available from the lab website or inside the repo:

- `workshop/` — offline lab guide content
- `README.pt_BR.md` and `README.es.md` — translated project landing pages
