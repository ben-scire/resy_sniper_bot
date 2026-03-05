# AGENTS.md

## Cursor Cloud specific instructions

**Project:** `resy_sniper_bot` — a Python bot for auto-booking Resy restaurant reservations.

**Stack:** Python 3.11+, `requests` library, setuptools build system.

### Quick reference

- **Install deps:** `pip install -e ".[dev]"`
- **Lint (type check):** `mypy resy_sniper/` — the source code currently has pre-existing type annotation issues (missing annotations, missing `types-requests` stubs, duplicate method name `getReservationDetails`)
- **Tests:** `pytest` — no tests exist yet
- **Build:** `python3 -m build`

### Caveats

- The original `pyproject.toml` from the upstream source had a TOML syntax error (unclosed string in `keywords`) and a wrong license file reference (`LICENSE.txt` vs `LICENSE`). Both have been fixed.
- `pip install` goes to user site-packages; ensure `~/.local/bin` is on `PATH` for `mypy`/`pytest` commands.
- The Resy API requires real credentials (apiKey + authToken from browser console) to make successful requests. Without credentials, API calls will return empty responses that fail JSON parsing.
