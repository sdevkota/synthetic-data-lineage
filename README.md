# Synthetic Data Lineage

Trace synthetic data back to generation policy, source class, and contamination risk.

> Version: 1.0.0 | License: MIT | Status: production-oriented v1 foundation

## Problem

Synthetic data is often treated as clean by default, even when it can memorize source data, launder licensing problems, or contaminate evals.

## What this project solves

A lineage checker that documents generation prompts, source classes, privacy tests, train/eval separation, and release constraints.

Synthetic Data Lineage ships as a small, dependency-free CLI and library. It validates a domain-specific JSON packet, emits actionable findings, and gives contributors a concrete surface for adding adapters, richer checks, schemas, and integrations.

## Who it is for

Data scientists, ML platform teams, benchmark maintainers.

## Quick start

```bash
npm test
npm start -- sample
```

Analyze your own packet:

```bash
synthetic-data-lineage ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | node src/cli.js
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

```js
const { analyze } = require("./src/index.js");

const report = analyze({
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
});
console.log(report.summary);
```

## v1 behavior

- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Suggests next actions and contributor extension points.
- Runs fully offline with no API keys and no network access.

## Contribution map

Good first contributions:

- Add membership inference plugins.
- Add benchmark contamination checks.
- Add DVC integration.
- Add privacy report templates.

Larger contributions:

- Add a JSON Schema and compatibility tests.
- Build import/export adapters for popular AI frameworks.
- Add real-world fixtures from public, non-sensitive examples.
- Improve scoring with transparent, documented heuristics.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.

## GitHub Pages

The marketing site lives in `site/index.html`. Enable GitHub Pages from the `site` folder or use the included Pages workflow after publishing.

## Security

This project does not process secrets by default. If you build adapters that touch production systems, keep least privilege, explicit consent, and auditable logs in the design.
