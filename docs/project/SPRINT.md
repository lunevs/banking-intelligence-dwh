# Sprint 1

**Goal** · Establish which business questions the FDIC source can support and collect evidence for the first data model discussion.

**Capacity** · Approximately one week. TASK-001 is the sole assignment and is IN PROGRESS.

## TASK-001 — Define pilot reporting requirements and profile FDIC BankFind

**Epic** · E1 Business requirements and source exploration  
**Priority** · P0  
**Estimated effort** · 4–6 hours  
**Learning objectives** · Turn business questions into testable requirements. Validate source grain and candidate keys. Separate report dates from publication, revision, and retrieval dates.

**Business context** · A risk analyst needs comparable quarterly bank figures with traceable definitions. An incorrect reporting grain or population can distort comparisons even when the SQL is correct.

**Technical context** · FDIC publishes separate institution and financial endpoints with their own field definitions. A business key identifies a business entity, while a row key identifies a record at the dataset's grain. Test each endpoint independently before proposing a join. [FDIC API documentation](https://api.fdic.gov/banks/docs/)

### Requirements

1. Write three analyst questions. For each, specify the intended population, time grain, expected output, and one testable success condition.
2. Explore the institutions and financials endpoints. Use a bounded sample with at least three institutions and four consecutive reporting periods for financials. Record selection criteria, coverage gaps, and effective sample size.
3. Record each endpoint's observed grain, proposed key, documented coverage and reporting frequency, and what the sample actually covers. Report row, duplicate-key, and null-key counts. Check institution-to-financial join matches and any fanout.
4. Profile fields for assets, deposits, and loans. For each, cite the field definition and record units, frequency, aggregation rules across banks and time, and assumptions. Assess deposit growth and loan-to-deposit ratio with formulas, denominator handling, and limitations. Classify metrics as source-reported, calculated, proxy, or unsupported.
5. Look for documented revision or version behavior and capture any timestamps visible in the payload. Explain what history the extract can reconstruct and what remains unknown.

### Constraints

Use bounded public FDIC requests and local analysis. Record open questions and the evidence needed to close them. Keep credentials out of all examples and deliverables.

### Acceptance criteria

- Three testable business questions map to available fields or explicit data gaps.
- Both endpoints have reproducible request parameters, retrieval timestamps, and observed response counts. The financial sample targets three institutions across four consecutive periods, with any missing observations documented.
- The proposed grain, key, and join are supported by counts and evidence. Sample uniqueness and documented guarantees are distinguished.
- Candidate metrics have source citations, units, aggregation rules, and limitations. Revision findings distinguish documentation, observation, and open questions.
- The notes recommend an MVP cohort, reporting window, and metric set with reasons grounded in the profile.

### Deliverables

Write `docs/discovery/BUSINESS_REQUIREMENTS.md` and `docs/discovery/FDIC_SOURCE_PROFILE.md`. Include sanitized request parameters and small evidence tables in the profile.

### Recommended reading

- [FDIC BankFind API and endpoint definitions](https://api.fdic.gov/banks/docs/)
- [FDIC BankFind API 101](https://banks.data.fdic.gov/bankfind-suite/bulkData/api101)
- [FDIC Bank Data Guide](https://www.fdic.gov/bank-data-guide/bank-data-guide.pdf)

### Hints

Start with a small response and the corresponding FDIC field definitions. Group by your proposed row key and compare input and joined row counts. Before computing growth, check for a missing prior period and decide how to represent it.

### Review questions

1. What does one row represent in each endpoint, and what evidence would disprove your proposed key?
2. How would using current institution attributes affect a historical comparison?
3. How would you explain the difference between quarter-end balances and changes across quarters?

### Definition of Done

Submit both documents for review. The lead reproduces selected queries and checks the evidence against the acceptance criteria. After verification, close TASK-001 and begin interview practice with one question at a time.
