# XC Archives Engine

## Overview

XC Archives Engine is a research and verification workflow for reconstructing and preserving historical high school cross-country records. The initial pilot targets Cleveland STEM High School in Seattle.

The system separates source claims, proposed identities and extracted values from reviewer-approved results. The planned implementation includes a revision-aware, offline-testable pipeline for importing incomplete listings and correcting disputed performances.

## Project Status

- **Stage:** Initial design and development.
- **Pilot:** A single-school, single-sport workflow for Cleveland STEM High School.
- **Planned deliverables:** Typed parsing, evaluated model extraction, async processing, durable recovery, human review and revision-aware rankings.
- **Environment:** No dependencies, services or CI workflows are configured yet.

## Getting Started

### Prerequisites

- Git
- Python 3.15
- uv

### Setup

1. Read the [pilot and learning plan](docs/pilot.md) and [engineering plan](docs/architecture.md).
2. Review the [research rules](docs/research.md) before implementing extraction or verification behavior.
3. Try the [incomplete-team fixture](fixtures/incomplete-team.json) and [synthetic example](fixtures/example.json).
4. Follow the [evaluation protocol](docs/evaluation.md) when preparing development cases and independent held-out evaluations.
5. Use `main` as the default branch and review staged changes before committing.

## Research and Data Privacy

Keep restricted research documents, raw model responses, held-out evaluation labels and credentials outside version control and synchronized directories. Git ignore rules do not prevent synchronization.

Keep any remote repository private until a publication review has been completed.

Use synthetic data in public demos and tests. Preserve source precision, uncertainty and conflicting evidence; do not promote a model result or extracted claim to a verified fact without review. Record permission separately for storage, model processing and redistribution.

## Documentation

- [Pilot and learning plan](docs/pilot.md)
- [Engineering architecture](docs/architecture.md)
- [Research rules](docs/research.md)
- [Evaluation protocol](docs/evaluation.md)
- [Workbook mapping](docs/workbook-map.md)
- [Acceptance cases](docs/acceptance-cases.md)
- [Season playbook](docs/season-playbook.md)
- [Long-term vision](docs/vision.md)

