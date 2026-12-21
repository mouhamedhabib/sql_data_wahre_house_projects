# Progress tracker

Status reflects repository evidence. COMPLETED means the stated artifact exists. IN PROGRESS indicates partial work. PLANNED identifies proposed work. BLOCKED identifies a missing prerequisite for the named activity.

| Deliverable | Status | Evidence or next acceptance check |
| --- | --- | --- |
| Database and schema initialization script | COMPLETED | [Initializer](../scripts/init_database.sql) defines the database and three schemas. Execution unverified |
| Bronze table definitions | IN PROGRESS | Six local definitions. Review types and publish separately before relying on a fresh clone |
| Real extract reconciliation | BLOCKED | No approved CSVs, file contracts or producer counts available in the repository |
| Local Bronze ingestion | IN PROGRESS | Procedure defines six full loads, console timing and error messages. Source files and execution remain unverified |
| Durable run logging and recovery | PLANNED | Demonstrate successful import, rollback, error propagation and retry using synthetic fixtures |
| Automated validation | PLANNED | Replace reliance on manual checks with repeatable count, key and total comparisons |
| Silver transformations | PLANNED | Confirm key mappings and test date parsing, code normalization and duplicate handling |
| Gold reporting model | PLANNED | Define fact grain, dimension history and measures. Reconcile with Silver |
| Power BI | PLANNED | Verify report filters and totals against approved Gold queries |

## Next milestone

Review and version the local Bronze DDL and procedure in a separate implementation change. Agree on one CRM customer file contract and create synthetic valid and malformed inputs. Test the current failure behavior in isolation, then prove that the proposed [refresh workflow](data-pipeline.md) preserves the last good data on failure before extending it to the other five tables. Real data validation remains dependent on approved extracts.
