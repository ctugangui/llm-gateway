# Sprint Plan: LLM Gateway v1
Re-planned Mon Dec 7, 2026 (option a). Gateway time dropped to about 6 hours a week (Tue and Thu) when the plumber app started. v1 still lands Fri Jan 15; the last gateway block is Thu Jan 14.

**Why the re-plan:** the open cards came to about 68 hours (rough estimates). At 8 hours a week the old plan had about 44 hours before Jan 15, so it was already over capacity. At 6 hours a week there are about 30. This plan keeps the strongest infra signals and cuts or moves the rest.

**v1 is gateway-only.** Headline findings: token-based limits (reserve, then settle), the fairness test, gateway-added latency, and the failure-mode table.

| Sprint | Dates | Gateway time | Goal | Cards |
|---|---|---|---|---|
| **0** | Nov 30 – Dec 4 | — | Setup | #1–#6 done. #7 on hold (see v1.1 below) |
| **1** | Dec 7 – 11 | Tue, Thu | Go on-ramp | #9 types, #10 mock provider, #11 pass-through proxy |
| **2** | Dec 14 – 18 | Tue, Thu | Failure handling | #12 fault injection, #13 timeouts, #14 retries |
| **3** | Dec 21 – 25 *(light)* | Tue Dec 22 | Ledger | #15 token/cost ledger |
| **4** | Dec 28 – Jan 1 *(light)* | Tue Dec 29 | Tenants | #21 tenant identity, start #22 limiter |
| **5** | Jan 4 – 8 | Tue, Thu | Limits and measure | #22 limiter (with #25 `-race` folded in), #26 metrics, #28 load test |
| **6** | Jan 11 – 15 | Tue, Thu | Prove it | #30 fairness test, #31 failure-mode table, #35 README (includes the "Why not LiteLLM" note, #34), #36 fresh-clone check |

**It's tight:** about 35 hours of work for about 30 hours of time. If behind at the Jan 8 retro, trim #31 to the faults the mock already injects and keep #36 to a quick pass. Don't cut #30.

**Fairness test without #29:** #30 compares the per-tenant token limiter on vs. off (noisy batch tenant, interactive p99), instead of a separate priority-admission policy.

## v1.1: Python and eval track (likely moves to the plumber app)
#16–#20, #32, #33, and #7 (on hold). This will probably be built inside the plumber app as its AI intake feature, using real anonymized data, and routed through this gateway later. Job postings may never be needed. Decision card: #43, once the plumber v1 pilot is running (around mid-January). Whatever is decided, the gateway-side eval claim needs a public trace in this repo.

## Dropped from v1
- #8 calculator port (#9 covers the same Go basics)
- #23 monthly spend cap
- #24 exact-match cache
- #27 Grafana dashboard JSON
- #29 priority classes in admission
- #41 model fallback A→B (the forced-failover eval config went with the eval track)

**Stretch goals (only after v1):** a second real provider, circuit breaker, Redis-backed limiter, SSE streaming (first v1.1 item), retry budget.
**Cut entirely:** semantic cache (write the argument instead), a UI, PII/guardrails, MCP, résumé matching.
**If a sprint slips:** trim #31 and #36 before #30. The fairness test is the finding to protect.

---

## Parked: draft label fields (for the eval track, if postings are used)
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
- **Monday, 1:00–1:15:** sprint planning. Pull this sprint's cards into To Do.
- **Tue and Thu, 1:00–4:15:** gateway build. One card in progress at a time.
- **Friday, 3:15–3:45:** review and retro, covering both projects. What shipped, what slipped, what to change. Rebalance hours here, not mid-week.
- **Applications:** maintenance mode, 1–2 high-fit per week (Wed 1:00–2:00).
