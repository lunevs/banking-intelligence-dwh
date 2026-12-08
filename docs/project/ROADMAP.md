# Roadmap

Use approximately one-week sprints. Milestones are ordered by evidence and dependencies. Each may take more than one sprint.

| Milestone | Epics | Exit evidence |
| --- | --- | --- |
| M1 — Source and requirements | E1 Business requirements and source exploration | Reviewed FDIC profile, pilot population and period, candidate metric definitions, and open questions |
| M2 — First end-to-end run | E2 Environment and Snowflake, E3 Terraform, E4 ingestion, E5 dbt, E8 Airflow | Reproducible ARM64 setup, approved low-cost Snowflake configuration, and a small Airflow run that loads FDIC data and executes tested dbt staging |
| M3 — Historical reporting | E6 Data Vault, E7 Business Vault and marts, E8 Airflow | Manual Hub, Link, and Satellite with replay and correction behavior demonstrated, plus a reconciled quarterly mart and a bounded backfill |
| M4 — MVP release | E9 BI, E10 production readiness | Dashboard, CI checks, runbook, lineage, and reproducibility demo |
| M5 — Additional sources and portfolio release | E6, E7, E8, E9, E10 | Incremental FFIEC and FRED integration, broader risk analysis, cost and performance findings, public repository, presentation, and interview practice |
