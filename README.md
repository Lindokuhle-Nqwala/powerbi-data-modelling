# Power BI Data Modelling: From a Messy Workbook to a Star Schema

A Power BI project that takes a messy Excel workbook of 23 sheets (orders split across years, a duplicated sheet, test records, lists packed into single cells) and turns it into a clean star schema with several fact tables and row-level security.

I built it by following [Data With Baraa](https://www.youtube.com/@DataWithBaraa)'s free "Nightmare Data Model" project. After finishing it, I checked the model against the source data myself. The results of those checks, including the problems I found, are below.

![Data model](images/data_model.svg)

## The model

**Fact tables**

| Table | One row is | Rows |
|---|---|---|
| `fact_sales` | one order line | 200 |
| `fact_order_process` | one order, shipment and payment combination (see check 3) | 97 |
| `fact_campaign_spend` | one campaign on one day | 140 |
| `fact_inventory` | one product in one month | 288 |
| `fact_sales_targets` | one month's revenue target | 20 |
| `fact_promotion_coverage` | one product promoted by one campaign (bridge table) | 30 |

**Dimensions**

| Table | What it holds | Rows |
|---|---|---|
| `dim_customer` | customer, segment, account manager, contact, city and region | 60 |
| `dim_product` | product, brand, subcategory and category | 60 |
| `dim_date` | calendar from 2025-01-01 to 2026-12-31 | 730 |
| `dim_geo` | city and region, used twice: ship-to (active) and bill-to (inactive) | 20 |
| `dim_order_flags` | junk dimension: channel, status and priority combinations | 14 |
| `dim_campaign` | campaign, channel, dates and budget | 6 |

**Row-level security:** the `Regional Access` role filters `dim_customer` by region, using the `security` table to look up the signed-in user's email.

**Measures:** `total_sales`, `total_orders`, `total_active_customers`, `base_total_customers` and `avg_order_to_pay`.

## Cleaning done in Power Query

- Appended `ORDERS_2025` and `ORDERS_2026` into one orders query.
- Ignored `Sheet1`, which is an exact copy of `shipments`.
- Removed the test customer (`9999 TEST ACCOUNT`), the `ZZZ-000 DO NOT USE` product, and two duplicate placeholder products (`ELE-901`, `HOM-902`).
- Merged addresses, cities, regions, contacts and credit limits into one customer dimension.
- Split the comma-separated SKU lists in `campaign_skus` into one row per product.
- Unpivoted `inventory` from one column per month to one row per product per month.

## Reconciliation: does the model match the source?

| Check | Source workbook | Model | Result |
|---|---|---|---|
| Order lines | 200 | 200 | Match |
| Orders | 80 | 80 | Match |
| Total sales | 526,643.91 | 526,643.91 | Match |
| Customers (excluding the test account) | 60 | 60 | Match |
| Products (excluding test and placeholder rows) | 60 | 60 | Match |
| Campaign spend rows | 140 | 140 | Match |
| Inventory rows (24 products x 12 months) | 288 | 288 | Match |

Total sales in the model equal the sum of the order totals in the source, so no sales were lost or double counted.

## Known issues and things to fix

I found these when checking the finished model. They are not fixed yet.

| # | Issue | Effect | Fix |
|---|---|---|---|
| 1 | Three order lines sell products that are not in the product master (`Retired Cable Z1`, `Legacy Widget X9`, `Old Model A0`, 687.50 in total). | Total sales are still right, but these lines show as "(Blank)" in any visual split by product or category. | Add an "Unknown / retired product" row to `dim_product` and map these lines to it. |
| 2 | `campaign_skus` lists `DSC-001`, which does not exist in the product master. | `fact_promotion_coverage` has one row with a blank product. | Map it to the unknown product row, or remove it and note it as a source data error. |
| 3 | `fact_order_process` has 97 rows for 80 orders, because some orders were shipped in parts or paid in instalments. | `avg_order_to_pay` averages rows, not orders: 32.8 days instead of 32.9. The gap is small here but would grow with more split orders. | Decide on one grain (for example one row per order, using the last payment date), or calculate the measure per order with `AVERAGEX(VALUES(...))`. |
| 4 | Auto date/time is switched on, so Power BI has created 7 hidden date tables. | A bigger file and date hierarchies that ignore `dim_date`. | Turn off Auto date/time and mark `dim_date` as the date table. |
| 5 | `fact_sales_targets` and `fact_campaign_spend` are joined to `dim_date` as one-to-one with filtering in both directions. | Campaign spend would fail to refresh as soon as two campaigns run on the same day. | Change both to many-to-one with single-direction filtering. |
| 6 | The column `fact_inventory[untis]` is misspelt. | Cosmetic, but it appears in field lists. | Rename it to `units`. |

## Files

- `project_datamodel.pbix`: the Power BI file
- `images/data_model.svg`: the model diagram

The dataset belongs to Data With Baraa and is not included here. You can get it from his free Power BI data modelling course on YouTube.

## Tools

Power BI Desktop, Power Query, DAX
