# Careflow Shadow Claims

A local evaluation harness that replays synthetic care-agent workflows, scores provider time saved, flags unsafe patient-facing recommendations, and emits an audit packet for healthcare AI deployment reviews.

![Careflow Shadow Claims working dashboard](outputs/project_working.svg)

## Why it exists

healthcare AI infrastructure needs deployment evidence that separates patient benefit, provider workload, and unsafe automation drift.

Most internal demos stop at a pretty chart. This repository is built around the harder part: a repeatable path from fixture, to failure, to evidence, to the operator action a serious team would actually trust.

## What is inside

- A deterministic replay harness tuned around healthcare, infrastructure, and deployment.
- Company-specific strategy code in `src/careflow_shadow_claims/strategy.py`, not just README-level customization.
- Citation-locked reports where every decision claim has to point back to a generated evidence ID.
- Two visual artifacts generated from the latest run: `outputs/project_working.svg` and `outputs/evidence_map.svg`.
- A portable demo pack with JSON, CSV, Markdown, HTML, SVG, and benchmark artifacts.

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
