# SQL Server data warehouse

This learning project explores how to turn CRM and ERP extracts into consistent sales reporting data. The first milestone is a reproducible landing area. Later milestones cover customer identity, product history and reporting measures.

**Current state** - The repository includes [database initialization](scripts/init_database.sql) for SQL Server. Six Bronze table definitions were available locally during review in `scripts/bronze/ddl_bronze.sql`. The loader `scripts/bronze/proc_load_bronze.sql` is also present locally. Both files are untracked and excluded from this documentation release. A fresh clone provides schema setup only. No database deployment or successful import has been verified.

## Architecture

Solid arrows show schema creation and local imports. Dotted arrows show planned transformations and reporting.

```mermaid
flowchart LR
    W[(DataWarehouse)] --> B[bronze]
    W --> S[silver]
    W --> G[gold]
    C[CRM CSV] --> B
    E[ERP CSV] --> B
    B -.-> S
    S -.-> G
    G -.-> P[Power BI]
```

The stack uses SQL Server, T-SQL and a batch-aware client such as SQL Server Management Studio (SSMS) or sqlcmd. Git tracks the scripts and Markdown documentation. CSV ingestion exists locally. Power BI is planned.

## Setup and verification

> **Destructive reset** - The initializer forces existing sessions off `DataWarehouse`, rolls back active work and drops the database if present. Use only a disposable development instance. Skip initialization when inspecting existing work.

1. Clone this repository and open [scripts/init_database.sql](scripts/init_database.sql) in SSMS. Check the connected server and confirm that the database name is unused. Use an account authorized to create the database and schemas.
2. For a new disposable environment, execute the script in order with a client that recognizes `GO`. It starts in `master` and switches to `DataWarehouse`.
3. In an existing or newly initialized warehouse, run this read-only check.

```sql
USE DataWarehouse;
GO
SELECT s.name AS layer, COUNT(t.object_id) AS visible_tables
FROM sys.schemas AS s
LEFT JOIN sys.tables AS t ON t.schema_id = s.schema_id
WHERE s.name IN ('bronze', 'silver', 'gold')
GROUP BY s.name
ORDER BY s.name;
```

Initialization alone should return three schemas with zero tables each. The local Bronze DDL requires the correct database context and drops matching tables before recreating them.

### Local Bronze execution

Only in an isolated test database with both local scripts available, review the [six file mappings](docs/data-sources.md), server permissions and absolute paths first. Select `DataWarehouse`, apply the Bronze DDL once to empty targets and run the procedure definition in its own batch. `EXEC bronze.load_bronze;` then **truncates all six targets in sequence**. Check client messages and reconcile every table against its input. A normal return can hide an error.

## Repository guide

| Path | Contents |
| --- | --- |
| `scripts/` | Database initializer and placeholder |
| `datasets/` | Placeholder only. No distributable extracts |
| `tests/` | Placeholder only. No automated checks |
| `docs/` | Design and learning guides below |
| [LICENSE](LICENSE) | MIT license |

Start with the [project overview](docs/project-overview.md) and [architecture](docs/architecture.md). Compare the [source inventory](docs/data-sources.md) with the [Bronze definitions](docs/bronze-layer.md), then review the [pipeline](docs/data-pipeline.md) and [technical decisions](docs/technical-decisions.md). Use the [learning notes](docs/learning-notes.md) for design reviews.

## Limitations and roadmap

There are no verified source contracts, snapshots, persistent run logs or reconciliation tests. A failed replacement load could lose data unless publication is protected. First review and version the Bronze scripts separately, then test ingestion with approved fixtures. Add Silver transformations and Gold reporting models before connecting Power BI. See the [progress tracker](docs/progress-tracker.md) for acceptance criteria.
