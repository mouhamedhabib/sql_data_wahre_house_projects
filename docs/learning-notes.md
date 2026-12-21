# Learning notes

Use a sales report to connect design vocabulary to decisions that can be tested.

| Concept | Purpose and practical example | Trade-off or review question |
| --- | --- | --- |
| Data warehouse | Integrates business data for analysis. Combine sales and product categories to compare revenue over time | Historical answers require explicit retention and consistent definitions |
| OLTP and OLAP | Transaction processing records individual orders. Analytical processing scans many orders to summarize a quarter | Separating workloads protects operational writes but introduces refresh delay |
| ETL and ELT | Extract, transform, load cleans before landing. Extract, load, transform can standardize country codes in Silver | Choose based on where raw values may reside and where compute is available |
| Medallion architecture | Bronze lands records, Silver resolves meaning and Gold serves reports. Convert sales dates before aggregating by month | Extra copies need maintenance and clear acceptance criteria |
| Database and schema | A database manages storage and recovery. A schema names and groups objects such as `bronze.crm_prd_info` within it | A separate schema does not provide independent recovery |
| Ingestion | Moves external records into managed storage. Parse a customer file against an agreed column order | A changed header or delimiter can invalidate an entire batch |
| Full and incremental loads | Replace a complete snapshot or apply changes since a checkpoint. A nightly order delta needs update and delete rules | Full loads reread unchanged rows. Incremental loads complicate retries and late corrections |
| BULK INSERT | SQL Server reads many file records in one operation, useful for recurring exports | Verify server access, parsing and rejected rows |
| Stored procedure | A named database routine can coordinate all six imports for one run | Shared execution logic needs explicit transaction ownership and failure signaling |
| Data validation | Tests completeness and meaning. Compare sales totals and identify missing customers | Equal counts can hide offsetting errors. Rules need business owners |
| Traceability | Links a report result to source versions and processing runs | Logs add storage and can expose sensitive values |
| Reprocessing | Reruns retained inputs after a rule changes, such as a corrected date parser | Repeating the same batch must avoid duplicate rows and preserve audit evidence |

## Practice reviewing an AI-generated loader

Ask the agent to state the input grain, file contract and expected behavior when the last file fails. Require evidence for three cases.

- A quoted delimiter survives parsing and the correct fields reach the target.
- One duplicate and one missing row preserve the count but fail a key reconciliation check at the agreed grain.
- A failed refresh preserves the last published batch. Replaying a corrected file set produces one consistent result and a separate audit entry.

Compare the proposed implementation with the [local DDL](bronze-layer.md). Reject assumptions about unique keys, date encodings or source paths until supported by data contracts.
