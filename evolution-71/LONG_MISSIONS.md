# Long-Horizon Missions

Five missions executed with real E68 workers, dependencies, cross-field recompute verification and v5 evidence:

| Mission | Deliverable | Acceptance |
|---|---|---|
| Software engineering | defect, patch, test result | patch line + real pytest pass |
| Security review | findings + classification | PASSWORD/eval findings, security label |
| Research synthesis | claims + contradiction + summary | 4 claims, 1 contradiction, no authority |
| Data intelligence | CSV statistics | rows=4, mean=25, count=4 |
| Infrastructure reliability | findings + recovery plan | ERROR + DEGRADED detected |

All five accepted (`artifacts/e71/long-missions.json`). Fixtures are local and labelled; no external research or
production system was touched.
