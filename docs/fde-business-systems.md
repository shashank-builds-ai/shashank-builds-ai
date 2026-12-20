# FDE Business Systems — Shashank Narayandas

Six original Python systems built the way a Forward Deployed Engineer works
with a customer: start from the business problem, price the decision, keep a
human in the loop where money or trust is at stake, and prove it with tests
and labelled synthetic evaluation. **426 tests** across the six repos.
Zero runtime dependencies (Python ≥ 3.11 stdlib only), no API keys.

> **Synthetic data only.** Every customer, ticket, invoice, shipment, account,
> job, and migration extract in these repos is generated. Metrics below
> describe behaviour on those generators — with deliberately injected noise —
> not production performance.

Live demos: https://shashank-builds-ai.github.io/interactive-projects-website/#fde-business

---

## 1. Support Ticket Triage Copilot (`support-ticket-triage-copilot`) — 68 tests

**Business problem:** enterprise support queues drown in misrouted tickets,
duplicate incidents, and SLA breaches nobody saw coming.

- Weighted-lexicon category classification (8 categories) + S1–S4 severity
  with signal-family deduplication and evidence-based confidence.
- SLA breach-risk scoring (logistic on elapsed window, queue load, reopens,
  tier) with named factors.
- Near-duplicate detection (Jaccard + containment token similarity).
- Queue/owner routing by skill, seniority for S1/S2, least load, overflow.
- Next-best-action planning behind a **human-approval gate** (money,
  credentials, security, S1/S2, low confidence) that always states why.
- Audit trail + idempotent resubmission.

**Measured (seed 42, n=400 synthetic):** category accuracy 0.943, severity
accuracy 0.908, duplicate precision/recall 0.881/0.894, SLA-risk AUC 0.775,
precision@25 0.72 (base breach rate 0.452).

```bash
support-triage demo
support-triage evaluate
```

**Interview talking point:** the approval gate is the product. Automation
routes and drafts; a human approves anything touching money, credentials, or
security — and the system must say which rule fired.

## 2. Revenue Leakage Detection Engine (`revenue-leakage-detection-engine`) — 49 tests

**Business problem:** SaaS companies earn revenue they never invoice —
unbilled overage, stale price cards, discounts beyond contract.

- Expected-charge engine: prorated base/seats, included allowances,
  cumulative usage tiers, discount capped at contractual max, `Decimal`
  money throughout.
- Six leakage categories — unbilled usage, underpriced, stale price, missing
  invoice, duplicate invoice (credit owed), discount overrun — each with
  recoverable amount, confidence, and line-level evidence.
- Algebraic decomposition of quantity vs price shortfalls so categories
  never double-count.
- Prioritised recovery queue (amount × confidence × age decay).

**Measured (seed 42, n=300 accounts, 178 with injected leakage):** precision
0.886, recall 1.000, dollar capture 0.9998 ($71,243 of $71,256),
false-positive dollars $745. Unbilled-usage precision 0.695 is the honest
number — synthetic metering noise is the false-positive source.

```bash
revenue-leakage demo
revenue-leakage evaluate
```

**Interview talking point:** decomposition before detection. If quantity and
price shortfalls aren't separated algebraically, the same dollar gets
"recovered" twice and Finance stops trusting the queue.

## 3. Supply Chain Delay Risk Engine (`supply-chain-delay-risk-engine`) — 88 tests

**Business problem:** expedite everything and freight eats the margin;
expedite nothing and stockouts eat the quarter.

- Transparent logistic delay scoring (supplier/carrier/lane/weather/port/
  customs + interaction) with ranked log-odds drivers, expected delay, ETA.
- Inventory days-of-cover + stockout risk (normal loss function, expected
  shortage, expected $ loss).
- Expedite/monitor/accept priced as avoided expected loss vs expedite cost;
  budget-constrained greedy-knapsack plan — positive net benefit only,
  budget deliberately left unspent.
- Supplier scorecards (OTD, mean/p90 delay, defects, A–F grade) and what-if
  scenarios vs base.

**Measured (n=5,000 synthetic, hidden true model ≠ scorer):** delay AUC
0.727, precision@riskiest-decile 0.680 (vs 0.342 base), stockout capture in
top decile 27.7% (vs 10% random), realised net **+$7.6M** vs expedite-all
**−$33.6M** vs none $0.

```bash
supply-chain-risk demo
supply-chain-risk evaluate
```

**Interview talking point:** AUC 0.727 is intentionally modest — the
generator hides latent supplier quality the scorer cannot see. The win is
decision pricing, not pretending the forecast is perfect.

## 4. Customer Churn Save Playbook Engine (`customer-churn-save-playbook-engine`) — 79 tests

**Business problem:** CSM teams have finite hours and a finite discount
budget; saving the loudest account is not saving the most ARR.

- 0–100 health score (usage, adoption, support, billing, relationship,
  integration) with plain-language top risk drivers.
- From-scratch logistic churn probability with ranked drivers and
  calibration buckets.
- 7-play catalog (training, exec review, integration fix, support
  escalation, sponsor re-engagement, success-plan workshop, guardrailed
  discount) with CSM hours / discount / efficacy.
- **Guardrails in code:** no discount without a value plan, 15% cap, no
  discount while seriously delinquent, signal-gated eligibility with
  human-readable blocking reasons.
- Selection maximises expected retained ARR under CSM-capacity + discount
  budget, one play per account.

**Measured (n=3,000 synthetic, 26.3% churn):** AUC 0.830,
precision@decile 0.823 (vs 0.263 base), Brier 0.134, calibration predicted ≈
observed by quintile; expected retained ARR $9.7M, simulated realised net
+$9.1M vs highest-ARR-first +$8.0M vs random +$3.1M.

```bash
churn-save demo
churn-save evaluate
```

**Interview talking point:** guardrails are encoded, not documented. A
discount play that violates policy is not "discouraged" — it is ineligible,
with the blocking reason returned to the CSM.

## 5. Field Service Dispatch Optimizer (`field-service-dispatch-optimizer`) — 60 tests

**Business problem:** dispatch is a constraint problem wearing a calendar —
skills, certifications, van parts, shifts, and SLA windows all bind at once.

- Static feasibility (skill/cert/parts/time window) + cumulative parts and
  route simulation pricing travel, wait, priority-weighted lateness,
  overtime.
- Greedy cheapest-insertion construction + relocate/swap/2-opt local search.
- Nearest-technician baseline, unassigned-job diagnosis with named reasons,
  what-if analysis for adding a technician.

**Measured (20 synthetic days, 36 jobs / 6 techs):** SLA hit rate **74.6% vs
57.6% baseline (+16.9 pts)**, late minutes 154 vs 952/day, overtime 52 vs
183, objective −63.8%. Assigned rate is honestly slightly lower (87.4% vs
88.2%) — the optimizer refuses to cram low-priority jobs in at the cost of
promised windows; the trade-off is tunable and documented.

```bash
field-dispatch demo
field-dispatch evaluate
```

**Interview talking point:** feasibility before optimality. An "optimal"
route that sends a tech without the part or certification is just a faster
way to miss the SLA.

## 6. Enterprise Data Migration Validator (`enterprise-data-migration-validator`) — 82 tests

**Business problem:** every FDE onboarding hits the same wall — the customer's
extract is messy, duplicates hide in plain sight, and cutover day finds out.

- Source→target schema mapping with type coercion (currency/thousands
  separators, Y/N bools, multi-format dates, email/phone normalisation).
- Row validation: required, type, range, enum, format, referential
  integrity, duplicate primary keys, unknown fields.
- Duplicate/entity resolution (blocking + Levenshtein/Jaccard similarity +
  union-find clusters; name-only matches face a higher bar).
- Cutover readiness score with **blocking vs warning** severities, ordered
  repair plan, and rollback plan. `--fail-if-not-ready` exits 1 for CI.

**Measured (10 datasets × 200 rows, 343 injected defects):** precision 1.000,
recall 0.974, F1 0.987; duplicate-entity recall 0.786 (the hard typo-name /
new-email cases — the real heuristic number, vs deterministic rule checks at
1.0); readiness-gate accuracy 1.000 over 20 labelled scenarios.

```bash
migration-validator demo
migration-validator evaluate
```

**Interview talking point:** blocking vs warning is the whole design. A
validator that treats a formatting quirk like a broken foreign key gets
ignored by Friday; one that gates cutover on real blockers gets trusted.

---

## How to run any of them

```bash
git clone https://github.com/shashank-builds-ai/<repo>.git
cd <repo> && pip install -e ".[dev]"
pytest
<console-script> demo
```

All six: original code, MIT licensed, deterministic seeds, synthetic data
labelled in code, CLI output, and README.
