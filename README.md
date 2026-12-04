<p align="center"><img src="docs/img/logo.svg" alt="Yesrule" width="420"></p>

<p align="center">
<b>An approval layer for AI agents that learns rules from your own decisions.</b><br>
<a href="https://github.com/Harshit-Makraria/yesrule/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Harshit-Makraria/yesrule/actions/workflows/ci.yml/badge.svg"></a> <img alt="tests" src="https://img.shields.io/badge/tests-89%20passing-2f45ff"> <img alt="fuzz" src="https://img.shields.io/badge/property%20test-500k%20cases%2C%200%20failures-141518"> <img alt="python" src="https://img.shields.io/badge/python-3.13-141518"> <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-141518"></a> <img alt="MCP" src="https://img.shields.io/badge/MCP-server-2f45ff">
</p>

<p align="center"><a href="#60-second-quick-start">Quick start</a> · <a href="#how-it-works-in-one-story">How it works</a> · <a href="#integrations">Integrations</a> · <a href="#how-rule-learning-works">Rule learning</a> · <a href="#faq-and-limitations">FAQ</a> · <a href="#contributing">Contributing</a></p>

Your agents (Claude Code, n8n workflows, MCP clients, voice agents, your own Python code) ask before doing anything risky. You answer from Telegram, Slack or the web inbox. After you've said yes to the same kind of thing enough times, Yesrule **proposes a rule**, backtests it against everything you've ever denied, and, once you accept it, approves those requests for you **with a receipt** showing why.

<!-- TODO(Harshit): record a 20-30 s demo GIF (docs/img/demo.gif) and put it here, above the screenshot.
     Suggested script: `yesrule demo` + `yesrule mine` in a terminal -> open the Rules page -> press Accept on R-1
     -> send one matching request -> it is auto-approved with a receipt -> click "Wrong" -> the rule pauses. -->

## Why Yesrule

- **Stop answering the same question 60 times.** Yesrule learns approve-rules from your own past decisions and proposes them with the evidence; nothing is applied until you press Accept.
- **Never hand over the risky ones.** Hard lines and high-risk requests always go to a person, and no learned rule can override that (checked by a 500,000-case property test).
- **Proof for every automatic yes.** Each auto-approval carries a receipt (which rule, learned from which decisions, accepted by whom) and lands in a SHA-256 hash-chained audit log.

## 60-second quick start

Needs Docker:

```bash
git clone https://github.com/Harshit-Makraria/yesrule && cd yesrule
docker compose up            # builds the dashboard + engine -> http://localhost:8787
```

Or, without Docker, see a rule get learned from demo data in three commands (needs Python 3.13+ and [uv](https://docs.astral.sh/uv/)):

```bash
cd engine && uv sync
uv run yesrule demo          # seeds 205 decisions from 30 days of realistic agency data
uv run yesrule mine          # -> R-1: send_email on n8n for acme-dental {approvals: 60, denials: 0, wilson_lower_bound: 0.94, ...}
```

Then wire up Claude Code with `uv run yesrule install claude-code --dry-run` (see [Integrations](#integrations)).

<p align="center"><img src="docs/img/rules.png" alt="Rules learned from your decisions" width="860"></p>

## How it works, in one story

1. **Your agent wants to act.** An n8n workflow is about to email a €1,200 invoice to `billing@acme-dental.com`. Instead of sending, it calls Yesrule (`POST /v1/requests`).
2. **Yesrule scores the risk** with plain reasons: amount, new vs known recipient, irreversible, production. No LLM in this path, so the same input always gets the same answer.
3. **It checks your rules in a fixed order.** Hard lines and high risk always go to a person; no learned rule can override them.
4. **No rule matches yet, so it asks you.** Your phone buzzes on Telegram or Slack with Approve and Deny buttons, and the request also appears in the web inbox. Secrets are redacted before anything leaves the server.
5. **You tap Approve.** The workflow continues down its *Approved* branch. Your decision is written to a hash-chained audit log.
6. **After a few weeks of the same yes,** the miner notices 61 approvals, 0 denials over 25 days. It proposes *"send_email on n8n for acme-dental, amount ≤ 1,795"* and backtests it against every past denial.
7. **You press Accept.** From now on those invoices go through on their own, each with a receipt: *approved by R-1, based on 61 of your approvals, accepted by you on …*
8. **If it ever gets one wrong,** click *Wrong* on the receipt. The rule pauses immediately and your correction counts as a denial.

The result: you stop answering the same question 60 times, and you never hand over the risky ones.

| Inbox | History with receipts | Phone |
|---|---|---|
| <img src="docs/img/inbox.png" width="300"> | <img src="docs/img/history.png" width="300"> | <img src="docs/img/mobile.png" width="140"> |

```mermaid
flowchart LR
    A[Agent: Claude Code / n8n / MCP / SDK] -->|POST /v1/requests| Y[Yesrule engine]
    Y --> R[Risk score + reasons]
    R --> HL{Hard line?}
    HL -->|yes| P[Ask a person: Telegram / Slack / web]
    HL -->|no| DR{Deny rule?}
    DR -->|yes| D[Auto-deny]
    DR -->|no| HR{High risk?}
    HR -->|yes| P
    HR -->|no| AR{Accepted approve rule?}
    AR -->|yes| OK[Auto-approve + receipt]
    AR -->|no| P
    P --> M[Miner proposes rules from your decisions]
    M -->|you press Accept| AR
    Y -.every step.-> L[(Hash-chained audit log)]
```

<details><summary>Plain-text version</summary>

```
agent ──► Yesrule ──► risk score + reasons ──► hard line?  → ask a person
                                          ├──► deny rule?  → auto-deny
                                          ├──► high risk?  → ask a person (no rule can override)
                                          ├──► approve rule (accepted by you)? → auto-approve + receipt
                                          └──► otherwise   → ask a person (Telegram / Slack / web)
                         every step ──► tamper-evident hash-chained audit log
```

</details>

## Why it's different

| | Yesrule | Typical HITL tools |
|---|---|---|
| Learns rules from your decisions | ✅ Wilson-bound confidence, backtested, never auto-applied | ❌ you write every rule by hand, or approve forever |
| Receipt on every automatic approval | ✅ rule, evidence, who accepted it | ❌ |
| High risk can never be auto-approved | ✅ enforced in the decision order and tested on 1,000,000 random cases | varies |
| Works across tools | Claude Code hook, n8n node, MCP server, Python SDK, REST | usually one platform |
| Tamper-evident audit log | ✅ SHA-256 chain, `yesrule audit verify` | rarely |
| Self-hosted, no LLM in the decision path | ✅ decisions are deterministic | often SaaS |

## Run from source

Full setup with the dashboard:

```bash
cd dashboard && npm ci && npm run build      # React app → served by the engine
cd ../engine && uv sync
uv run yesrule demo          # 30 days of realistic agency data
uv run yesrule mine          # → 3 proposed rules with evidence
uv run yesrule serve         # dashboard + API on http://localhost:8787 (OpenAPI docs at /docs)
```

Working on the dashboard: `npm run dev` in `dashboard/` (hot reload on :5173, API proxied to the engine on :8787).

## Integrations

| Integration | How |
|---|---|
| Claude Code | `yesrule install claude-code` adds PreToolUse/PostToolUse hooks |
| n8n | community node in `integrations/n8n-nodes-yesrule` (Approved / Denied outputs) |
| MCP clients (Claude Desktop, Cursor, Codex, ...) | `yesrule mcp` over stdio |
| Python | `yesrule.sdk.Yesrule` with a `@guard` decorator |
| Anything else | REST API, OpenAPI docs at `/docs` |
| Telegram / Slack | set the `YESRULE_TELEGRAM_*` / `YESRULE_SLACK_*` variables from `.env.example` |

### Claude Code
```bash
uv run yesrule install claude-code --dry-run   # shows exactly what changes in ~/.claude/settings.json
uv run yesrule install claude-code             # backs up your settings, adds PreToolUse/PostToolUse hooks
uv run yesrule install claude-code --remove    # removes only Yesrule's hooks
```
- Low-risk calls still use Claude Code's normal prompt, and your answer there becomes training data.
- Risky calls (`npm publish`, `git push --force`, `rm -rf`, edits to `.env`) are sent to your phone.
- **If the engine is down or nobody answers, it falls back to the normal prompt. It never silently allows.**

### n8n
`integrations/n8n-nodes-yesrule`: a **Yesrule Approval** node with **Approved** and **Denied** outputs.

### MCP (Claude Desktop, Cursor, Codex, any MCP client)
```json
{ "mcpServers": { "yesrule": { "command": "uv", "args": ["--directory", "/path/to/yesrule/engine", "run", "yesrule", "mcp"] } } }
```
Tools: `request_approval`, `check_approval`, `list_pending`, `explain_rules`.

### Python
```python
from yesrule.sdk import Yesrule
yr = Yesrule(agent="billing-bot")

@yr.guard(action="refund", amount=lambda order_id, value: value, reversible=False)
def refund(order_id: str, value: float): ...
```

### Bring your history
`yesrule import decisions.json` accepts a simple JSON list or an **n8n executions export** (Send-and-Wait approval nodes), so rule learning starts from your past decisions instead of from zero.

## How rule learning works

1. Group your human decisions by *action shape* (platform, action, target, known recipient, environment, client).
2. A group qualifies only with **≥10 approvals, zero denials, spread over ≥2 days**.
3. Confidence is the **95% Wilson lower bound** of the approval rate, and must be at least 0.90 (35 clean approvals). "Suggest early" mode lowers the bar to 0.80.
4. The rule is the **tightest** fit: amount ≤ the largest amount you actually approved.
5. It's **backtested** against all history: if it would have approved anything you denied, it's dropped.
6. It's created as `proposed`. Nothing changes until you press **Accept**.
7. **Drift watch:** mark an automatic approval as "Wrong" and the rule is paused, with your correction counted as a denial.

## Features

- Risk scoring with plain reasons
- Hard lines that always go to a person
- Two-person approvals (`approvals_needed`)
- Expiry
- Secret redaction before anything goes to chat
- Signed Slack requests (HMAC with replay protection) and a Telegram secret token
- Insights: automation rate, response time, time saved
- Monthly per-client reports for agencies
- Dashboard: Inbox, History, Rules, Hard lines, Insights, Audit, with light/dark themes and a phone layout

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Engine | Python 3.13, FastAPI, Pydantic v2, SQLAlchemy 2 | typed models end to end; SQLite by default, Postgres by URL |
| Decisions | pure functions in `core/`, no LLM | deterministic and testable; the same input always gets the same answer |
| Dashboard | React 19, TypeScript (strict), Vite | fast builds, code-split per page |
| Data | TanStack Query | caching, polling, optimistic approve/deny with rollback |
| Routing | TanStack Router | type-safe routes, lazy pages preloaded on hover |
| API types | openapi-typescript + openapi-fetch | generated from FastAPI's OpenAPI schema; CI fails if they drift |
| Styling | Tailwind CSS v4 design tokens, Motion | one token set for light and dark themes; layout animations |
| Tests | pytest, a 500k-case property test, Vitest + Testing Library, Playwright | unit → property → component → real browser |
| Ship | multi-stage Docker (Node build → Python runtime, non-root), GitHub Actions | |

## Testing

| Suite | What it checks |
|---|---|
| `engine/tests` (66 tests) | unit, API and end-to-end loops: learning, the Telegram and Slack webhooks, the hook, the installer, MCP, the importer and dashboard serving (including path traversal) |
| `dashboard` Vitest (14 tests) | components against a mocked engine: rendering, decisions, empty and error states, input parsing |
| `dashboard` Playwright (9 tests) | the real UI against a real engine: ask → decide → learn → accept → auto-approve → flag pauses the rule, plus hard lines, theme and phone width |
| `engine/stress/fuzz.py` | **500,000 randomised cases** per run, checked against safety invariants (below) |
| `integrations/n8n-nodes-yesrule` | type-checks against real `n8n-workflow` types, plus logic tests |

Invariants checked by `stress/fuzz.py`:
- high risk is never auto-approved
- a crossed hard line always asks a person
- inactive rules never change a verdict
- a learned rule never matches a past denial
- the amount bound is never wider than what was approved
- risk is always the capped sum of its reasons
- every edit, deletion, reorder or forged hash in the audit log is detected
- secrets never survive redaction
- the first final decision always wins through the real database

```bash
uv run python stress/fuzz.py --cases 500000 --seed 1
```

Results: seed 1 and seed 2 each ran **500,000 cases with 0 failures**.

The harness was itself verified by **planting bugs** in a scratch copy of the engine. Every planted bug was caught.

## Layout
```
engine/                     Python 3.13 · FastAPI · SQLAlchemy · Pydantic
  src/yesrule/core/         pure decision logic (risk, rules, miner, audit, redact)
  src/yesrule/adapters/     Claude Code hook, MCP server
  stress/fuzz.py            500k-case property test
dashboard/                  React 19 · TypeScript · Vite · Tailwind v4 · TanStack Query/Router
  src/api/                  generated OpenAPI types, typed client, query hooks
  src/routes/               one lazy-loaded page per section
  e2e/                      Playwright tests (start their own engine)
integrations/n8n-nodes-yesrule/   n8n community node (TypeScript)
docs/OVERVIEW.md · docs/BUILD_LOG.md
```

## FAQ and limitations

**Does an LLM decide anything?** No. Risk scoring, rule matching and rule mining are deterministic pure functions in `engine/src/yesrule/core/`.

**Can a learned rule approve something risky?** No. Hard lines and high-risk requests are checked before approve rules, and the property test asserts this on every run.

**What happens if the engine is down?** The Claude Code hook falls back to Claude Code's normal permission prompt; it never silently allows.

**Where is data stored?** SQLite (`yesrule.db`) by default; set `YESRULE_DATABASE_URL` for Postgres.

Current limitations:
- Python 3.13+ is required for the engine.
- The n8n node is installed from this repo; it is not yet published to npm.
- It is self-hosted only; there is no hosted version.
- Rules need history: a group qualifies only after at least 10 approvals over 2+ days (use `yesrule import` to bring past decisions).

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, tests and the safety invariants every change must keep. Look for issues labelled `good first issue`; good starting points are new risk reasons in `core/risk.py`, more importer formats in `importer.py`, and new notification channels in `channels.py`.

## License

[MIT](LICENSE)
