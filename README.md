# Synthetic Data Lineage

Trace synthetic data back to generation policy, source class, and contamination risk.

> Version: 2.0.0 | Runtime: Python | License: MIT | Status: production-oriented v2 foundation

## Problem

Synthetic data is often treated as clean by default, even when it can memorize source data, launder licensing problems, or contaminate evals.

## What this project solves

A lineage checker that documents generation prompts, source classes, privacy tests, train/eval separation, and release constraints.

Synthetic Data Lineage is now Python-first. It ships as a dependency-free Python package and CLI that validates a domain-specific JSON packet, emits actionable findings, and gives contributors a practical foundation for adapters, datasets, evals, and workflow integrations.

## Quick start

```bash
python3 -m unittest discover -s tests
python3 -m synthetic_data_lineage.cli sample
```

Analyze your own packet:

```bash
python3 -m synthetic_data_lineage.cli ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | python3 -m synthetic_data_lineage.cli
```

## Example packet

```json
{
  "dataset": {
    "name": "synthetic-tickets",
    "records": 10000
  },
  "generation": {
    "model": "local-llm",
    "promptPolicy": "no_pii"
  },
  "privacy": {
    "nearestNeighborChecked": true,
    "evalOverlapChecked": false
  }
}
```

## Library usage

```python
from synthetic_data_lineage import analyze

report = analyze({
  "dataset": {
    "name": "synthetic-tickets",
    "records": 10000
  },
  "generation": {
    "model": "local-llm",
    "promptPolicy": "no_pii"
  },
  "privacy": {
    "nearestNeighborChecked": True,
    "evalOverlapChecked": False
  }
})
print(report["summary"])
```

## v2 behavior

- Python-first CLI and importable library.
- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Runs fully offline with no API keys and no network access.

## Contribution map

- Add membership inference plugins.
- Add benchmark contamination checks.
- Add DVC integration.
- Add privacy report templates.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.
