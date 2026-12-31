# Contributing

KMRL-DocuSense is a collaborative team project. If you are a team member or an outside contributor,
please coordinate with the team before making substantial changes, and follow the conventions
already used in the codebase.

## Development setup (backend)

```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # add your LLM provider settings (keys stay local, never committed)
```

See [docs/setup.md](docs/setup.md) for the full setup, and [docs/architecture.md](docs/architecture.md)
for the system design.

## Before opening a pull request

- Run the backend tests: `python -m pytest -q` (from `backend/`).
- Keep changes focused and reviewable; one logical change per pull request.
- **Never commit secrets or real operational documents.** Keys belong in a git-ignored `.env`.
- Preserve existing contributor attribution and licensing (MIT, see `LICENSE`).

## Commit style

Short, imperative subject lines; explain the *why* in the body when it is not obvious.
