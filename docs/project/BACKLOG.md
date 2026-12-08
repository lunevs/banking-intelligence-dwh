# Product backlog

Status values are BACKLOG, READY, IN PROGRESS, IN REVIEW, BLOCKED, and DONE. Only one implementation task is active at a time. DONE requires verified acceptance criteria.

| ID | Epic | Priority | Status | Story or task | Dependency | Acceptance evidence |
| --- | --- | --- | --- | --- | --- | --- |
| TASK-001 | E1 | P0 | IN PROGRESS | As a risk analyst, I want to know which bank comparisons FDIC data can support | — | Reproducible source profile and three testable reporting questions |
| TASK-002 | E2 | P0 | BACKLOG | Establish the Git repository and reproducible local environment | TASK-001 | Clean ARM64 startup and documented dependency versions |
| TASK-003 | E3 | P0 | BACKLOG | Plan low-cost Snowflake infrastructure and ownership boundaries | TASK-002 | Reviewed Terraform plan, grants, and resource monitor design |
| TASK-004 | E4, E5, E8 | P0 | BACKLOG | Run a narrow FDIC ingestion and dbt staging slice through Airflow | TASK-003 and approved provisioning | Bounded successful run with traceable batches and repeatable results |
| TASK-005 | E6 | P1 | BACKLOG | Model institution and reporting history in the Raw Vault | TASK-004 | Reviewed manual Hub, Link, and Satellite with replay and correction evidence |
| TASK-006 | E7, E8 | P1 | BACKLOG | Publish a reconciled quarterly mart and exercise recovery | TASK-005 | Reviewed metric catalog, reconciliation results, and backfill evidence |
| TASK-007 | E9, E10 | P1 | BACKLOG | Release an analyst dashboard and engineering demo | TASK-006 | Dashboard, CI results, runbook, and reproducibility demo |
| TASK-008 | E6–E10 | P2 | BACKLOG | Expand coverage with FFIEC and FRED and prepare the portfolio release | TASK-007 | Source-specific profiling and staged integration with lineage and validation |

## Technical debt

No implementation debt has been recorded. Track accepted workarounds here with their impact and repayment trigger.
