# Sales & Marketing Data Model (Power BI)

A Power BI data modeling project that consolidates sales orders, order fulfillment, inventory, sales targets and marketing campaign data into a star-schema model. The source data comes from an Excel workbook with 23 sheets, which is reshaped into 12 fact and dimension tables, a security table and a measures table.

## Project Goals

- Combine data from multiple operational sources into one consistent model.
- Organize the data into fact and dimension tables for accurate reporting.
- Provide a shared date dimension for time-based analysis across sales, targets and inventory.
- Enforce row-level security so each user only sees the data they are allowed to see, based on their email.

## Repository Contents

| File | Description |
|---|---|
| `project_datamodel.pbix` | Power BI data model |
| `dataset.xlsx` | Source data (23 sheets) |

## Data Source

The model is loaded from `dataset.xlsx`. The sheets fall into the groups below.

| Domain | Sheets |
|---|---|
| Sales | `ORDERS_2025`, `ORDERS_2026`, `dim_order`, `order_line_items` |
| Finance | `INVOICES`, `invoice_lines`, `payments`, `exchange_rates`, `sales_targets` |
| Customers | `CUST_MASTER`, `customer_contacts`, `user_details`, `Address` |
| Products & inventory | `products`, `subcategories`, `inventory` |
| Geography & logistics | `cities`, `regions`, `shipments`, `Sheet1` |
| Marketing | `CAMPAIGN_LOG`, `campaign_skus` |
| Security | `security` |

## Data Model

The model follows a star-schema design with 14 tables.

### Fact tables

| Table | Purpose |
|---|---|
| `fact_sales` | Sales at order-line level (including line total) |
| `fact_sales_targets` | Monthly revenue targets |
| `fact_inventory` | Inventory units |
| `fact_campaign_spend` | Marketing campaign spend and performance |
| `fact_promotion_coverage` | Promoted products per campaign |
| `fact_order_process` | Order process and fulfillment tracking |

### Dimension tables

| Table | Purpose |
|---|---|
| `dim_date` | Date dimension with a Year > Quarter > Month hierarchy |
| `dim_customer` | Customers, including their region |
| `dim_product` | Product catalog |
| `dim_geo` | Geography (cities and regions) |
| `dim_campaign` | Marketing campaigns |
| `dim_order_flags` | Order attributes and flags |

### Other tables

| Table | Purpose |
|---|---|
| `security` | Maps user emails to regions, used for row-level security (connected to `dim_customer`) |
| `_measures` | Holds the model's DAX measures |

## Relationships

- All relationships are **one-to-many (1:*)**, going from a dimension (the "one" side) to a fact table (the "many" side).
- Relationships always run from a dimension to a fact. Facts are never connected directly to each other.
- A fact table that is not directly connected to a particular dimension is analyzed through a **shared dimension** that both facts connect to (for example `dim_date`).

## Validation

The report visuals in the project file are not a finished dashboard. They were built as test visuals to check the data while the merges were being done in Power Query. After each merge, the totals in these visuals were compared to confirm that the merge did not change the numbers (for example by duplicating or dropping rows).

This check caught an issue during the creation of the `dim_product` dimension, where a merge was breaking the results. The merge was then corrected in Power Query.

## Data Preparation

Power Query was used to prepare the data before modeling:

- Cleaning the raw data (removing test and duplicate records, fixing data types, handling missing values).
- Creating IDs and keys so that dimension and fact tables can be related.
- Reshaping tables where needed to fit the star-schema design.

## Row-Level Security

Row-level security (RLS) is built on the `security` table, which maps each user email to a region.

- The `security` table is connected to the `dim_customer` dimension.
- The security filter flows from `dim_customer` to the fact tables, so each user only sees the data of the customers in their region, based on the email they sign in with.
- Regions: North America, Europe, Asia Pacific, Latin America, Middle East.

## Source Data Notes

Points in the raw workbook that are worth knowing:

- `ORDERS_2025` and `ORDERS_2026` hold orders for different years and have slightly different column sets (the 2025 sheet has extra `LegacyRef` and `SourceFile` columns).
- `Sheet1` is an exact copy of `shipments`.
- The `products` sheet contains a test row (`ZZZ-000`, "DO NOT USE") and two product names that appear twice with different codes.
- `CUST_MASTER` contains a test account (`9999`).
- `inventory` is in wide format, with one column per month of 2025.
- `subcategories` stores category and subcategory in one column, separated by `|`.
- `campaign_skus` stores promoted SKUs as a comma-separated list per campaign.
- Some shipments have no delivery date yet.

## How to Use

1. Open `project_datamodel.pbix` in Power BI Desktop.
2. If the data does not load, update the data source path to the location of `dataset.xlsx` (Home > Transform data > Data source settings).
3. Click **Refresh** to reload the data.
4. Use the model tables and the `_measures` table to build your own visuals.

## Requirements

- Power BI Desktop (latest version recommended)
- Microsoft Excel file `dataset.xlsx`
