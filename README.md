# Careflow Shadow Claims

A local evaluation harness that replays synthetic care-agent workflows, scores provider time saved, flags unsafe patient-facing recommendations, and emits an audit packet for healthcare AI deployment reviews.

![Careflow Shadow Claims working dashboard](outputs/project_working.svg)

## Why it exists

healthcare AI infrastructure needs deployment evidence that separates patient benefit, provider workload, and unsafe automation drift.

The project is intentionally built as a local replay harness instead of a slide. It creates fixtures, plants realistic failure modes, produces citation-locked evidence, and turns the result into a dashboard a reviewer can inspect without credentials or hosted services.

## What is inside

- Deterministic fixture generation for the company-specific risk surface.
- Strategy code in `src/careflow_shadow_claims/strategy.py` with project-specific scoring and visual evidence.
- Citation-locked reports where every decision claim points to a generated evidence ID.
- Two regenerated visual artifacts: `outputs/project_working.svg` and `outputs/evidence_map.svg`.
- A portable demo pack with JSON, CSV, Markdown, HTML, SVG, benchmark, and test artifacts.

![Careflow Shadow Claims evidence map](outputs/evidence_map.svg)

## Signals it measures

- `healthcare coverage`
- `infrastructure risk`
- `deployment precision`
- `separates latency`

## Failure modes it plants

- healthcare drift
- infrastructure gap
- deployment misroute
- separates blindspot

## Run it locally

```bash
uv sync
uv run careflow-shadow-claims all
uv run pytest -q
uv run ruff check .
```

## Outputs worth opening

- `outputs/dashboard.html`
- `outputs/project_working.svg`
- `outputs/evidence_map.svg`
- `outputs/operator_brief.md`
- `outputs/decision_report.md`
- `outputs/strategy_model.json`
- `outputs/demo_pack.zip`

## Sources

- https://www.amigo.ai/about
- https://www.employbl.com/companies/Amigo-AI

## Boundary

Everything runs locally against synthetic fixtures. There are no credentials, no customer records, no outreach files, and no hosted API dependency.
