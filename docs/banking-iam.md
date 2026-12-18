# Banking & IAM — Shashank Narayandas

Four original, from-scratch Python systems covering the two sides of a
financial platform that have to be right every time: **moving money**
(scoring transactions for fraud, and recording them in a ledger that
always balances) and **proving identity and permission** (deciding
whether a login is trustworthy, and whether an authenticated principal
is allowed to do what it asked). Each project is a standalone repository
with its own README, tests, CI, and offline demo; this document is the
map that shows what each one does, how it works internally, what was
actually measured, and how the four fit together.

All four are pure Python (standard library only, zero runtime
dependencies, Python ≥ 3.11) and all data is **synthetic** — seeded
generators, invented accounts, invented policies, invented logins. No
real financial data, no real credentials, no real AWS account is
involved anywhere.

## Honesty conventions used in this document

- **Measured metrics are only numbers stated in each project's README.**
  Nothing here is estimated, extrapolated, or rounded up.
- **Synthetic data is labelled as such** wherever it appears. Detection
  rates, precision/recall, and throughput numbers below measure these
  pipelines on simulated patterns on a development machine; they
  validate the mechanics, and are never presented as production
  benchmarks or real-world fraud/attack performance.
- **Two README gaps are reported as gaps, not filled in.** The fraud
  engine's README still contains unfilled latency/throughput
  placeholders (`p50 __P50__ ms, p99 __P99__ ms, __THROUGHPUT__
  events/sec`), and the IAM engine's README contains an unfilled
  benchmark placeholder (`<!-- BENCHMARK_NUMBERS -->`) and an unfilled
  quickstart-output placeholder. No latency or throughput number is
  claimed for either project in this document.
- **Test counts are the counts stated in each README**, cross-checked
  against `pytest --collect-only -q` collection counts, which matched
  exactly. They sum to **227 tests** across the four projects.
- Limitations stated in the READMEs are repeated, not softened.

## Category overview

| # | Project | Category | One-line summary | Tests |
|---|---|---|---|---:|
| 1 | `banking-transaction-fraud-engine` | Banking — fraud | Real-time transaction scoring: streaming features + 9 rules + from-scratch logistic regression, 0–1000 score, allow/review/block | 55 |
| 2 | `double-entry-ledger-core` | Banking — ledger | Bank-grade double-entry ledger: balanced journal, idempotent transfers, holds, reversals, snapshots, reconciliation | 60 |
| 3 | `iam-policy-engine` | IAM — authorization | AWS-IAM-style policy evaluation: explicit-deny-wins, conditions, boundaries ∩ session policies, role chains, access analyzer | 58 |
| 4 | `identity-risk-mfa-engine` | IAM — authentication | Adaptive login risk scoring (6 signals), RFC 6238 TOTP step-up with replay protection, rotating session tokens with reuse detection | 54 |
|   | **Total** | | | **227** |

Headline measured result per project (all synthetic; details and
caveats in each section):

| Project | Headline metric (from README) |
|---|---|
| `banking-transaction-fraud-engine` | Synthetic holdout (10,937 events): flagged (review-or-block) **recall 0.988, precision 0.762, F1 0.860**; block-only precision 0.942, F1 0.929 |
| `double-entry-ledger-core` | **4,084 idempotent transfers/sec** (20,000 transfers) and **50,000-entry journal replay in 0.398s** (125,732 entries/sec), integrity check OK — shared 1.5-CPU VM, order-of-magnitude only |
| `iam-policy-engine` | **No measured benchmark number in the README** (placeholder unfilled); 58 tests, analyzer catalog of ~70 actions across 14 services |
| `identity-risk-mfa-engine` | Synthetic benchmark (2,940 logins): **89.3% attack detection** (step-up or block) at a **0.60% false step-up rate** on normal logins |

## Why these four together: money movement + identity

A payment is only safe if four independent questions all get the right
answer, and each project owns one of them:

1. **Is this login really the account holder?**
   (`identity-risk-mfa-engine`) — authentication. Risk-score the login;
   step up to TOTP when it looks wrong; issue session tokens that
   detect theft via refresh-token reuse.
2. **Is this principal allowed to perform this action on this
   resource?** (`iam-policy-engine`) — authorization. Evaluate identity
   policies intersected with permission boundaries and session
   policies, explicit deny wins, and explain the decision statement by
   statement. The analyzer also answers the offline version of the
   question: which grants should never have been made?
3. **Does this transaction look like fraud?**
   (`banking-transaction-fraud-engine`) — real-time risk decisioning on
   the money movement itself: velocity, amount anomaly, impossible
   travel, card testing, combined rules + model into an
   allow/review/block band with reason codes an analyst can act on.
4. **Is the money recorded correctly, exactly once, and auditable
   forever?** (`double-entry-ledger-core`) — the system of record.
   Balanced debits and credits, idempotency keys so retries cannot
   double-post, holds that reserve without moving, reversals instead
   of mutation, and a trial balance that must balance.

The pairing is deliberate. Fraud scoring without a correct ledger
decides well and records badly; a correct ledger without fraud scoring
records theft perfectly. Authentication without authorization lets a
verified user do anything; authorization without authentication
enforces policy for whoever shows up. Together the four cover the
request lifecycle of a banking platform end to end:

```mermaid
flowchart TD
    L["Login attempt"] --> ID["identity-risk-mfa-engine<br/>risk score 0-100 · allow / TOTP step-up / block<br/>session tokens + refresh rotation"]
    ID -->|"authenticated session"| IAM["iam-policy-engine<br/>identity ∩ boundary ∩ session policy<br/>explicit deny wins · decision trace"]
    IAM -->|"authorized action"| FR["banking-transaction-fraud-engine<br/>streaming features · 9 rules + logistic model<br/>score 0-1000 · allow / review / block"]
    FR -->|"approved transaction"| LD["double-entry-ledger-core<br/>balanced journal entry · idempotency key<br/>holds · reversals · trial balance"]
    FR -.->|"review / block"| AN["Analyst queue<br/>reason codes + audit log"]
    LD -.->|"reconciliation"| RC["verify_integrity()<br/>replay == cached balances<br/>signed balances sum to zero"]
    IAM -.->|"offline analysis"| AA["Access analyzer<br/>over-privilege · unused permissions<br/>privilege-escalation paths"]
```

Shared design themes run through all four, and they are the same themes
production banking/IAM systems are judged on:

- **Idempotency / exactly-once under retries.** The fraud engine
  dedupes by `transaction_id` so at-least-once delivery cannot
  double-count velocity; the ledger dedupes by idempotency key so a
  retried transfer cannot double-post; the TOTP verifier rejects a
  replayed code even inside its validity window; refresh-token reuse
  revokes the whole token family.
- **Explainable decisions.** Every fraud decision carries reason codes
  and a feature snapshot in an audit log; every IAM decision carries a
  per-statement trace naming which element failed; every login risk
  score decomposes into named signal contributions; every ledger
  balance can be reconstructed point-in-time from an immutable journal.
- **Never mutate history.** Ledger corrections are reversal entries;
  fraud audit entries are immutable per unique decision; IAM traces
  record expected vs. actual condition values.
- **Adversarial synthetic data, honestly labelled.** The fraud and
  identity generators deliberately include hard cases (early velocity
  bursts that look ordinary; stealthy attacks with residential proxies
  and spoofed devices) so the measured numbers are below a meaningless
  100%.

---

## 1. `banking-transaction-fraud-engine`

Real-time fraud scoring for card/bank transactions, from scratch in
pure Python — no numpy, no scikit-learn, zero runtime dependencies.
Streaming feature computation, a deterministic rule engine, and a
logistic-regression model trained by hand-written gradient descent
combine into a 0–1000 risk score with allow / review / block bands,
exactly-once event processing, watermark-based late-event handling, and
a per-decision audit log with reason codes.

### Problem

A card transaction must be approved or stopped in the moment, on
partial information, and the decision must be defensible afterwards.
The hard parts are not the classifier; they are the streaming
semantics around it:

- Features must be **causal** — a transaction's velocity, amount
  z-score, and geo features may only use that account's past, never
  itself or the future — and training must use the identical feature
  path as serving, or train/serve skew silently destroys the model.
- Delivery is at-least-once, so the same event can arrive twice;
  counting it twice corrupts velocity windows and can block a
  legitimate customer.
- Events arrive late and out of order; folding a stale event into
  current state corrupts the windows, but dropping it silently hides
  attacks replayed with old timestamps.
- Fraud is a few percent of traffic, so an unweighted model learns to
  say "legit" almost always; and a score nobody can explain cannot be
  actioned by an analyst or defended to a customer.

### Architecture

```mermaid
flowchart TD
    TXN["Transaction event (stream)"] --> DEDUP{"transaction_id<br/>seen before?"}
    DEDUP -->|"yes"| CACHED["Return cached decision<br/>duplicate=True, no state change,<br/>no new audit entry"]
    DEDUP -->|"no"| WM{"Past watermark?<br/>max_event_time - 300s"}
    WM -->|"late"| LATE["Score + audit, flag LATE_EVENT,<br/>force at least review,<br/>do NOT update account state"]
    WM -->|"on time / in-window"| FEAT["Feature extraction<br/>per-account state, event-time order"]
    LATE --> FEAT
    FEAT --> RULES["Rule engine: 9 rules<br/>reason codes + points"]
    FEAT --> MODEL["Logistic regression<br/>P(fraud), top contributions"]
    RULES --> SCORE["Score 0-1000<br/>700 * P(fraud) + min(rule points, 300)"]
    MODEL --> SCORE
    SCORE --> BAND{"Band"}
    BAND -->|"< 300"| ALLOW["allow"]
    BAND -->|"300-699"| REVIEW["review"]
    BAND -->|">= 700"| BLOCK["block"]
    ALLOW --> AUDIT["Audit log entry<br/>score, band, reason codes,<br/>feature snapshot, model factors"]
    REVIEW --> AUDIT
    BLOCK --> AUDIT
    AUDIT --> UPDATE["Fold event into account state<br/>(skipped for late events)"]
```

Module layout (`src/fraud_engine/`): `models.py` (Transaction /
Decision / AuditEntry types + validation), `geo.py` (haversine,
implied speed, impossible-travel test), `features.py` (per-account
streaming feature extraction), `rules.py` (deterministic rule engine +
reason codes), `model.py` (logistic regression from scratch, SGD),
`data.py` (seeded synthetic generator, 4 labelled fraud patterns),
`training.py` (stream → causal features → trained model), `engine.py`
(dedup, watermark, scoring, bands, audit log), `benchmark.py` (holdout
precision/recall/F1, latency, throughput), `cli.py` (`fraud-demo`).

### How it works

1. **Dedup first.** Redelivery of a `transaction_id` returns the cached
   decision flagged `duplicate=True`, with no new audit entry and no
   state change, so at-least-once upstream delivery cannot double-count
   velocity. An optional FIFO dedup capacity bounds the cache, and
   processing is thread-safe under concurrent duplicate delivery.
2. **Watermark / late check.** Watermark = `max_event_time_seen −
   allowed_lateness` (default 300 s). Out-of-order events inside the
   lateness window are inserted in event-time order, so velocity and
   geo-predecessor features are computed as of the event's own
   timestamp. Events past the watermark are still scored and audited,
   flagged `LATE_EVENT`, forced to at least review, but not folded into
   account state — stale data cannot corrupt current windows, and a
   replayed attack is not silently dropped.
3. **Causal features** are computed from per-account state *before* the
   event is folded in (velocity counts include the current event, so a
   first transaction has `velocity_1m = 1`): velocity windows
   1m/1h/24h (counts + 1h amount sum), amount z-score vs. the account's
   own running mean/std, geo-distance from the previous transaction
   and impossible-travel detection, merchant-category novelty,
   device-fingerprint change, small-amount (card-testing) and
   night-time flags.
4. **Rules + model.** Nine deterministic rules fire on hard domain
   signals and add points with stable reason codes. The model's
   probability contributes up to 700 points; rule points are capped at
   300, so neither side alone can block — a block needs model agreement
   (or overwhelming rule evidence in rules-only mode, which is
   supported). In the README's terms: an account takeover (impossible
   travel + new device + novel category + z-score) scores ~1000; a
   normal purchase scores ~0.
5. **Decision + audit.** Band from configurable thresholds
   (`<300` allow, `300–699` review, `≥700` block); reason codes from
   rules plus `MODEL_HIGH_RISK` / `MODEL_ELEVATED_RISK` / `LATE_EVENT`;
   one immutable audit entry per unique decision with score, band,
   model probability, rule points, reason codes, full feature
   snapshot, and top model factors. Exportable as JSON Lines.
6. **Training** replays the synthetic stream through the identical
   extract → update path as serving, so there is no train/serve feature
   skew and no label leakage: labels live on a separate wrapper type
   the engine never sees.

### Key algorithms

- **Streaming velocity windows** — sorted per-account event-time lists
  with `bisect`, keeping window extraction O(log n) per window;
  event-time semantics for velocity/geo/novelty.
- **Welford's online algorithm** for per-account amount mean/std
  (arrival-order; order-independent up to floating-point rounding),
  with a std floor of 20% of the account mean so a very regular account
  doesn't produce huge z-scores on ordinary purchases.
- **Haversine distance + implied speed** for impossible travel:
  >900 km/h implied speed over >100 km.
- **Logistic regression from scratch** — feature standardisation,
  balanced class weights (`n / (2·n_pos)` vs. `n / (2·n_neg)`), L2
  regularisation, decaying learning rate `lr / (1 + 0.1·epoch)`,
  seeded SGD shuffle; fully reproducible. Numerically stable sigmoid;
  top per-feature contributions `w_j · standardised(x_j)` recorded for
  explainability.
- **Rule points table** (from `rules.py`): impossible travel 250,
  velocity ≥5/min 180, amount z ≥ 6 → 180, card-testing pattern 150,
  velocity ≥10/h 150, velocity ≥30/24h 100, large amount (≥ $10,000)
  80, geo distance >2000 km 80, device change 60, merchant-category
  novelty 40, with tiered lower points for elevated-but-not-extreme
  velocity/z-score.
- **Seeded synthetic generator** — per-account home city/device/
  preferred categories/log-normal amounts, legitimate travel with
  flight-time gaps, and four labelled fraud patterns: card testing,
  account-takeover travel, velocity burst, amount anomaly.

### Measured metrics (synthetic holdout, from README)

From an actual run of `fraud-benchmark` reported in the README: train
seed 42 (7,483 events, 391 fraud / 5.2%); holdout seed 1234 (10,937
events, 405 fraud / 3.7%; different accounts, amounts, and attack
timings from training).

| Metric | Flagged = review or block | Block only |
|---|---|---|
| Precision | **0.762** | **0.942** |
| Recall | **0.988** | **0.916** |
| F1 | **0.860** | **0.929** |
| Confusion | TP=400 FP=125 FN=5 TN=10,407 | TP=371 FP=23 |

Per-pattern recall (flagged): account-takeover travel 39/39 = 1.000,
amount anomaly 21/21 = 1.000, card testing 173/173 = 1.000, velocity
burst 167/172 = 0.971 — the misses are the first charges of a burst,
which look ordinary until velocity builds.

The cost shape is intentional: most false positives land in the review
band (125 FP flagged, only 23 blocked), so the price of high recall is
analyst time, not declined customers.

**Not reported:** scoring latency and throughput. The README's latency
line still contains unfilled placeholders (`p50 __P50__ ms, p99
__P99__ ms, __THROUGHPUT__ events/sec`), so this document claims no
latency/throughput number for this project. The README does state the
design constraint honestly: pure Python caps throughput in the
thousands of events/sec per thread rather than the hundreds of
thousands a compiled implementation would reach.

Limitations (from README): synthetic patterns are stylised — real
fraud adapts, labels arrive weeks late via chargebacks; in-memory
state grows without bound unless `dedup_capacity` is set (no
persistence, sharding, or cross-process exactly-once); single currency,
UTC-based night flag, single-previous-transaction geo, linear model on
hand-built features; no feedback loop, drift monitoring, or
cost-curve threshold tuning.

### How to run

```bash
cd banking-transaction-fraud-engine
pip install -e ".[dev]"
fraud-demo        # train on synthetic data, replay a scripted attack scenario
fraud-benchmark   # full synthetic holdout: precision/recall/F1, latency, throughput
python -m pytest  # 55 tests
python examples/quickstart.py
```

Programmatic use (from README): `train_model(SyntheticConfig(seed=42,
n_accounts=160, days=12))`, then `FraudEngine(model=model).process(...)`
per `Transaction`; `engine.export_audit_jsonl("audit.jsonl")` exports
the audit log.

### Tests

**55 tests** (README; collection count verified), CI on Python
3.11/3.12, covering features, rules, model, data, engine, and
benchmark/CLI (`tests/test_features.py`, `test_rules.py`,
`test_model.py`, `test_data.py`, `test_engine.py`,
`test_geo_and_models.py`, `test_benchmark_and_cli.py`).

### Interview talking points

1. **Why rules + model, with a 700/300 split?** Rules encode
   non-negotiables (impossible travel must fire even if a model is
   uncertain) and are trivially explainable; the model catches
   combinations no single rule covers. Capping rule points at 300 of
   1000 means neither side can unilaterally block.
2. **Exactly-once on an at-least-once stream.** Dedup by
   `transaction_id` returns the cached decision with no state change
   and no second audit entry — and the watermark design scores late
   events (forced to at least review, flagged `LATE_EVENT`) without
   folding them into state, so neither attacks nor stale data are
   silently mishandled.
3. **No train/serve skew, no leakage.** Training replays the stream
   through the identical causal extract → update path; labels live on
   a wrapper type the engine never sees. Features never see the
   current event's outcome or the future.
4. **Class imbalance handling.** At ~4% fraud, unweighted logistic
   regression learns to say "legit"; balanced class weights trade
   precision for recall, the right direction for fraud — visible in
   the flagged-vs-block-only numbers (recall 0.988 flagged, and most
   false positives absorbed by the review band rather than declines).
5. **Honest failure mode.** Velocity-burst recall is 0.971, not 1.000,
   because the first charges of a burst genuinely look ordinary until
   velocity builds — a property of causal streaming features, stated
   rather than hidden.

---

## 2. `double-entry-ledger-core`

A bank-grade double-entry ledger from scratch in pure Python —
standard library only, zero runtime dependencies. Balanced journal
entries, atomic idempotent transfers, holds/authorizations, reversal
entries, balance snapshots with point-in-time reconstruction, and
reconciliation (trial balance, integrity verification, statements).

### Problem

Every fintech system sits on a ledger, and the ledger's job is to make
certain classes of bug impossible rather than merely unlikely:

- Money must never be created or destroyed by a posting: every entry's
  debits must equal its credits, atomically, or the entry is rejected
  with no balance changes.
- Clients retry. A retried transfer must return the original result,
  not move the money twice — and reusing an idempotency key with a
  *different* payload must be an error, not a silent second posting.
- A card authorization reserves money without moving it; the held funds
  must not be spendable twice, and capture may be partial.
- Mistakes happen, but history is never mutated: corrections are new
  entries that reference the original, so any past balance can be
  reconstructed and audited.
- Floating-point money is a bug by construction; amounts are integer
  minor units, and floats are rejected at the boundary rather than
  silently rounded.

### Architecture

```mermaid
flowchart TD
    API["Ledger API<br/>post_entry · transfer · authorize<br/>post_hold · void_hold · reverse_entry"] --> VAL["Validation (all before any mutation)<br/>balanced? int cents? currency match?<br/>funds incl. holds? expected_versions?"]
    VAL -->|"reject"| ERR["Typed error, no balance change<br/>idempotency key not burned"]
    VAL -->|"accept"| IDEM{"Idempotency key<br/>seen?"}
    IDEM -->|"same payload"| ORIG["Return original entry<br/>no double-post"]
    IDEM -->|"different payload"| CONF["IdempotencyConflictError"]
    IDEM -->|"new"| JOURNAL["Append immutable JournalEntry<br/>monotonic sequence from 1"]
    JOURNAL --> BAL["Update cached balances<br/>debit-positive internally;<br/>account versions increment"]
    JOURNAL --> SNAP["snapshot() at sequence"]
    SNAP --> ASOF["balance_as_of(sequence / timestamp)<br/>newest snapshot ≤ target + replay delta"]
    JOURNAL --> RECON["Reconciliation<br/>trial_balance · find_unbalanced_entries<br/>verify_integrity · account_statement"]
    HOLDS["Holds: pending → posted / voided / expired<br/>available = balance - pending holds"] --> VAL
```

Data model (from README): `ACCOUNT` (asset | liability | equity |
revenue | expense, currency, `overdraft_enabled`, optimistic-concurrency
`version`) appears in many `LINE`s; each `JOURNAL_ENTRY` (monotonic
`sequence`, timestamp, memo, `idempotency_key`, `reversal_of`) contains
balanced `LINE`s (debit/credit, positive int `amount_cents`); a `HOLD`
reserves on an account and captures into at most one entry; a
`SNAPSHOT` captures balances at a sequence. Internally balances are
stored debit-positive (debits − credits), so the sum of signed
balances over all accounts is always exactly zero — that single
invariant is what makes the trial balance balance.

Module layout (`src/double_entry_ledger/`): `models.py` (account /
entry / hold / snapshot types, errors, validation), `ledger.py`
(accounts, posting, transfers, holds, reversals, snapshots),
`reconciliation.py` (trial balance, integrity check, statements),
`benchmark.py` (synthetic transfer-throughput + journal-replay
benchmark), `cli.py` (`ledger-demo`).

### How it works

1. **Accounts** — five types, each with its normal balance side (debit
   for asset/expense, credit for liability/equity/revenue); reported
   balances are normal-side positive.
2. **Balanced journal entries** — multi-line entries are rejected
   unless sum(debits) == sum(credits); posting is atomic (all
   validation before any balance changes); entries are immutable
   frozen dataclasses. Mixed-currency entries are rejected — FX belongs
   in explicit conversion entries, not implicit in a posting.
3. **Atomic transfers with idempotency keys** — replaying a key returns
   the original entry with no double-post; reusing a key with a
   different payload raises `IdempotencyConflictError`; a failed post
   does not burn the key. Transfers require matching normal sides
   (customer → customer, cash → expense): decreasing one reported
   balance while increasing another only balances when both accounts
   share a normal side. Cross-type movements (a cash deposit increases
   both cash and the customer liability) are journal entries, and
   `transfer()` rejects them with a pointer to `post_entry` instead of
   guessing.
4. **Optimistic concurrency** — every account carries a `version` that
   increments per touching entry; `expected_versions=` on
   post/transfer (and `expected_version=` on hold capture/void) rejects
   stale writers.
5. **No negative balances** unless `overdraft_enabled` — and available
   balance (balance minus pending holds) is protected too, so held
   funds cannot be spent twice.
6. **Holds / authorizations** — `authorize` reserves available balance;
   `post_hold` captures fully or partially (remainder released, card
   style); `void_hold` releases; TTL expiry via `expire_holds()` sweep
   or lazily on capture/void. Double-capture and capture-after-void are
   rejected. An injectable `clock` callable makes expiry and as-of
   queries deterministic in tests.
7. **Reversal entries** — corrections mirror the original entry and
   reference it (`reversal_of`); an entry can be reversed at most once,
   and a reversal cannot itself be reversed.
8. **Snapshots + point-in-time balances** — `snapshot()` captures
   balances at a journal sequence; `balance_as_of(sequence=…)` /
   `balance_as_of(timestamp=…)` reconstructs from the newest snapshot
   at or before the target, then replays the delta.
9. **Reconciliation** — `trial_balance()` (debit vs. credit balances
   grouped by account type), `find_unbalanced_entries()` over any
   journal, `verify_integrity()` (every entry balanced + cached
   balances == from-scratch replay + signed balances sum to zero), and
   `account_statement()` with running balance over a sequence window.

### Key algorithms / invariants

Enforced on every mutation and asserted by seeded property tests after
every operation in random sequences of transfers, holds, captures,
voids, reversals, expiries, and idempotent replays:

1. Every journal entry balances: sum(debits) == sum(credits), or it is
   rejected atomically with no balance changes.
2. Sum of debit-positive signed balances over all accounts == 0.
3. Trial-balance debit total == credit total; equivalently
   Assets = Liabilities + Equity + Revenue − Expenses.
4. Non-overdraft accounts never have a negative reported or available
   balance.
5. An idempotency key posts at most once; replays return the original.
6. History is immutable; corrections are reversal entries, each entry
   reversed at most once.
7. Cached balances always equal a from-scratch journal replay
   (`verify_integrity()`), and point-in-time reconstruction matches the
   journal at every sequence.

The core mechanisms are validate-before-mutate atomic posting, integer
minor units with boundary rejection of floats/bools/non-positive
amounts, debit-positive internal balances making the zero-sum invariant
structural, and snapshot-plus-delta-replay for point-in-time queries
instead of replaying from genesis.

### Measured metrics (synthetic, in-memory, from README)

Benchmark on a shared 1.5-CPU VM (Python 3.12), synthetic data, single
process; median of 3 runs. Transfer throughput varied 3,100–7,100/sec
across runs under CPU contention, so these are order-of-magnitude, not
a production claim:

| Metric | Measured |
|---|---|
| Transfers (20,000 idempotent transfers across 200 customer accounts) | **4,084 transfers/sec** (20,000 in 4.897s) |
| Journal replay (rebuild all balances from scratch) | **50,000 entries in 0.398s** (125,732 entries/sec) |
| Integrity check after benchmark | OK (trial balance balances, replay == cached balances) |
| Test suite | **60 tests, all passing** (incl. seeded property tests) |

Limitations (from README): in-memory, single-process — no persistence,
WAL, or crash recovery; a lock serializes threads within the process
only. No interest/fees engine or FX (fees are ordinary entries;
scheduling and rate logic live outside the core). Hold capture is
one-shot (partial capture releases the remainder). Throughput is
pure-Python; the point is correctness semantics, not beating a
database.

### How to run

```bash
cd double-entry-ledger-core
pip install -e ".[dev]"
ledger-demo    # demo (transfers, holds, reversal, snapshot, trial balance, statement) + benchmark
ledger-demo --transfers 20000 --replay-entries 50000
python -m pytest
python examples/quickstart.py
```

Programmatic use (from README): create accounts with `AccountType`,
capitalize via `post_entry([debit("cash", …), credit("equity", …)])`
(amounts in integer cents), `transfer(..., idempotency_key=...)`,
`authorize` / `post_hold` for holds, and `trial_balance(ledger).render()`
for reconciliation output.

### Tests

**60 tests, all passing** (README; collection count verified),
including seeded property tests (`tests/test_properties.py`) plus
accounts/entries, transfers/idempotency, holds, reversals/snapshots,
and reconciliation suites.

### Interview talking points

1. **Why debit-positive internal balances?** Storing balances as
   debits − credits makes "signed balances sum to zero" a structural
   invariant, and the trial balance balancing becomes a consequence,
   not a hope. Reported balances flip sign by normal side at the API
   boundary.
2. **Idempotency semantics done completely.** Same key + same payload
   returns the original entry; same key + different payload is a
   conflict error; a failed post does not burn the key, so a corrected
   retry can still succeed. Each case is a distinct test.
3. **Available balance, not just balance.** Funds checks use balance
   minus pending holds, so an authorization genuinely reserves money;
   partial capture releases the full reservation while posting only the
   captured amount.
4. **Immutability + reversals + point-in-time.** Frozen entries,
   reversal entries referencing the original (at most once, reversals
   not reversible), and snapshot-plus-delta reconstruction give a
   complete audit trail and as-of balances at any sequence.
5. **Property tests as the spec.** Seeded random operation sequences
   assert every invariant after every operation — the strongest
   practical evidence that the invariants hold under interleavings no
   hand-written test list would enumerate. And transfers deliberately
   reject cross-normal-side movements rather than guessing debit/credit
   direction.

---

## 3. `iam-policy-engine`

An AWS-IAM-style policy evaluation engine from scratch in pure Python —
standard library only, zero runtime dependencies. Wildcard matching,
explicit-deny-wins evaluation, condition operators, permission
boundaries and session policies as intersecting layers, role-assumption
chains through trust policies, and access analysis (over-privilege,
unused permissions, privilege-escalation paths). Every decision comes
with a full trace of which statement allowed or denied it, and why. All
data in the demo, tests, and benchmark is synthetic.

### Problem

Cloud authorization looks simple — "is there an Allow for this
action?" — and is not. The real decision procedure has to answer:

- An explicit `Deny` anywhere must win over every `Allow`, and the
  absence of an allow is itself a deny (implicit deny). Confusing the
  two is how over-permissive policies ship.
- Permissions are an **intersection of layers**: identity policies,
  a permission boundary, and a session policy. A boundary or session
  policy can only narrow, never grant — and when access is denied,
  "the boundary capped it" vs. "nobody granted it" is the single most
  useful debugging fact.
- Conditions carry the real guardrails (source IP CIDR, principal tag,
  MFA present, external ID, time windows), including set semantics for
  multi-valued keys and `...IfExists` behaviour.
- Roles are assumed through trust policies, chained sessions have
  their own caps (AWS's one-hour role-chaining limit), and the
  dangerous grants are often combinations — `iam:PassRole` plus any
  compute-create action is a path to admin that no single statement
  reveals.

### Architecture

```mermaid
flowchart TD
    R["Request: principal, action, resource, context"] --> I["Identity layer<br/>evaluate each statement:<br/>action ∧ resource ∧ principal ∧ condition"]
    I --> B["Permission boundary layer"]
    B --> S["Session policy layer"]
    I -.-> D{"Any explicit Deny<br/>in any layer?"}
    B -.-> D
    S -.-> D
    D -->|"yes"| ED["ExplicitDeny"]
    D -->|"no"| A{"Allow in<br/>every layer?"}
    A -->|"yes"| AL["Allow"]
    A -->|"no"| ID["ImplicitDeny<br/>naming the blocking layer"]
    AL --> TR["Decision trace<br/>per statement: matched? which element<br/>failed? per-condition PASS/FAIL,<br/>expected vs actual"]
    ED --> TR
    ID --> TR
    TRUST["Trust policy evaluated as<br/>sts:AssumeRole request<br/>(ExternalId, MFA conditions)"] --> SESS["Session: expiry, 1-hour<br/>chaining cap, session policy"]
    SESS --> S
    POL["Policy documents"] --> AN["Access analyzer<br/>over-privilege findings · unused<br/>permissions vs access log · BFS<br/>privilege-escalation search"]
```

Module layout (`src/iam_policy_engine/`): `matching.py` (wildcard +
principal matching), `conditions.py` (condition operators and set
semantics), `policy.py` (policy document parsing/validation),
`engine.py` (layered evaluation + decision trace), `roles.py`
(principals, roles, trust, chained sessions), `analyzer.py`
(over-privilege, unused permissions, escalation search),
`benchmark.py` (synthetic throughput benchmark), `cli.py` (`iam-demo`).

### How it works

1. **Policy documents** — `Effect` / `Action` / `NotAction` /
   `Resource` / `NotResource` / `Principal` / `NotPrincipal` /
   `Condition`, parsed and validated from dicts or JSON with precise
   error messages (exclusive elements, unknown operators, bad
   effects).
2. **Wildcard matching** — `*` and `?` exactly as in IAM; actions match
   case-insensitively, resource ARNs case-sensitively; account-root
   principal delegation (`arn:aws:iam::<account>:root`) is honoured in
   trust policies. Matching is a cached compiled regex.
3. **Explicit-deny-wins evaluation** within each layer: a statement
   matches when its action, resource, principal, and condition
   elements all match; the layer is `ExplicitDeny` if any matching
   statement is a `Deny`, `Allow` if any matching statement is an
   `Allow`, else `ImplicitDeny`.
4. **Layered intersection** — effective permissions are
   `identity ∩ permission boundary ∩ session policy`, evaluated as
   separate layers (not merged) precisely so the trace can distinguish
   which layer blocked. An explicit deny in any layer wins; an
   implicit deny names the blocking layer.
5. **Condition operators** — `StringEquals` / `StringNotEquals` /
   `StringLike` / `StringNotLike`; `NumericEquals` / `LessThan` /
   `LessThanEquals` / `GreaterThan` / `GreaterThanEquals` (and
   `NotEquals`); `DateEquals` / `LessThan` / `GreaterThan` (ISO-8601
   or epoch); `IpAddress` / `NotIpAddress` with real CIDR matching via
   the `ipaddress` module; `Bool`; `Null` (presence checks); the set
   operators `ForAnyValue:` / `ForAllValues:`; and the `...IfExists`
   suffix. Context keys are case-insensitive; multi-valued keys follow
   AWS set semantics.
6. **Role assumption chains** — trust policies evaluated as
   `sts:AssumeRole` requests (so `sts:ExternalId` and
   `aws:MultiFactorAuthPresent` conditions work), sessions that can
   assume further roles when trusted by role ARN, the AWS one-hour
   role-chaining cap, session expiry, and caller-supplied session
   policies.
7. **Decision trace** — a first-class return value, not a debug log:
   for every statement, matched or not, which element (action /
   resource / principal / condition) failed, and per-condition
   PASS/FAIL detail with expected vs. actual values. A denial is
   explainable without re-running anything.
8. **Access analyzer** (offline):
   - *Over-privilege findings*: admin-like `Allow * on *`, wildcard
     actions, `NotAction` allows, service wildcards (`iam:*`),
     sensitive actions on `resource *` or with no condition guardrail.
   - *Unused permissions*: granted action patterns (and concrete
     catalog actions) never observed in a synthetic access log,
     respecting resource scope.
   - *Privilege-escalation path search*: granted actions are expanded
     against a built-in catalog (~70 well-known actions across 14
     services; evaluation itself never consults the catalog — any
     action string evaluates), then a breadth-first search over a
     capability graph finds paths to `ADMIN`: direct policy-write
     paths (`iam:CreatePolicyVersion`, `iam:AttachRolePolicy`, …),
     credential theft (`iam:CreateAccessKey`), and multi-step combos
     such as `iam:PassRole` + `ec2:RunInstances` /
     `lambda:CreateFunction` → privileged code execution. Explicit
     denies break paths; resource-scoped grants downgrade severity.

### Key algorithms

- **Layered explicit-deny-wins evaluation** — per-layer
  ExplicitDeny/Allow/ImplicitDeny, combined by intersection; the
  blocking layer is reported for implicit denies.
- **Wildcard → cached regex** compilation with IAM's case rules
  (actions case-insensitive, ARNs case-sensitive).
- **Condition evaluation with AWS set semantics** — `ForAnyValue:` /
  `ForAllValues:` over multi-valued context keys, `...IfExists`
  suffix parsing, CIDR containment via `ipaddress`, ISO-8601/epoch
  date coercion.
- **Capability-graph BFS for escalation** — actions grant capabilities
  (`CAN_PASS_ROLE`, `CAN_RUN_CODE`, `OTHER_USER_CREDENTIALS`, …);
  transitions combine capabilities (e.g. `CAN_PASS_ROLE` +
  `CAN_RUN_CODE` → `PRIVILEGED_CODE_EXEC` → `ADMIN`); BFS over
  capability sets finds multi-step paths and reports each distinct
  route (EC2 vs. Lambda vs. ECS vs. Glue vs. CloudFormation), rather
  than enumerating action pairs.

### Measured metrics (from README)

**No measured benchmark number is stated in the README.** Its
"Measured numbers (synthetic benchmark)" section contains an unfilled
placeholder (`<!-- BENCHMARK_NUMBERS -->`), and the quickstart-output
block is likewise an unfilled placeholder
(`<!-- QUICKSTART_OUTPUT -->`). This document therefore claims no
throughput or latency figure for this project; the reproducible
commands below (`iam-demo --benchmark`) exist, but no resulting number
is recorded in the README to quote.

What the README does state as facts of the implementation: **58
tests**, CI on Python 3.11/3.12, and an analyzer action catalog of
~70 well-known actions across 14 services used to expand wildcards for
analysis.

Limitations (from README) — a faithful model of IAM's core evaluation
logic, not a full AWS IAM clone: no SCPs, resource-based policies,
ACLs, or VPC endpoint policies (the layer mechanism would extend to
them); no policy variables (`${aws:username}`) or directory-populated
principal tags — the caller supplies the context dict; condition
operators cover the common families, not the exhaustive AWS set; the
analyzer's catalog is a representative subset, so wildcard expansion
and unused-permission results are relative to that catalog; escalation
paths assume a passed/existing role is privileged (the standard
research assumption) and ignore conditions on the granting statements;
trust evaluation models the trust policy as the authority for
assumption (same-account semantics) without additionally requiring an
identity-policy `sts:AssumeRole` allow.

### How to run

```bash
cd iam-policy-engine
pip install -e ".[dev]"
iam-demo              # end-to-end walkthrough (synthetic)
iam-demo --benchmark  # + synthetic throughput numbers
python -m iam_policy_engine.benchmark
python -m pytest
python examples/quickstart.py
```

Programmatic use (from README): build a `PolicyDocument.from_dict(...)`,
call `evaluate([identity], Request(action=..., resource=...,
principal=..., context={...}))`, and print `decision.explain()` for the
trace. Role assumption via `assume_role(alice, role,
session_name=..., session_policy=..., mfa_present=True)`, then
`session.authorize(...)`; offline analysis via
`analyze(identity, access_log=[...])` and `report.summary()`.

### Tests

**58 tests** (README; collection count verified), CI on Python
3.11/3.12, covering evaluation, conditions, roles, analyzer, and
benchmark/CLI — including the deny-overrides, boundary-intersection,
and condition edge-case matrix.

### Interview talking points

1. **Layers, not merged policies.** Identity, boundary, and session
   policies are evaluated separately and intersected, because "the
   boundary capped it" vs. "nobody granted it" is the most useful
   debugging fact in IAM — and an implicit deny that names its
   blocking layer is what makes the trace actionable.
2. **Explicit deny vs. implicit deny.** Any matching `Deny` in any
   layer denies outright; otherwise every layer must allow. The trace
   reports per statement which element failed and per condition the
   expected vs. actual values, so a denial never requires re-running
   with debug flags.
3. **Escalation search over capabilities, not action pairs.** Actions
   grant capabilities; transitions combine them; BFS over capability
   sets finds the multi-step `iam:PassRole` + compute-create →
   privileged-code-execution → admin paths and reports each distinct
   route, with explicit denies breaking paths and resource scoping
   downgrading severity.
4. **Trust as evaluation.** Role assumption is modelled by evaluating
   the trust policy as an `sts:AssumeRole` request, so `ExternalId`
   and MFA conditions work through the same engine — plus chained
   sessions with the one-hour cap and expiry.
5. **Honest scope.** No SCPs/resource policies/policy variables, a
   representative ~70-action catalog for analysis (evaluation never
   consults it), and stated assumptions for escalation paths — the
   README names exactly what is not modelled instead of implying a
   full IAM clone. (And its benchmark section is still a placeholder,
   so no throughput number is claimed.)

---

## 4. `identity-risk-mfa-engine`

Adaptive authentication from scratch in pure Python (standard library
only, zero runtime dependencies): explainable login risk scoring, TOTP
step-up MFA implemented directly from RFC 4226 / RFC 6238 with replay
protection, and opaque session tokens with refresh rotation and reuse
detection.

### Problem

Static MFA on every login is secure and hated; password-only login is
smooth and breach-prone. Adaptive authentication threads the needle:
score each login's risk from context signals, let normal logins
through frictionlessly, force suspicious ones to prove possession of a
second factor, and block obvious attacks before they ever reach the
MFA prompt. The failure modes to design against:

- A risk score nobody can decompose cannot be tuned or defended; each
  signal must contribute named, inspectable points.
- A TOTP code is valid for a window (±1 time step for clock skew) —
  without replay protection, a phished or shoulder-surfed code can be
  reused inside that window.
- Session tokens leak. Storing them server-side in plaintext turns a
  store leak into live sessions; refresh tokens that never rotate turn
  one theft into permanent access. Reuse of a rotated refresh token is
  positive evidence of copying and must revoke the whole family.
- The trusted profile (known devices, hours, last location) must only
  learn from fully authenticated logins, or an attacker who is stepped
  up or blocked can train the profile to look normal.

### Architecture

```mermaid
flowchart TD
    A["Login attempt"] --> B["RiskEngine.evaluate<br/>6 signals, named points"]
    B --> C{"Score 0-100"}
    C -->|"< 30"| D["Allow"]
    C -->|"30-69"| E["Step-up: TOTP verify<br/>RFC 6238, ±1 step,<br/>replay-protected, constant-time"]
    C -->|">= 70"| F["Block"]
    E -->|"valid, not replayed"| D
    E -->|"invalid / replayed"| F
    D --> G["confirm_login<br/>update trusted profile<br/>(only after full auth)"]
    G --> H["Issue access + refresh tokens<br/>256-bit opaque, SHA-256 hashes<br/>stored server-side only"]
    H --> I["Refresh rotates token"]
    I -->|"old token replayed"| J["Revoke whole token family<br/>incl. legitimate successor"]
    I -->|"normal rotation"| H
```

Module layout (`src/identity_risk_mfa/`): `signals.py` (geo, login
event/profile types, the six signal functions), `risk.py`
(`RiskEngine`, decision bands, `explain()`), `totp.py` (HOTP/TOTP,
secrets, provisioning URIs, `TOTPVerifier`), `sessions.py`
(`SessionManager`, token families, reuse detection), `synthetic.py`
(labelled login generator), `benchmark.py`, `cli.py` (`identity-demo`).

### How it works

1. **Six login risk signals**, each returning points + a human-readable
   reason:

   | Signal | Max points | How it works |
   |---|---:|---|
   | Impossible travel | 35 | Haversine distance since last confirmed login ÷ elapsed time; points ramp in above 900 km/h implied speed |
   | Credential stuffing | 25 | Distinct accounts seen from one IP inside a 10-minute window |
   | IP reputation | 20 | Synthetic CIDR reputation table (longest-prefix match), badness 0–1 |
   | New device | 15 | Device fingerprint not in the user's enrolled set |
   | Failed-attempt velocity | 15 | Failed logins for the account inside a 10-minute window |
   | Time-of-day anomaly | 10 | Login hour vs. the user's historical hour histogram |

2. **Explainable score → decision bands**: `< 30` allow, `30–69`
   step-up MFA, `≥ 70` block (thresholds configurable).
   `assessment.explain()` prints every signal's contribution — e.g.
   the README's worked example (London one hour after New York, unknown
   device, bad-reputation IP) scores 69.0/100 → step-up, decomposed as
   impossible travel 35.0/35, IP reputation 19.0/20, new device
   15.0/15, …
3. **TOTP from scratch** (RFC 4226 HOTP + RFC 6238 TOTP): HMAC-SHA1
   (SHA-256/512 also supported), base32 secrets from `secrets`
   (≥128-bit, 160-bit default), `otpauth://` provisioning URIs, ±1
   time-step verification window, **replay protection**, and
   constant-time comparison via `hmac.compare_digest`. Verified
   against the published RFC 4226 Appendix D and RFC 6238 Appendix B
   test vectors.
4. **Session management**: 256-bit opaque tokens from `secrets`, only
   SHA-256 hashes stored server-side, access/refresh TTLs,
   **refresh-token rotation with reuse detection**, per-token /
   per-family / per-user revocation.
5. **Profile training discipline**: trusted profile state (devices,
   hours, last location) updates only via `confirm_login()` after full
   authentication; attempt history for velocity/stuffing signals is
   recorded for every evaluated event.

### Key algorithms

- **Impossible travel**: haversine distance between last confirmed
  login location and current location, divided by elapsed time;
  points ramp in above 900 km/h implied speed (max 35).
- **Longest-prefix CIDR match** over the synthetic IP-reputation table,
  scaled by badness 0–1 (max 20).
- **Sliding 10-minute windows** for failed-attempt velocity (per
  account) and credential stuffing (distinct accounts per IP).
- **HOTP/TOTP**: HMAC over the 8-byte big-endian counter (time step
  for TOTP), dynamic truncation, mod 10^digits; verification checks
  all candidate codes in the ±1-step window with
  `hmac.compare_digest` and no early exit, so timing reveals neither
  the code nor which step matched. The verifier records the matched
  counter for every accepted code and rejects it thereafter; counters
  older than the window are pruned so the replay set stays bounded.
- **Refresh-token family revocation**: each refresh rotates the token
  and marks the predecessor rotated; presenting a rotated token again
  revokes the entire family descended from that login, including the
  legitimately rotated successor, forcing a fresh login.
- **Synthetic generator**: normal users with home cities, devices, and
  hour patterns, plus labelled account-takeover, credential-stuffing,
  and brute-force scenarios — deliberately including stealthy attacks
  (residential proxies, spoofed device fingerprints, plausible travel
  timing, roughly 5–15% of each attack scenario) and noisy normal
  logins (new phone, legitimate travel, odd hours).

### Measured metrics (synthetic, from README)

From the built-in synthetic benchmark (`identity-demo`, seed 42):
2,940 labelled logins — 2,000 normal, 940 attack (300 account-takeover,
400 credential-stuffing, 240 brute-force) across 60 synthetic users.
"Detected" means the decision was step-up MFA or block.

| Metric | Result |
|---|---|
| Attack detection rate (step-up or block) | **89.3%** (839 / 940) |
| Attack block rate | 32.1% (302 / 940) |
| False step-up rate on normal logins | **0.60%** (12 / 2,000) |
| Account-takeover detection | 86.3% (259 / 300) |
| Credential-stuffing detection | 85.0% (340 / 400) |
| Brute-force detection | 100% (240 / 240) |
| Risk evaluations / second | ~11,000–15,000 in unloaded runs on the dev machine (observed range ~2,000–27,000 depending on machine load) |

These numbers describe the synthetic scenario mix, not production
traffic. Detection is ~89% rather than a meaningless 100% precisely
because the generator includes stealthy attacks that mostly evade
detection and noisy normal logins that occasionally stack into a false
step-up — the tradeoff surface (detection vs. false step-ups) is the
point of the measurement.

Limitations (from README): all data synthetic (invented CIDR
reputation ranges, city-level coordinates supplied by the caller — no
GeoIP, opaque device-fingerprint strings); in-memory single-process
state (production would need a shared store with atomic
compare-and-set for rotation/replay checks); risk weights and
thresholds are hand-tuned constants, not learned from labelled
production data; TOTP only — no WebAuthn/passkeys, push approval, or
recovery-code flow; clock skew beyond ±1 step (30 s) fails
verification by design.

### How to run

```bash
cd identity-risk-mfa-engine
pip install -e ".[dev]"
identity-demo          # end-to-end demo + synthetic benchmark
python -m pytest       # 54 tests
python examples/quickstart.py   # full score -> step-up -> session path
```

Programmatic use (from README): register a `UserProfile` with
`RiskEngine`, `engine.evaluate(event).explain()` for the decomposed
score, `TOTPVerifier(generate_secret())` with `code_at(now)` /
`verify(code, now)` (first use OK, replay rejected).

### Tests

**54 tests** (README; collection count verified), including all RFC
4226 Appendix D and RFC 6238 Appendix B test vectors; CI on Python
3.11 / 3.12. Suites cover risk scoring, sessions, TOTP, and the
synthetic benchmark.

### Interview talking points

1. **Explainable additive scoring.** Six signals with named max points
   and human-readable reasons; `explain()` decomposes any decision.
   Bands (<30 / 30–69 / ≥70) make the friction tradeoff explicit:
   step-up is the middle outcome that converts suspicion into proof
   instead of a hard block.
2. **TOTP correctness + replay protection.** Implemented from RFC
   4226/6238 and verified against the published test vectors; the
   verifier records accepted counters, compares all window candidates
   in constant time with no early exit, and prunes old counters so
   the replay set stays bounded.
3. **Refresh-token reuse = theft evidence.** Rotation with family
   revocation (including the legitimate successor) and SHA-256-only
   token storage, so a store leak yields nothing usable and a copied
   refresh token burns the whole session family on first reuse.
4. **Anti-poisoning profile updates.** Trusted state learns only via
   `confirm_login()` after full authentication, so stepped-up/blocked
   attackers cannot train the profile to look normal — while attempt
   history still records every event for velocity/stuffing signals.
5. **Honest detection numbers.** 89.3% detection at 0.60% false
   step-ups on a generator that deliberately includes stealthy attacks
   (5–15% per scenario) and noisy normals — reporting the tradeoff
   surface instead of tuning the synthetic data until it shows 100%.

---

## Cross-cutting summary

| | Fraud engine | Ledger core | IAM policy engine | Identity risk + MFA |
|---|---|---|---|---|
| Question it answers | Is this transaction fraud? | Is the money recorded correctly, exactly once? | Is this principal allowed this action? | Is this login really the user? |
| Core decision | allow / review / block (0–1000) | post / reject atomically | Allow / ExplicitDeny / ImplicitDeny | allow / step-up MFA / block (0–100) |
| Explainability | Reason codes + feature snapshot + top model factors, audit log | Immutable journal, reversal trail, point-in-time balances, trial balance | Per-statement trace, per-condition expected vs. actual | Per-signal points + reasons via `explain()` |
| Exactly-once mechanism | `transaction_id` dedup, cached decision | Idempotency keys, conflict detection | n/a (pure evaluation); explicit denies break escalation paths | TOTP counter replay set; refresh-token family revocation |
| Headline synthetic metric | Recall 0.988 flagged, precision 0.942 block-only (10,937-event holdout) | 4,084 transfers/sec; 50,000-entry replay in 0.398s; integrity OK | None recorded in README (placeholder) | 89.3% attack detection, 0.60% false step-ups (2,940 logins) |
| Tests | 55 | 60 | 58 | 54 |

**227 tests total** across the four projects, all pure Python with zero
runtime dependencies, all data synthetic. Known documentation gaps,
stated rather than papered over: the fraud engine's README latency/
throughput placeholders and the IAM engine's README benchmark and
quickstart-output placeholders are unfilled, so no such numbers are
claimed here.
