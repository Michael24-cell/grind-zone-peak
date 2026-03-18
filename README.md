# Adaptive Peak Engine

A pharmacokinetic calibration engine that learns when a medication peaks in an individual user based on subjective log data rather than relying solely on population averages.

The system combines weighted user input with pharmacokinetic priors to produce a stable, data-driven estimate of peak timing. It uses bucketing, decay weighting, and constrained optimization to balance real-world observations with known biological limits.

Built to explore adaptive modeling, signal extraction from noisy human data, and time-based system behavior.

---

## Problem

Published drug peak times (Tmax) are population averages. Individual variation is real and documented — Ritalin's second peak ranges from 3 to 10 hours depending on the person. Concerta's FDA label reports a standard deviation of ±1.8 hours around its 6.8-hour mean.

This engine takes a user's subjective feel-score logs and finds where their personal peak actually lands, using the pharmacokinetic default as a starting point that resists change until real data outweighs it.

---

## Inputs

A list of log entries, each with three fields:

| Field | Type | Description |
|---|---|---|
| `elapsed_hours` | float | Hours since dose at time of logging |
| `feel_score` | int (1–10) | Subjective feeling score |
| `timestamp` | string | ISO 8601 — used for recency sorting |

Plus a `drug` string: `ritalin`, `concerta`, `wellbutrin`, `lamictal`, `remeron`, or `lexapro`.

---

## Algorithm Overview

The engine runs seven steps in sequence:

**1. Bucketing** — Elapsed hours are snapped to the nearest 0.2-hour boundary (every 12 minutes). This groups entries that are close in time so minor logging differences don't create noise.

**2. Phantom anchors** — Eight synthetic entries are injected at the drug's published default peak, each with a feel score of 8. These act as a prior: real data must accumulate and agree before it can meaningfully shift the peak away from the pharmacokinetic default.

**3. Exponential decay weighting** — Entries are sorted oldest to newest. The newest entry gets weight 1.0, each older entry is multiplied by 0.88. Recent logs matter more because your response to a drug changes over time.

**4. Bucket aggregation** — Weighted feel scores are averaged within each 0.2-hour bucket. Each bucket gets one number: weighted average feel score at that elapsed time.

**5. Peak centroid detection** — The highest-scoring bucket is found. Any bucket within 85% of that score is included. A weighted centroid across those top buckets gives the detected peak time.

**6. Shift clamping** — The raw shift (detected peak minus default peak) is clamped to a per-drug maximum derived from published Tmax variability ranges. The engine cannot place your peak outside pharmacokinetically plausible bounds.

**7. Confidence scoring** — Two signals are averaged: how many logs exist (saturates at 30) and how many are high-feel entries of 7 or above (saturates at 10). Returns 0.0 to 1.0. Below 6 entries the engine returns uncalibrated.

---

## Flow

```
entries + drug
      |
      v
[1] bucket_elapsed()       — snap times to 0.2hr grid
      |
      v
[2] build_phantom_anchors() — inject 8 anchors at default peak
      |
      v
[3] apply_decay_weights()  — weight by recency (0.88 per step)
      |
      v
[4] aggregate_buckets()    — weighted avg feel per bucket
      |
      v
[5] detect_peak_centroid() — centre of mass of top buckets
      |
      v
[6] clamp_shift()          — cap shift to per-drug max
      |
      v
[7] compute_confidence()   — 0.0 to 1.0 score
      |
      v
{ shift, confidence, adjusted_peak, calibrated }
```

---

## Example Input

```python
entries = [
    {"elapsed_hours": 1.2, "feel_score": 6, "timestamp": "2024-01-01T09:00:00"},
    {"elapsed_hours": 1.4, "feel_score": 7, "timestamp": "2024-01-02T09:00:00"},
    {"elapsed_hours": 1.6, "feel_score": 9, "timestamp": "2024-01-03T09:00:00"},
    {"elapsed_hours": 1.8, "feel_score": 8, "timestamp": "2024-01-04T09:00:00"},
    {"elapsed_hours": 2.0, "feel_score": 7, "timestamp": "2024-01-05T09:00:00"},
    {"elapsed_hours": 1.6, "feel_score": 9, "timestamp": "2024-01-06T09:00:00"},
    {"elapsed_hours": 1.8, "feel_score": 8, "timestamp": "2024-01-07T09:00:00"},
]
```

---

## Example Output

```
shift              0.198
confidence         0.417
adjusted_peak      1.698
default_peak       1.5
entry_count        7
calibrated         True
```

The engine detected that this user's Ritalin peak lands about 12 minutes later than the published default. Confidence is moderate at 42% — it will increase as more logs accumulate.

---

## Limitations

**Subjective input.** Feel scores are self-reported. Logging mood is noisy — the same underlying drug level can produce different scores depending on sleep, stress, food, or expectation. The phantom anchors and decay weighting reduce but do not eliminate this noise.

**Minimum data requirement.** The engine requires at least 6 entries before calibrating. Early results (6–10 logs) should be treated as directional, not definitive.

**Single-peak assumption.** The centroid method finds one peak region. Drugs with bimodal curves (Ritalin LA has two distinct peaks) are simplified — the engine will find whichever peak dominates the user's high-feel logs, not both.

**No time-of-day awareness.** The engine works on elapsed hours since dose, not clock time. It does not account for circadian effects, tolerance accumulation across a day, or interactions with food or other medications.

**Not medical software.** This is a personal data tool built around published pharmacokinetic research. It does not constitute clinical guidance. Always follow prescriber instructions.

---

## Running the Example

```
python adaptive_peak_engine.py
```
