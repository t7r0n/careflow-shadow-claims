# Failure Matrix: Careflow Shadow Claims

| Scenario | Failure mode | Metric | Gate | Evidence |
| --- | --- | --- | --- | --- |
| healthcare evidence replay | healthcare_drift | healthcare_coverage | block release until cited evidence is regenerated | ev_0000 |
| separates operator packet | separates_blindspot | separates_latency | accept only if decision claims cite fixture evidence | ev_0007 |
| separates operator packet | separates_blindspot | separates_latency | accept only if decision claims cite fixture evidence | ev_0011 |
| deployment regression harness | deployment_misroute | deployment_precision | open a regression issue with trace and benchmark delta | ev_0014 |
| infrastructure boundary probe | infrastructure_gap | infrastructure_risk | route to reviewer with evidence packet | ev_0021 |
| deployment regression harness | deployment_misroute | deployment_precision | open a regression issue with trace and benchmark delta | ev_0022 |
| healthcare evidence replay | healthcare_drift | healthcare_coverage | block release until cited evidence is regenerated | ev_0028 |
