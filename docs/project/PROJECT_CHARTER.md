# Banking Intelligence Data Warehouse

## Business objective

Build a reproducible analytical warehouse for public US banking data. Enable analysts to compare institutions over time, trace metrics to their source, and explain changes in published results. Later releases will extend coverage to credit, capital, liquidity, funding, profitability, and macroeconomic analysis.

## Proposed MVP

Answer three questions for a documented cohort of FDIC-insured institutions over four consecutive available quarters.

1. How did assets and deposits change across the cohort?
2. How did deposit growth and the loan-to-deposit ratio differ by institution and quarter?
3. Can an analyst trace a published figure to the FDIC extract and rebuild it from the same inputs?

Use FDIC BankFind financial and institution data, subject to discovery. Include a classified metric catalog, one quarterly fact table, one institution dimension, and one dashboard. Keep system-wide conclusions outside the pilot until population coverage and reconciliation are demonstrated. FFIEC, FRED, regulatory liquidity ratios, and AWS are outside the MVP.

## Architecture hypothesis

Python ingests source extracts into Snowflake RAW. dbt stages the extracts and builds a representative manually modeled Hub, Link, and Satellite, a Business Vault transformation where a business rule warrants it, and the dimensional mart. Airflow runs an early ingestion-to-dbt slice, then gains scheduling, backfill, and recovery as required. Build and test on the implementation Mac using ARM64-compatible dependencies and a resource-conscious Compose setup.

Proposed ownership is Terraform for Snowflake databases, schemas, warehouses, roles, grants, and resource monitors. Python ingestion writes and audits raw batches into the landing objects defined by an agreed bootstrap process. dbt owns its transformation relations and Airflow owns orchestration. Record landing-object ownership and confirm boundaries in an ADR before provisioning.

## Definition of Done

Verify each task against its acceptance criteria in review and record the evidence. For the MVP, run a bounded batch and rerun it without duplicate business results. Preserve input vintages and distinguish reporting period from observation and load times. Demonstrate source-to-mart reconciliation, document exceptions, and reproduce a published result from a recorded batch. Run applicable tests, confirm cost controls, and publish documentation that contains only public data and safe examples.

The engineer implements each assignment. The lead maintains project records, provides conceptual guidance and hints, and reviews submissions. Cloud changes, major architecture decisions, and Git commits or pushes require explicit approval. Work in English.
