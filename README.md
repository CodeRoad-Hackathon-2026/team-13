# Team 13 — AI Incident Response

Hackathon workspace that groups the two repositories of our incident-response
platform into one folder. Both are git submodules (see `.gitmodules`).

| Repo | Role | Stack | Link |
|---|---|---|---|
| [`rag-core/`](rag-core) | Backend: grounded retrieval + answers over incident knowledge, with agents | Python, FastAPI, PostgreSQL + pgvector, Redis, Docker | https://github.com/Undes-core/rag-core |
| [`Incident-tracker-ui/`](Incident-tracker-ui) | Frontend: dashboard for on-call engineers to watch, approve and measure AI-triaged incidents | React 19, Vite, TypeScript, Tailwind, MSW | https://github.com/Undes-core/Incident-tracker-ui |

```bash
# First clone
git clone --recurse-submodules <this-repo>
# Already cloned without submodules
git submodule update --init --recursive
```

> **Status of the integration:** the two projects run independently today. The UI
> is built against a mock API (MSW) and, in production, expects the separate
> *orchestrator* backend (`CR-INC-Backend`) at `/api`; `rag-core` is the
> knowledge/RAG layer that orchestrator calls. That orchestrator is **not in this
> workspace** (see [Known limits](#known-limits)).

---

## 1. rag-core

### Purpose
Provider-agnostic RAG service for incident-response agents. Hybrid retrieval
(vector + full-text fused with RRF), cross-encoder reranking, and grounded
generation with **mandatory citations, confidence-based abstention and an LLM
groundedness judge**. It also ships a web UI (Ask / Search / Corpus / Setup /
Metrics), an MCP server, connectors (filesystem, git, Jira, Slack, Confluence,
CloudWatch, HTTP JSON, MCP) and a CrewAI incident crew that consumes the public
API. Deeper docs: `rag-core/README.md`, `rag-core/HACKATHON.md`, `rag-core/docs/`.

### Prerequisites
- Docker with Compose, and `make`
- Node 22 (only for building the web UI: `make ui`)
- Python 3 on the host (only used by `make secrets-key`)
- API keys for the configured providers — by default `ANTHROPIC_API_KEY` and
  `VOYAGE_API_KEY`; or `OPENAI_API_KEY` for the OpenAI combo documented in
  `.env.example`
- Free host ports: `8000` (API), `55432` (Postgres), `56379` (Redis); override
  with `API_PORT` / `POSTGRES_PORT` / `REDIS_PORT`

### Launch steps
```bash
cd rag-core
cp .env.example .env     # set provider keys and BOOTSTRAP_API_KEY
make secrets-key         # prints SECRETS_KEY=… — paste it into .env
make up                  # postgres + redis + api + worker
make ui                  # build the web UI served by the API
make seed                # demo runbooks and incidents
```

No vendor key? For wiring checks only, set `EMBEDDING_PROVIDER=hash`,
`RERANK_PROVIDER=none` and `GROUNDEDNESS_CHECK=false` in `.env` (hash embeddings
have no semantics).

### How to confirm it runs
```bash
make health                                   # liveness + resolved providers
open http://localhost:8000                    # web UI
open http://localhost:8000/docs               # OpenAPI
make ask Q="checkout is timing out after the deploy"   # cited, grounded answer
make test                                     # unit tests (inside the api container)
make eval-quick                               # retrieval eval, no LLM tokens
```
Expected: `health` reports the providers, `ask` returns `answer`, `citations`,
`confidence` and a `groundedness` verdict, and a question outside the corpus
returns `abstained: true`. Useful extras: `make logs`, `make psql`, `make reset`.

---

## 2. Incident-tracker-ui

### Purpose
Dashboard for the AI Incident Response Orchestrator. A persistent **alert strip**
(active P1s + actions awaiting approval) sits above four tabs: **Now** (live
incident table, KPIs, approval queue with proposed change / evidence / pre-flight
panels, detail drawer with agent run trace), **Performance** (funnel, outcome mix,
volume and median time to resolve), **Agent** (agent roster, guardrails and
knowledge sources) and **Knowledge** (what the corpus is missing, classification
accuracy and feedback impact). Operators can approve or reject proposed actions. Driven by Spec Kit —
see `Incident-tracker-ui/CLAUDE.md` and `specs/001-incident-response-dashboard/`.

### Prerequisites
- Node 20 (dependency versions are pinned for it; the Dockerfile builds on Node 22)
- npm (a project-local `.npmrc` points to the public registry)
- **No backend needed** in dev — MSW serves a seeded dataset in the browser
- Playwright browsers for e2e tests: `npx playwright install` (first time only)

### Launch steps
```bash
cd Incident-tracker-ui
npm install
npm run dev              # http://localhost:5173, mock API included
```

Production-like (static build behind Nginx, proxying `/api` to a real
orchestrator at `:8001`):
```bash
docker build -t incident-tracker-ui .
docker run -p 8080:80 incident-tracker-ui
```
`VITE_USE_API=true` is baked into that image, so MSW is off and an orchestrator
must be reachable (see `deploy/nginx.conf`).

### How to confirm it runs
```bash
npm run typecheck && npm run lint
npm run test             # Vitest unit/component tests (383 at last count)
npm run test:e2e         # Playwright (incl. accessibility checks)
```
In the browser at http://localhost:5173: the alert strip shows at least one P1 and
one pending approval, the Now tab is selected, clicking a KPI tile filters the
table, and the strip's counts do not change when switching tabs. The full manual
checklist is in `specs/001-incident-response-dashboard/quickstart.md`.

---

## Open issues and TODOs

### rag-core — open GitHub issues
| # | Issue | Labels |
|---|---|---|
| 1 | Test coverage and test examples — cover guardrail code, add fixtures, coverage gate and CI (`docs/roadmap/01-test-coverage.md`) | enhancement, area:tests, size:M |
| 2 | Notification agent (Slack first) (`docs/roadmap/02-notification-agent.md`) | enhancement, area:agents, size:M |
| 3 | Security-review agent for code proposals (`docs/roadmap/03-security-review-agent.md`) | enhancement, area:agents, area:security, size:L |

Planned order: tests/CI → notifier → security reviewer (`docs/roadmap/README.md`).

Other TODOs from the docs:
- PagerDuty / ServiceNow / Datadog connectors (`http_json` covers most today).
- Per-tenant isolation via Postgres RLS.
- Restrict CORS, add TLS/replicas/backups before any real deployment.
- Remove the `watchfiles` worker wrapper for production.
- Re-derive `MIN_CONTEXT_SCORE` whenever the embedding model or corpus changes.
- Decide on the failing Learning Agent eval set (see Known limits).

### Incident-tracker-ui — open GitHub issues
None open. All five user stories and the Phase 8 polish pass are marked done in
`specs/001-incident-response-dashboard/tasks.md`. Remaining work is integration:
- Run the UI against the real orchestrator (`CR-INC-Backend`) with
  `VITE_USE_API=true` — see `Incident-tracker-ui/.env.example`.
- Verify every contract in `specs/.../contracts/` against that real backend.

---

## Known limits

### rag-core
- **Small eval set:** 12 golden questions over 9 documents. Recall/MRR of 1.0 does
  not show it scales; recall is expected to fall as passages compete. Trust the
  calibration gap and abstention counts.
- **Learning Agent eval set currently fails**, deliberately left red: cosine
  cannot separate "undo" from "delete" and a prompt instruction is not honoured.
- **Guardrail code is under-tested** until issue #1 lands (58 tests today).
- **API key lives in browser localStorage** in the bundled UI — fine for a demo; a
  public deployment needs a session-cookie BFF.
- **CORS wide open; local-only compose** — no TLS, replicas or backups.
- **No per-tenant isolation** — collections and metadata filters only.
- **Bundled web UI rendering was never verified visually** (endpoints tested,
  type-check and build clean).
- **Embedding changes need a full re-embed**; `hash` embeddings are a stub.
- **Model latency varies sharply** (e.g. `gpt-4.1` ~30s TTFT on the current prompt
  vs ~1s for `gpt-4o`) — measure before choosing a model.
- **Redis is a soft dependency:** without it, no background queue or rate limiting.
- **SSE deltas are unverified;** citation validation and the judge only apply to
  the final message.
- The `mcp` connector runs its command inside the worker container (`npx` is not
  installed there by default).

### Incident-tracker-ui
- **Mock data only in dev:** all data comes from a seeded MSW fixture; nothing is
  persisted and approvals do not execute anything.
- **Frontend only:** the orchestrator it targets (`CR-INC-Backend`, FastAPI,
  `:8001`) lives in a separate repo that is not part of this workspace; it is the
  only service that talks to `rag-core`, so end-to-end needs all three running.
- **No real authentication:** the operator identifies by name only (stored for
  attribution of approvals).
- **Node 20 pinned** dependency versions; upgrading the toolchain needs re-checking
  (see its `CLAUDE.md`).
- Feedback-impact widget is suppressed below 10 feedback items by design.
