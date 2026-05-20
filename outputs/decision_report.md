# Decision Report: Careflow Shadow Claims

A local evaluation harness that replays synthetic care-agent workflows, scores provider time saved, flags unsafe patient-facing recommendations, and emits an audit packet for healthcare AI deployment reviews.

## Evidence-Grounded Findings

CLAIM: deployment regression harness should `open a regression issue with trace and benchmark delta` because blocks=3 reviews=5 mean_severity=2.528. [EVID: ev_0066]
CLAIM: healthcare evidence replay should `block release until cited evidence is regenerated` because blocks=4 reviews=5 mean_severity=2.611. [EVID: ev_0000]
CLAIM: infrastructure boundary probe should `route to reviewer with evidence packet` because blocks=3 reviews=4 mean_severity=2.528. [EVID: ev_0077]
CLAIM: separates operator packet should `accept only if decision claims cite fixture evidence` because blocks=4 reviews=5 mean_severity=2.556. [EVID: ev_0055]
