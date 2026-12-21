# Bronze layer

The local, untracked `scripts/bronze/ddl_bronze.sql` defines six tables under `bronze`. It has no `USE` statement. Each batch checks for a user table by name and drops it if present before creating its replacement. This rebuild loses existing rows and can leave a partially rebuilt schema if a batch fails. It is a development reset, distinct from a data refresh.

## Column inventory

Columns appear in declaration order. All tables use the `bronze` schema.

| Table | Columns and SQL Server types |
| --- | --- |
| crm_cust_info | `cst_id INT`, `cst_key NVARCHAR(50)`, `cst_firstname NVARCHAR(50)`, `cst_lastname NVARCHAR(50)`, `cst_marital_status NVARCHAR(50)`, `cst_gndr NVARCHAR(50)`, `cst_create_date DATE` |
| crm_prd_info | `prd_id INT`, `prd_key NVARCHAR(50)`, `prd_nm NVARCHAR(50)`, `prd_cost INT`, `prd_line NVARCHAR(50)`, `prd_start_dt DATETIME`, `prd_end_dt DATETIME` |
| crm_sales_details | `sls_ord_num NVARCHAR(50)`, `sls_prd_key NVARCHAR(50)`, `sls_cust_id INT`, `sls_order_dt INT`, `sls_ship_dt INT`, `sls_due_dt INT`, `sls_sales INT`, `sls_quantity INT`, `sls_price INT` |
| erp_loc_a101 | `cid NVARCHAR(50)`, `cntry NVARCHAR(50)` |
| erp_cust_az12 | `cid NVARCHAR(50)`, `bdate DATE`, `gen NVARCHAR(50)` |
| erp_px_cat_g1v2 | `id NVARCHAR(50)`, `cat NVARCHAR(50)`, `subcat NVARCHAR(50)`, `maintenance NVARCHAR(50)` |

The script declares no primary keys, foreign keys, explicit nullability, audit fields or indexes. Confirm actual nullability in the deployed environment. No table has a declared uniqueness guarantee.

## Local refresh

The separate `bronze.load_bronze` procedure replaces CRM customers, products and sales, then ERP locations, customer attributes and categories. It performs no business cleansing or row count checks. Each refresh overwrites the previous contents. See the [execution and failure paths](data-pipeline.md).

## What survives ingestion?

The layout keeps source-specific fields separate. Typed storage can change or reject input. An integer loses leading zeros, an invalid birth date may fail conversion and a 50-unit text column has finite capacity. An integer sales date can hold an impossible calendar date. Preserve approved original files under a retention policy if exact replay matters. No snapshot mechanism is present.

## Read-only validation example

After confirming the table exists in the intended database, compare the result with a producer count for the same snapshot.

```sql
SELECT COUNT_BIG(*) AS loaded_rows,
       COUNT_BIG(*) - COUNT_BIG(sls_cust_id) AS missing_customer_ids,
       SUM(CAST(sls_sales AS bigint)) AS sales_control_total
FROM bronze.crm_sales_details;
```

A duplicate can replace a missing row and leave the count unchanged. Also reconcile rejected records, compare totals in agreed units and investigate missing references. A missing customer ID is a signal to investigate before enforcing a rejection rule. No checks currently run automatically.

See the [source mapping](data-sources.md) and [procedure flow](data-pipeline.md) for the remaining ingestion work.
