# Contributing to Yesrule

Thanks for helping. Bug reports, docs fixes, new integrations and tests are all welcome.

## Setup

```bash
# engine (Python 3.13+, uv)
cd engine && uv sync
uv run pytest -q                                   # unit, API and end-to-end tests
uv run ruff check src tests
uv run python stress/fuzz.py --cases 100000 --seed 1   # property test of the safety invariants

# dashboard (Node 22+)
cd dashboard && npm ci
npm run typecheck && npm run lint && npm test
npm run e2e                                        # Playwright, starts its own engine

# n8n node
cd integrations/n8n-nodes-yesrule && npm ci && npm test
```

If you change the API, run `npm run gen:api` in `dashboard/` and commit the updated `src/api/schema.d.ts` (CI fails if it drifts).

## Rules that must not break

Decision logic in `engine/src/yesrule/core/` is pure and has no LLM in it. Keep it that way. Every change must keep the invariants checked by `stress/fuzz.py`, for example: high risk is never auto-approved, a crossed hard line always asks a person, and a learned rule never matches a past denial. If you add decision logic, add an invariant for it.

## Good first issues

Look for issues labelled `good first issue`. Good places to start:
- a new risk reason in `core/risk.py` (with a test)
- another import format in `importer.py`
- a new notification channel in `channels.py` alongside Telegram and Slack
- docs and examples for an integration

## Pull requests

- One focused change per PR, with tests.
- Describe what changed and how you verified it.
- Never include real tokens or secrets in tests, logs or screenshots.
