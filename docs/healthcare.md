# Healthcare — Shashank Narayandas

Six original, from-scratch Python systems covering the full path a piece of
healthcare data travels: **getting it in clean** (FHIR interoperability and
data-quality gates), **making it safe to use** (clinical-note
de-identification and entity extraction), **predicting what happens next**
(30-day readmission risk), **watching the patient in real time** (sepsis
early warning from a vitals stream), and then the **payer side** of the same
encounter — prior-authorization decision support before care is delivered,
and claims fraud/waste/abuse detection after it is billed. Each project is a
standalone repository with its own README, tests, and offline demo; this
document is the map that shows what each one does, how it works internally,
what was actually measured, and how the six fit together.

All six are pure Python (standard library only, zero runtime dependencies;
Python ≥ 3.11 for the FHIR, clinical-NLP, readmission, and prior-auth
projects, ≥ 3.10 for the sepsis and claims projects) and all data is
**synthetic — no real PHI anywhere**. Patients, notes, admissions, vitals,
authorization requests, policies, providers, and claims are all invented by
seeded generators in each repo. Nothing here is a medical device, a certified
de-identification tool, or a coverage/adjudication system, and none of it
should be run on real patient data.

## Honesty conventions used in this document

- **Measured metrics are only numbers stated in each project's README.**
  Nothing here is estimated, extrapolated, or rounded up. Where a README
  gives a range or a second seed in parentheses, both are reported.
- **Synthetic data is labelled as such** wherever it appears. Detection
  rates, AUCs, sensitivities, and precision/recall below measure these
  pipelines against their own simulated ground truth; they validate the
  mechanics and the evaluation harness, and are never presented as clinical
  performance or real-world payer performance.
- **Perfect scores are reported with their README caveat attached.** Two
  projects (clinical NLP de-identification, prior authorization) report
  1.000 on their headline metrics because the generator and the detectors
  are co-designed; both READMEs say so explicitly, and this document
  repeats that reading rather than letting "1.000" stand alone.
- **Test counts are the counts stated in each README where one is stated,
  cross-checked against `pytest --collect-only -q`.** Five matched exactly.
  The claims project's README states no test count; its count below (43) is
  the `pytest --collect-only -q` collection count. They sum to **323 tests**
  across the six projects. One collection quirk, stated plainly: in the
  sepsis repo, bare `pytest` does not collect from a fresh checkout because
  the package sits at the repo root with no `pythonpath` test config —
  `PYTHONPATH=. python3 -m pytest -q` (or an editable install) collects its
  54 tests. The README's test command is quoted as written, with that note.
- **One README inconsistency is reported, not silently resolved.** The
  claims README's intro line says "924 claims flagged" while its own
  per-type table totals 931 flagged (246 + 120 + 222 + 233 + 110); the
  table's overall precision/recall/F1 are consistent with 931. Both numbers
  are shown in that section.
- Limitations stated in the READMEs are repeated, not softened.

## Category overview

| # | Project | Lane | One-line summary | Tests |
|---|---|---|---|---:|
| 1 | `fhir-data-quality-pipeline` | Interoperability | FHIR R4 profile validation + cross-resource quality gates, Safe-Harbor-style de-identification, unit-normalized cohort builder | 58 |
| 2 | `clinical-nlp-deidentification` | Clinical NLP / privacy | Layered PHI detection (HIPAA Safe Harbor categories), consistent surrogates + date shifting, entity extraction with negation/experiencer | 58 |
| 3 | `readmission-risk-predictor` | Prediction | 30-day readmission risk: Charlson index, from-scratch logistic regression + gradient-boosted stumps, calibration, fairness slices, intervention list | 56 |
| 4 | `sepsis-early-warning-engine` | Streaming / patient safety | qSOFA + SIRS + NEWS2 from scratch over a vitals/labs stream, trend detection, escalation levels, cooldown suppression vs alarm fatigue | 54 |
| 5 | `prior-authorization-llm-pipeline` | Payer workflow | BM25 policy retrieval from scratch + structured extraction + cited evidence checklist; approve-ready or missing-evidence, never auto-deny | 54 |
| 6 | `claims-anomaly-detection` | Payer analytics | Five claims FWA detector families + provider peer z-scores, ranked investigator cases with reason codes and dollar exposure | 43 |
|   | **Total** | | | **323** |

Headline measured result per project (all synthetic, no PHI; details and
caveats in each section):

| Project | Headline metric (from README) |
|---|---|
| `fhir-data-quality-pipeline` | **200/200 injected defects caught (100%)**, 0 false positives on the clean bundle; validation throughput 4,600–26,700 resources/sec across runs on a shared 1.5-CPU VM |
| `clinical-nlp-deidentification` | PHI detection **P/R/F1 1.000/1.000/1.000** on 300 labelled synthetic notes (6,528 gold PHI spans) — co-designed generator/detectors, a regression harness, not a clinical claim |
| `readmission-risk-predictor` | Synthetic holdout (n=1,500, prevalence 21.4%): logistic regression **AUC 0.756, precision@top-decile 0.527 (2.5× lift), ECE 0.015** |
| `sepsis-early-warning-engine` | Synthetic ward (200 patients × 72 h): **89.1% sensitivity before onset** at **0.71 alerts/patient-day**; disabling cooldown gives 15.89 alerts/patient-day (22×) at the same sensitivity |
| `prior-authorization-llm-pipeline` | **1.000** extraction accuracy, retrieval top-document accuracy, decision agreement, and missing-evidence F1 on 240 gold-labelled synthetic requests — template-generated, pipeline-consistency measure, not real-world NLP accuracy |
| `claims-anomaly-detection` | 8,946 synthetic claims, 880 planted anomalies: overall **precision 0.945, recall 1.000, F1 0.972**, $118,034 estimated exposure |

## Why these six together: one encounter, end to end

A single hospital encounter touches all six systems in sequence, and each
project owns one question that a health-tech, hospital, payer, or pharma
data/ML team actually hires for:

1. **Can we trust the data that arrived?** (`fhir-data-quality-pipeline`) —
   interoperability. Validate FHIR R4 resources against profiles, catch
   duplicates and orphan references, normalize units before any threshold
   is applied, and score completeness/validity/conformance per resource
   type before the feed reaches an analysis dataset.
2. **Can we use the notes without exposing the patient?**
   (`clinical-nlp-deidentification`) — privacy + NLP. Find and replace PHI
   across the HIPAA Safe Harbor categories with consistent surrogates, then
   extract conditions, medications, and labs with negation and
   family-history attribution, so "denies chest pain" and "mother has
   diabetes" never become patient facts.
3. **Who is likely to bounce back, and who do we call first?**
   (`readmission-risk-predictor`) — prediction under a CMS penalty metric.
   A calibrated risk score (not just a ranking), exact per-patient drivers,
   fairness slices, and a ranked intervention list sized to care-management
   capacity.
4. **Who is deteriorating right now, without paging the ward into alarm
   fatigue?** (`sepsis-early-warning-engine`) — streaming + patient safety.
   Published scores (qSOFA/SIRS/NEWS2) plus trend slopes, persistence, and
   cooldown suppression, evaluated on sensitivity *and* alerts per
   patient-day *and* lead time — the three numbers that decide whether
   nurses keep listening.
5. **Is this requested care documented well enough to approve?**
   (`prior-authorization-llm-pipeline`) — regulated workflow. Retrieve the
   governing policy section, extract the evidence, and hand a human reviewer
   either an approve-ready packet or a missing-evidence list where every
   item cites the policy sentence behind it. No auto-denial path exists.
6. **Was what got billed what actually happened?**
   (`claims-anomaly-detection`) — payer analytics. Upcoding, duplicates,
   impossible days, unbundling, and amount outliers detected against peer
   distributions, rolled into investigator-ready cases with reason codes
   and estimated dollar exposure.

```mermaid
flowchart TD
    FEED["Clinical feed<br/>FHIR R4 bundle (synthetic)"] --> FHIR["1 · fhir-data-quality-pipeline<br/>profile validation · duplicates / orphan refs<br/>unit normalization · quality report"]
    FHIR -->|de-identified, analysis-ready| NLP["2 · clinical-nlp-deidentification<br/>PHI detection + surrogates + date shifting<br/>conditions / meds / labs, negation, experiencer"]
    NLP -->|structured clinical facts| PRED["3 · readmission-risk-predictor<br/>Charlson · logistic regression / boosted stumps<br/>calibration · fairness · intervention list"]
    VITALS["Streaming vitals + labs<br/>(synthetic ward)"] --> SEPSIS["4 · sepsis-early-warning-engine<br/>qSOFA · SIRS · NEWS2 · trend slopes<br/>watch / warning / critical + cooldown"]
    AUTH["Prior-auth request<br/>(free text, synthetic)"] --> PA["5 · prior-authorization-llm-pipeline<br/>extraction · BM25 policy retrieval<br/>cited evidence checklist"]
    PA -->|approve-ready / missing evidence| HUMAN["Human reviewer<br/>(never auto-denied)"]
    CLAIMS["Billed claims<br/>(synthetic, planted anomalies)"] --> CL["6 · claims-anomaly-detection<br/>upcoding · duplicates · impossible day<br/>unbundling · outliers · peer z-scores"]
    CL --> SIU["Investigator cases<br/>reason codes + $ exposure"]
    PRED -.-> CARE["Care-management outreach<br/>top-decile list"]
    SEPSIS -.-> WARD["Ward team<br/>0.71 alerts / patient-day"]
```

Shared design themes run through all six, and they are the themes
production healthcare systems are judged on:

- **Ground truth by construction, measured not asserted.** Every project
  ships a seeded synthetic generator that records labels as it writes —
  injected FHIR defects with a manifest, gold PHI/entity spans at exact
  character offsets, a latent readmission risk function, known sepsis onset
  times, gold prior-auth fields and missing-criterion sets, planted claims
  anomalies. The headline number is always a measurement against that
  manifest, reproducible from a seed.
- **Privacy as a pipeline stage, not an afterthought.** Two of the six
  projects exist solely to remove identifiers (structured FHIR resources
  and free-text notes), both Safe-Harbor-style, both preserving analytic
  utility deliberately: per-patient date shifting keeps intervals (length
  of stay, follow-up gaps) exact, consistent surrogates keep coreference
  alive, ages over 89 aggregate to `90+`.
- **Explainable, citable outputs.** Structured validation `Issue`s with
  machine-readable categories; exact log-odds risk drivers that sum to the
  model score; alerts that name the criteria and slopes that fired them;
  checklist items citing the policy sentence; claim findings with reason
  codes and evidence lines. A clinician, reviewer, or investigator can
  verify each output in seconds.
- **Human-in-loop where the stakes demand it.** Prior auth can only say
  "approve-ready" or "here is what is missing"; sepsis scores are screening
  tools, not diagnoses; readmission output is an outreach list, not a
  discharge decision. The strongest automated output is always a packet for
  a person.
- **The operational metric, not just the model metric.** Precision@top-
  decile because care management can only call so many patients; alerts per
  patient-day because alarm fatigue kills early-warning systems; missing-
  evidence precision/recall because a wrong checklist wastes reviewer time;
  dollar exposure because an SIU triages by money at issue.

---

## 1. `fhir-data-quality-pipeline`

**Lane:** healthcare interoperability — the ingest gate.
**Tests:** 58 (README; `pytest --collect-only -q` agrees).
**Stack:** pure Python ≥ 3.11, standard library only, zero runtime
dependencies. Package `fhir_data_quality` under `src/`, console script
`fhir-demo`.

### Problem

Clinical feeds fail quietly. A glucose arrives in mmol/L and slips under a
mg/dL threshold; a Condition points at a patient who was never sent; a LOINC
code is truncated by an interface engine; the same lab is delivered twice.
None of these raise an error — they silently corrupt the analysis dataset,
the cohort definition, and eventually the clinical conclusion drawn from it.
This pipeline is the gate that catches those defects at ingest, scores the
feed's quality per resource type, removes identifiers Safe-Harbor-style, and
only then builds analysis-ready cohorts. It validates five FHIR R4 resource
types — Patient, Observation, Encounter, Condition, MedicationRequest —
against simplified profiles, entirely from scratch: no FHIR library, no
terminology server.

Synthetic patients only: names come from small fixed lists, MRNs are
prefixed `SYN-`, emails are on `example.invalid`, phone numbers are 555
numbers. There is no real PHI anywhere in the repo.

### Architecture

```mermaid
flowchart LR
    A["Synthetic FHIR bundle<br/>(seeded generator,<br/>injectable defects + manifest)"] --> B["Profile validation<br/>required fields · types · cardinality<br/>value sets · reference + code format"]
    B --> C["Cross-resource gates<br/>duplicate Observations / ids<br/>orphan references"]
    C --> D["Quality report<br/>completeness / validity /<br/>conformance per resource type"]
    C --> E["De-identification<br/>Safe-Harbor-style, deep copy<br/>date shifting · pseudonyms"]
    C --> F["Cohort builder<br/>condition code + lab threshold<br/>after unit normalization"]
    F --> G["Analysis-ready rows / CSV"]
    B -.-> H["Benchmark<br/>throughput + defect-detection<br/>vs injection manifest"]
```

| Module | Responsibility |
|---|---|
| `validation.py` | Simplified R4 profiles (`Profile`/`FieldSpec`), single-resource validation, structured `Issue` findings |
| `codes.py` | LOINC / SNOMED CT / ICD-10-CM format checks, dispatched by coding-system URI |
| `units.py` | Glucose mg/dL ↔ mmol/L, temperature °F ↔ °C, weight lb ↔ kg, keyed by LOINC code |
| `quality.py` | Duplicate detection, referential integrity, `validate_bundle`, quality report |
| `deidentify.py` | Safe-Harbor-style de-identification of a deep copy; input never mutated |
| `cohort.py` | Condition + lab-threshold cohort (post-normalization), one row per patient, CSV export |
| `synthetic.py` | Seeded bundle generator + defect injection with ground-truth manifest |
| `benchmark.py` / `cli.py` | Measured throughput + defect detection; `fhir-demo` end-to-end demo |

### How it works

**Profile validation.** Each resource type has a profile of required
fields, JSON types, cardinality (list vs scalar, minimum items), and
value-set checks — gender, Observation/Encounter/MedicationRequest status,
MedicationRequest intent, Condition clinical status — plus `ResourceType/id`
reference format, the FHIR id pattern, and date/dateTime shape. Every
finding is a structured `Issue` (severity, machine-readable category,
resource, path, message), so downstream tooling can route or count defects
by category instead of parsing prose.

**Code-system format checks.** Codings are dispatched by system URI to
format validators: LOINC (`2345-7`), SNOMED CT (numeric SCTID), ICD-10-CM
(`E11.9`). Format only — no terminology-server lookups, so a well-formed but
nonexistent code passes; the README states this limitation explicitly.

**Unit normalization before thresholds.** Glucose, temperature, and weight
conversions are keyed by LOINC code, so a cohort threshold like "glucose
≥ 126 mg/dL" compares like with like even when the feed mixes mg/dL and
mmol/L. This is the classic silent-failure case: 7.0 mmol/L is 126 mg/dL,
and an un-normalized comparison reads it as a perfectly normal 7.0.

**Cross-resource gates.** Duplicate Observations (same patient + code +
timestamp), duplicate `(resourceType, id)` pairs, and orphan references
(`subject`/`encounter` pointing at resources not in the bundle) — the
defects no single-resource validator can see.

**Quality report.** Three scores per resource type and overall:
completeness (present required fields / required slots), validity
(resources with no error / resources), and conformance (1 − value-set/format
issues / gated elements). A feed owner gets a number to trend, not just a
pile of errors.

**De-identification.** Safe-Harbor-style (HIPAA 45 CFR 164.514(b)(2)
inspired), applied to a deep copy: names, telecom, identifiers/MRN,
contacts, and photos removed; street address and city removed (state kept);
ZIP truncated to 3 digits; birth date reduced to year, or removed entirely
with `ageGroup: "90+"` when age > 89 at the reference date; event dates
shifted by a per-patient consistent offset (±1–180 days, keyed hash) so
intervals between a patient's events are preserved — or generalized to year
with `date_mode="year"`, the stricter option; resource ids replaced with
keyed-hash pseudonyms with references rewritten so the bundle stays
internally linked; dosage free text removed. The default secret is a demo
value — pass your own `secret=` and keep it out of the output dataset, or
pseudonyms and shifts become reversible by dictionary attack.

**Cohort builder.** Patients with a given condition code and a lab value
clearing a threshold *after* unit normalization; one analysis-ready row per
patient (most extreme qualifying lab), exportable as CSV. Condition matching
is exact-code: query ICD-10 `E11.9` and SNOMED `44054006` separately if a
feed mixes terminologies — stated, not papered over with a fake crosswalk.

**Defect injection.** The seeded generator produces deterministic bundles
(mixed units, mixed ICD-10/SNOMED condition coding, a few patients over 89)
and injects five defect kinds — missing field, bad code, duplicate, orphan
reference, invalid enum — recording each in a ground-truth manifest, so the
detection rate below is measured against known defects, not asserted.

### Key algorithms

- **Profile-as-data validation:** declarative `FieldSpec`s (type,
  cardinality, value set, format) interpreted by one validator, so adding a
  resource type is data, not new control flow.
- **Keyed-hash pseudonymization + date shifting:** per-patient offsets and
  id pseudonyms derived from a secret-keyed hash — deterministic for
  linkage, interval-preserving for analysis, and explicitly flagged as
  reversible if the secret leaks.
- **Completeness/validity/conformance scoring:** three orthogonal quality
  dimensions instead of one blended score, so "fields are present but codes
  are malformed" is distinguishable from "fields are missing."

### Measured metrics (synthetic data, from README)

Measured live by `fhir-demo` / `run_benchmark()` on a shared 1.5-CPU VM —
nothing hard-coded:

| Metric | Result |
|---|---|
| Validation throughput | **4,600–26,700 resources/sec** across runs (median of 3 per run; 1,000-patient / 7,936-resource synthetic bundle, profile + duplicate + referential-integrity checks; wide range reflects shared-CPU noise) |
| Defect detection | **200/200 injected defects caught (100%)** — 40 each of missing field, bad code, duplicate, orphan reference, invalid enum, verified against the injection manifest |
| False positives | **0 issues** on the clean synthetic bundle (200 patients / 1,582 resources in the demo) |
| Tests | **58 passing** (`python -m pytest`) |

Read the throughput range honestly: it is a shared-VM measurement with wide
run-to-run noise, reported as a range for exactly that reason. The defect
number is the headline — every injected defect of the five modelled kinds
was caught, with zero false positives on the clean bundle.

**Limitations (from README):** simplified profiles, not a certified FHIR
validator — no StructureDefinition resolution, FHIRPath invariants, slicing,
or terminology-server validation; code checks verify format, not existence
in a terminology release; five resource types only. De-identification is
educational: it covers the identifier types present in this synthetic data,
while real Safe Harbor also covers certificate/license numbers, device
identifiers, URLs, IP addresses, biometric identifiers, and full-face
photos, and real deployments need expert review of residual
re-identification risk. Date shifting preserves intervals, a deliberate
utility/privacy trade-off beyond strict Safe Harbor. In-memory,
single-bundle processing; no streaming, persistence, or FHIR REST API.

### How to run

```bash
pip install -e ".[dev]"
fhir-demo            # end-to-end demo + benchmark (synthetic data)
python -m pytest     # 58 tests
python examples/quickstart.py
```

Library use (from README):

```python
from datetime import date
from fhir_data_quality import (
    build_cohort, deidentify_bundle, generate_bundle, quality_report,
)
from fhir_data_quality.units import GLUCOSE_LOINC

bundle, manifest = generate_bundle(
    n_patients=200, seed=42,
    defects={"missing_field": 8, "bad_code": 8, "duplicate": 8,
             "orphan_reference": 8, "invalid_enum": 8})
print(quality_report(bundle)["overall"])

clean, _ = generate_bundle(n_patients=200, seed=42)
deidentified = deidentify_bundle(clean, reference_date=date(2026, 12, 17))
rows = build_cohort(clean, condition_code="E11.9",
                    lab_code=GLUCOSE_LOINC, lab_threshold=126.0)
```

### Tests

58 tests across validation, codes/units, quality, de-identification, and
cohort building — including each defect kind detected individually and all
together, age-89 vs age-over-89 boundary behaviour, pseudonym stability per
secret, interval/link preservation after de-identification, and cohort
unit-normalization before thresholding.

### Interview talking points (medical-side hiring angle)

- **"Where do clinical data pipelines actually break?"** — Not at parse
  time; silently, in units, orphan references, duplicates, and truncated
  codes. This project is an ingest gate built around exactly those failure
  modes, with a defect-injection harness that measures detection (200/200)
  instead of asserting it — the same discipline as chaos-testing a feed.
- **Unit normalization as a patient-safety issue:** a glucose of 7.0 mmol/L
  read as mg/dL passes every threshold check and poisons a diabetes cohort.
  Normalizing by LOINC code before any comparison is a small design choice
  with outsized clinical consequences; be ready to walk through it.
- **Safe Harbor is a trade-off, not a checkbox:** date shifting preserves
  intervals (length of stay, time-to-readmission) that year-generalization
  destroys, at the cost of deviating from strict Safe Harbor — the pipeline
  offers both modes and documents the trade-off, plus the dictionary-attack
  caveat on keyed pseudonyms. That nuance is what a privacy review probes.
- **Quality as three numbers, not one:** completeness, validity, and
  conformance per resource type give a feed owner something trendable and
  assignable; a single pass/fail hides which team owns the fix.
- **Know the boundary of the tool:** simplified profiles vs a certified
  validator (StructureDefinitions, FHIRPath, terminology servers) is stated
  in the README — interviewers reward candidates who can name what their
  system deliberately does not do.

---

## 2. `clinical-nlp-deidentification`

**Lane:** clinical NLP / privacy — the highest-signal health-AI skill in the
set: de-identify the note, then extract structured facts from it.
**Tests:** 58 (README; `pytest --collect-only -q` agrees).
**Stack:** pure Python ≥ 3.11, standard library only, no ML models, no NLP
libraries. Package `clinical_nlp_deid` under `src/`, console script
`clinical-deid` (`demo | evaluate | deidentify`).

### Problem

Most clinical knowledge lives in free text — discharge summaries, clinic
notes — and almost none of it can be used until two problems are solved.
First, the text is saturated with protected health information (PHI) across
all 18 HIPAA Safe Harbor identifier categories, in wildly varied surface
formats. Second, even a clean note is not data: "denies chest pain, fever,
or cough," "mother has diabetes," and "possible pneumonia — rule out sepsis"
must not become affirmed patient conditions. This project solves both from
scratch: a synthetic note generator with planted PHI and gold labels, a
regex + dictionary + context-rule PHI detector, consistent surrogate
replacement with per-patient date shifting, and entity extraction with
negation and family-history attribution.

Synthetic data only: every patient, name, address, number, and clinical
fact is invented by the seeded generator. This is a demonstration system,
not a certified de-identification tool — do not run it on real patient data
and assume Safe Harbor compliance.

### Architecture

```mermaid
flowchart LR
    GEN["Synthetic generator<br/>discharge + clinic notes<br/>gold PHI/entity spans<br/>at exact offsets"] --> NOTE["Clinical note<br/>(synthetic)"]
    NOTE --> PHI["PHI detection (phi.py)<br/>1 context/label rules<br/>2 self-describing patterns<br/>3 formatted numbers<br/>4 names<br/>overlap resolution"]
    PHI --> DEID["Deidentifier (per patient)<br/>consistent surrogates<br/>one date-shift offset<br/>format preserved"]
    DEID --> CLEAN["De-identified note<br/>555-01xx phones · example.com<br/>TEST-NET-1 IPs · 90+"]
    NOTE --> ENT["Entity extraction (entities.py)<br/>55 conditions · 30 meds · 16 labs<br/>NegEx-style negation<br/>family vs patient experiencer"]
    GEN -.-> EVAL["Evaluate<br/>per-type P/R/F1<br/>negation / experiencer accuracy"]
    PHI -.-> EVAL
    ENT -.-> EVAL
```

| Module | Responsibility |
|---|---|
| `lexicons.py` | Name/address pools; condition, medication, and lab lexicons |
| `generator.py` | Synthetic notes + gold PHI/entity spans, seeded |
| `phi.py` | Layered PHI detection, overlap resolution |
| `deidentify.py` | Consistent surrogates, per-patient date shifting |
| `entities.py` | Conditions/meds/labs, negation/uncertainty, experiencer |
| `evaluate.py` | Per-type P/R/F1, negation/experiencer/attribute accuracy |
| `cli.py` | `demo`, `evaluate`, `deidentify` commands |

### How it works

**Synthetic generator.** Discharge summaries and clinic visit notes are
assembled segment by segment, recording gold PHI spans and gold entities at
exact character offsets as they are written — so evaluation never has to
guess where a label is. It plants all 20 PHI types in varied formats (5
phone formats, 6 date formats, labelled / title / narrative name mentions,
"Last, First" headers, ages over 89) plus distractor numbers that must
**not** be flagged: vital signs, dosages, lab values, ages ≤ 89, standalone
years. The distractors are the point: a detector that flags every number
has perfect recall and useless precision.

**PHI detection — layered, highest precision first,** with overlap
resolution preferring earlier layers and longer spans:

1. **Context/label rules** — `MRN:`, `Fax:`, `Health Plan ID:`,
   `pacemaker serial`, `fingerprint ID`, `accession number`, …
2. **Self-describing patterns** — email, URL, IPv4 (octet-validated), SSN
   (area/group/serial-validated), VIN (17 chars, no I/O/Q).
3. **Formatted numbers** — phones, dates (validated by parsing, so
   `13/40/2026` is rejected), street addresses / PO boxes, ZIP+4, ages
   over 89.
4. **Names** — field labels (`Patient:`, `Attending: Dr. …`), titles
   (`Mr. Smith`), dictionary first+last pairs, given name + reporting verb
   (`John reports …`), given name + age appositive.

Coverage spans the 18 HIPAA Safe Harbor categories (45 CFR 164.514(b)(2)):
names; geographic subdivisions below state (address, ZIP); dates except
year and ages over 89; phone; fax; email; SSN; MRN; health-plan beneficiary
numbers; account numbers; certificate/license numbers; vehicle identifiers
(VIN, plate); device serials; URLs; IP addresses; biometric identifiers;
and other unique numbers (accession/encounter IDs). Category 17, full-face
photographs, cannot occur in a text note.

**Surrogates + date shifting.** A `Deidentifier` is bound to one patient:
the same original always maps to the same surrogate across all of that
patient's notes — `John Smith`, `Mr. Smith`, and `John` resolve to one fake
identity, so coreference survives de-identification. All dates shift by one
patient-specific offset, preserving intervals exactly (length of stay,
follow-up gaps) and preserving each date's surface format. Surrogates keep
the shape of the original but come from clearly synthetic ranges: 555-01xx
phones, `example.com` emails, TEST-NET-1 IPs (192.0.2.0/24), ages over 89
aggregated to `90+`. The original→surrogate mapping is exportable for audit;
in a real deployment it is the re-identification key and must be stored
separately under stricter access.

**Entity extraction.**

- **Conditions** — 55 canonical conditions, longest-alias matching,
  abbreviation canonicalisation (`HTN` / `high blood pressure` →
  `hypertension`); ALL-CAPS abbreviations match case-sensitively so
  lowercase `mi` is not a myocardial infarction.
- **Medications** — 30 drugs with dose, unit, and frequency parsed
  (`metformin 500 mg BID`, `amlodipine 2.5 mg twice daily`).
- **Labs** — 16 labs with value, unit, and high/low/normal flag against
  reference ranges; short abbreviations (`K`, `Ca`, `Na`) require a
  physiologically plausible value, which rejects the state `CA` and the
  middle initial `K.`.
- **Negation / uncertainty** — NegEx-style trigger + clause scope:
  `denies chest pain, fever, or cough` negates all three;
  `denies chest pain but reports cough` negates only the first (`but`
  terminates scope); `pneumonia was ruled out` is post-negation;
  `possible pneumonia` / `rule out sepsis` are `uncertain`;
  pseudo-negation (`no change in the cough`) stays affirmed.
- **Experiencer** — entities in a `Family History:` section or attributed
  to a relative in-clause (`mother has diabetes`) are `family`, not
  `patient`.

### Key algorithms

- **Layered detection with overlap resolution:** precision-ordered rule
  layers (labels → self-describing → formatted → names) compete for spans;
  earlier layers and longer spans win. This is what separates fax from
  phone, ZIP-inside-address from standalone ZIP, and state `CA` from lab
  calcium.
- **Validation, not just pattern matching:** SSNs are area/group/serial
  checked, IPs octet-checked, dates parse-checked — a regex that matches
  `13/40/2026` is a false-positive generator.
- **NegEx-style scope:** trigger phrases with clause-bounded scope,
  coordination handling, scope terminators (`but`), post-negation, and
  pseudo-negation exceptions — the difference between a condition list and
  a clinically true condition list.
- **Consistent surrogate identity:** name-variant resolution to one fake
  identity per patient plus a single date offset, preserving coreference
  and intervals — analytic utility is designed in, not recovered later.

### Measured metrics (synthetic, from README)

On 300 labelled synthetic notes (seed 42; 6,528 gold PHI spans, 6,205 gold
entities), measured with `clinical-deid evaluate`:

| Task | Precision | Recall | F1 |
|---|---:|---:|---:|
| PHI detection (20 types, overlap match) | 1.000 | 1.000 | 1.000 |
| — exact-boundary rate on matched spans | | | 0.966 |
| Condition extraction (3,563 gold) | 1.000 | 1.000 | 1.000 |
| Medication + dose/frequency (1,289 gold) | 1.000 | 1.000 | 1.000 |
| Lab + value/unit/flag (1,353 gold) | 1.000 | 1.000 | 1.000 |
| Negation accuracy (affirmed vs negated) | | | 1.000 |
| Status accuracy (incl. uncertain) | | | 1.000 |
| Experiencer accuracy (patient vs family) | | | 1.000 |

A held-out seed (1234, another 300 notes) gives the same headline numbers.
Per-type PHI precision/recall (all 20 types, gold counts 60–1,416) is
printed by the evaluate command; every type is at 1.000/1.000 on this
corpus, including the easy-to-confuse pairs: fax vs phone, age > 89 vs
age ≤ 89, ZIP inside an address vs standalone ZIP, state abbreviation
"CA" vs lab calcium, middle initial "K." vs lab potassium.

**Read these correctly (README's own caveat):** the generator and the
detectors are co-designed, so this measures that the rule system correctly
and completely handles its own labelled synthetic distribution — varied
surface formats, distractor numbers, coordinated negation lists,
family-history sections — not performance on real clinical text. Real notes
would break it in known ways (see Limitations). The value of the harness is
that every rule change is regression-tested against thousands of labelled
spans, per PHI type. The one sub-1.000 number is also the most informative:
exact-boundary rate 0.966 — spans are found, but boundaries occasionally
differ from gold by a character or two.

**Limitations (from README):** dictionary name detection only finds names
in its lexicon or in labelled/title contexts — unseen or misspelled names
in narrative text are missed (a production system would add a trained NER
model and use these rules as a high-precision layer); date/phone/address
formats are the common US ones enumerated in `phi.py`; negation scope is
clause-based, with no long-range, cross-sentence, or double negation;
lexicons are demonstration-sized (55 conditions / 30 medications / 16 labs),
not UMLS/RxNorm/LOINC; metrics are on co-designed synthetic data — a
regression harness, not a clinical performance claim.

### How to run

```bash
pip install -e ".[dev]"
clinical-deid demo --seed 7        # synthetic note -> PHI -> de-identified -> entities
clinical-deid evaluate --n 300     # per-type metrics on labelled synthetic corpus
echo "Patient: John Smith, MRN: 1234567, seen 11/03/2026" | clinical-deid deidentify
python -m pytest                   # 58 tests
```

Library use (from README):

```python
from clinical_nlp_deid import Deidentifier, detect_phi, extract_entities

spans = detect_phi(note_text)
clean = Deidentifier(patient_key="opaque-id").deidentify(note_text, spans)
entities = extract_entities(note_text)   # status + experiencer included
```

### Tests

58 tests (unittest style, collected by pytest) across PHI detection
(labelled identifiers, self-describing patterns, dates/ages, names/
addresses, distractor rejection, span non-overlap), de-identification
(consistency across mentions and notes, interval preservation, synthetic
surrogate ranges, mapping table), entities (canonicalisation, negation
scope incl. coordination and `but`-termination, experiencer, meds, labs),
and generator/evaluation (gold spans match text, seeded reproducibility,
all PHI types planted, per-type metrics).

### Interview talking points (medical-side hiring angle)

- **Recall is the safety metric, precision is the utility metric:** a missed
  PHI span is a HIPAA incident; an over-redacted note is useless for
  research. Layered detection (labels first, names last) plus validated
  patterns is how you push both — and per-type P/R reporting is how you
  prove it type by type instead of hiding behind one blended F1.
- **Negation and experiencer are where clinical NLP earns its keep:**
  "denies chest pain, fever, or cough," "no change in the cough," and
  "mother has diabetes" are the three classic ways naive extraction
  manufactures false patient facts. NegEx-style clause scope with
  coordination and terminators handles all three; be ready to trace each.
- **De-identification that preserves analysis:** consistent surrogates keep
  coreference, one date offset keeps length-of-stay and follow-up intervals
  exact, format-preserving replacement keeps downstream parsers working.
  Redaction-to-`[REDACTED]` destroys all three — a strong talking point for
  research-data-platform roles.
- **The honest 1.000:** explaining *why* the score is perfect (co-designed
  generator/detectors), what it does prove (complete coverage of a labelled
  distribution, regression-tested per type), and what production adds
  (trained NER under the rule layer, UMLS/RxNorm/LOINC lexicons) is exactly
  the maturity health-AI hiring managers screen for.
- **Distractors as a design discipline:** vitals, dosages, lab values, and
  ages ≤ 89 planted specifically to be *not* flagged — evaluation sets that
  only contain positives cannot measure precision, in NLP or anywhere else.

---

## 3. `readmission-risk-predictor`

**Lane:** clinical prediction — the CMS Hospital Readmissions Reduction
Program metric every hospital is penalized on.
**Tests:** 56 (README; `pytest --collect-only -q` agrees).
**Stack:** pure Python ≥ 3.11, standard library only — no numpy, no
scikit-learn, no pandas. Package `readmission_risk` under `src/`, console
script `readmission-risk`.

### Problem

A patient discharged today who is back within 30 days costs the hospital
twice: the readmission itself, and a CMS penalty under the Hospital
Readmissions Reduction Program. Care-management teams can prevent some of
these with follow-up calls, medication reconciliation, and early clinic
visits — but they can only work a fixed number of patients per day. So the
operational question is not "can we rank patients by risk?" but "is the
slice we can actually work enriched for true readmissions, does the score
mean what it says in absolute terms, and can we explain to a nurse *why*
this patient is on the list?" This project builds that whole chain from
scratch: Charlson Comorbidity Index from ICD-10 codes, logistic regression
by gradient descent, gradient-boosted decision stumps, calibration
analysis, per-patient risk drivers, fairness slices, and a ranked
intervention list.

Synthetic data only: every admission is generated from hand-set
distributions loosely calibrated to published aggregate statistics. No real
patient data, no PHI; the metrics measure the pipeline against its own
synthetic ground truth and are not clinical performance claims.

### Architecture

```mermaid
flowchart LR
    GEN["Synthetic admissions<br/>6,000 · 12 diagnosis groups<br/>latent logistic risk + noise"] --> CH["Charlson index (charlson.py)<br/>ICD-10 → 17 categories<br/>weights + hierarchy rules"]
    CH --> FE["Feature encoding (features.py)<br/>winsorised continuous · clinical flags<br/>one-hot diagnosis/disposition"]
    FE --> STD["Standardise<br/>(fit on train split only — no leakage)"]
    GEN --> SPLIT["Stratified 75/25 split<br/>holdout n=1,500"]
    STD --> LR["Logistic regression<br/>L2 · full-batch GD<br/>prevalence-init bias"]
    STD --> GB["Gradient-boosted stumps<br/>Newton leaf values<br/>quantile split search"]
    LR --> EVAL["Holdout evaluation<br/>AUC · log loss · Brier · ECE<br/>precision/recall@top-decile"]
    GB --> EVAL
    EVAL --> FAIR["Fairness slices<br/>age band · sex"]
    LR --> EXPL["Explain (explain.py)<br/>exact weight × value drivers<br/>log-odds, sums to score"]
    EXPL --> LIST["Intervention list<br/>ranked · risk tier · drivers<br/>CSV / JSON export"]
```

| Module | Responsibility |
|---|---|
| `charlson.py` | Charlson Comorbidity Index from ICD-10 (Quan et al. mapping), hierarchies, age-adjusted variant |
| `data.py` | Synthetic admissions generator with latent-risk labels |
| `features.py` | Encoding (winsorise, clinical flags, one-hot) + train-fit `Standardizer` |
| `model.py` | L2 logistic regression (gradient descent) and gradient-boosted stumps, from scratch |
| `metrics.py` | AUC, log loss, Brier, calibration bins + ECE, precision/recall@k and @top-decile |
| `explain.py` | Exact per-patient drivers, risk tiers, age/sex fairness slice report |
| `pipeline.py` | Stratified split, train, intervention list, CSV/JSON export, experiment runner |
| `cli.py` | `readmission-risk` demo with metrics, calibration, fairness, top 10 |

### How it works

**Charlson from scratch.** ICD-10 prefix mapping to the 17 Charlson
categories (Quan et al. algorithm), standard weights, and the hierarchy
rules that naive implementations get wrong: diabetes with complications
supersedes diabetes without; metastatic tumour supersedes malignancy;
moderate/severe liver disease supersedes mild. Plus the age-adjusted
variant. Duplicate codes count once; unknown codes are ignored.

**Synthetic admissions.** Demographics, 12 primary-diagnosis ICD-10 groups
(heart failure, COPD, pneumonia, AMI, sepsis, CKD, …), age-dependent
comorbidities, length of stay, prior admissions/ED visits, medication
count, ICU stay, admission type, and discharge disposition (home / home
health / SNF / rehab / AMA / hospice). Labels come from a latent logistic
risk function plus noise, so the Bayes-optimal AUC is well below 1.0 — the
same regime real readmission models live in, where an AUC of 0.75 is a
respectable result and 0.95 would mean leakage.

**Feature encoding.** Winsorised continuous features, clinical flags
(frequent admitter, polypharmacy, long stay, piecewise age), one-hot
diagnosis/disposition, and standardisation fit on the training split only.
The label mechanism's latent probability is never exposed as a feature.

**Two models, both from scratch.** L2-regularised logistic regression
(full-batch gradient descent, decaying learning rate, prevalence-initialised
bias so it starts calibrated) and gradient boosting over decision stumps
with Newton leaf values and exhaustive quantile-threshold split search.
Running both is itself an experiment: does non-linearity buy anything over
well-engineered clinical features?

**Metrics from scratch.** AUC (Mann-Whitney with tie correction), log loss,
Brier score, calibration bins + expected calibration error (ECE),
precision/recall@top-decile, confusion at threshold.

**Explainability without approximation.** Per-patient drivers are exact:
`weight × standardised value` contributions in log-odds units that sum with
the bias to the model's decision function. No post-hoc surrogate, no SHAP
approximation — the explanation *is* the model arithmetic, which matters
when a clinician asks why a patient is flagged.

**Intervention list.** Every discharged patient ranked by risk with tier
(low / moderate / high / very_high) and top drivers, exportable to CSV/JSON
for care-management outreach — the artefact the whole pipeline exists to
produce.

### Key algorithms

- **Charlson hierarchy resolution:** category supersession rules applied
  before weighting, so a patient with both uncomplicated and complicated
  diabetes is scored once, at the higher weight.
- **Prevalence-initialised logistic regression:** bias starts at the log-odds
  of the training prevalence, so the untrained model is already calibrated
  in the large and gradient descent refines rather than rescues it.
- **Gradient-boosted stumps with Newton leaves:** second-order leaf values
  (gradient/hessian) over exhaustive quantile split candidates — the core
  of XGBoost-style boosting, reduced to its essentials.
- **Tie-corrected Mann-Whitney AUC + ECE:** rank-based discrimination and
  binned calibration error implemented directly, so both numbers are
  auditable line by line.

### Measured metrics (synthetic holdout, from README)

6,000 synthetic admissions, stratified 75/25 split (seed 42), holdout
n=1,500, readmission prevalence 21.4%. Reproduce with
`readmission-risk --n 6000 --seed 42`.

| Model | AUC | Precision@top-decile | Recall@top-decile | Log loss | Brier | ECE |
|---|---:|---:|---:|---:|---:|---:|
| Logistic regression (from scratch) | **0.756** | **0.527** | 0.246 | 0.448 | 0.144 | **0.015** |
| Gradient-boosted stumps (from scratch) | 0.749 | 0.513 | 0.240 | 0.453 | 0.145 | 0.026 |

- **2.5× lift where it matters operationally:** the top decile of predicted
  risk readmits at 52.7% vs a 21.4% base rate — that is the slice a
  care-management team with fixed outreach capacity works first.
- **Calibration, not just discrimination:** mean predicted 0.221 vs observed
  0.214; binned predicted vs observed tracks closely (0.065/0.064,
  0.146/0.131, 0.247/0.261, 0.345/0.336, 0.448/0.465 …), ECE 0.015. A risk
  score used to allocate outreach has to mean what it says.
- **Fairness slices:** AUC by sex 0.755 (F) / 0.756 (M) with calibration
  gaps +0.013 / +0.002. Age-band AUCs range 0.67–0.76 for bands 50+; the
  <50 band (n=152, only 4 events in this holdout) is small-sample noise —
  its mean prediction 0.102 matches the generator's true ~0.10 rate for
  that band. Slice reporting exists precisely so gaps like this get
  investigated instead of averaged away.
- **The linear model matching/beating boosting is itself a finding:** with
  well-engineered clinical features (Charlson, utilisation history,
  disposition), readmission signal is mostly additive — which is why
  production scores like LACE/HOSPITAL are linear.

**Design notes / honest limits (from README):** calibration is a headline
metric because CMS penalties and outreach-capacity decisions are made on
absolute risk, not ranks — a model can win AUC and still misallocate
nurses. Precision@top-decile is reported because care management can only
call so many patients. No leakage: standardisation statistics and both
models are fit on the training split only. Synthetic labels come from a
logistic ground truth, which flatters the logistic model relative to real
EHR data (messy coding, social determinants, post-discharge factors this
generator does not model). Nothing here is validated for clinical use.

### How to run

```bash
pip install -e ".[dev]"
readmission-risk                                  # full demo: metrics, calibration, fairness, top 10
readmission-risk --n 6000 --seed 42 \
  --export-csv intervention.csv --export-json intervention.json
python -m pytest                                  # 56 tests
python examples/quickstart.py                     # library API walkthrough
```

Library use (from README):

```python
from readmission_risk import generate_admissions, stratified_split, train, intervention_list

admissions = generate_admissions(6000, seed=42)   # synthetic only
train_set, test_set = stratified_split(admissions, seed=42)
trained = train(train_set)
for row in intervention_list(trained, test_set, limit=10):
    print(row["rank"], row["patient_id"], row["risk"], row["top_risk_drivers"])
```

### Tests

56 tests covering Charlson weights/hierarchies, generator determinism and
plausibility, encoding/standardisation, both models learning, metric
correctness (including tie-handled AUC and exact-calibration ECE),
explanation additivity (drivers sum to log-odds), fairness slice coverage,
intervention ranking/export, and an end-to-end run asserting AUC, lift over
base rate, and calibration bounds on the synthetic holdout.

### Interview talking points (medical-side hiring angle)

- **Calibration vs discrimination is the senior-level distinction:** AUC
  0.756 says the ranking works; ECE 0.015 and mean-predicted 0.221 vs
  observed 0.214 say the *number* can be trusted for staffing decisions.
  Most candidate projects report only AUC — leading with calibration is a
  differentiator for hospital analytics roles.
- **Precision@top-decile is a capacity statement:** 52.7% hit rate in the
  top decile vs 21.4% base rate (2.5× lift) translates directly into "of
  the 50 patients your team can call this week, ~26 would have readmitted"
  — the language care-management leadership actually budgets in.
- **Why linear beats boosting here, and why that's expected:** additive
  clinical features (Charlson, prior utilisation, disposition) leave little
  interaction signal; production scores (LACE, HOSPITAL) are linear for the
  same reason. Knowing when *not* to reach for gradient boosting — and
  proving it with a from-scratch implementation of both — reads as
  modelling judgement, not tool limitation.
- **Fairness slices with small-sample honesty:** sex AUCs within 0.001,
  calibration gaps reported per slice, and the <50 age band explicitly
  flagged as 4-event noise rather than a disparity finding. Slice reporting
  that distinguishes signal from noise is what model-governance reviews ask
  for.
- **Exact explanations:** drivers are weight × standardised value in
  log-odds, summing exactly to the score — no post-hoc approximation to
  defend in front of clinicians. Pair that with the no-leakage discipline
  (train-fit standardisation, latent probability never a feature) for the
  "how do you know this isn't cheating?" question.

---

## 4. `sepsis-early-warning-engine`

**Lane:** streaming clinical data / patient safety — real-time deterioration
alerting.
**Tests:** 54 (README; `pytest --collect-only -q` agrees with
`PYTHONPATH=.` — see the collection note under How to run).
**Stack:** pure Python ≥ 3.10, standard library only. Package
`sepsis_early_warning` at the repo root, console script
`sepsis-early-warning`; the demo and evaluation run with no install.

### Problem

Sepsis kills by delay: every hour of late recognition worsens outcomes, yet
the early physiology — a heart rate creeping up, a blood pressure drifting
down, a respiratory rate climbing — sits inside "normal" ranges that
threshold-based monitors ignore. The obvious fix, alerting on everything,
creates the opposite failure: alarm fatigue, where nurses learn to ignore a
system that pages them 16 times per patient-day, including for the patient
who is actually deteriorating. This engine is built around that tension:
published early-warning scores (qSOFA, SIRS, NEWS2) implemented from
scratch, rolling trend detection, three escalation levels, persistence so a
single artifact reading never pages anyone, and cooldown suppression so a
known problem doesn't re-page — then scored against a synthetic ward where
the true sepsis onset time is known, on sensitivity, lead time, *and*
alerts per patient-day together.

Honest labelling (README): all data is synthetic, generated by the
simulator in this repo. No real patient data (PHI) is used anywhere. The
numbers measure the engine against its own simulation, not clinical
performance. **This is not a medical device and must not be used for
patient care.**

### Architecture

```mermaid
flowchart TD
    SIM["WardSimulator (vitals.py)<br/>personal baselines · AR(1) wander · circadian<br/>deterioration ramp 4–9 h pre-onset<br/>confounders · artifacts · stale labs"] --> STREAM["Observation stream<br/>HR · BP/MAP · temp · RR · SpO2 · GCS q15min<br/>WBC · lactate q6h, carried forward"]
    STREAM --> SCORES["scores.py<br/>qSOFA (Sepsis-3) · SIRS · NEWS2 (RCP bands)<br/>per-criterion breakdowns"]
    STREAM --> TRENDS["trends.py<br/>least-squares slopes, trailing 4 h<br/>HR rising? MAP falling? RR climbing?"]
    SCORES --> ALERTS["alerts.py — assess_level()<br/>watch / warning / critical<br/>persistence: 2 consecutive readings<br/>cooldown suppression, escalation breaks through"]
    TRENDS --> ALERTS
    ALERTS --> OUT["Alert with human-readable reasons<br/>'SIRS 2 >= 2 with qSOFA 1 >= 1;<br/>HR rising +4.1 bpm/h'"]
    OUT --> EVAL["evaluate.py — vs known synthetic onset<br/>sensitivity · lead time · alerts/patient-day<br/>false-warning rate · specificity"]
```

| Module | Responsibility |
|---|---|
| `vitals.py` | Synthetic ward generator: baselines, AR(1) wander, circadian component, smoothstep deterioration ramp, confounder episodes, artifacts, stale labs with recorded lab age |
| `scores.py` | qSOFA, SIRS, NEWS2 (SpO2 Scale 1) transcribed from published criteria, per-criterion points |
| `trends.py` | Rolling-window least-squares slopes per hour |
| `alerts.py` | Escalation levels, persistence, cooldown suppression, alert reasons |
| `evaluate.py` | Metric definitions (in the module docstring) and scoring vs known onset |
| `cli.py` | `demo` (one patient's escalation story + ward metrics) and `evaluate` commands |

### How it works

**The simulator is deliberately not a pushover.** ~30% of septic patients
are *blunted responders* (elderly / immunosuppressed / beta-blocked
physiology — the same sepsis, a much quieter signal); some go hypothermic
or leukopenic instead of febrile; 20% of well patients get a transient
fever/tachycardia confounder episode; labs are stale between 6-hourly draws
(carried forward, with lab age recorded); single-reading artifacts (lead
off, probe slip) are sprinkled through the stream. Vitals arrive every
15 minutes, labs (WBC, lactate) every 6 hours.

**Scores from scratch, with breakdowns.** qSOFA (Sepsis-3), SIRS, and NEWS2
(RCP band chart, SpO2 Scale 1) each return per-criterion points so alerts
can explain themselves. The level logic encodes the known trade-offs:
SIRS ≥ 2 is famously non-specific, so it is watch-level, not a page;
qSOFA ≥ 2 is specific but late; NEWS2 sits between.

**Trends, not just thresholds.** Least-squares slopes over a trailing 4-hour
window. A heart rate climbing 78 → 96 is still "normal" to a threshold; the
slope is the story. A deteriorating trend can upgrade a watch to a warning.

**Alert discipline.** Three escalation levels with per-level cooldowns
(watch 8 h / warning 6 h / critical 12 h); persistence (2 consecutive
readings) so one artifact spike never alerts, while critical fires
immediately; escalation always breaks through cooldown, and a lower level
is suppressed during a higher level's cooldown. Deliberately *no*
standalone low-SpO2 critical rule — that reading is the classic probe
artifact; real desaturation reaches critical through NEWS2 ≥ 7 with
corroborating physiology. Patients have independent state.

**Anti-gaming evaluation.** Sensitivity credits only warning+ alerts in
[onset − 12 h, onset]; a warning more than 12 h before onset is not
credited as a detection (it counts as false). Lead time is onset minus the
first such alert; false alerts are warning+ in well patients or > 12 h
pre-onset. Definitions live in `evaluate.py`, not buried in a notebook.

### Key algorithms

- **Published-score transcription:** qSOFA/SIRS/NEWS2 band tables
  implemented criterion by criterion with boundary tests (temperature in
  both directions, WBC high *and* low, every NEWS2 band edge).
- **Rolling least-squares trend slopes:** per-vital slope-per-hour over a
  trailing window, with minimum-points and window-exclusion handling.
- **Cooldown suppression with escalation breakthrough:** the anti-alarm-
  fatigue mechanism — repeat same-level alerts suppressed, genuine
  escalation never suppressed. This single mechanism is worth a 22×
  reduction in alert volume at identical sensitivity (below).
- **Persistence filtering:** warning requires 2 consecutive qualifying
  readings; critical does not wait. Artifact rejection without delaying
  true emergencies.

### Measured metrics (synthetic ward, from README)

200 synthetic patients × 72 h, vitals every 15 min, labs (WBC, lactate)
every 6 h carried forward, 64 patients developing sepsis at a known
synthetic onset (seed 7; a 400-patient run at seed 11 is in parentheses):

| Metric | Result |
|---|---|
| Sensitivity before onset (warning+ alert ≤ 12 h ahead) | **89.1%** (90.9%) |
| Sensitivity within +3 h after onset | **98.4%** (99.0%) |
| Median lead time before onset | **1.5 h** (IQR 0.8–2.2 h) |
| Alerts per patient-day, all levels | **0.71** (0.55) |
| Warning+ alerts per patient-day | 0.54 (0.42) |
| False warning rate / non-septic patient-day | 0.115 (0.101) |
| False-alert share of warning+ alerts | 15.4% (19.7%) |
| Patient-level specificity (well patients never warned) | 80.1% (77.1%) |
| Candidate alerts suppressed by cooldown | 9,108 of 9,533 |

**Alarm fatigue is the headline:** disabling cooldown suppression on the
identical stream produces **15.89 alerts per patient-day instead of 0.71
(22× more)** at exactly the same sensitivity — every extra alert is a
repeat of one the team already received. Reproduce both with `evaluate`
and `evaluate --no-suppression`. The ~11% missed before onset are mostly
blunted responders — which is who real early-warning systems miss too.

Example escalation from the README demo (P186, synthetic onset at t=12.4h):
watch at t=10.5h (1.9h before onset) on "NEWS2 3 with deteriorating trend;
MAP falling −4.4 mmHg/h; RR rising +1.4/h", critical at t=10.8h (1.7h
before onset) on qSOFA 2 with MAP falling −5.6 mmHg/h — trend first, score
confirmation second, both before onset.

**Design notes & limitations (from README):** scores are screening tools,
not diagnoses. Stated simplifications: NEWS2 consciousness maps GCS 15 →
Alert, GCS < 15 → 3 points; SIRS omits the PaCO2/bandemia alternatives (not
in the stream); supplemental oxygen is derived from SpO2 < 93%; the
physiology model is a smooth ramp, not a validated patient simulator. Real
deployment would need EHR/FHIR ingestion, per-unit threshold calibration on
real labelled data, an alert-acknowledgement workflow, prospective
silent-mode evaluation, and regulatory review — none of that is claimed.

### How to run

```bash
git clone https://github.com/shashank-builds-ai/sepsis-early-warning-engine
cd sepsis-early-warning-engine

# Demo: one patient's escalation story + ward metrics (no install needed)
python3 -m sepsis_early_warning.cli demo

# Evaluate a bigger ward, JSON out
python3 -m sepsis_early_warning.cli evaluate --patients 400 --seed 11 --json

# The alarm-fatigue comparison
python3 -m sepsis_early_warning.cli evaluate --no-suppression

# Library use
python3 examples/demo.py

# Tests (54)
pip install pytest && python3 -m pytest -q
```

Collection note (verified for this document): from a fresh checkout the
bare `python3 -m pytest -q` above fails to collect, because the package
sits at the repo root and the pytest config sets no `pythonpath` —
`PYTHONPATH=. python3 -m pytest -q` (or `pip install -e .` first) collects
all 54 tests. The demo/evaluate commands work as written.

### Tests

54 tests across scores (every qSOFA/SIRS criterion, every NEWS2 band,
boundaries in both directions), vitals/trends (slope exactness, degenerate
inputs, window exclusion, simulator determinism, lab carry-forward,
physiological bounds), and alerts/evaluation (level logic per rule,
persistence, artifact rejection, cooldown suppression and escalation
breakthrough, per-patient state independence, hand-computed metric scoring,
the too-early-alert anti-gaming rule, end-to-end seeded-ward sanity, and
suppression reducing alert volume).

### Interview talking points (medical-side hiring angle)

- **Alarm fatigue is a patient-safety metric, not a UX nicety:** 0.71 vs
  15.89 alerts per patient-day at *identical* sensitivity is the single
  strongest number in this project — it proves the suppression design, not
  just the detection design. Any hospital hiring for clinical alerting will
  ask about alert burden before they ask about AUC.
- **Sensitivity, lead time, and burden are a triple, never a single
  number:** 89.1% before onset, median 1.5 h lead, 0.115 false warnings per
  non-septic patient-day. Reporting all three — with an anti-gaming rule
  that refuses credit for alerts > 12 h early — shows evaluation maturity
  that single-metric projects lack.
- **Know your scores' personalities:** SIRS sensitive but non-specific
  (watch), qSOFA specific but late (critical), NEWS2 in between (warning);
  trend slopes catch the within-normal-range deterioration all three miss.
  Encoding that trade-off into escalation levels is clinical-workflow
  thinking, not just coding.
- **Design for the patients you'll miss:** blunted responders (~30% of
  septic patients in the simulator), hypothermic/leukopenic presentations,
  confounder fevers in well patients, stale labs, probe artifacts — and the
  deliberate absence of a standalone low-SpO2 critical rule. Naming who the
  system misses and why is exactly what a clinical safety review probes.
- **Silent-mode honesty:** the README lists what real deployment needs
  (FHIR ingestion, per-unit calibration, acknowledgement workflow,
  prospective silent evaluation, regulatory review) and claims none of it —
  the right posture for anything that pages a nurse.

---

## 5. `prior-authorization-llm-pipeline`

**Lane:** payer/provider workflow — the hottest health-admin AI use case,
built as decision support with a hard human-in-loop boundary.
**Tests:** 54 (README; `pytest --collect-only -q` agrees — 50 test functions,
one parametrized over the 5 policies).
**Stack:** pure Python ≥ 3.11, zero runtime dependencies, runs fully
offline. Package `prior_auth` under `src/`, console script `prior-auth`
(`demo | review | evaluate | policies`).

### Problem

Prior authorization is where clinical care meets administrative delay: a
provider requests a procedure, a payer's medical-necessity policy lists the
evidence required (weeks of conservative treatment, medication trials,
numeric thresholds, documentation), and a human reviewer checks the request
against the policy — slowly, inconsistently, and with the patient waiting.
Automating the *checking* is valuable; automating the *denial* is where
these systems become harmful and indefensible. This pipeline therefore
produces exactly two outputs: an **approve-ready packet** for a human
reviewer when every criterion is documented, or a **missing-evidence list**
where each item cites the exact policy text behind it. There is no
automated denial path, by design. Under the hood: BM25 retrieval over
policy sections implemented from scratch, deterministic structured
extraction from the request text, and an evidence checklist evaluated
criterion by criterion — with a pluggable LLM adapter seam for the messy
real-world text the rule extractor doesn't claim to handle.

Synthetic data only: every policy document and every authorization request
is invented. No real PHI, no real payer policy text. This is a
portfolio/engineering project, not a clinical or coverage tool.

### Architecture

```mermaid
flowchart LR
    A["Auth request<br/>(free text, synthetic)"] --> B["Structured extraction (extraction.py)<br/>procedure/diagnosis codes · PT weeks<br/>med trials · BMI · HbA1c · evidence<br/>negation-aware"]
    B --> C["BM25 retrieval (bm25.py)<br/>from scratch, over<br/>20 policy sections"]
    C --> D["Governing policy<br/>+ cited sections"]
    B --> E["Evidence checklist (checklist.py)<br/>met / missing per criterion<br/>observed value + citation"]
    D --> E
    E --> F{"All criteria met?"}
    F -->|yes| G["Approve-ready packet<br/>for human reviewer"]
    F -->|no| H["Missing-evidence list<br/>each item citing policy text"]
    F -->|no procedure identified| I["Route to human review<br/>(never guess a policy)"]
    B -.-> J["LLM adapter seam (llm_adapter.py)<br/>offline rules default ·<br/>optional operator-supplied model"]
```

Five synthetic policies ship in `src/prior_auth/policies.py`, each with
Indications / Conservative treatment / Documentation / Exclusions sections
and structured criteria citing those sections:

| Policy | Procedure | Criteria |
|---|---|---|
| `POL-LUMBAR-MRI` | Lumbar spine MRI (72148) | diagnosis, ≥6wk symptoms, ≥6wk PT, ≥2 med classes, neuro exam |
| `POL-KNEE-ARTHRO` | Knee arthroscopy (29881) | diagnosis, ≥12wk symptoms, ≥8wk PT, ≥1 med class, imaging |
| `POL-BARIATRIC` | Sleeve gastrectomy (43775) | diagnosis, BMI ≥35, ≥6mo diet program, ≥1 weight-loss med, psych + dietitian evals |
| `POL-CGM` | Continuous glucose monitor (E2103) | diagnosis, insulin therapy, HbA1c ≥7.0, diabetes education, glucose log |
| `POL-SLEEP` | Polysomnography (95810) | diagnosis, witnessed apnea, Epworth ≥10, BMI ≥30, specialist referral |

| Module | Responsibility |
|---|---|
| `bm25.py` | Okapi BM25 index over policy sections, from scratch |
| `policies.py` | 5 synthetic policy documents + structured criteria with citations |
| `extraction.py` | Structured extraction from request free text |
| `checklist.py` | Met/missing evaluation with observed value + policy citation |
| `pipeline.py` | Extract → retrieve → checklist → recommendation |
| `synthetic.py` / `evaluation.py` | Seeded gold-labelled requests; extraction/retrieval/decision metrics |
| `llm_adapter.py` | Pluggable LLM interface; offline rule adapter is the default |
| `models.py` / `cli.py` | Core data models (`Citation`, `Criterion`, `ReviewResult`, …); CLI |

### How it works

**Retrieval over sections, not documents.** Okapi BM25 from scratch
(Robertson IDF, deterministic tie-breaking) indexes the 20 policy
*sections*, so every hit is citable as (document, section, quote) — the unit
a reviewer actually verifies. Tokenization keeps diagnosis/procedure codes
intact and drops stopwords.

**Structured extraction with negation discipline.** Deterministic rules pull
CPT-like/ICD-like codes or procedure/diagnosis names and abbreviations
(CGM, OSA, ESS), conservative-treatment history (physical-therapy weeks in
digits or spelled-out numbers, medication trials including brand names),
numeric fields (BMI, HbA1c, Epworth, diet-program months), and an evidence
set — with negation handling throughout: "not documented" ≠ documented,
"No imaging attached" is missing evidence, family history ≠ member
diagnosis, unrelated medications ≠ trials, "no improvement with PT" is not
negated PT. These distinctions are where prior-auth automation succeeds or
embarrasses itself.

**Cited checklist.** Each criterion of the governing policy is evaluated as
met/missing with the observed value and its policy citation, e.g.
`[MET] At least 6 weeks of physical therapy completed -- pt_weeks = 6
(policy requires >= 6)` with citation `[POL-LUMBAR-MRI :: Conservative
treatment] "complete at least 6 weeks of physical therapy"`. A checklist
item without the policy sentence behind it would be an assertion; with it,
a reviewer can verify in seconds.

**Refuse to guess.** If no procedure can be identified, the pipeline routes
to human review instead of letting stray word overlap pick a policy.

**The honest LLM seam.** The shipped core is offline and deterministic, no
API keys. `OfflineRuleAdapter` is the default; `CallableLLMAdapter` wraps
any operator-supplied `prompt -> str` model callable and parses its JSON
into the same structured shape (tolerating code fences, rejecting non-JSON).
Without a client it refuses to run rather than faking output. The "LLM" in
the project name is an interface, clearly labelled — not a hidden
dependency or a simulated model.

### Key algorithms

- **Okapi BM25 from scratch:** term-frequency saturation, document-length
  normalization, Robertson IDF over section-level documents; deterministic
  tie-breaking so retrieval is reproducible run to run.
- **Negation-aware evidence extraction:** scoped negation checks per field
  type (evidence, PT, medications, diet program), plus distractor rejection
  (family history, unrelated meds) — extraction precision is a safety
  property here, since a false "met" sends an incomplete packet forward as
  approve-ready.
- **Criterion evaluation as data:** policies are structured criteria
  (kind, threshold, citation) interpreted by one checklist evaluator;
  unknown criterion kinds are rejected loudly, boundary values
  (`pt_weeks = 6` vs `>= 6`) are met — both covered by tests.

### Measured metrics (synthetic gold set, from README)

`prior-auth evaluate --n 240 --seed 7` over 240 seeded, template-generated
requests with gold labels known by construction (48 per procedure):

| Metric | Result |
|---|---|
| Extraction accuracy — procedure / diagnosis code | 1.000 / 1.000 (n=240) |
| Extraction accuracy — PT weeks / symptom duration | 1.000 / 1.000 (n=96) |
| Extraction accuracy — medication trials | 1.000 (n=240) |
| Extraction accuracy — BMI / HbA1c / Epworth / diet months | 1.000 each |
| Retrieval top-document accuracy (BM25) | 1.000 |
| Decision agreement vs gold (approve-ready vs missing-evidence) | 1.000 |
| Missing-evidence precision / recall / F1 | 1.000 / 1.000 / 1.000 |
| Approve-ready rate (pipeline = gold) | 0.146 |

Same result at `--n 500 --seed 42` (all metrics 1.000, approve-ready 0.174).
54 tests, all green, zero runtime dependencies (Python ≥ 3.11 stdlib only).

**Read those numbers honestly (README's own caveat):** the gold set is
generated from templates whose vocabulary the extractor is built to handle —
varied phrasing, spelled-out numbers, brand-name medications, abbreviations
(CGM, OSA, ESS), negated evidence ("No imaging attached"), and distractors
(family history, unrelated medications) included. A perfect score therefore
measures end-to-end pipeline consistency on labelled synthetic data, **not**
real-world clinical NLP accuracy. Real prior-auth notes are messier; that
is exactly what the pluggable LLM adapter seam is for. Note also what the
approve-ready rate says about the synthetic mix: only ~15% of generated
requests arrive complete — the missing-evidence list is the common case,
which is why its precision/recall is a headline metric.

### How to run

Requires Python 3.11+. No runtime dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
prior-auth demo
```

More commands (from README):

```bash
prior-auth review --file examples/demo_request.txt
prior-auth review --text "Sleep study for OSA. Epworth score 15. BMI 33.1." --json
prior-auth evaluate --n 240 --seed 7
prior-auth policies
pytest
```

Demo output shows both paths: a complete lumbar-MRI packet recommended
`approve_ready`, and a knee-arthroscopy request recommended
`needs_more_evidence` with `[MISSING] Mechanical symptoms persisted at
least 12 weeks -- symptom_duration_weeks = 4 (policy requires >= 12)` citing
`[POL-KNEE-ARTHRO :: Indications]` — each labelled "human-in-loop decision
support; never an auto-denial".

### Tests

54 tests across BM25 (tokenization keeping codes, IDF behaviour, ranking,
determinism, empty/stopword queries, parameter validation), extraction
(codes and names, abbreviations, family-history rejection, PT weeks in
digits/words, negation vs "no improvement", brand-name meds, numeric
fields, evidence negation, empty-request rejection), pipeline (complete
packet approve-ready for all 5 policies, missing-evidence citations,
recommendation is never a denial, unmatched → human review, boundary
criteria), synthetic evaluation (balanced/deterministic dataset, gold
criterion validity, end-to-end metrics), and the LLM adapter + CLI
(offline default, JSON parsing incl. code fences, refusal without a client,
demo/review/evaluate/policies commands).

### Interview talking points (medical-side hiring angle)

- **No auto-denial is an architecture decision, not a disclaimer:** the
  output type itself has no denial value — approve-ready, missing-evidence,
  or route-to-human. For payer/provider AI roles, showing that the safety
  boundary is enforced by the type system rather than by a prompt is a
  strong signal.
- **Citations are the product:** BM25 over *sections* (not documents) so
  every checklist item carries (policy, section, quote). In a regulated
  workflow, an uncited "criterion not met" is an assertion a reviewer must
  re-derive; a cited one is verifiable in seconds. This is the RAG design
  choice that matters, ahead of embedding model choice.
- **Extraction negation is where admin NLP breaks:** "No imaging attached,"
  "not documented," family history vs member diagnosis, unrelated meds vs
  trials, "no improvement with PT" — each is a tested case. Interviewers in
  health-admin AI probe exactly these.
- **The honest 1.000, again:** template-generated gold data measures
  pipeline consistency, not clinical NLP accuracy — and the design answer
  to messier real text is the adapter seam (offline rules default, optional
  operator-supplied LLM, refusal instead of faked output), not a bigger
  claim. That framing is what regulated-industry hiring managers want.
- **Refuse-to-guess routing:** no identified procedure → human review,
  never a BM25 best-effort policy. Knowing when retrieval confidence is
  insufficient to act is the difference between decision support and
  automated adjudication.

---

## 6. `claims-anomaly-detection`

**Lane:** payer analytics — healthcare claims fraud / waste / abuse (FWA)
detection, the post-payment mirror of prior authorization.
**Tests:** 43 (`pytest --collect-only -q`; the README states no test count).
**Stack:** pure Python ≥ 3.10, standard library only. Package
`claims_anomaly` at the repo root; the demo runs with no install.

### Problem

Once care is delivered and billed, the payer's question flips: was what got
billed what actually happened? The classic FWA patterns are statistical,
not clinical — a provider billing level-5 evaluation-and-management visits
far more often than same-specialty peers (upcoding), the same claim
submitted twice, more timed-service units in a day than there are plausible
working hours (impossible day), component codes billed separately instead
of the comprehensive code that already includes them (unbundling), and
allowed amounts wildly above what peers charge for the same procedure. No
single claim proves anything; the signal is deviation from a peer
distribution, and the output an SIU (special investigations unit) needs is
not a flag list but ranked provider cases with reason codes, evidence
lines, and dollars at issue. This project builds that chain: five detector
families plus provider peer-group z-scores, rolled into investigator-ready
cases scored 0–100.

Synthetic data only: every patient and provider is fictional (`PAT-000001`,
`PRV-001`), generated by a seeded simulator with planted, labelled
anomalies. No real PHI, no real claims, no production usage claimed. The
metrics are measured against those planted labels — they prove the
detectors work on known patterns, not performance on real payer data.

### Architecture

```mermaid
flowchart TD
    GEN["generator.py<br/>seeded synthetic claims<br/>normal billing + 5 planted<br/>anomaly types, labelled"] --> DET["detectors.py<br/>upcoding · duplicates · impossible day<br/>unbundling · amount outliers<br/>provider peer z-scores"]
    CODES["codes.py<br/>CPT-like catalogue: E/M levels,<br/>timed codes, unbundling groups<br/>ICD-10-like diagnoses"] --> DET
    STATS["stats.py<br/>mean · stdev · median · MAD<br/>robust z · proportion z<br/>(from scratch)"] --> DET
    DET --> FIND["Claim findings<br/>reason code + evidence<br/>+ $ exposure per finding"]
    DET --> PEER["Provider peer findings<br/>amount / units z-scores"]
    FIND --> SCORE["scoring.py<br/>one case per provider, 0–100<br/>noisy-or evidence · breadth<br/>volume · log exposure · peer deviation"]
    PEER --> SCORE
    SCORE --> CASES["Ranked cases<br/>severity low / medium / high / critical<br/>investigator evidence lines"]
    FIND --> MET["metrics.py<br/>precision / recall / F1<br/>per planted type"]
    CASES --> REP["report.py<br/>Markdown / JSON<br/>investigator report"]
    MET --> REP
```

| Module | Responsibility |
|---|---|
| `codes.py` | CPT-like procedure catalogue (E/M levels, timed codes, unbundling groups), ICD-10-like diagnoses |
| `generator.py` | Seeded synthetic claims: normal billing distributions + five planted anomaly types |
| `detectors.py` | Five detector families + provider peer z-scores; never reads the ground-truth label (there is a test for that) |
| `stats.py` | Mean/stdev/median/MAD/robust-z/proportion-z from scratch |
| `scoring.py` | Case ranking: noisy-or claim evidence, breadth, volume, exposure, peer deviation |
| `metrics.py` | Precision/recall/F1 per planted type and overall |
| `report.py` / `cli.py` | Markdown/JSON investigator report; `demo` command |

### How it works

**Detectors** (thresholds as stated in the README):

| Detector | Reason code | Signal |
|---|---|---|
| Upcoding | `UPCODING_PEER_DEVIATION` | Provider's level-5 E/M share vs same-specialty peers (leave-one-out peer rate, proportion z ≥ 4 and ≥15-point gap, ≥30 E/M claims) |
| Duplicate claims | `DUPLICATE_CLAIM` | Exact resubmission: same patient/provider/code/date/units/amounts; first occurrence is the original |
| Impossible day | `IMPOSSIBLE_DAY` | Timed services per provider-day exceed 16 plausible hours (units × minutes-per-unit per code) |
| Unbundling | `UNBUNDLING_COMPONENT_CODES` | ≥2 component codes for one encounter instead of the comprehensive code (e.g. 82947+82565+84132 instead of 80053) |
| Amount outliers | `AMOUNT_OUTLIER_PEER_Z` | Per-unit allowed amount vs procedure-code peers, robust median/MAD z ≥ 8 and >2× median |
| Provider peer z-scores | `PROVIDER_PEER_AMOUNT_ZSCORE`, `PROVIDER_PEER_UNITS_ZSCORE` | Provider's mean amount / mean units per code vs other providers billing that code (z ≥ 3) |

**Design choices worth noting (README):**

- **Robust statistics.** Amount outliers use median/MAD, not mean/stdev —
  the outliers themselves would inflate a standard deviation and hide.
  Zero-spread peer groups (fixed fee schedules) are handled explicitly:
  deviation from identical peers is extreme, not z=0.
- **Per-unit normalization.** Timed codes (97110, per 15 min) legitimately
  vary with units; comparing raw allowed amounts both hides outliers and
  flags honest multi-unit claims.
- **Leave-one-out peers.** A heavy upcoder is excluded from its own peer
  rate so it can't raise the bar it is measured against.
- **Exposure estimates.** Each finding carries dollars at issue: full
  allowed for duplicates, level-5-minus-level-3 delta for upcoding,
  component-total-minus-comprehensive for unbundling,
  amount-minus-peer-median for outliers.

**Case scoring.** Findings roll up into one case per provider, scored 0–100
from the strongest claim evidence (noisy-or combination of detector
weights), reason-code breadth, flagged volume and exposure (log-scaled),
and peer-group deviation — with severity bands (low / medium / high /
critical) and example evidence lines an investigator can act on, e.g.
`PRV-001 (family_medicine, score 85.9) — UPCODING_PEER_DEVIATION claim
CLM-000035 — Provider bills level-5 E/M on 66% of 88 visits vs 15% for
family_medicine peers (z=13.5).`

### Key algorithms

- **Leave-one-out proportion z-test for upcoding:** the suspect provider is
  removed from its own peer baseline before the z-score and percentage-point
  gap are computed, with a minimum-volume gate (≥30 E/M claims) so small
  denominators can't manufacture significance.
- **Median/MAD robust z for amounts:** outlier-resistant location and scale,
  per-unit normalized, with explicit zero-MAD handling for fixed-fee peer
  groups.
- **Noisy-or case scoring:** independent detector evidences combine as
  1 − Π(1 − wᵢ), so breadth across detector families raises a case score
  without any single weak signal dominating; exposure enters log-scaled so
  one huge claim can't swamp the ranking.
- **Label-blind detectors:** detectors never read the planted ground-truth
  label, enforced by a dedicated test — the evaluation can't leak.

### Measured metrics (seed 42, synthetic, from README)

8,946 claims across 56 providers, 880 planted anomalies, $118,034
estimated exposure. (Flagged count: the README's intro line says 924 claims
flagged; its per-type table below totals 931, and the overall
precision/recall/F1 are consistent with 931. Both figures are reported here
rather than silently picking one.)

| Anomaly type | Planted | Flagged | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| Upcoding | 219 | 246 | 0.890 | 1.000 | 0.942 |
| Duplicate claims | 120 | 120 | 1.000 | 1.000 | 1.000 |
| Impossible day | 200 | 222 | 0.901 | 1.000 | 0.948 |
| Unbundling | 231 | 233 | 0.991 | 1.000 | 0.996 |
| Amount outliers | 110 | 110 | 1.000 | 1.000 | 1.000 |
| **Overall** | **880** | **931** | **0.945** | **1.000** | **0.972** |

Recall is 1.000 across all five planted types; the precision cost is
concentrated exactly where a human investigator would expect it. The false
positives are instructive, not noise (README): upcoding flags a heavy
upcoder's *legitimate* level-5 visits too (27 of them) — once a provider's
level-5 share is extreme, claim-level separation of honest from inflated
visits isn't possible from billing data alone — and impossible-day flags
the honest claims that happen to share a provider-day with 20 planted
therapy sessions (22). That is the real precision/recall trade-off an SIU
triages; the case file carries the evidence either way, which is why cases
are provider-level with evidence lines rather than claim-level verdicts.

**Limitations (from README):** synthetic patterns are cleaner than real
fraud — real upcoding is subtler, duplicates often differ by a modifier or
a cent, and unbundling rules (NCCI edits) are far richer than the three
groups modelled here. Thresholds (z ≥ 4, 16-hour cap, 2× median) are tuned
on the synthetic set and would need calibration on adjudicated case
outcomes before any real use. No medical-necessity, eligibility, or
coordination-of-benefits checks — this is pattern detection over claim
lines, not claim adjudication.

### How to run

```bash
git clone https://github.com/shashank-builds-ai/claims-anomaly-detection
cd claims-anomaly-detection

# Full pipeline on synthetic data (no install needed)
python3 -m claims_anomaly.cli demo
python3 -m claims_anomaly.cli demo --seed 7 --top 5
python3 -m claims_anomaly.cli demo --format json --out report.json

# Tests
pip install pytest && python3 -m pytest -q
```

### Tests

43 tests (collection count; README states no count) across the generator
(determinism, all anomaly types planted, unique ids, synthetic identifiers
only, planted duplicates match an original, zero-anomaly config), detectors
(duplicate copy-not-original, near-duplicate rejection, triple submission,
impossible-day unit counting and per-provider scoping, unbundling edge
cases, upcoding volume gate and honest-provider rejection, per-unit amount
outliers, peer z-scores, label-blindness), and scoring/metrics (median/MAD,
robust-z outlier resistance, noisy-or, severity bands, case ranking,
peer-only providers still getting cases, end-to-end metrics, report
renderers, CLI markdown/JSON).

### Interview talking points (medical-side hiring angle)

- **Peer-relative detection is the payer-analytics core skill:** upcoding
  isn't "bills level 5 often," it's "66% vs 15% for same-specialty peers,
  z=13.5, leave-one-out so the suspect can't contaminate its own baseline."
  That sentence, with the minimum-volume gate, is the whole methodology in
  miniature.
- **Robust statistics because the outliers are the signal:** mean/stdev
  peer comparisons let extreme billers inflate the scale and hide inside
  it; median/MAD doesn't. Per-unit normalization and zero-spread
  (fixed-fee-schedule) handling are the follow-up details that show claims
  domain fluency.
- **Precision/recall as an SIU workload statement:** recall 1.000 on
  planted patterns at precision 0.945, with the false positives explained
  mechanistically (a heavy upcoder's legitimate level-5s; honest claims
  sharing an impossible day). Investigators triage cases, not claims —
  hence provider-level scoring with reason-code breadth and dollar
  exposure, ranked for a finite team.
- **Exposure dollars, not just flags:** every finding prices itself
  (duplicate = full allowed, upcoding = level-5-minus-level-3 delta,
  unbundling = components minus comprehensive), totalling $118,034 on the
  synthetic set. Payer leadership funds recovery, not detection counts.
- **Know what pattern detection isn't:** no medical-necessity, eligibility,
  or COB checks; NCCI edits are far richer than three unbundling groups;
  thresholds need adjudicated-outcome calibration. Stating that boundary
  unprompted is what separates FWA analytics from fraud accusation.

---

## Cross-cutting summary

| | FHIR pipeline | Clinical NLP de-id | Readmission predictor | Sepsis early warning | Prior-auth pipeline | Claims anomaly |
|---|---|---|---|---|---|---|
| Question it answers | Can we trust the feed that arrived? | Can we use the notes without exposing the patient? | Who bounces back in 30 days, and who do we call first? | Who is deteriorating now, without alarm fatigue? | Is this care documented well enough to approve? | Was what got billed what actually happened? |
| Core output | Quality report + de-identified bundle + cohort rows | De-identified note + structured entities | Calibrated risk + drivers + intervention list | Watch/warning/critical alert with reasons | Approve-ready packet or cited missing-evidence list | Ranked provider cases, reason codes, $ exposure |
| Explainability | Structured `Issue`s by category/path | Per-type PHI P/R; negation/experiencer labels | Exact log-odds drivers summing to score | Per-criterion score points + trend slopes in alert text | Policy citation (document, section, quote) per checklist item | Evidence lines with peer rates and z-scores |
| Privacy / safety boundary | Safe-Harbor-style de-id, keyed pseudonyms, date shifting | Safe Harbor categories, consistent surrogates, 90+ aggregation | Synthetic only; fairness slices before deployment thinking | Screening, not diagnosis; persistence + cooldown | No auto-denial path exists; refuse-to-guess routing | Pattern detection, not adjudication; label-blind detectors |
| Headline synthetic metric | 200/200 defects caught, 0 false positives | PHI P/R/F1 1.000 (6,528 spans, co-designed) | AUC 0.756, precision@top-decile 0.527, ECE 0.015 | 89.1% sensitivity pre-onset, 0.71 alerts/patient-day | 1.000 extraction/retrieval/decision (240 gold, template-generated) | Precision 0.945, recall 1.000, F1 0.972 (880 planted) |
| Tests | 58 | 58 | 56 | 54 | 54 | 43 |

**323 tests total** across the six projects, all pure Python with zero
runtime dependencies, all data synthetic, no PHI anywhere. Known
documentation gaps, stated rather than papered over: the claims README
states no test count (43 by `pytest --collect-only -q`) and its flagged
count differs between its intro line (924) and its table total (931); the
sepsis README's bare `pytest` command needs `PYTHONPATH=.` or an editable
install to collect from a fresh checkout. The two perfect scores (clinical
NLP, prior auth) are co-designed-generator measurements and are labelled as
such wherever they appear in this document.
