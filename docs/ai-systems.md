# AI Systems — Shashank Narayandas

Nine original, from-scratch Python systems covering the layers of a
production AI stack: model adaptation, retrieval, serving, agents, tooling,
caching, evaluation, and monitoring. Each project is a standalone repository
with its own README, tests, and offline demo; this document is the map that
shows what each one does, how it works internally, what was actually
measured, and how the pieces fit together.

## Honesty conventions used in this document

- **Measured metrics are only numbers stated in each project's README.**
  Nothing here is estimated, extrapolated, or rounded up.
- **Synthetic / sample / demo data is labelled as such** wherever it appears.
  Several demos deliberately use invented corpora, a deterministic fake
  model, or seeded synthetic vectors so the whole system can run offline
  with no API key and no network. Those numbers prove the mechanics work;
  they are not production benchmarks and are never presented as such.
- **Test counts are the counts stated in each README.** They sum to
  **478 tests** across the nine projects (see the table below).
- Limitations stated in the READMEs are repeated, not softened. Where an
  adapter was tested only against mocked/fake transport, that is said
  explicitly.

## Category overview

| # | Project | Category | One-line summary | Tests (README) |
|---|---|---|---|---:|
| 1 | `agent-orchestration-system` | Agents | Multi-agent supervisor with approval gates, SQLite state, audit trail | 68 |
| 2 | `llm-gateway-fallback-routing` | LLM serving / platform | Shared gateway: budgets, rate limits, circuit breakers, provider failover | 43 |
| 3 | `rag-hybrid-search-pipeline` | Retrieval / RAG | BM25 + dense hybrid search, RRF fusion, verbatim citation verification | 50 |
| 4 | `hnsw-vector-database` | Vector search | HNSW approximate nearest-neighbour index from scratch, pure Python | 61 |
| 5 | `mcp-server-toolkit` | Agent tooling / protocol | MCP-style server + client: JSON-RPC 2.0, tools, resources, prompts, cancellation | 57 |
| 6 | `lora-finetuning-from-scratch` | Model training | Tiny transformer + hand-written autodiff + LoRA adapters in pure NumPy | 48 |
| 7 | `llm-eval-harness` | Evaluation | Pluggable scorers, regression diffs, bootstrap confidence intervals | 69 |
| 8 | `ml-drift-detection-monitor` | ML monitoring | PSI / KS / Jensen–Shannon / chi-square drift statistics from scratch | 43 |
| 9 | `semantic-cache-llm` | LLM cost / latency | Semantic cache: paraphrased prompts reuse a previous answer | 39 |
|   | **Total** | | | **478** |

## How the nine fit together as a stack

Read bottom-up, the nine projects form one coherent AI platform. The
training layer adapts a model; the retrieval layer grounds it in documents
and vectors; the serving layer routes, caches, and budgets its calls; the
agent layer plans and acts through tools; and the evaluation/monitoring
layer checks that quality and data distributions have not silently moved.

```mermaid
flowchart TD
    subgraph Quality["Evaluation & monitoring"]
        EVAL["llm-eval-harness<br/>scorers · regression diffs · bootstrap CIs"]
        DRIFT["ml-drift-detection-monitor<br/>PSI · KS · JS · chi-square"]
    end
    subgraph Agents["Agents & tools"]
        AGENT["agent-orchestration-system<br/>supervisor · specialists · approval gates · audit"]
        MCP["mcp-server-toolkit<br/>JSON-RPC tools / resources / prompts"]
    end
    subgraph Serving["LLM serving"]
        CACHE["semantic-cache-llm<br/>paraphrase hits · TTL · LRU · namespaces"]
        GW["llm-gateway-fallback-routing<br/>budgets · token bucket · circuit breaker · failover"]
    end
    subgraph Retrieval["Retrieval"]
        RAG["rag-hybrid-search-pipeline<br/>BM25 + dense · RRF · citation verification"]
        HNSW["hnsw-vector-database<br/>ANN graph index · filters · tombstones"]
    end
    subgraph Training["Model adaptation"]
        LORA["lora-finetuning-from-scratch<br/>autodiff · transformer · rank-4 adapters"]
    end

    AGENT -->|"tool calls"| MCP
    AGENT -->|"model calls"| CACHE
    CACHE -->|"on miss"| GW
    GW -->|"provider chain"| LORA
    AGENT -->|"grounded answers"| RAG
    RAG -->|"dense vectors at scale"| HNSW
    EVAL -.->|"scores outputs of"| AGENT
    EVAL -.->|"scores outputs of"| RAG
    DRIFT -.->|"watches data feeding"| RAG
    DRIFT -.->|"watches data feeding"| LORA
```

Concrete seams between projects (as described in their own READMEs):

- **RAG → HNSW.** The RAG pipeline deliberately uses exact brute-force
  cosine at its target scale and names the upgrade path: "swap
  `DenseIndex`'s brute force for an ANN index." The HNSW project is that
  ANN index, with metadata filtering and recall measured against the same
  kind of exact baseline.
- **Semantic cache → gateway.** The cache sits in front of a model call:
  on a hit no call is made at all; on a miss the call goes through
  whatever serving layer exists. The gateway is that layer — it reserves
  budget, rate-limits per team, and fails over across providers, so a
  cache miss is still bounded in cost and resilient to a provider outage.
- **Agent → MCP toolkit.** The orchestrator's tools are schema-validated,
  allow-listed, and timeout/ retry-guarded. The MCP toolkit implements
  the protocol layer such tools are exposed through in real agent hosts:
  `tools/list`, `tools/call` with JSON-Schema validation, resources,
  prompts, and cooperative cancellation.
- **Eval + drift → everything.** The eval harness diffs two runs case by
  case (which cases flipped pass→fail) and attaches bootstrap confidence
  intervals so a small dataset's pass rate is not over-read. The drift
  monitor watches the data side: whether the distributions a model or
  retrieval corpus was built on have moved.
- **LoRA → serving.** LoRA's merge step (`W += (alpha/r)·B@A`) produces a
  plain weight matrix with zero inference overhead — exactly the kind of
  adapted model a gateway would route to as one provider in a chain.

A recurring design stance across all nine: **offline-first and
inspectable.** Every project runs end to end with no API key and no
network (deterministic fake/echo/extractive defaults, clearly labelled),
external providers are optional adapters behind environment variables, and
core algorithms (BM25, HNSW, PSI/KS, autodiff, token bucket, circuit
breaker) are implemented from scratch rather than imported, so the
mechanics can be read and tested directly.

---

## 1. Agent Orchestration System (`agent-orchestration-system`)

### Problem

Multi-agent systems fail in boring, expensive ways: a plan references a
tool that does not exist, a write action executes without a human seeing
it, a process restart loses the run, and afterwards nobody can reconstruct
what happened. This project is a small multi-agent orchestrator in pure
Python — **zero runtime dependencies** — built around those failure modes:
a supervisor plans a goal and delegates steps to specialist agents
(researcher, analyst, writer); agents call schema-validated, allow-listed
tools with timeouts and retries; long-term memory and every run live in
one SQLite file; any step flagged as a write pauses for a human to
approve, reject, or edit — including across process restarts; and every
transition lands in an append-only audit trail.

It runs fully offline by default. The default provider is deterministic
and rule-based, and the README says so plainly: it is not a language
model, it exists so the whole system can be run and tested with no key
and no network. Optional OpenAI and Anthropic adapters are included and
tested against a fake transport — not exercised against the live services
in the repo's tests.

### Architecture

```mermaid
flowchart TD
    CLI["CLI (agent-orch) / Python API"] --> ORCH["Orchestrator<br/>supervisor + state machine"]
    ORCH -->|"plan prompt"| PROV["Provider<br/>offline default · OpenAI · Anthropic"]
    PROV -->|"JSON plan, validated"| ORCH
    ORCH --> AGENTS["Specialists<br/>researcher · analyst · writer"]
    AGENTS --> TOOLS["Tool registry<br/>schema · allow-list · timeout · retries"]
    TOOLS --> MEM[("SQLite<br/>runs · events · memories")]
    ORCH -->|"persist every transition"| MEM
    ORCH -->|"approval_requested"| HUMAN["Human<br/>approve / reject / edit"]
    HUMAN -->|"resume from DB"| ORCH
```

| Module | Responsibility |
|---|---|
| `orchestrator.py` | Supervisor planning, plan validation, the run state machine, placeholder substitution (`{previous_output}`, `{step:<id>}`) |
| `tools.py` | Registry, argument-schema validation, allow-lists, timeouts, retries; built-in `calculator` (AST allow-list, never `eval`) and `text_stats` |
| `agents.py` | The three specialists and the memory-backed tools |
| `memory.py` | SQLite memories, TF-IDF cosine retrieval |
| `store.py` | Runs as JSON documents, events as append-only rows |
| `providers.py` | Offline provider; OpenAI/Anthropic HTTP adapters (stdlib `urllib`) |
| `cli.py`, `demo.py` | Command line and the end-to-end demo |
| `audit.py` | Audit-log export to JSON Lines with composable filters |

### How it works

1. **Planning.** The supervisor prompt lists the agents and tool schemas
   and demands JSON. The returned plan is validated before anything runs:
   known agents/tools, unique step ids, ≤20 steps. Invalid plan JSON,
   unknown agents/tools, duplicate ids, and unresolvable placeholders
   fail the run with the reason persisted and audited — never a silent
   skip.
2. **Execution.** Steps run sequentially (later steps consume earlier
   outputs via placeholders), which keeps the audit trail one readable
   story. Every transition is written to SQLite before the next step
   starts, so a crash mid-run loses at most the in-flight step.
3. **State machine.** `created → running → completed | failed`, with
   `running ⇄ waiting_approval` whenever a gated (write) step is
   reached. Rejecting skips that step and continues; editing records
   before/after in the audit trail, then approves. Illegal actions
   (approving a run that is not waiting, advancing a completed run) raise
   `StateError`; advancing a waiting run is idempotent. Because state
   lives in SQLite, a brand-new `Orchestrator` process can resume a
   paused run — the demo proves this with a simulated restart.
4. **Tools fail closed.** Validation and permission errors are never
   retried (repeating a malformed call cannot help); timeouts are not
   retried either, because a Python thread cannot be killed and a retry
   would stack a second runaway thread. Transient tool exceptions retry
   with exponential backoff.
5. **Memory.** Long-term notes are stored in SQLite and retrieved with
   TF-IDF cosine — no model download, identical results offline and in
   tests. The honest cost, stated in the README: it matches words, not
   meaning, and a query sharing no vocabulary with a stored note returns
   nothing rather than guessing. `MemoryStore.search` is the single seam
   for swapping in embeddings.
6. **Audit export.** The trail exports as JSON Lines (one object per
   line, joined with each run's goal and status) with composable
   filters: run, run status, event kind (repeatable; pseudo-kind `step`
   adds step records), inclusive ISO-8601 time window, and record limit.

### Key algorithms

- **Plan validation** — structural checks (known agents/tools, unique
  ids, step cap) before execution, so a bad plan costs zero tool calls.
- **TF-IDF cosine retrieval** over SQLite-stored memories.
- **AST allow-list calculator** — arithmetic is parsed and only
  whitelisted nodes/operators execute; `eval` is never used.
- **Exponential-backoff retries** for transient tool errors only;
  validation/permission/timeout errors are terminal by design.
- **JSON-Schema subset validator** (properties, required, primitive
  types, enums, bounds, closed objects) — deliberately not the full spec.

### Measured metrics

From the README demo (invented sample data; run/memory ids will differ):
the supervisor planned **4 steps** (recall→researcher, compute→analyst,
draft→writer, save→writer); the calculator step computed
`1250 * 0.08 = 100`; the write step paused in `waiting_approval`; after a
simulated restart plus approval the run completed; memory then held
**4 notes** (3 seeded sample memories + 1 saved); top recall scores were
**0.5615** and **0.4884**; and the audit trail contained **13 events**
(`run_created, plan_created, step_started, step_completed, …,
approval_requested, approval_granted, …, run_completed`). These are
demonstration outputs on invented data, not performance benchmarks — the
README claims no latency or throughput numbers for this project.

### How to run

Requires Python 3.11+. Exact commands from the README:

```bash
git clone https://github.com/shashankvardhan170300-dotcom/agent-orchestration-system.git && cd agent-orchestration-system
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest
agent-orch --db /tmp/demo.db demo
```

```bash
agent-orch --db /tmp/ex.db remember "Deploy window is Tuesday evening."
agent-orch --db /tmp/ex.db run "Compute 20 + 22 and save a note"
agent-orch --db /tmp/ex.db export --status failed --steps -o audit.jsonl
agent-orch --db /tmp/ex.db export --kind run_created --kind approval_granted
```

Other commands: `status <id>`, `events <id>`, `approve <id> [--note]`,
`reject <id>`, `edit <id> --tool-args '{"text": "..."}'`, `runs`,
`recall "<query>"`. `python examples/python_api.py` shows the Python API,
including registering a custom tool. Docker:

```bash
docker build -t agent-orchestration-system .
docker run --rm -v agent-orch-data:/data agent-orchestration-system demo
```

### Tests

**68 tests** (`pytest` → `68 passed`), no network, no keys: tool
validation/permissions/timeouts/retries and calculator safety, memory
persistence and ranking, provider adapters against fake transports, the
full state machine (gate, restart, approve/reject/edit, illegal
transitions, audit-trail order), plan validation, audit-log export
filtering, CLI round-trips, and the demo itself. CI is configured for
Python 3.11–3.13.

### Interview talking points

- "I wrote the state machine directly (~250 lines) instead of using an
  agent framework, because pause/persist/resume and the audit trail were
  the point — a framework's checkpointing would have hidden exactly the
  mechanics I wanted inspectable. The cost is no framework ecosystem."
- "Human approval survives process restarts because every transition is
  persisted to SQLite before the next step runs; the demo kills the
  orchestrator mid-run and resumes from the database alone."
- "Tools fail closed: validation and permission errors are never
  retried, and timeouts aren't either — a Python thread can't be killed,
  so retrying a timeout stacks a second runaway thread."
- "Memory retrieval is TF-IDF, honestly labelled lexical: deterministic
  and offline, but it matches words not meaning. The store interface is
  the seam where embeddings would plug in."
- "SQLite in one file makes restart-and-resume trivially testable; it's
  the wrong choice for many concurrent writers, and the store classes
  are the seam to swap for Postgres."

---

## 2. LLM Gateway with Fallback Routing (`llm-gateway-fallback-routing`)

### Problem

When several teams call model providers independently, each client
re-implements budgets, rate limits, and failover — badly and
inconsistently. This project centralises that logic in one shared HTTP
service: per-team budgets and request limits, and provider failover,
instead of duplicating it in each client. It is built from scratch in
Python (FastAPI + httpx); the token bucket, circuit breaker, budget
ledger, router, and metrics exporter are original code in
`src/llm_gateway/`, with no other runtime dependencies.

It runs end to end offline: a deterministic echo provider stands in for a
model, so the demo and full test suite need no API keys and no network.
OpenAI, Anthropic, and Ollama adapters are included and tested against
mocked HTTP transport; they have not been exercised against the live
vendor APIs in this repo.

### Architecture

```mermaid
flowchart LR
    C[Client] -->|Bearer team key| A[FastAPI app]
    A --> AU[Auth: hashed team keys]
    AU --> RL[Token bucket per team]
    RL --> B[Budget reservation]
    B --> R[Router: ordered chain]
    R --> CB1{Circuit breaker}
    CB1 --> P1[Primary provider]
    R -->|on failure| CB2{Circuit breaker}
    CB2 --> P2[Fallback provider]
    P1 --> S[Settle reservation once<br/>at actual token cost]
    P2 --> S
    S --> M[Metrics + JSON logs]
    S --> C
```

API surface: `POST /v1/chat/completions` (OpenAI-style subset),
`GET /v1/usage`, `/healthz`, `/readyz`, `/metrics`. Auth is a bearer key
per team; config stores only the SHA-256 hash, compared with
`hmac.compare_digest`. Observability is a Prometheus text `/metrics`
endpoint, JSON request logs with request/trace IDs (also returned as
headers), and an original Grafana dashboard in `dashboards/` — with a
test that the dashboard only queries metrics the gateway actually emits.

### How it works

1. **Auth → rate limit → budget, in that order.** Unknown/missing key →
   `401`; unknown model alias → `404` before any limit is consumed;
   empty token bucket → `429` with `Retry-After`; budget that cannot
   cover the hold → `402`.
2. **Reserve, then settle.** Each request first reserves an estimated
   cost, then settles exactly once at the actual cost of
   provider-reported token usage (a second settle raises). Checking
   "spent < limit" before a call would let concurrent requests all pass
   against the same remaining budget; a reservation holds the estimate up
   front. Retries and fallbacks happen inside one reservation, so they
   cannot double-charge. A request that fails everywhere releases its
   reservation and returns `502` with the attempt list — a team is only
   ever charged for an answer it received.
3. **The hold is the priciest provider's estimate** for the route, at
   full `max_tokens`, so fallback never changes what was held. The
   trade-off: a nearly-exhausted budget can reject a request a cheaper
   provider could have served. Prompt tokens are estimated by whitespace
   for the hold only; charging always uses provider-reported usage, so a
   budget is a strong guardrail, not a hard cap on one request. Money is
   `Decimal`, converted from config via `str`, so ledger arithmetic does
   not accumulate float error.
4. **Routing.** A model alias maps to an ordered provider chain.
   Retryable errors (provider 429/5xx, timeout, transport error) retry
   the same provider with backoff, then fall back to the next.
   Non-retryable errors (provider 4xx, malformed body) skip same-provider
   retries but still fall back — a 400 from one vendor does not predict
   the next vendor. Hard timeout per attempt. Upstream error bodies are
   dropped (status only), so vendor payloads cannot leak into logs or
   client responses.
5. **Circuit breaker.** Per provider: opens after N consecutive failed
   requests, skips the provider during the reset window, then allows one
   half-open trial. One breaker failure is recorded per provider per
   request however many retries ran — otherwise a retry setting would
   silently change the breaker threshold.
6. **Provider health scoring.** The graded version of the breaker: every
   attempt folds latency and outcome into per-provider EWMA averages
   (`alpha=0.2` by default), blended into a score in [0, 1] where errors
   dominate latency (`error_weight=0.7`, latency measured against a 2s
   budget), shrunk toward a neutral 0.5 prior until enough samples
   accumulate — one fast success does not crown a provider, and an unseen
   provider is neither preferred nor avoided. Scores appear on `/readyz`
   and as the `llm_gateway_provider_health_score` gauge; routing keeps
   configured order by default, with opt-in healthiest-first ordering
   (ties keep configured order).

Defaults are in-memory and single-process: budgets, buckets, breakers,
and metrics reset on restart and are not shared across replicas. There is
no Redis, OpenTelemetry, streaming, or database — left out rather than
shipped as untested stubs. No streaming responses, tool calls, or
embeddings; chat subset only. Budgets are lifetime-of-process limits,
not monthly windows.

### Key algorithms

- **Token bucket** per team (capacity + refill/second) with
  `429` + `Retry-After`.
- **Reserve/settle budget ledger** in `Decimal`, settle-once semantics.
- **Circuit breaker** with closed → open → half-open trial cycle.
- **EWMA health scoring** with prior shrinkage (Bayesian-style): score
  blends error rate and latency, pulled toward 0.5 until evidence
  accrues.
- **Exponential-backoff retries** inside a single budget reservation.
- **Hand-rolled Prometheus metrics** (counters + latency sum/count) —
  enough for the shipped dashboard, one less dependency; the cost is no
  histograms/quantiles, only mean latency.

### Measured metrics

Verified demo output from the README (the primary is a scripted outage;
keys and prices are invented demo numbers): the failover request returned
**HTTP 200** after two failed primary attempts and one successful
fallback attempt, with usage `prompt_tokens=4, completion_tokens=6,
total_tokens=10` and `cost_usd: 0.0022`; a second request also returned
200; a third request (bucket capacity 2) returned **HTTP 429,
Retry-After: 10s**; usage then showed `budget_usd: 1.0, spent_usd:
0.0044, reserved_usd: 0.0, remaining_usd: 0.9956`. The verified server
example: a `hello gateway` request cost `0.0014` USD against a `25.0`
budget, leaving `24.9986` — all with the echo provider and invented demo
pricing, so these demonstrate accounting shape, not real provider costs.
No latency/throughput benchmark is claimed.

### How to run

Exact commands from the README (offline, no keys):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
python -m llm_gateway.demo
```

Running the server:

```bash
GATEWAY_CONFIG=config.example.json uvicorn llm_gateway.app:create_app --factory --port 8000
```

```bash
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Authorization: Bearer demo-key-alpha-not-a-secret" \
  -H "Content-Type: application/json" \
  -d '{"model":"default","messages":[{"role":"user","content":"hello gateway"}],"max_tokens":32}'
```

`config.example.json` defines two teams (fake demo keys, stored as
hashes) and the echo provider. A `Dockerfile` is included (non-root,
healthcheck, example config by default). Real providers are added in
config with keys read from the environment only; prices are set per 1k
tokens by the operator — the repo ships no vendor pricing claims. Team
key hashes:
`python3 -c "from llm_gateway.config import hash_api_key; print(hash_api_key('your-key'))"`.

### Tests

**43 passed** (`pytest`, Python 3.12, per README), covering failover, no
double-charge, budget cutoff, 429 + refill, the full circuit-breaker
cycle, provider health scoring and health-ordered routing, timeouts,
auth, metrics, the three HTTP adapters with mocked transport, and a check
that the Grafana dashboard only queries metrics the gateway actually
emits.

### Interview talking points

- "Reserve-then-settle is the core correctness idea: a check-then-call
  budget lets concurrent requests all pass against the same remaining
  balance. The reservation holds the priciest provider's estimate up
  front and settles exactly once, which is also what makes retries and
  fallback incapable of double-charging."
- "One circuit-breaker failure per provider per request, however many
  retries ran — otherwise changing a retry setting silently changes the
  breaker threshold."
- "Health scoring is the graded breaker: EWMA latency and error rate
  blended into [0, 1], shrunk toward a neutral 0.5 prior so one fast
  success doesn't crown a provider and an unseen provider is neither
  preferred nor avoided."
- "Non-retryable errors still fall back: a 400 from one vendor doesn't
  predict the next vendor; only same-provider retries are skipped.
  Upstream error bodies are dropped so vendor payloads can't leak."
- "State is deliberately in-memory and single-process, with the
  ledger/bucket/breaker interfaces as the seam for a shared store —
  scaling out is an interface swap, not a rewrite, but it is not
  implemented and the README says so."

---

## 3. RAG Pipeline with Hybrid Search (`rag-hybrid-search-pipeline`)

### Problem

Retrieval-augmented generation over internal documents has a trust
problem: a fluent answer with a fabricated citation is worse than no
answer. This pipeline's defining rule is that **every answer is checked
against its evidence before it is returned** — BM25 and dense retrieval
run side by side, their rankings are fused and reranked, and an answer
whose citations do not verify verbatim against the retrieved chunks is
refused instead of shipped.

It runs end to end with **no API key and no model download**: the
defaults are a local hashing embedder and an extractive answerer.
External embedding and chat providers are optional adapters behind
environment variables. The sample corpus in `sample_corpus/` is original,
fictional demo data — an internal handbook for an invented company —
written for this project.

### Architecture

```mermaid
flowchart LR
    A[".md / .txt folder"] --> B["Heading-aware chunking<br/>overlap + stable IDs"]
    B --> C[("JSON index")]
    C --> D["BM25<br/>(from scratch)"]
    C --> E["Dense vectors<br/>local hashing, or external adapter"]
    Q["Question"] --> D
    Q --> E
    D --> F["Reciprocal-rank fusion"]
    E --> F
    F --> G["Lexical reranker<br/>coverage, headings, phrase"]
    G --> H["Answerer<br/>extractive default, LLM optional"]
    H --> I{"Citations verify<br/>verbatim?"}
    I -->|yes| J["Answer + citations"]
    I -->|no| K["Refusal with reason"]
```

| Stage | Default (offline) | Optional |
|---|---|---|
| Ingestion | `.md`, `.markdown`, `.txt`, recursive, UTF-8 | — |
| Chunking | Markdown-heading sections first, then 900-char windows with 150-char overlap; IDs hash source + heading path + position + text | `--max-chars`, `--overlap` |
| Sparse | Okapi BM25 from scratch (`k1=1.5`, `b=0.75`, `log(1+…)` IDF) | — |
| Dense | Signed feature hashing of unigrams + bigrams, 512 dims, sublinear TF, cosine | `ExternalEmbedder` (OpenAI-style `/embeddings`, env-keyed) |
| Fusion | Reciprocal-rank fusion, `k=60` | per-retriever weights |
| Reranking | Own lexical reranker: fused rank, query coverage, heading match, exact phrase | MMR diversification (`mmr_lambda` / `--mmr-lambda`) |
| Answering | Extractive: best verbatim sentences, one per chunk, coverage threshold | `LLMAnswerer` (env-keyed chat model, JSON + citations) |
| Storage | Plain JSON chunk file; indexes rebuilt on load | — |

### How it works

1. **Ingestion and chunking.** Markdown heading sections are chunked
   first, then split into 900-char windows with 150-char overlap. Chunk
   IDs hash source + heading path + position + text, so they are stable
   across re-ingests. Ingestion failures are loud: a non-UTF-8 file
   raises instead of being skipped — a corpus that quietly loses a
   document is worse than a crash.
2. **Two retrievers, rank fusion.** BM25 (sparse, exact-term) and dense
   hashing vectors (lexical overlap + word order via bigrams) retrieve
   independently; reciprocal-rank fusion (`k=60`) merges by rank only,
   because BM25 scores and cosine similarities are not comparable scales
   and score blending would let whichever retriever has larger numbers
   drown the other. Dense search floors tiny positive scores so hashing
   collisions do not enter the candidate pool.
3. **Transparent reranking.** A lexical reranker combines fused rank,
   query coverage, heading match, and exact-phrase signals; every weight
   is in the constructor and every component score is returned by
   `/search`, so a surprising ranking is debuggable. (Example from the
   README: top result `score=0.867 (bm25=11.745, coverage=1.000,
   dense=0.442, exact_phrase=0.000, heading_match=0.667, reranked=0.867,
   rrf=0.033)`.) Optional MMR diversification re-picks the top-k greedily
   maximising `lambda * relevance - (1 - lambda) * max_similarity_to_already_picked`;
   `lambda=1` is pure relevance, `lambda=0` pure diversity after the
   first pick, 0.5–0.7 the useful middle; off by default.
4. **Answering with a citation gate.** The default extractive answerer
   selects the best verbatim sentences (one per chunk) subject to a
   coverage threshold; below it, the pipeline refuses with the reason
   (README example: "best retrieved sentence covers 0% of the question
   terms, below the 30% threshold"). The optional LLM answerer goes
   through the **same gate**: a citation passes only if the chunk was
   actually retrieved, the quote appears verbatim in that chunk
   (whitespace aside), and the source matches the chunk's real source —
   the source name is always taken from the chunk, never from the model.
   Invented quotes, paraphrases presented as quotes, and unretrieved
   chunk IDs all produce a refusal; each case has a test. Malformed
   JSON or an empty model answer also gets a refusal, not a best effort.
5. **API.** `GET /health`, `GET /stats`, `POST /documents` (re-posting a
   source replaces its chunks), `POST /search`, `POST /answer`. Querying
   an empty index returns `409`, not an empty answer. One in-memory index
   per API process, rebuilt on every `POST /documents`; no auth, no
   persistence of API-posted documents, no concurrent-writer safety.

Honest limits from the README: Markdown/plain text only (no PDF/HTML/
structured tables); no stemming or synonyms offline, so paraphrases
sharing no vocabulary with the source can miss; extractive answers do not
synthesise across documents or answer multi-hop questions; sentence
splitting is punctuation-based and will mishandle abbreviations.

### Key algorithms

- **Okapi BM25 from scratch** (`k1=1.5`, `b=0.75`, `log(1+…)` IDF).
- **Signed feature hashing** of unigrams + bigrams into 512 dims with
  sublinear TF and cosine similarity — captures lexical overlap and word
  order, honestly not semantics ("car" and "automobile" are unrelated to
  it); the external adapter is the semantic route into the same index.
- **Reciprocal-rank fusion** (`k=60`, optional per-retriever weights).
- **Lexical reranking** with fully exposed component scores.
- **MMR diversification** (optional, greedy relevance/diversity trade-off).
- **Verbatim citation verification** as a hard gate on both extractive
  and LLM answers.

### Measured metrics

Measured evaluation from the README, on the included original sample
corpus only — **8 documents, 29 chunks, 24 original labelled questions**
(including paraphrases such as "Can engineers ship code on a Friday?"),
relevant sources labelled by hand:

```text
Corpus: 8 documents, 29 chunks | questions: 24 | k=5
recall@5: 1.000
MRR: 0.951
```

The README's own reading, repeated here because it is the honest one:
29 chunks is small enough that recall@5 saturates, so this is a
regression harness and sanity check, not a benchmark. MRR below 1.0 comes
from two paraphrase questions whose best source ranked second and third.
The harness labels relevant *sources*, not chunk IDs, so the question set
survives chunking changes. Retrieval quality on a large, messy corpus is
unmeasured. Demo behaviour: "How long are audit logs retained?" is
answered with two verbatim citations (400 days, append-only storage —
fictional sample corpus), and an unsupported question (parental leave) is
refused with the coverage reason.

### How to run

Requires Python 3.11+. Exact commands from the README:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
rag-hybrid ingest sample_corpus --index index.json
rag-hybrid query "How long are audit logs retained?" --index index.json
rag-hybrid query "What is the parental leave allowance?" --index index.json
rag-hybrid search "audit logs retained" --index index.json --top-k 2
pytest
rag-hybrid eval --corpus sample_corpus --questions eval/questions.json --k 5
```

API:

```bash
rag-hybrid serve --index index.json --port 8765
curl -s -X POST localhost:8765/answer \
  -H 'Content-Type: application/json' \
  -d '{"query": "How long are audit logs retained?", "top_k": 3}'
```

Docker (builds the sample index into the image; no key needed):

```bash
docker build -t rag-hybrid .
docker run --rm -p 8000:8000 rag-hybrid
```

### Tests

**50 tests**, all offline. External adapters are tested through a fake
in-process transport; no test touches the network or a real key. Coverage
includes chunking/ingestion, retrieval, MMR, answering and citation
refusal cases, store/eval, providers, and API/CLI.

### Interview talking points

- "Citation verification is the point of the project: a citation passes
  only if the chunk was retrieved, the quote is verbatim in it, and the
  source matches the chunk's real source — taken from the chunk, never
  the model. The LLM path goes through the same gate as the extractive
  path, and invented quotes produce a refusal, with a test per case."
- "Rank fusion, not score blending: BM25 and cosine aren't comparable
  scales, so RRF merges ranks and neither retriever can drown the other."
- "The reranker is transparent instead of a cross-encoder: it ranks
  worse, but every weight is visible and every component score is
  returned, so a surprising ranking is debuggable."
- "The hashing embedder is honestly labelled lexical — zero-setup is the
  benefit, no synonym handling is the price, and the external embedder
  plugs into the same index when semantics matter."
- "recall@5 = 1.000 on 29 chunks saturates; I present it as a regression
  harness, not a benchmark, and MRR 0.951 with the two paraphrase misses
  named. Knowing what a metric can't claim is part of the engineering."

---

## 4. HNSW Vector Database (`hnsw-vector-database`)

### Problem

Production vector databases (Qdrant, Weaviate, pgvector's HNSW) are
usually treated as black boxes: insert embeddings, get neighbours back.
This project implements a **Hierarchical Navigable Small World (HNSW)**
approximate nearest-neighbour index **from scratch in pure Python** — no
numpy, no FAISS, no hnswlib; the core index is standard-library only and
FastAPI is used solely for the optional HTTP service — to understand end
to end what those systems do under the hood: multi-layer proximity
graphs, greedy layer descent, beam search, diversity-based neighbour
selection, and the recall/latency trade-off tuned with `M`,
`efConstruction`, and `efSearch`.

### Architecture

```mermaid
flowchart TD
    CLI["CLI demo (hnsw-demo)"] --> DB["VectorDatabase<br/>metadata · filters · persistence"]
    API["FastAPI service"] --> DB
    DB --> IDX["HNSWIndex<br/>multi-layer proximity graph"]
    DB --> EXACT["ExactIndex<br/>brute-force ground truth / fallback"]
    IDX --> DIST["distance.py<br/>cosine · euclidean · dot"]
    EXACT --> DIST
    DB --> JSON[("JSON snapshot<br/>graph included, atomic save")]
    BENCH["benchmark.py<br/>seeded synthetic vectors"] --> IDX
    BENCH --> EXACT
```

```
layer 2   o-------------------------o            sparse express lanes
layer 1   o------o------o-----------o------o
layer 0   o--o--o--o--o--o--o--o--o--o--o--o     every vector, degree ≤ 2M
          ^ entry point: greedy walk per layer, then beam search (ef)
```

| File | Responsibility |
|---|---|
| `hnsw.py` | The index: levels, greedy descent, beam search, neighbour heuristic, tombstones |
| `exact.py` | Brute-force baseline (ground truth for recall; selective-filter fallback) |
| `database.py` | Metadata, Mongo-style filters, delete/update, JSON persistence |
| `benchmark.py` | Synthetic data + recall/latency harness |
| `distance.py` | Cosine (unit-normalised hot path: one dot product), euclidean, dot |
| `api.py` | FastAPI service |
| `cli.py` | `hnsw-demo` / `hnsw-demo benchmark` |

### How it works

1. **Level assignment.** Each inserted vector draws a random maximum
   layer from a geometric distribution (`P(level ≥ l) = M^-l`), so upper
   layers stay exponentially sparser — the "express lanes."
2. **Search.** Starts at the entry point on the top layer and greedily
   walks to the closest reachable node, then drops a layer and repeats —
   long hops first, fine-grained steps last. On layer 0 it switches to a
   beam search of width `efSearch`, keeping the best candidates seen.
3. **Insertion.** The new node connects on every layer it occupies.
   Neighbours are chosen with the **diversity heuristic**: a candidate is
   kept only if it is closer to the new node than to any
   already-selected neighbour, which avoids wasting all edges on one
   tight cluster. Linking is bidirectional with degree caps (`M` per
   layer, `2M` on layer 0).
4. **Tuning knobs.** `m` (default 16) — graph connectivity → recall, at
   memory/build cost; `ef_construction` (default 200) — graph quality at
   insert time, at build cost; `ef_search` (default 50) — recall at query
   time, tunable per query, at latency cost. Raising `efSearch` buys
   recall back without rebuilding the index.
5. **Metadata + filtering.** Mongo-style filters (`$eq/$ne/$gt/$gte/
   $lt/$lte/$in/$nin`, implicit AND). Filtered search over-fetches from
   the graph and falls back to an exact filtered scan when the filter is
   very selective, so it never silently drops matches — correct, but
   latency degrades toward brute force in that regime.
6. **Delete / update / tombstones.** Hard delete removes the node from
   the graph (entry point re-elected if deleted); upsert replaces a
   vector in place. **Soft delete** leaves a tombstone: the node remains
   as a navigation waypoint but never appears in results, `len`, or
   `get`, so delete churn doesn't tear holes in graph connectivity.
   Search widens its beam past tombstones so top-k stays full.
   Tombstones and metadata survive save/load, `restore` brings a record
   back exactly, upsert revives a tombstoned id, and `compact()` rebuilds
   the graph from live vectors only — the periodic rebuild production
   stores run once tombstones pile up. `stats()` reports `size` (live),
   `tombstones`, and `total_nodes` separately.
7. **Persistence.** The whole database, graph structure included, saves
   to JSON atomically and reloads with identical search results.

Honest limits: pure Python build/query are far slower than native
libraries — practical scale here is tens of thousands of vectors, not
millions; single process, in-memory, no sharding/replication/WAL/
concurrent-writer safety; persistence is a full JSON snapshot.

### Key algorithms

- **Geometric level assignment** for the layered small-world graph.
- **Greedy layer descent + beam search (`ef`)** on layer 0.
- **Diversity-based neighbour selection heuristic** (the HNSW paper's
  heuristic, not naive closest-M).
- **Exact brute-force baseline** with the same interface, used as recall
  ground truth and selective-filter fallback.
- **Tombstone soft-delete + compaction**, with beam widening past
  tombstones.

### Measured metrics

Benchmark from the README: seeded **synthetic** clustered Gaussian
vectors (50 clusters, dim 64), 100 queries per row, recall@10 against
exact brute-force search on the same data, measured on the development
VM (pure Python, single thread). Absolute numbers will differ on other
hardware; the shape of the trade-off is the point, and recall on real
embedding distributions will differ from synthetic Gaussians.

| Vectors | Dim | k | M | efConstruction | efSearch | recall@k | HNSW mean ms | HNSW p95 ms | Exact mean ms | Speedup | Build s |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 64 | 10 | 16 | 100 | 50 | 1.000 | 2.294 | 3.150 | 15.979 | 7.0x | 6.01 |
| 5,000 | 64 | 10 | 16 | 100 | 50 | 0.950 | 1.975 | 2.803 | 84.011 | 42.5x | 32.78 |
| 5,000 | 64 | 10 | 16 | 100 | 100 | 0.980 | 2.772 | 4.405 | 88.592 | 32.0x | 30.33 |
| 10,000 | 64 | 10 | 16 | 100 | 50 | 0.955 | 3.273 | 5.300 | 176.518 | 53.9x | 66.73 |

Reading: recall stays near-perfect while HNSW query latency grows far
more slowly than the exact scan; raising `efSearch` from 50 to 100 at
5,000 vectors moves recall@10 from 0.950 to 0.980 at query time without
rebuilding. Build time is the honest cost of pure Python — a native
implementation (hnswlib/FAISS) builds orders of magnitude faster.

Demo (actual `hnsw-demo` output, 500 seeded synthetic vectors, dim 32):
graph `max_level=2, nodes_per_layer=[500, 33, 5], edges=14378`; filtered
search (`topic=rag, year>=2025`), delete + metadata update, and a
save/load round-trip preserving search results (`True`) are all shown.

### How to run

Exact commands from the README:

```bash
pip install -e ".[dev]"
hnsw-demo              # end-to-end walkthrough
hnsw-demo benchmark    # recall/latency table vs brute force
python -m pytest       # 61 tests
```

Python API:

```python
from hnsw_vector_db import VectorDatabase

db = VectorDatabase(dim=384, metric="cosine", m=16,
                    ef_construction=200, ef_search=50)
db.insert("doc-1", embedding, {"topic": "rag", "year": 2026})
db.upsert("doc-2", embedding2, {"topic": "agents", "year": 2025})
results = db.search(query_embedding, k=10,
                    filter={"topic": "rag", "year": {"$gte": 2025}})
db.delete("doc-1")
db.save("vectors.json")
db = VectorDatabase.load("vectors.json")   # identical search results
```

HTTP service:

```bash
HNSW_DIM=384 uvicorn hnsw_vector_db.api:app --port 8000
curl -X POST localhost:8000/vectors -H 'content-type: application/json' \
  -d '{"id": "doc-1", "vector": [0.1, "..."], "metadata": {"topic": "rag"}}'
curl -X POST localhost:8000/search -H 'content-type: application/json' \
  -d '{"vector": [0.1, "..."], "k": 10, "filter": {"topic": "rag"}}'
```

### Tests

**61 tests**, CI on Python 3.11/3.12: index behaviour, filters,
tombstones (soft-delete/restore/compact), persistence round-trip,
benchmark harness, and the HTTP API.

### Interview talking points

- "I implemented HNSW from the paper in pure Python — geometric levels,
  greedy descent, beam search, and the diversity neighbour heuristic —
  then measured recall against an exact brute-force baseline with the
  same interface, so every recall number has ground truth."
- "The tuning story is concrete: at 5,000 synthetic vectors, raising
  efSearch 50→100 moved recall@10 from 0.950 to 0.980 without a rebuild;
  build time (tens of seconds in pure Python) is the honest cost versus
  hnswlib."
- "Filtered ANN search is where correctness quietly dies, so filtered
  search over-fetches and falls back to an exact filtered scan when the
  filter is very selective — it never silently drops matches."
- "Hard deletes tear holes in graph connectivity under churn, so I added
  tombstone soft-delete: the node stays routable but invisible, search
  widens its beam past tombstones, and compact() rebuilds from live
  vectors — the same lifecycle production stores run."
- "Benchmark data is labelled synthetic clustered Gaussians; recall on
  real embeddings will differ, and I say so rather than implying a
  production benchmark."

---

## 5. MCP Server Toolkit (`mcp-server-toolkit`)

### Problem

Agent hosts talk to tools through the Model Context Protocol, but the
protocol mechanics — handshake, capability negotiation, schema-validated
tool calls, error taxonomy, cancellation — are usually hidden inside an
SDK. This project is an MCP-style **server + client toolkit built from
scratch in pure Python**: JSON-RPC 2.0 core, `initialize` capability
handshake, tools with JSON-Schema-validated inputs, resources, prompts,
stdio and HTTP transports, cooperative request cancellation, and a client
SDK with request timeouts. Zero runtime dependencies; everything runs
offline.

**Honest scope, from the README:** it implements a deliberate, tested
*subset* of the protocol — `initialize`, `ping`, `tools/list`,
`tools/call`, `resources/list`, `resources/read`, `prompts/list`,
`prompts/get`, plus `notifications/cancelled` — speaking protocol version
`2024-11-05`. It does not claim full MCP spec compliance: sampling,
roots, elicitation, resource subscriptions, list-changed notifications,
and the streamable-HTTP session/SSE transport are out of scope, and it is
not verified against third-party MCP hosts. The HTTP transport is a
simple request/response `POST /mcp` endpoint. The point is a readable,
dependency-free implementation of the core mechanics agent tooling is
built on.

### Architecture

```mermaid
flowchart TD
    CLIENT["MCPClient SDK<br/>ids · timeouts · typed errors"] --> TRANS["Transport<br/>InProcess · Stdio (subprocess) · HTTP POST"]
    TRANS -->|"JSON-RPC 2.0 dicts"| SERVER["MCPServer<br/>initialize handshake + capabilities<br/>tools/list · tools/call (schema-validated)<br/>resources/list · resources/read<br/>prompts/list · prompts/get<br/>structured errors (-32700 … -32001)"]
    SERVER --> HANDLERS["Your tools / resources / prompts<br/>example: calculator, text_stats,<br/>sandboxed workspace_search"]
```

| Module | Responsibility |
|---|---|
| `server.py` | `MCPServer.handle_message(dict) -> dict` — transport-agnostic protocol core |
| `client.py` | Client SDK: request ids, per-request timeouts, `cancel()` |
| `transports.py` | In-process, stdio subprocess, and HTTP POST transports |
| `validation.py` | Built-in JSON Schema subset validator |
| `cancellation.py` | `CancellationToken`, in-flight request tracking |
| `errors.py` | JSON-RPC error codes, incl. `-32800` request cancelled |
| `example.py` | Example server: calculator, text_stats, sandboxed workspace_search |
| `cli.py` | `mcp-toolkit demo / serve-stdio / serve-http` |

### How it works

1. **Transport-agnostic core.** `MCPServer.handle_message(dict) -> dict`
   knows nothing about sockets or pipes, so the same server runs
   in-process (tests, embedding), over stdio (the classic MCP subprocess
   model), or over HTTP — and the client code is identical across all
   three, including per-request `timeout=` enforcement.
2. **Handshake first.** Tools called before `initialize` are rejected
   (`-32001`); capabilities are negotiated in the handshake response
   (demo: `{"tools": {"listChanged": false}, "resources": {"subscribe":
   false, "listChanged": false}, "prompts": {"listChanged": false}}`).
   Notifications produce no response; batch requests, malformed requests,
   and parse errors are handled and tested.
3. **Validation before execution.** Tool arguments are checked against
   each tool's JSON Schema (built-in validator: types, required,
   `additionalProperties`, enums, ranges, patterns, nested
   objects/arrays) and rejected with `-32602` plus per-field
   `validationErrors` — handlers never see malformed input. The validator
   covers the common subset, not the full spec (no `$ref`,
   `oneOf`/`anyOf`, formats).
4. **Two kinds of failure, kept distinct.** Protocol problems (unknown
   method/tool, bad params, not initialized) are JSON-RPC errors. Tool
   *execution* failures return a normal result with `isError: true`, so a
   model or client can read the failure and react — matching MCP
   semantics. Demo example: `calculator 1/0 -> isError=True:
   ZeroDivisionError: float division by zero`.
5. **Cooperative cancellation.** A client abandons an in-flight request
   with `notifications/cancelled`. Python threads can't be killed
   safely, so the server tracks in-flight request ids and hands each
   handler a `CancellationToken` (declare a second handler parameter, or
   call `server.cancellation_token()`); one-argument handlers keep
   working unchanged. A cancelled request gets JSON-RPC error `-32800`,
   not an `isError` tool result — cancellation is a protocol event, not a
   tool failure — and it wins over a non-cooperative handler's result if
   it landed mid-flight. Cancelling an unknown or finished id is a
   harmless no-op. On the client, `client.cancel(request_id)` sends the
   notification, and a request that times out automatically sends a
   cancellation for its own id so the server stops work nobody is
   waiting for. Over stdio, cancellation can only be read between
   requests (that transport serves one message at a time); it is fully
   effective in-process and over the threaded HTTP transport.
6. **Sandboxed example tools.** `workspace_search` and
   `workspace://file/…` reads are confined to one directory; `../`
   traversal is rejected and covered by tests. The calculator parses an
   AST and whitelists operators — no `eval` — and rejects code injection
   and huge exponents.

HTTP transport limits, stated plainly: plain request/response, no
sessions, SSE streaming, auth, or TLS — bind to localhost or put a real
proxy in front. The stdio client reads one response line per request (no
interleaved server-initiated requests/notifications). In-process timeouts
abandon the worker thread; a hung handler keeps running in the background.

### Key algorithms

- **JSON-RPC 2.0 dispatch** with structured error codes (`-32700` …
  `-32001`, `-32602` invalid params with per-field details, `-32800`
  cancelled).
- **JSON Schema subset validation** before handler execution.
- **Cooperative cancellation tokens** with in-flight id tracking and
  timeout-triggered auto-cancellation.
- **AST-whitelist calculator** and **path-sandboxed workspace search**.

### Measured metrics

This is a protocol-mechanics project; the README claims no performance
benchmark. The verified demo transcript (real run; sample workspace files
created in a temp directory, labelled sample data) shows:
`initialize -> example-workspace-server protocol 2024-11-05`;
`tools/list -> ['calculator', 'text_stats', 'workspace_search']`;
`calculator` evaluating `(1250 * 0.08) + 42` to `142`;
`workspace_search 'drift'` returning 2 matches across `notes.md` and
`plan.txt`; `resources/list -> ['workspace://index']`;
`prompts/list -> ['summarize', 'code_review']`; and the `1/0` execution
error surfacing as `isError=True`. These demonstrate protocol behaviour,
not throughput.

### How to run

Exact commands from the README:

```bash
pip install -e ".[dev]"     # or just use PYTHONPATH=src, no deps needed
mcp-toolkit demo            # offline client <-> server demo
python -m pytest -q         # 57 tests
```

Serve the example server the way an MCP host would launch it:

```bash
mcp-toolkit serve-stdio --workspace examples/workspace
mcp-toolkit serve-http  --workspace examples/workspace --port 8765
# POST JSON-RPC to http://127.0.0.1:8765/mcp · GET /health
```

Build your own server:

```python
from mcp_toolkit import MCPServer, MCPClient, InProcessTransport

server = MCPServer(name="my-server", version="0.1.0")

@server.tool(
    "add",
    "Add two numbers",
    {
        "type": "object",
        "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
        "required": ["a", "b"],
        "additionalProperties": False,
    },
)
def add(args):
    return {"sum": args["a"] + args["b"]}

with MCPClient(InProcessTransport(server)) as client:  # initialize handshake
    print(client.list_tools())
    print(client.call_tool("add", {"a": 2, "b": 3}))
```

Swap `InProcessTransport` for `StdioClientTransport(["mcp-toolkit",
"serve-stdio", "--workspace", "."])` or
`HttpClientTransport("http://127.0.0.1:8765")` — client code identical.

### Tests

**57 tests**: handshake ordering (tools before `initialize` → `-32001`),
capability shape, notifications, batch requests, malformed/parse errors;
tool listing/calling, unknown tools, schema-validation failures with
structured details, execution errors as `isError` results; resources and
prompts incl. missing-argument errors; cancellation (token semantics,
cooperative tool cancelled from another thread, cancellation winning over
a non-cooperative handler, unknown/finished-id no-ops, client `cancel()`
and timeout auto-cancellation); all three transports for real (in-process
timeouts, stdio against an actual subprocess, HTTP against a live
localhost server incl. `/health` and 404s); example-tool safety
(calculator injection/huge exponents, workspace path traversal).

### Interview talking points

- "The core is transport-agnostic — `handle_message(dict) -> dict` — so
  the identical server and client code run in-process, over stdio as a
  subprocess, and over HTTP. That separation is what makes the protocol
  testable."
- "Protocol errors and tool errors are different things: unknown tool or
  bad params is a JSON-RPC error; a tool that raises returns `isError:
  true` so the model can read the failure and react. Conflating them
  breaks agent recovery."
- "Arguments are schema-validated before execution with per-field
  `validationErrors`, so handlers never see malformed input — important
  when the caller is a language model."
- "Cancellation is cooperative because Python threads can't be killed:
  handlers poll a token, cancellation returns `-32800` (a protocol
  event, not a tool failure), it wins over a late handler result, and a
  client timeout auto-cancels its own request server-side."
- "Scope is honest: a tested subset at protocol version 2024-11-05, not
  full spec compliance and not verified against third-party hosts —
  sampling, roots, elicitation, and SSE sessions are named as out of
  scope."

---

## 6. LoRA Fine-Tuning From Scratch (`lora-finetuning-from-scratch`)

### Problem

LoRA is usually one config flag in a fine-tuning library; the mechanics —
why a low-rank update works, what stays frozen, why merging is exact —
stay invisible. This project builds the whole stack underneath: a tiny
transformer language model in pure NumPy, including a **hand-written
reverse-mode autodiff engine**, pretrained on a small original corpus,
then fine-tuned with **LoRA** (low-rank adaptation) on a second style
corpus while the base weights stay frozen. No PyTorch, no TensorFlow, no
autograd library; every gradient is computed by the autodiff engine in
`src/lora_finetuning/autodiff.py` and verified against finite differences
in the tests.

**Honesty note from the README:** this is a mechanics demonstration. The
model has ~20k parameters, the corpora are a few kilobytes of original
sample sentences written for this repo, and generated text is
character-level babble with recognizable fragments — not fluent language.
All losses below are measured from the actual seeded demo run, not
estimated.

### Architecture

```mermaid
flowchart TD
    BASE["data/base_corpus.txt<br/>original engineering-English sentences"] --> TOK["Character tokenizer<br/>37 chars"]
    TOK --> PRE["Pretrain: 2-layer, 4-head, d_model=32<br/>decoder-only transformer · Adam<br/>warmup + cosine decay · grad clipping"]
    PRE --> FROZEN["Frozen base weights<br/>20,581 parameters"]
    STYLE["data/style_corpus.txt<br/>nautical captain's-log sentences"] --> LORA["LoRA fine-tune<br/>rank-4 adapters on Q, V, MLP-input<br/>both blocks · 1,792 trainable (8.71%)"]
    FROZEN --> LORA
    LORA --> MERGE["Merge / unmerge<br/>W += (alpha/r)·B@A · identical outputs"]
    MERGE --> GEN["Generation before/after LoRA<br/>same prompt and seed + JSON results"]
    AUTODIFF["autodiff.py<br/>reverse-mode engine over NumPy"] -.->|"every gradient"| PRE
    AUTODIFF -.->|"every gradient"| LORA
```

| File | Responsibility |
|---|---|
| `autodiff.py` | Reverse-mode autodiff over NumPy (matmul, softmax, layernorm, GELU, embedding, cross-entropy) |
| `tokenizer.py` | Character-level tokenizer built from the corpus alphabet |
| `model.py` | TinyTransformer, Linear with LoRA adapter, merge/unmerge, freeze |
| `schedule.py` | LR schedules: linear warmup + cosine decay, constant |
| `train.py` | Adam, batching, train loop, grad clipping, evaluation, sampling |
| `cli.py` | Demo: pretrain → LoRA → merge check → JSON report |
| `data/` | `base_corpus.txt` (pretraining), `style_corpus.txt` (fine-tuning, different voice) |

### How it works

1. **Tokenizer.** Character-level, built from the corpus alphabet
   (37 chars here).
2. **Pretraining.** A 2-layer, 4-head, d_model=32 decoder-only
   transformer — pre-norm blocks, causal multi-head attention
   (`softmax(QKᵀ/√d_head + mask) V` per head, concatenated), GELU MLP,
   learned position embeddings — trained with Adam, linear warmup +
   cosine decay, and global gradient-norm clipping on the base corpus.
3. **LoRA fine-tuning.** Base weights frozen; rank-4 adapters
   (`(alpha/r) · B@A`, alpha=8) attached to the query, value, and MLP
   input projections of both blocks (6 layers), trained on the style
   corpus. Only **1,792 of 20,581 parameters (8.71%)** train in this
   phase. `A` is initialized randomly and `B` at zero, so the adapter is
   an **exact no-op at initialization** (tested). Trainable parameters
   per adapted layer drop from `in·out` to `r·(in+out)`.
4. **Merge / unmerge.** Adapters fold into the base weights
   (`W += (alpha/r)·B@A`) with identical outputs, and unfold again —
   zero-overhead inference, or swap adapters per task while sharing one
   base model.
5. **Schedule and clipping as inspectable objects.** Warmup over the
   first 5% of steps, cosine decay to 10% of base lr, gradients clipped
   to norm 1.0 by default (`WarmupCosineSchedule`, steps 1-indexed;
   defaults reproduce the original hard-coded behaviour exactly, pinned
   by a test against the legacy formula). Every knob is a `train_steps`
   option (`warmup_ratio`, `min_lr_ratio`, `max_grad_norm`,
   `schedule="constant"`/`"cosine"`/custom `lr_at(step)` object).
   History entries record the `lr` actually used and the pre-clip
   `grad_norm` at each logged step, so a run's schedule and gradient
   spikes are visible after the fact.
6. **Generation + report.** Text is generated before/after LoRA from the
   same prompt and seed, and a JSON results file carries full loss
   histories. Fully offline, seeded/deterministic, no downloads.

Limits: character-level, ~20k parameters, kilobyte corpora — output is
fragmentary by design; no dropout, weight decay, KV cache, or mixed
precision (generation recomputes the full context each token, fine at
context=32); the autodiff engine supports only the ops this model needs;
evaluation loss uses fixed-seed random windows from the same corpora (no
held-out split), so it measures fit, not generalization; single-process
CPU NumPy, no GPU path.

### Key algorithms

- **Reverse-mode autodiff from scratch** over NumPy — matmul (incl.
  batched broadcast), add/mul broadcast, softmax, GELU, layernorm,
  transpose/reshape, embedding, cross-entropy — each gradient-checked
  against central finite differences.
- **Causal multi-head self-attention** with pre-norm blocks.
- **LoRA low-rank update** `W' = W + (alpha/r)·B@A` with zero-init `B`
  (exact no-op at init) and exact merge/unmerge.
- **Adam + warmup/cosine schedule + global-norm gradient clipping.**

### Measured metrics

Verified demo output (seed 7, original sample corpora; losses measured
from the actual run):

```text
vocab=37 chars  total parameters=20,581
pretrain 300 steps: step 1 loss 4.118  step 50 loss 2.314  step 100 loss 2.181  step 150 loss 2.084  step 200 loss 1.873  step 250 loss 1.667
base model loss: base corpus 1.7013 | style corpus 2.4724
LoRA rank=4 alpha=8.0 on 6 layers: 1,792 trainable of 20,581 (8.71%)
lora train 200 steps: step 1 loss 2.488  step 50 loss 2.077  step 100 loss 1.853  step 150 loss 1.806  step 200 loss 1.734
after LoRA loss: style corpus 1.7711 | base corpus 2.0583
merged-adapter style loss: 1.7711 (should match LoRA loss)
```

Reading the numbers (README's own interpretation): pretraining takes
base-corpus loss from ~4.12 to **1.70**; the unseen style corpus sits at
**2.47** — the domain gap LoRA has to close. Training only the 8.71%
adapter parameters brings style loss to **1.77**, while base-corpus loss
rises to 2.06 (the expected style/forgetting trade-off, visible even at
this scale). Merged-adapter loss matches adapter loss exactly
(**1.7711**), confirming merge equivalence numerically, not just in unit
tests. Generated text before/after is character-level fragments, quoted
in the README without cosmetic cleanup.

### How to run

Exact commands from the README:

```bash
pip install -e ".[dev]"
lora-finetune demo                 # full run, ~1 minute on CPU
lora-finetune demo --out results.json
python -m pytest -q                # 48 tests
```

No API keys, no downloads, fully offline and seeded/deterministic.
Schedule/clipping options are exercised from Python via
`WarmupCosineSchedule` and `train_steps(...)` (see README examples).

### Tests

**48 tests**: gradient checks for every autodiff op against central
finite differences; LoRA invariants (no-op at init, only adapters
trainable, exact trainable-parameter formula, frozen base bit-identical
after training, merge/unmerge output equivalence after training); model
(forward shapes, causal-mask isolation — future tokens cannot change
past logits — seeded determinism, generation length/determinism);
training (overfit-a-tiny-batch loss decrease, seeded reproducibility,
short end-to-end run where LoRA measurably reduces style-corpus loss);
schedule & clipping (legacy-formula pin, warmup ramp/peak/cosine floor,
floor clamping past the final step, option validation, clip
scaling/direction/no-op, history `lr`/`grad_norm` recording).

### Interview talking points

- "Every gradient comes from an autodiff engine I wrote, and every op is
  verified against central finite differences — so when LoRA training
  works, I know the gradients are right, not just plausible."
- "The LoRA invariants are tested, not assumed: adapter is an exact
  no-op at init (B=0), the frozen base is bit-identical after training,
  trainable count matches the `r·(in+out)` formula exactly — 1,792 of
  20,581, 8.71% — and merged loss equals adapter loss to four decimals."
- "The forgetting trade-off shows up even at 20k parameters: style loss
  2.47→1.77 while base loss rises 1.70→2.06. Small scale, same physics
  as production fine-tuning."
- "Warmup + cosine decay + gradient clipping are inspectable objects
  with the actually-used lr and pre-clip grad norm recorded per logged
  step, so schedule behaviour is auditable after a run."
- "Honest scope: character-level babble from kilobyte corpora
  demonstrates training mechanics, not language quality, and eval loss
  is fit on the training corpora, not generalization."

---

## 7. LLM Eval Harness (`llm-eval-harness`)

### Problem

Prompt or model changes silently break things. This harness turns "does
it still work?" into a repeatable check: define cases once in JSONL,
score every response the same way, and diff two runs to see exactly which
cases flipped. It is a small, dependency-free Python harness with
pluggable scorers, regression comparison between runs, and JSON/HTML
reports, running **fully offline** with a deterministic fake model so
demos and tests need no API keys.

**Honesty note from the README:** the bundled dataset and fake model are
invented sample data for demonstrating the mechanics. The demo pass rate
says nothing about any real model's quality, and the fake model's
latency/cost figures are fixed synthetic values, not measurements.

### Architecture

```mermaid
flowchart LR
    DATA["JSONL dataset"] --> DS["dataset.py<br/>line-numbered errors<br/>duplicate-id checks"]
    DS --> ENG["engine.py<br/>run orchestration<br/>per-case error capture<br/>no scorers = fail closed"]
    ENG --> MODELS["models.py<br/>ScriptedModel (offline fake)<br/>OpenAICompatibleModel (env-keyed)"]
    ENG --> SCORERS["scorers.py<br/>exact · contains · regex · json_schema<br/>latency/cost budget · custom callable"]
    ENG --> RESULT["RunResult"]
    RESULT --> REPORT["report.py<br/>JSON round-trip · HTML (escaped)"]
    RESULT --> COMPARE["compare.py<br/>pass-rate delta · improved/regressed flips<br/>latency/cost deltas"]
    RESULT --> STATS["stats.py<br/>percentile bootstrap CIs<br/>paired comparison"]
    CLI["cli.py<br/>llm-eval demo | run | compare"] --> ENG
```

| Module | Responsibility |
|---|---|
| `types.py` | `EvalCase`, `ModelResponse`, `ScorerResult`, `CaseResult`, `RunResult` |
| `dataset.py` | JSONL loading with line-numbered errors and duplicate-id checks |
| `scorers.py` | Pluggable scoring; a case passes only if *all* its scorers pass |
| `models.py` | `ScriptedModel` (deterministic offline fake), `OpenAICompatibleModel` (optional, env-keyed, injectable transport) |
| `engine.py` | Run orchestration; model errors captured per case; no-scorer cases fail closed |
| `compare.py` | Pass-rate delta, per-case improved/regressed flips, latency/cost deltas |
| `stats.py` | Percentile bootstrap CIs; paired candidate-vs-baseline comparison |
| `report.py` | JSON round-trip; self-contained HTML report, all model output escaped |
| `cli.py` | `llm-eval demo \| run \| compare`, CI-friendly exit codes |

### How it works

1. **Cases as data.** One JSON object per line (`#` comments and blank
   lines allowed), each with an id, prompt, scorer specs, and tags.
   Loading errors carry line numbers; duplicate ids are rejected.
2. **Scorers.** A case passes only if all its scorers pass:

   | Type | Spec | Passes when |
   |---|---|---|
   | `exact` | `{"value": "Paris", "case_sensitive": false}` | normalized response equals value |
   | `contains` | `{"values": ["30 days", "receipt"], "mode": "all"}` | substrings present (`all`/`any`) |
   | `regex` | `{"pattern": "\\brefund\\b", "flags": ["i"]}` | pattern searches successfully |
   | `json_schema` | `{"required": [...], "types": {"k": "string"}}` | response is a JSON object with required keys of the given simple types |
   | `latency_budget` | `{"max": 500}` | response latency ≤ max ms |
   | `cost_budget` | `{"max": 0.01}` | response cost ≤ max USD |
   | `callable` | `{"name": "my_scorer"}` | a Python function registered via `register_scorer` returns truthy |

   `json_schema` is intentionally schema-ish (required keys + simple
   types), not full JSON Schema — no nesting rules, enums, or numeric
   ranges. There is no LLM-as-judge scorer; custom callables are the
   extension point.
3. **Fail-closed engine.** Model errors are captured per case rather than
   aborting the run, and cases with no scorers fail closed instead of
   inflating the pass rate.
4. **Regression comparison.** `compare` diffs a baseline and candidate
   report: pass-rate delta, exactly which cases improved/regressed, and
   latency/cost deltas. CI-friendly exit codes: `run` exits 1 on any
   failure, `compare` exits 1 on any regression.
5. **Uncertainty, quantified.** A pass rate from a small dataset is a
   point estimate, not a fact — 8/10 and 80/100 both read as 80% but
   support very different conclusions. `stats.py` attaches percentile
   bootstrap intervals (2,000 resamples by default, deterministic for a
   given `seed`) to aggregate scores, and compares two runs *paired* over
   their shared cases so case difficulty cancels out: mean difference,
   CI, win/loss/tie rates, and a `significant` flag when the CI excludes
   0. `bootstrap_ci(values)` works on any per-case numeric score
   (latencies, costs, graded scores), not just pass/fail. Intervals are
   percentile bootstrap — a noise gauge for small datasets rather than an
   exact significance test, per the README.
6. **Real models, optionally.** Any OpenAI-compatible
   `/chat/completions` endpoint; the key is read from an environment
   variable at call time and never written to reports. The HTTP adapter
   is covered by mock-transport unit tests only; no live vendor API was
   called while building the project. Cost figures for HTTP models are a
   flat per-1k-token estimate supplied by the operator, not provider
   billing data. Runs are sequential and single-process — no
   concurrency, retries, or caching.

### Key algorithms

- **All-scorers-must-pass** case semantics with per-scorer detail on
  failure (e.g. `contains: missing substring(s): ['receipt']`).
- **Percentile bootstrap confidence intervals** (2,000 resamples,
  seed-deterministic) for pass rates and arbitrary per-case scores.
- **Paired bootstrap comparison** over shared cases — mean difference,
  CI, win/loss/tie rates — so case difficulty cancels.
- **Per-case flip diffing** between baseline and candidate runs.

### Measured metrics

Verified demo output from the README (invented sample dataset and
scripted fake model; latency/cost are fixed synthetic values):

```text
Run 'demo' on model 'scripted-fake (sample)': 5/6 passed (83%), mean latency 12 ms, total cost $0.0006
  [PASS] capital-france
  [PASS] arithmetic
  [PASS] sentiment-json
  [FAIL] refund-policy
         contains: missing substring(s): ['receipt']
  [PASS] latency-budget
  [PASS] unknown-topic
```

The refund case fails on purpose — the sample fake's summary omits the
word "receipt" — so the failure path and scorer detail are visible in the
demo. The README's bootstrap example illustrates interval width at small
n: a pass-rate CI of estimate 0.8, lower 0.5, upper 1.0 at n=10 (example
values in the README, showing why 8/10 ≠ 80/100). No real-model quality
number is claimed anywhere in this project.

### How to run

No dependencies; Python 3.10+. Exact commands from the README:

```bash
git clone https://github.com/shashank-builds-ai/llm-eval-harness.git
cd llm-eval-harness
pip install -e .          # or just use PYTHONPATH=src

llm-eval demo                                   # offline sample run
llm-eval demo --json reports/base.json --html reports/base.html
llm-eval run examples/cases.jsonl --name candidate --json reports/cand.json
llm-eval compare reports/base.json reports/cand.json
```

Evaluating a real model (optional):

```bash
export LLM_EVAL_API_KEY="..."   # your key; never commit it
llm-eval run examples/cases.jsonl --model http \
  --base-url https://api.example.com/v1 \
  --model-name your-model \
  --price-per-1k 0.002 \
  --json reports/real.json --html reports/real.html
```

Docker (provided for convenience; the README notes it was not
build-verified in the authoring environment):

```bash
docker build -t llm-eval-harness .
docker run --rm llm-eval-harness demo
```

### Tests

**69 tests** — scorers, dataset parsing, engine, comparison flips,
bootstrap intervals and paired comparison, mock HTTP adapter, report
escaping/round-trip, CLI exit codes:

```bash
python -m pytest -q                 # with dev extras installed
PYTHONPATH=src python -m unittest discover -s tests   # zero-install option
```

### Interview talking points

- "The harness is built around regression detection: cases defined once
  in JSONL, scored identically every run, and `compare` names exactly
  which cases flipped — with exit code 1 on any regression so it gates
  CI."
- "It fails closed: model errors are captured per case, and a case with
  no scorers fails rather than inflating the pass rate."
- "Small-sample pass rates lie by omission, so I added percentile
  bootstrap CIs and a paired comparison over shared cases — case
  difficulty cancels, and `significant` means the CI excludes zero."
- "Latency and cost are scorers, not afterthoughts: a change that keeps
  answers right but blows the budget fails the case."
- "The demo dataset and fake model are labelled invented sample data,
  the one failing case fails on purpose to show scorer detail, and no
  real-model quality is claimed."

---

## 8. ML Drift Detection Monitor (`ml-drift-detection-monitor`)

### Problem

Models degrade silently when the data they see in production stops
resembling the data they were built on. This project is reference-vs-
current **data and model drift monitoring** in pure Python — standard
library only, no scipy/numpy. Every statistic (PSI, Kolmogorov–Smirnov,
Jensen–Shannon, chi-square) is implemented from scratch in
`ml_drift_monitor/stats.py`, so it runs anywhere Python does, offline.

**Honest labelling from the README:** the bundled demo data is a seeded,
fictional subscription dataset with deliberately injected drift. It
exists to prove the detector works — it is not production data and no
production usage is claimed.

### Architecture

```mermaid
flowchart LR
    REF["reference rows"] --> CMP["compare_datasets()"]
    CUR["current rows"] --> CMP
    CMP --> SCHEMA["schema checks<br/>columns · types"]
    CMP --> NUM["numeric: PSI (reference quantile bins)<br/>KS · mean shift"]
    CMP --> CAT["categorical: Jensen–Shannon · chi-square<br/>total variation · Cramér's V<br/>per-category breakdown · new/vanished"]
    CMP --> MISS["missing-rate deltas"]
    SCHEMA --> SEV["severity per feature<br/>ok / warn / alert"]
    NUM --> SEV
    CAT --> SEV
    MISS --> SEV
    SEV --> VERDICT["verdict: stable / warning / drift"]
    VERDICT --> REPORT["Markdown / JSON report<br/>--fail-on-drift exits 2 for CI"]
```

| Module | Responsibility |
|---|---|
| `stats.py` | Statistics from scratch: quantiles, PSI, KS with correct tie handling, JS divergence, chi-square with unseen-category pooling, total variation, Cramér's V, chi-square p-values via a from-scratch incomplete gamma, per-category share breakdown |
| `monitor.py` | Comparison engine, thresholds, severity roll-up |
| `report.py` | Markdown and JSON renderers |
| `sample.py` | Seeded synthetic data generator with optional injected drift |
| `cli.py` | `demo` and `compare` commands; `--fail-on-drift` exits 2 for CI gating |

### How it works

Each feature gets a severity (`ok` / `warn` / `alert`); the dataset
verdict is `stable`, `warning`, or `drift`. Thresholds are configurable
via the `Thresholds` dataclass.

| Signal | Applies to | Default warn / alert |
|---|---|---|
| Population Stability Index (PSI) | numeric | 0.10 / 0.25 |
| Two-sample KS statistic | numeric | 0.10 / 0.20 |
| Mean shift (reference std devs) | numeric | 0.5 / 1.0 |
| Jensen–Shannon divergence | categorical | 0.05 / 0.15 |
| Chi-square statistic + p-value | categorical | reported |
| Total variation distance | categorical | reported |
| Cramér's V (effect size) | categorical | reported |
| Per-category share breakdown | categorical | largest shift noted |
| Missing-rate increase | all | +5 pts / +15 pts |
| Schema drift (missing/new columns, type changes) | all | warning |
| New / vanished categories | categorical | warning |

Key design points:

- **PSI bins come from reference quantiles**, so the reference defines
  the expected distribution. Very small reference samples make bins and
  thresholds noisy — treat sub-~200-row comparisons as indicative.
- **"Which category moved?" detail.** JS divergence and chi-square say
  *that* a categorical feature moved; the report also says *which*
  categories moved and how big the effect is: `total_variation` (share of
  rows that would have to change category to match reference),
  `cramers_v` (effect size in [0, 1], comparable across batch sizes —
  unlike the raw chi-square statistic), `chi_square_p_value` with degrees
  of freedom, and a per-category `category_breakdown` in JSON sorted by
  absolute share movement with `new` / `vanished` / `present` status.
  Severity still comes from JS divergence and new-category warnings;
  these are reported diagnostics, and a tiny p-value on a huge batch
  should be read alongside Cramér's V.
- **Thresholds are rules of thumb, not significance tests** — tune them
  per feature via `Thresholds` for your domain.
- **Batch comparison only** — no streaming/windowed monitoring or alert
  delivery; wire the JSON report or exit code into your own scheduler/CI.
  Univariate checks per feature; no multivariate drift or concept drift
  against labels. CSV input only in the CLI (the Python API accepts any
  `list[dict]`).

### Key algorithms

- **Population Stability Index** over reference-quantile bins.
- **Two-sample Kolmogorov–Smirnov** statistic with correct tie handling.
- **Jensen–Shannon divergence** for categorical distributions.
- **Chi-square** with unseen-category pooling; **p-values via a
  from-scratch incomplete gamma function**, tested against known critical
  values.
- **Total variation distance** and **Cramér's V** effect size.
- **Mean shift in reference standard deviations** and missing-rate
  deltas, rolled up into per-feature severity and a dataset verdict.

### Measured metrics

Actual demo output from the README (`python3 -m ml_drift_monitor.cli demo
--rows 1000`; seeded synthetic data, second batch has injected
age/income/plan/region/missingness shifts):

Same distribution (expect: stable) — verdict **stable** (reference 1000
rows, current 1000 rows): `age psi=0.015, ks=0.035`; `income psi=0.031,
ks=0.045`; `plan jensen_shannon=0.000, total_variation=0.021,
cramers_v=0.039`; `region jensen_shannon=0.000, total_variation=0.015,
cramers_v=0.021`; `tenure_months psi=0.021, ks=0.051` — all `ok`.

Injected drift (expect: drift) — verdict **drift**: `age` alert
(`psi=2.361, ks=0.479`); `income` alert (`psi=1.680, ks=0.550`, missing
2.4% → 12.8%); `plan` warn (`jensen_shannon=0.068,
total_variation=0.301, cramers_v=0.574`, largest category shift 'basic'
49.5% → 19.4%, −30.1 pts); `region` warn (`jensen_shannon=0.046,
total_variation=0.126, cramers_v=1.000`, largest shift 'central' 0.0% →
12.6%, new category: central); `tenure_months` stays `ok`
(`psi=0.017, ks=0.035`). The untouched feature staying `ok` is the point:
the monitor flags what actually moved, not everything. All figures are
on seeded synthetic data with deliberately injected drift.

### How to run

Exact commands from the README:

```bash
git clone https://github.com/shashank-builds-ai/ml-drift-detection-monitor
cd ml-drift-detection-monitor

# Demo on synthetic data (no install needed)
python3 -m ml_drift_monitor.cli demo

# Compare your own CSVs
python3 -m ml_drift_monitor.cli compare reference.csv current.csv
python3 -m ml_drift_monitor.cli compare reference.csv current.csv \
    --format json --out report.json --fail-on-drift   # exit 2 on drift

# Tests
pip install pytest && python3 -m pytest -q
```

Python API:

```python
from ml_drift_monitor import compare_datasets, to_markdown

report = compare_datasets(reference_rows, current_rows)  # list[dict]
print(report.verdict, report.drifted_features)
print(to_markdown(report))
```

### Tests

**43 tests** cover the statistics (including KS tie handling, JS bounds,
total variation, Cramér's V, chi-square p-values against known critical
values, and per-category breakdowns), severity roll-up, schema/type/
missing-rate checks, custom thresholds, report rendering, the seeded
generator, and the CLI (demo, CSV compare, JSON output,
`--fail-on-drift` exit code).

### Interview talking points

- "Every statistic is from scratch, standard library only — including
  chi-square p-values via an incomplete gamma implementation tested
  against known critical values, and KS with correct tie handling."
- "The report answers 'which category moved', not just 'something
  moved': per-category share breakdown sorted by movement, total
  variation, and Cramér's V as a batch-size-comparable effect size —
  because a tiny p-value on a huge batch means little without one."
- "PSI bins come from reference quantiles, thresholds are explicit
  warn/alert rules of thumb in a config dataclass, and small-sample
  comparisons are labelled indicative."
- "The demo proves specificity as well as sensitivity: injected drift
  flags age/income/plan/region while the untouched tenure feature stays
  ok, and the same-distribution batch verdicts stable."
- "CI gating is a first-class output: `--fail-on-drift` exits 2, and the
  JSON report is the integration seam for schedulers — no fake alerting
  layer."

---

## 9. Semantic Cache for LLM Responses (`semantic-cache-llm`)

### Problem

LLM calls are billed per token and take real time, yet a large share of
traffic is paraphrases of questions already answered. This project is a
small, original Python semantic cache: paraphrased prompts reuse a
previous LLM answer instead of paying for a new call. Embeddings are
hashing vectors built from scratch, entries persist in SQLite, and
everything runs offline with a deterministic fake LLM — no API keys, no
model downloads.

**Honest labelling from the README:** the fake LLM, its answers, and all
dollar figures are invented demo data. Saved-cost numbers use a made-up
price ($0.002 / 1K tokens) purely to show the accounting shape; they are
not a real provider bill or a measured production saving.

### Architecture

```mermaid
flowchart TD
    P["prompt"] --> EMB["HashingEmbedder<br/>unigrams + bigrams · 256-dim signed<br/>stopwords dropped · L2-normalized"]
    EMB --> SCAN["cosine scan<br/>one namespace, live entries"]
    SCAN --> DEC{"best ≥ threshold?<br/>(default 0.72)"}
    DEC -->|"hit"| HIT["return stored answer<br/>refresh LRU recency"]
    DEC -->|"miss"| CALL["call LLM"]
    CALL --> STORE["store entry<br/>TTL · LRU cap per namespace"]
    HIT --> STATS["stats: hits, estimated saved tokens/$ (demo pricing)"]
    STORE --> STATS2["stats: misses, puts, evictions, expirations"]
    STORE --> DB[("SQLite<br/>entries + counters survive restarts")]
    DB --> SNAP["JSON snapshot export/import<br/>versioned · validated · diffable"]
```

| File | Responsibility |
|---|---|
| `embeddings.py` | Hashing-vector embedder + cosine similarity |
| `cache.py` | `SemanticCache`: lookup/put/get_or_call, TTL, LRU, stats, SQLite, snapshots |
| `snapshot.py` | Snapshot format, strict validation, import result types |
| `fake_llm.py` | Deterministic offline fake LLM (invented demo pricing) |
| `api.py` | FastAPI: `/health`, `/v1/complete`, `/v1/stats`, DELETE namespace |
| `cli.py` | Scripted demo (`semantic-cache-demo`) |

### How it works

1. **Embed.** Tokenize, drop stopwords, feature-hash unigrams + bigrams
   into a 256-dim signed vector, L2-normalize.
2. **Look up.** Linear cosine scan over one namespace's live entries;
   best match at or above the threshold (default `0.72`, tuned so
   paraphrases hit and different topics miss on the demo set) is a hit.
   Threshold choice is a precision/recall trade-off: too low returns
   answers to different questions ("capital of France" vs "capital of
   Japan" score ~0.42 here, safely below the 0.72 default); too high
   wastes hits. Tune it on your own prompt traffic.
3. **Expire and evict.** Per-entry TTL, purged lazily on access; LRU
   eviction per namespace (`max_entries_per_namespace`, default 512),
   with a hit refreshing recency.
4. **Namespace isolation.** The same prompt in two namespaces is two
   independent entries (e.g. per tenant, per product surface) — the demo
   shows the identical France prompt missing in `support` after hitting
   in `trivia`, because a cached trivia answer must never leak into
   support.
5. **Stats that persist.** Hits, misses, hit rate, evictions,
   expirations, estimated saved tokens and demo dollars are persisted
   alongside entries in SQLite and survive restarts.
6. **Portable snapshots.** Export/import a warmed cache as one versioned,
   validated JSON document (embeddings, responses, metadata, timestamps,
   counters): live entries only (expired purged first), sorted so
   snapshots diff cleanly, with a `format`/`version`/`dimension` header.
   Import validates the whole document before touching the cache — wrong
   version, dimension mismatch, malformed entries, or duplicate ids
   raise `SnapshotError` and change nothing. Expired entries are skipped
   by default; merge mode skips existing ids and leaves counters
   untouched; `replace=True` clears each namespace in the snapshot and
   restores its counters.

Limits, stated plainly: hashing embeddings capture lexical overlap, not
learned semantics — paraphrases with no shared vocabulary ("forgot my
login" vs "reset password") will miss; a real deployment plugs in a
sentence-embedding model behind the same interface. Linear-scan lookup is
O(entries) per namespace — fine for hundreds to a few thousand entries,
not millions; at larger scale an ANN index replaces the scan behind the
same `lookup()` contract. Single-process SQLite, no cross-instance
coherence, no auth on the demo API, cached answers can go stale within
their TTL by design, token counts are word-based approximations.

### Key algorithms

- **Signed feature hashing** (unigrams + bigrams, stopword removal,
  256 dims, L2-normalized) with cosine similarity.
- **Thresholded nearest-neighbour lookup** with an explicit
  precision/recall trade-off discussion.
- **TTL lazy expiry + per-namespace LRU eviction.**
- **Validate-before-mutate snapshot import** (all-or-nothing on
  `SnapshotError`).

### Measured metrics

Demo output from the README (fake LLM, invented demo pricing): of
**8 prompts, 5 LLM calls were made** — 3 paraphrase hits:
`'password reset steps please'` hit at sim=**0.776**,
`'refund policy details'` at sim=**0.811**, and `'capital of France?'`
at sim=**1.000** in the trivia namespace, while the identical France
prompt in the support namespace correctly missed (namespace isolation).
Final stats: `support: entries=4 hits=2 misses=4 hit_rate=33%
estimated_saved=$0.000092 (demo pricing) saved_tokens=46`;
`trivia: entries=1 hits=1 misses=1 hit_rate=50%
estimated_saved=$0.000032 (demo pricing) saved_tokens=16`. The dollar
figures use the invented $0.002/1K-token demo price and word-based token
approximations — accounting shape only, not a measured saving. The
near-miss reference point from the README: "capital of France" vs
"capital of Japan" score ~0.42, safely below the 0.72 default threshold.

### How to run

Exact commands from the README:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python -m pytest          # 39 tests
semantic-cache-demo       # offline CLI demo
uvicorn semantic_cache.api:app --app-dir src   # http://127.0.0.1:8000/docs
```

Python API:

```python
from semantic_cache import FakeLLM, SemanticCache

cache = SemanticCache("cache.db")          # or ":memory:"
llm = FakeLLM()                            # swap in any callable -> LLMResult
cache.get_or_call("How do I reset my password?", llm.complete, namespace="support")
hit = cache.get_or_call("password reset steps", llm.complete, namespace="support")
print(hit.cached, hit.similarity, hit.text)   # True 0.776 ...
print(cache.stats("support"))                  # hits, hit_rate, saved estimate
```

HTTP API:

```bash
curl -X POST localhost:8000/v1/complete \
  -H 'content-type: application/json' \
  -d '{"prompt": "password reset steps", "namespace": "support"}'
curl 'localhost:8000/v1/stats?namespace=support'
curl -X DELETE localhost:8000/v1/namespaces/support
```

### Tests

**39 tests**: embeddings, cache behaviour (hit/miss, TTL, LRU, namespace
isolation, stats), API, CLI, and snapshots (export/import, validation,
merge vs replace, expired/duplicate handling).

### Interview talking points

- "The cache key is meaning, approximated honestly: hashing embeddings
  capture lexical overlap, so 'password reset steps' hits at 0.776 while
  'capital of Japan' vs 'capital of France' sits at ~0.42, safely below
  the 0.72 threshold — and paraphrases with zero shared vocabulary are a
  named limitation with the embedding model as the plug-in seam."
- "Namespace isolation is a correctness feature, not organisation: the
  demo's identical prompt misses across namespaces so a trivia answer
  can never leak into support."
- "TTL plus per-namespace LRU bounds staleness and memory; hits refresh
  recency, expiry is lazy, and stats — hits, hit rate, evictions,
  expirations, estimated saved tokens — persist in SQLite across
  restarts."
- "Snapshots make a warmed cache portable, and import validates the
  entire document before mutating anything — a bad snapshot changes
  nothing, which is the only acceptable failure mode for a restore."
- "Saved-cost figures are labelled demo pricing throughout; the
  accounting shape is real, the dollars are invented, and the README
  never confuses the two."

---

## Summary

| Project | Category | Tests (README) | Headline measured result (as labelled in its README) |
|---|---|---:|---|
| agent-orchestration-system | Agents | 68 | Demo: 4-step plan, approval gate, restart-resume, 13-event audit trail (invented sample data) |
| llm-gateway-fallback-routing | LLM serving | 43 | Demo: failover 200 after 2 failed attempts; 429 + Retry-After at bucket capacity (invented demo pricing) |
| rag-hybrid-search-pipeline | Retrieval / RAG | 50 | recall@5 1.000, MRR 0.951 on 8 docs / 29 chunks / 24 labelled questions (sample corpus; regression harness, not a benchmark) |
| hnsw-vector-database | Vector search | 61 | recall@10 0.950–1.000, up to 53.9x vs exact at 10,000 vectors (seeded synthetic Gaussians) |
| mcp-server-toolkit | Agent tooling | 57 | Protocol subset at 2024-11-05; demo handshake/tools/cancellation transcript (sample workspace) |
| lora-finetuning-from-scratch | Model training | 48 | Style loss 2.4724 → 1.7711 training 1,792/20,581 params (8.71%); merged loss matches exactly (seeded demo, sample corpora) |
| llm-eval-harness | Evaluation | 69 | Demo 5/6 passed with one deliberate failure (invented sample data, synthetic latency/cost) |
| ml-drift-detection-monitor | ML monitoring | 43 | Stable vs drift verdicts correct on 1,000-row batches; untouched feature stays ok (seeded synthetic, injected drift) |
| semantic-cache-llm | LLM cost / latency | 39 | 5 LLM calls for 8 prompts; paraphrase hits at sim 0.776 / 0.811 / 1.000 (fake LLM, demo pricing) |
| **Total** | | **478** | |

Every project runs offline with no API key, implements its core
algorithm from scratch, states its limitations in its own README, and
labels synthetic or demo data as such. That consistency — measured
numbers only, honest scope, tested failure paths — is the through-line of
the stack.
