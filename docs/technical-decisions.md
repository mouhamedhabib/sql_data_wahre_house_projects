# Technical decisions

## Choices visible in the scripts

| Choice | Benefit | Cost and review trigger |
| --- | --- | --- |
| Recreate the database for setup | Gives a learner a predictable empty starting point | Disconnects users and destroys existing work. Use migrations when data must survive |
| Separate schemas in one database | Makes ownership and processing stages visible in object names | Shared resources and recovery. Review grants before sharing access |
| Separate CRM and ERP tables | Keeps conflicting definitions visible until mapping rules are known | Consumers need a later integration layer |
| Typed Bronze columns | Exposes some conversion errors early | May discard source formatting. Revisit after profiling invalid dates and text lengths |

## Open decisions before loading

- **Refresh strategy.** Choose full replacement for complete snapshots when the batch fits the load window. An incremental feed requires stable keys, a change boundary, deletion handling and a late-arrival policy. Truncating a target for a delta file would discard unchanged records.
- **Publication boundary.** Use a common batch when reports require consistent customer, product and sales versions. Independent publication reduces lock duration but needs explicit freshness rules.
- **Recovery.** A rollback protects an uncommitted change. Correcting a bad batch after commit requires retained inputs or another recovery mechanism. Agree on retention and access before copying personal data.
- **Execution environment.** Prefer approved server-readable locations and narrowly scoped access. The local loader embeds six machine-specific paths. Externalize their common root and validate allowed locations. Keep environment settings separate from source control.

The [refresh design](data-pipeline.md) applies these choices to a complete snapshot. Revisit it when the delivery contract is known.
