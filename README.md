# Careflow Shadow Claims

A local evaluation harness that replays synthetic care-agent workflows, scores provider time saved, flags unsafe patient-facing recommendations, and emits an audit packet for healthcare AI deployment reviews.

## Why This Exists

healthcare AI infrastructure needs deployment evidence that separates patient benefit, provider workload, and unsafe automation drift.

## What It Builds

- Replays synthetic `healthcare` and `infrastructure` cases against the project's evidence rules.
- Scores `healthcare_coverage`, `infrastructure_risk`, and `deployment_precision` so regressions are visible in CSV and JSON.
- Plants `healthcare drift` and `infrastructure gap` failures as negative controls.
- Writes citation-locked decision claims; unsupported claims fail verification.
- Exports a review dashboard and demo pack for `careflow-shadow-claims` without hosted services.

## Local Run

```bash
uv sync
uv run careflow-shadow-claims all
uv run pytest -q
uv run ruff check .
```

## Outputs

- `outputs/analysis.json`
- `outputs/scenario_report.csv`
- `outputs/decision_report.md`
- `outputs/evidence_packet.md`
- `outputs/domain_rubric.json`
- `outputs/failure_matrix.md`
- `outputs/trace_graph.mmd`
- `outputs/dashboard.html`
- `outputs/demo_pack.zip`

## Sources

- https://www.amigo.ai/about
- https://www.employbl.com/companies/Amigo-AI

## Boundary

This repository uses synthetic fixtures only. It has no credentials, no customer data, no outreach data, and no dependency on a hosted API.
