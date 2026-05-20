# Operator Brief: Amigo AI

Amigo AI gets a local, deterministic pressure test around healthcare, infrastructure, and deployment. The useful part is not the dashboard; it is the repeatable evidence path from fixture to failure to operator action.

## Highest-leverage checks

- healthcare evidence replay -> block release until cited evidence is regenerated (healthcare_coverage, evidence ev_0000).
- separates operator packet -> accept only if decision claims cite fixture evidence (infrastructure_risk, evidence ev_0055).
- deployment regression harness -> open a regression issue with trace and benchmark delta (deployment_precision, evidence ev_0066).
- infrastructure boundary probe -> route to reviewer with evidence packet (separates_latency, evidence ev_0077).

## What makes this useful

The workflow is intentionally local and deterministic. A reviewer can run the same fixture set, inspect the evidence IDs, open the dashboard, and see exactly why a recommendation passed, went to review, or blocked.
