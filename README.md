# Zepto dataset & SQL analysis

This repo contains a product dataset and an example SQL analysis for PostgreSQL.

Files
- [Zepto.sql](Zepto.sql) — table schema and analysis queries (includes CREATE TABLE and exploration / cleaning / Q1–Q8).
- [zepto_v2.csv](zepto_v2.csv) — primary CSV dataset (header: Category,name,mrp,discountPercent,availableQuantity,discountedSellingPrice,weightInGms,outOfStock,quantity).
- [zepto_v1.xlsx](zepto_v1.xlsx) — original spreadsheet copy.

Schema
The main table is the [`zepto` table](Zepto.sql) created in [Zepto.sql](Zepto.sql) with columns:
- sku_id (SERIAL PRIMARY KEY)
- category (VARCHAR)
- name (VARCHAR NOT NULL)
- mrp (NUMERIC)
- discountPercent (NUMERIC)
- availableQuantity (INTEGER)
- discountedSellingPrice (NUMERIC)
- weightInGms (INTEGER)
- outOfStock (BOOLEAN)
- quantity (INTEGER)

Quick start (PostgreSQL)
1. Create a database:
   - createdb zepto_db

2. Create the table:
   - Open psql: psql -d zepto_db
   - Copy & paste the CREATE TABLE block from [Zepto.sql](Zepto.sql) (the top of the file) and run it in psql. This creates the [`zepto` table](Zepto.sql).

3. Import the CSV:
   - From within psql run:
     \copy zepto(category,name,mrp,discountPercent,availableQuantity,discountedSellingPrice,weightInGms,outOfStock,quantity) FROM 'zepto_v2.csv' CSV HEADER;

   (Use the full path to zepto_v2.csv if needed.)

4. Run the cleaning & analysis queries:
   - The rest of the commands (data cleaning, conversions, and Q1–Q8 analysis) are in [Zepto.sql](Zepto.sql). Best practice:
     - Create a copy of [Zepto.sql](Zepto.sql) that excludes the CREATE/DROP block (so it doesn't recreate/drop the table).
     - Run that copy: psql -d zepto_db -f zepto_queries.sql

What the included queries do
- Row count and sample rows (data exploration).
- Null-checks.
- Distinct categories and out-of-stock counts.
- Identify duplicate product names.
- Remove zero-priced rows and convert paisa→rupees (see conversion UPDATE in [Zepto.sql](Zepto.sql)).
- Q1–Q8: business queries (top discounts, high-MRP OOS items, estimated revenue by category, high-MRP low-discount products, top categories by avg discount, price-per-gram ranking, weight buckets, total inventory weight per category). See the labeled query blocks in [Zepto.sql](Zepto.sql) (`Q1`…`Q8`).

Notes & tips
- The CSV contains quoted names with commas — use the CSV WITH HEADER import to preserve fields.
- [Zepto.sql](Zepto.sql) uses PostgreSQL types (SERIAL, NUMERIC); the instructions assume Postgres.
- If you rerun [Zepto.sql](Zepto.sql) end-to-end, be careful: the file begins with DROP TABLE and CREATE TABLE (it will wipe data if run after import). Run only the analysis portion after data import.

Reference links
- SQL file: [Zepto.sql](Zepto.sql)
- Dataset: [zepto_v2.csv](zepto_v2.csv)
- Original spreadsheet: [zepto_v1.xlsx](zepto_v1.xlsx)

For quick edits, open the active SQL in the