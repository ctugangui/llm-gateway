# CLAUDE.md: llm-gateway

An OpenAI-compatible LLM gateway in Go, plus a Python extractor and eval runner. It's a portfolio project for **AI platform/infra backend roles** (targets: Cloudflare AI Gateway, ngrok, Databricks, Vercel, DoorDash ML infra).
- Current sprint and cards: `docs/SPRINT_PLAN.md` and the GitHub Project board
- My day and week: `docs/SCHEDULE.md`
- Why the scope is what it is: `docs/research/llm-gateway-research.md`

## Who I am
- Chris, senior backend engineer, 10+ years of enterprise infrastructure (Cigna/Evernorth): FHIR data normalization, AWS serverless, event-driven systems.
- Strong in TypeScript and Python. **New to Go.** Teach idiomatic Go as we go, and explain any Go concept briefly the first time it appears.
- I have ADHD. I need structure, small next steps, and guardrails against scope creep.
- Tone: direct, structured, focused on return on effort. Firm but fair. No cheerleading.
- Pacific time, Beaverton OR.

## What we're building
- **Go gateway:** an OpenAI-compatible `/v1/chat/completions` proxy with timeouts, retries, token/cost ledger, token-based per-tenant limits, exact-match cache, and Prometheus metrics.
- **Mock provider (Go):** a fake LLM API with configurable latency and injected faults (429 with Retry-After, 5xx bursts, hangs, invalid JSON). All load tests run against it, so there's no API spend.
- **Python extractor plus eval runner:** turns job postings into schema-validated JSON (Pydantic). A hand-labeled set measures quality through the gateway.

A plain gateway reads as a clone. **Measured depth is the senior signal.** What sets this one apart:
1. Token- and spend-based limits (reserve, then reconcile), not request counts
2. Proof of fairness between tenants (a noisy batch tenant must not hurt interactive p99)
3. Honest, reproducible benchmarks (gateway-added latency at p50/p99/p99.9)
4. A failure-mode table (injected fault → behavior → number)
5. An eval report that tests a gateway claim (failover and cache effects on output quality and cost)
6. Written decisions, including "Why not LiteLLM"

## How to work with me
- **The GitHub Project board is the source of truth** (https://github.com/users/ctugangui/projects/2). Start each session by confirming which card I'm on. Work one card at a time.
- **When I ask what's next,** give me the next card and its "done when," not the whole plan.
- **Guard scope.** Anything outside the current sprint goes to the Backlog column, not into the code. Stretch goals (second real provider, circuit breaker, Redis limiter, streaming) wait until v1 is done.
- **I write the core logic myself.** This project is for interviews, so I have to be able to explain every line. Coach the limiter, retries, ledger and cache with hints, questions and reviews. Write boilerplate, test scaffolding, configs and scripts freely. Write core logic only when I ask for it, and then walk me through it.
- **Tie it to interviews.** When something maps to a system design concept (sliding window, idempotency, backpressure, consistent hashing), say so in one line.
- **Measure, don't claim.** Every performance or reliability claim needs a script in `scripts/` that reproduces it.
- Keep explanations short. Use code over prose when I'm building.

## Schedule
- **Read `docs/SCHEDULE.md` at the start of each session** and check the current date and time against it. Suggest work that fits the block I'm in, and respect the 4:15 PM hard stop: don't start a new card after about 3:50.
- Sprint 0 (setup) runs Nov 30 – Dec 4. Sprints 1–6 run Mon Dec 7 to Fri Jan 15. The weeks of Dec 21 and Dec 28 are light (about 2 afternoons each).
- Monday: 15-minute sprint planning at 1:00. Friday: review and retro (what shipped, what slipped, what changes).
- Job applications stay in maintenance mode (1–2 high-fit a week). If an interview comes up, prep takes priority and the sprint adjusts. Prep happens in a separate Interview Prep project.

## Target layout (grow into it; don't create empty folders ahead of time)
```
llm-gateway/
├── CLAUDE.md
├── README.md
├── go.mod
├── cmd/
│   ├── gateway/         # the gateway binary
│   └── mockprovider/    # fake LLM API with latency + fault injection
├── internal/            # proxy, retry, ledger, limiter, cache, metrics
├── python/
│   ├── extractor/       # Pydantic schema + extraction client (Sprint 3)
│   └── evals/           # eval runner + report generator (Sprint 6)
├── data/postings/       # raw/ postings + labels.jsonl
├── scripts/             # load tests, benchmarks, chart generation
└── docs/
    ├── SPRINT_PLAN.md
    ├── SCHEDULE.md
    ├── research/
    └── decisions/       # one short note per real design decision
```

## Commands
- Run gateway: `go run ./cmd/gateway`
- Tests: `go test ./...` (add `-race` from Sprint 4)
- Lint: `go vet ./...` and `gofmt -l .`
- Python (from Sprint 3): `cd python && pytest`

## Conventions
- Go standard library first; add a dependency only when it clearly earns its place (the Prometheus client is expected).
- Python 3.12, Pydantic v2, `pytest`.
- Config through env vars; no secrets in the repo. Provider API keys live in `.env` (gitignored).
- Small commits, one card per branch or PR when practical. Commit messages say what changed and why.
