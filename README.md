# Databricks Sales Pipeline

A practice project that turns messy sales files into clean,
report-ready tables, using Databricks Free Edition.
All data is invented.

## What it does

**Sales:** raw_sales → clean_sales → gold_city_sales
- Removes duplicate orders
- Fixes mixed date formats, currency symbols and city names
- Marks missing quantities instead of guessing them
- Calculates total sales per city

**Orders:** CSV files → auto_orders → silver_orders
- Loads only new files, using Auto Loader
- Converts text to numbers without failing on bad values
- Labels each bad row with the reason

## Files

| File | Purpose |
|---|---|
| clean_sales_job | Cleans the sales data and builds the city summary |
| load_bronze | Loads new order files |
| build_silver | Cleans and checks the orders |

##
