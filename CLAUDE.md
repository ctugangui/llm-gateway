# CLAUDE.md: llm-gateway

An OpenAI-compatible LLM gateway in Go, plus a Python extractor and eval runner. It's a portfolio project for AI platform/infra roles. Read `docs/SPRINT_PLAN.md` for the current sprint and `docs/research/llm-gateway-research.md` for why the scope is what it is.

## Working rules
- The GitHub Project board is the source of truth. Work one card at a time and confirm which card before starting.
- Chris is new to Go. Explain Go concepts briefly on first use. He writes core logic (limiter, retries, ledger, cache) himself. Coach and review it rather than writing it, unless he asks.
- Anything outside the current sprint goes to Backlog, not into the code.
- Every performance or reliability claim needs a script in `scripts/` that reproduces it.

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
    ├── research/
    └── decisions/       # one short note per real design decision
```

## Commands
- Run gateway: `go run ./cmd/gateway`
- Tests: `go test ./...` (add `-race` from Sprint 4)
- Lint: `go vet ./...` and `gofmt -l .`
- Python (from Sprint 3): `cd python && pytest`

## Conventions
- Go standard library first; add a dependency only when it clearly earns its place (Prometheus client is expected).
- Config through env vars; no secrets in the repo. Provider API keys live in `.env` (gitignored).
- Small commits that explain why.
