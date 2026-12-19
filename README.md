# RestoHost Quality Monitoring System

Quality monitoring for an LLM voice agent that answers phone calls for a restaurant group (Baires Grill: BG Las Olas, BG Doral, BG Brickell).

The system generates synthetic calls with an LLM, classifies each call's failures in three layers (deterministic rules → LLM judge → human-review policy), computes quality KPIs and alerts in real time, and shows everything in a monitoring dashboard.

---

## Why it is built this way

- **Three-layer classifier.** Deterministic rules (R01–R10) always run: they are fast, free and predictable. The LLM judge only runs when the rules are inconclusive (confidence < 0.85 or a marker that needs reading the conversation). A human-review policy (H1–H9) then decides which calls a person should check. Without an LLM (CI, tests) the system falls back to the rules and sends ambiguous cases to human review.
- **The LLM is never trusted blindly.** When rules and LLM agree, confidence is the max of both. When they disagree, the LLM label wins but confidence is capped at 0.50 (grey zone). When the rules were weak, the LLM label is capped at 0.80.
- **Human review where errors are costly.** Besides the standard rules, H8 sends any error label with confidence < 0.55 to review (a missed real error costs more than an extra review), and H9 flags silent unnecessary transfers before they show up as operational cost.
- **`silent_error_ratio`.** Share of errors that are *wrong information* or *incomplete tasks* where the customer showed no frustration. These are the agent's blind spot: complaint-based metrics (NPS, reviews) never see them, yet they have real impact (unconfirmed bookings, customers sent to a closed restaurant). A high ratio means the agent fails in ways nobody notices.
- **Synthetic data with a purpose.** 60% of generated calls contain a failure, rotating through 7 failure types so short demos still trigger metrics and alerts; few-shot prompts use 4 examples sampled from 20 annotated real calls.

Full design rationale, known limitations and next steps (in Spanish): [DECISIONS.md](./DECISIONS.md).

---

## Setup

Requires **Python 3.10+** (the code uses PEP 604 syntax: `str | None`). Tested with 3.13.

```bash
cd restohost-monitor
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then fill in GROQ_API_KEY
```

`.env` must contain:

```
GROQ_API_KEY=gsk_...
GROQ_MODEL=llama-3.3-70b-versatile   # optional, this is the default
GENERATOR_BATCH_SIZE=5               # optional
GENERATOR_TEMPERATURE=0.9            # optional
```

---

## How to run

### Batch mode (sequential)

Generates N calls, classifies them and computes metrics, one step after the other:

```bash
python main.py --mode batch --n 30
```

### Stream mode (parallel processes)

Starts the generator, classifier and metrics engine as separate processes. Each module reads the previous module's JSONL file as it grows:

```bash
python main.py --mode stream --n 30
```

### Skip the generator with your own calls

If you already have calls (a `.jsonl` or `.json` file of valid `CallRecord`s), go straight to the classifier and metrics with `--input-calls`:

```bash
python main.py --mode batch --input-calls path/to/my_calls.jsonl
python main.py --mode stream --input-calls path/to/my_calls.jsonl   # the classifier tail-follows the file
```

With `--input-calls`, `--n` is ignored and the generator does not run. Records must validate against the schema in `shared/models.py` (same format as `data/calls_seed.json`).

### Dashboard

In another terminal:

```bash
streamlit run dashboard/app.py
```

Then open `http://localhost:8501` and click **Start**.

### Run modules one by one

```bash
python -m generator.cli --n 20 --out data/generated_calls.jsonl
python -m classifier.cli --input data/generated_calls.jsonl --output data/classified_calls.jsonl
python -m classifier.cli --input data/generated_calls.jsonl --output data/classified_calls.jsonl --stream
python -m metrics.cli --batch
```

---

## Tests

```bash
python3 -m pytest generator/tests/ classifier/tests/ metrics/tests/ dashboard/tests/ -v
```

Tests do not need `GROQ_API_KEY`: the classifier runs offline (layer 1 only, no LLM).

---

## Project structure

```
restohost-monitor/
├── main.py                     # Pipeline orchestrator
├── requirements.txt
├── .env.example
├── DECISIONS.md                # Design decisions (Spanish)
│
├── data/
│   ├── calls_seed.json         # 20 annotated real calls
│   ├── generated_calls.jsonl   # Synthetic calls (created at runtime)
│   ├── classified_calls.jsonl  # Classifications (created at runtime)
│   ├── alerts.jsonl            # Fired alerts (created at runtime)
│   ├── current_metrics.json    # Current metrics snapshot (created at runtime)
│   └── review_state.json       # Human-review state (created at runtime)
│
├── shared/                     # Shared models, enums and utilities
│   ├── models.py               # CallRecord, Classification, Alert, MetricsSnapshot, ReviewState
│   ├── enums.py                # ErrorType, OutcomeCategory, Priority, AlertSeverity, ...
│   ├── constants.py            # SMS_EXPECTED_MAP, THRESHOLDS
│   ├── llm_client.py           # Groq wrapper with JSON mode and backoff
│   └── io.py                   # append_event(), read_all(), tail_follow()
│
├── generator/                  # Module 1: synthetic call generation
├── classifier/                 # Module 2: three-layer classification
│   ├── rules.py                # Layer 1: rules R01–R10
│   ├── llm_classifier.py       # Layer 2: LLM analysis
│   └── human_review.py         # Layer 3: human-review policy H1–H9
├── metrics/                    # Module 3: KPIs and alerts
│   ├── kpis.py                 # resolution_rate, error_rate, silent_error_ratio, ...
│   └── alerts.py               # check_alerts(), ALERT_RULES, 300 s dedup
└── dashboard/                  # Module 4: Streamlit dashboard
```

## Pipeline

```
calls_seed.json
       │
       ▼
[generator] ──► generated_calls.jsonl
                        │
                        ▼
               [classifier] ──► classified_calls.jsonl
                                         │
                                         ▼
                                  [metrics engine] ──► current_metrics.json
                                                   └──► alerts.jsonl
                                                            │
                                                            ▼
                                                     [dashboard]
```

In stream mode the modules run in parallel and each one `tail_follow()`s the previous module's JSONL file.
