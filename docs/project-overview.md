# Project overview

A useful first reporting question is how much was sold by product category and customer country. Sales, category and location attributes appear in separate candidate tables. Joining them immediately could multiply sales if a product has several effective dates or a customer has several location records.

## Work backwards from the question

1. **Define the measure.** Confirm the currency, treatment of returns and meaning of `sls_sales`. Do not assume it equals price times quantity.
2. **Establish the grain.** Decide what one sales row represents. The local definition has an order number and product key but no declared line identifier. Repeated products on an order may be legitimate.
3. **Preserve the evidence.** Retain approved source versions and load identifiers so a discrepancy can be traced to a specific extract.
4. **Prove the joins.** Measure unmatched rows and compare sales totals before and after enrichment. Decide whether a report should use historical or current attributes.

These are design questions for future work. The [initializer](../scripts/init_database.sql) establishes namespaces. The [local table inventory](bronze-layer.md) shows which fields could support the analysis.

## Scope of verification

The review covered the tracked files and local working tree. SQL definitions establish intent only. No live database, source values, scheduled jobs or dashboard results were verified. The [tracker](progress-tracker.md) separates deliverables from proposed work.
