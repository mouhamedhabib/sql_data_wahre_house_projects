# Architecture

## One database, three schemas

The [initializer](../scripts/init_database.sql) creates `DataWarehouse` and three schemas. A schema groups objects and can serve as a permission boundary. Keeping layers together simplifies qualified references and local development. They share compute and the database recovery lifecycle. The script defines no layer-specific grants.

The design adapts the [medallion pattern](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion) to SQL Server. Each handoff should answer a different question.

| Layer | Question | Intended responsibility | Evidence |
| --- | --- | --- | --- |
| Bronze | What arrived? | Land source-shaped records with minimal changes | Schema, six local definitions and loader |
| Silver | Which values can we trust? | Parse dates, standardize codes and reconcile keys | Schema only |
| Gold | What should a report count? | Publish measures at a documented grain | Schema only |

Separate layers help when several reports reuse cleaning rules. They also add storage, latency and checks at each boundary. Without contracts and tests, schema names alone provide no quality guarantee.

## Where transformation happens

[ETL and ELT](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl) differ in where business transformations run. ETL could normalize CRM codes before SQL Server receives them. This suits data that must be filtered before storage, but replaying new rules may require another extract. ELT would load eligible records into Bronze and apply those rules in SQL Server. It supports reuse of landed data while increasing database workload and access-control requirements.

**Neither workflow is implemented end to end.** The local procedure implements the extraction and loading step. The Bronze-first flow follows ELT if Silver and Gold transformations run in SQL Server. Parsing a date during import does not establish a complete transformation pipeline. See the [pipeline design](data-pipeline.md).
