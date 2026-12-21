# Bronze refresh

## Current local procedure

The untracked `scripts/bronze/proc_load_bronze.sql` defines `bronze.load_bronze` with no parameters. It centralizes the same full refresh for every caller. Use it only with complete snapshots. Delta files would replace all previous rows.

1. Inside one `TRY`, capture the batch start with `GETDATE()`. Process CRM then ERP in [file order](data-sources.md).
2. Start a table timer, print the target, truncate it and issue `BULK INSERT` directly into that table. Absolute Windows paths tie execution to a particular directory on the SQL Server host.
3. `FIRSTROW = 2` assumes one header row. A comma separates fields. No CSV-aware quoting option is specified, so test embedded commas. `TABLOCK` requests a table lock for bulk loading, which can improve throughput at the cost of concurrent access.
4. After each import, print `DATEDIFF(second, start, end)` for the truncate and import together. After all six, print total batch time. These values count second boundaries and can show zero for short operations. There is no durable log or source count comparison.
5. A caught error skips remaining work. `CATCH` prints the message, number and state without rethrowing or returning an explicit failure code. An orchestrator checking only for raised errors may report success.

There is no explicit transaction or rollback. Under autocommit, if the first ERP file is missing, the CRM tables may already contain new data, locations may be empty and the last two ERP tables may still contain prior data. No historical snapshot is retained by the procedure.

## Proposed recovery design

The following safeguards are future work.

```mermaid
flowchart TD
    A[Register run and source versions] --> B{All files accessible?}
    B -->|Yes| C[Bulk load staging tables]
    C --> D{Counts and quality checks pass?}
    D -->|Yes| E[Replace Bronze tables in one transaction]
    E --> F[Check targets and commit]
    F --> G[Record success and duration]
    B -->|No| H[Record failure and signal caller]
    D -->|No| H
    C -->|Import error| H
    E -->|SQL error| I[Roll back active transaction]
    F -->|Before commit failure| I
    I --> H
```

## Proposed procedure responsibilities

1. **Preflight.** A stored procedure could give operators one repeatable entry point. Assign a run ID, record UTC start time and verify the source manifest. Avoid hardcoded workstation paths. SQL Server needs access to the file under the effective security context. A path visible in the client may be unavailable on the server.
2. **Stage.** Use [BULK INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql?view=sql-server-ver17) to read each file into an isolated staging table. Match parsing options to the confirmed format and installed SQL Server version. Account for headers, rejected records and encoding. A successful statement alone does not establish completeness.
3. **Reconcile.** Compare source data records with staged and rejected counts per file. Require a documented reject policy. Check key coverage and control totals across the batch. Stop before publication if any required input fails.
4. **Publish.** A direct full load clears a target with [TRUNCATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/truncate-table-transact-sql?view=sql-server-ver17) and inserts the replacement rows. Under autocommit, a successful truncate followed by a failed bulk insert can leave an empty target. Independent commits can expose new customers alongside old sales. Instead, use one SQL Server transaction for all target truncations, inserts from validated staging and final checks. Commit only when the batch passes. Budget for locks, staging space and transaction log growth.
5. **Handle failures.** Wrap the work in [TRY/CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql?view=sql-server-ver17). In the handler, inspect transaction state, roll back any active procedure-owned transaction, persist error details and rethrow with `THROW`. Printing an error and returning normally can mislead a scheduler. Some failures, including broken connections, may bypass the handler. Reconcile unfinished runs independently.

## Operational evidence

Store run ID, file version, target, start and end times, expected and accepted rows, rejects, status and sanitized error details. Capture per-table and overall elapsed time with UTC timestamps and a millisecond difference. Compare timings for similar volumes. Client messages disappear unless captured.

Record the published batch ID atomically with target changes so a logging failure after commit can be distinguished from a failed load. Test by supplying a malformed final file and verifying that every prior target remains intact, the failure reaches the caller and a corrected retry reconciles.
