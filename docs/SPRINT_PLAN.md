# Sprint Plan: LLM Gateway v1
Shifted one week on Nov 30, 2026, after a week off. Build starts Mon Dec 7, v1 lands Fri Jan 15.

| Sprint | Dates | Goal | Done when |
|---|---|---|---|
| **0** | Nov 30 – Dec 4 | Setup | Repo and GitHub Kanban board exist, Go installed, `hello world` runs, 10 postings saved and labeled |
| **1** | Dec 7 – 11 | Go on-ramp | Calculator ported to Go; a basic pass-through proxy talks to a **mock provider** |
| **2** | Dec 14 – 18 | Failure handling | Timeouts (`context`), retries with backoff and jitter, fault injection in the mock, token/cost ledger |
| **3** | Dec 21 – 25 *(light)* | Python side | Extractor with Pydantic schema validation; 50 postings labeled |
| **4** | Dec 28 – Jan 1 *(light)* | Limits and cache | Token-based per-tenant limiter (reserve, then settle), exact-match cache, tests pass under `-race` |
| **5** | Jan 4 – 8 | Measure | Prometheus metrics, load tests, the **fairness test**, the failure-mode table |
| **6** | Jan 11 – 15 | Prove it | Eval runner and eval report; README with benchmarks, failure modes, "Why not LiteLLM" |

**Stretch goals (only if ahead):** a second real provider, circuit breaker, Redis-backed limiter, SSE streaming (first v1.1 item).
**Cut from v1:** semantic cache (write the argument instead), a UI (ship Grafana dashboard JSON), PII/guardrails, MCP, résumé matching.
**If a sprint slips:** drop the cache and stretch goals before the fairness test or the eval report. Those two produce the project's distinctive findings.

---

## Sprint 0 cards (this week)
- [ ] Create public repo `llm-gateway`, clone it into the local project folder
- [ ] Add `CLAUDE.md`, `docs/SPRINT_PLAN.md`, `docs/research/` and commit
- [ ] Create the GitHub Project board (columns: Backlog, To Do, In Progress, Done) and load the cards for Sprints 0–6
- [ ] `brew install go`, then `go version`
- [ ] `go mod init github.com/<user>/llm-gateway`, `cmd/gateway/main.go` prints hello world, then `go run ./cmd/gateway`, commit and push
- [ ] Save 10 job postings as raw text in `data/postings/raw/`
- [ ] Label those 10 in `data/postings/labels.jsonl` using the draft fields below

### Draft label fields (these become the Pydantic schema in Sprint 3)
| Field | Type | Example |
|---|---|---|
| `id` | str | `"cloudflare-ai-gateway"` |
| `title` | str | `"Senior Systems Engineer, AI Gateway"` |
| `seniority` | enum | `junior` / `mid` / `senior` / `staff` / `principal` |
| `languages` | list[str] | `["go", "typescript", "rust"]` |
| `mentions_gateway` | bool | `true` |
| `mentions_evals` | bool | `true` |
| `mentions_cost_attribution` | bool | `false` |
| `mentions_observability` | bool | `true` |
| `remote` | enum | `remote` / `hybrid` / `onsite` / `unknown` |
| `salary_min` / `salary_max` | int or null | `185000` / `266000` |

Keep labels binary or enumerated so precision and recall are easy to compute later.

---

## Scrum rhythm
- **Monday, 15 min:** sprint planning. Pull this sprint's cards into To Do.
- **Build days:** about 1:00–4:15. One card in progress at a time.
- **Friday:** review and retro, folded into the weekly review. What shipped, what slipped, what to change.
- **Applications:** maintenance mode, 1–2 high-fit per week.
