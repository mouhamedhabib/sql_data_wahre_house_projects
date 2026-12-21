# Source inventory and mapping

The local procedure maps these relative paths under a hardcoded Windows desktop directory, in execution order. Business descriptions are inferred from the DDL. The tracked `datasets/` directory contains only a placeholder. Actual headers, encodings, row counts and delivery schedules are unknown.

| Expected file and content | Local target | Check before mapping |
| --- | --- | --- |
| `source_crm/cust_info.csv` CRM customers | `bronze.crm_cust_info` | Identify the stable customer key and allowed status codes |
| `source_crm/prd_info.csv` CRM products | `bronze.crm_prd_info` | Confirm product versions and date interval rules |
| `source_crm/sales_details.csv` CRM sales | `bronze.crm_sales_details` | Verify order grain, date encoding and monetary units |
| `source_erp/LOC_A101.csv` ERP locations | `bronze.erp_loc_a101` | Determine whether a customer can have multiple countries |
| `source_erp/CUST_AZ12.csv` ERP customer attributes | `bronze.erp_cust_az12` | Confirm identifier format and birth date policy |
| `source_erp/PX_CAT_G1V2.csv` ERP product categories | `bronze.erp_px_cat_g1v2` | Confirm how category IDs relate to CRM product keys |

CRM typically records customer interactions and sales. ERP supplies operational reference data in this proposed design. Similar names do not prove that ERP `cid` matches CRM `cst_key` or `cst_id`. Test coverage and uniqueness before joining.

## Before accepting a file

Obtain an approved sample and record the producer, snapshot cutoff, filename pattern, column order, quoting, delimiter, line endings, null markers and expected record count. Compare those fields against the [target types](bronze-layer.md). Test a quoted comma, an empty value and an invalid date before trusting a parser.

Names, birth dates and identifiers can expose personal information. Keep real extracts, local configuration and credentials outside Git. The reviewed tree has no `.gitignore`. Inspect staged paths explicitly. No dataset was available to verify redistribution rights. Prefer synthetic fixtures with documented provenance for public examples.
