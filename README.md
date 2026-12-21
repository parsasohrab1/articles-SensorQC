
# articles-SensorQC

Water-quality **sensor QC** and **drift alarms** on USGS NWIS daily values (DV) for temperature, dissolved oxygen, specific conductance, and turbidity — supporting trustworthy hydrologic use of continuous water-quality records.

**Author:** Mohammad Parsa Sohrabi (محمد پارسا سهرابی)  
**Affiliation:** Petro Pala Toos, Tehran, Iran; Parsa International Group, Istanbul, Türkiye

## Maturity (honest)

**Level:** maturity level **5** — integrated QC stack exercised on **operational USGS NWIS DV records** (2019–2024, four gauging sites), not synthetic series. Validation includes temporal hold-out on primary sites, leave-one-site-out generalisation, an independent external site (09380000), and rolling operational replay (latency and failure accounting).

**Not claimed:** Certified USGS fault labels, regulatory sign-off, or live deployment on agency telemetry buses.

| Evidence block | Status |
|----------------|--------|
| Relevant environment (NWIS DV, multi-year, multi-site) | ✅ |
| Download + preprocess reproducible | ✅ `scripts/download_data.py` |
| Model train/infer + alerts (production path = isolation forest) | ✅ |
| Temporal hold-out vs union-drift and qualifier baselines | ✅ `results.json` → `baseline_metrics` |
| Leave-one-site-out | ✅ |
| Second independent site (09380000) | ✅ |
| Operational rolling replay + latency | ✅ (see `replay_failures` when windows are sparse) |
| Unit tests + one-command run | ✅ |
| Weak-label QC metrics | ⚠️ Daily DV mostly `A` qualifiers; metrics use **extreme residual** weak labels — not ground-truth faults |

## Distinct from LeakGraph

**LeakGraph** manuscripts (e.g. ENVSOFT-D-26-04512, BattLeDIM L-Town **simulated** distribution-system leak localisation) are a different study. **SensorQC** operates on **real NWIS water-quality** daily values and targets hydrologic data stewardship (QC/drift before model calibration), not hydraulic leak isolation on synthetic networks.

## Quick start

```bash
python3 -m pip install -r environment.lock
pip install -e .
python3 scripts/run_all.py
python3 -m pytest -q
```

## Data (real, public)

| Source | Sites | Period | Parameters |
|--------|-------|--------|------------|
| [USGS NWIS DV](https://waterservices.usgs.gov/nwis/dv/) | 14211720, 01651800, 07374000 (train/val); **09380000** (external) | 2019-01-01 – 2024-12-31 | 00010, 00300, 00095, 63680 |

Download: `python3 scripts/download_data.py`

## Pipeline

| Step | Module |
|------|--------|
| Ingest | `src/sensorqc/ingest.py` |
| Features + IsolationForest + drift | `src/sensorqc/model.py` |
| Temporal hold-out, LOSO, external site | `src/sensorqc/evaluate.py` |
| QC alert JSONL | `src/sensorqc/alerts.py` |
| Rolling replay (latency / failures) | `src/sensorqc/operational.py` |

Outputs: `results/results.json`, `results/qc_alerts.jsonl`, `results/operational_replay.json`, `figures/`.

See `results/results.json` for numeric metrics after `run_all`.