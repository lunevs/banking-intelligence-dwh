# Risks and blockers

| Risk | Impact | Response and checkpoint |
| --- | --- | --- |
| Source revisions lack accessible vintages | Cannot reconstruct what FDIC published before the first extraction | Verify source behavior in TASK-001 and capture future extracts with observed times and provenance |
| Institution changes distort historical comparisons | Survivorship bias or incorrect joins | Profile joined cardinality and investigate inactive or changed institutions before expanding cohort |
| Metrics mix units, populations, or reporting periods | Misleading dashboards and failed reconciliation | Require citations, units, timing and aggregation rules in metric review |
| Snowflake usage exceeds budget | Unexpected spend | Agree budget before provisioning, propose smallest suitable warehouse with auto-suspend and monitor, explain chargeable actions before execution |
| ARM64 incompatibility or memory pressure | Local stack is unreliable | Verify image support and test a minimal Compose profile on the engineer's Mac |
| Windows workspace and Mac checkout diverge | Project documents drift from implementation | Confirm the canonical Git checkout at repository initialization |

No blocker prevents FDIC discovery.
