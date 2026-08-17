# Sales-Data-SQL-Analysis

An exploratory sales data analysis project using SQL in **DBeaver** (with DuckDB/PostgreSQL) to analyze customer purchasing behavior, revenue trends over time, and product line drivers.

## Executive Summary
* **Total Shipped Revenue**: $9,291,501.08 across 286 completed orders, with an average line item value of $3,550.44.
* **Top Revenue Generator**: **Classic Cars** dominated sales volume, generating **$3,919,615.66** (over 39% of total revenue).
* **Key Global Accounts**: **Euro Shopping Channel** (Spain) and **Mini Gifts Distributors Ltd.** (USA) emerged as the top two highest-spending global accounts.

## SQL Query Highlights
* **Data Aggregation**: Calculated key business metrics (`SUM`, `COUNT`, `AVG`).
* **Categorical Grouping**: Evaluated sales and order volume across product lines using `GROUP BY`.
* **Trend Analysis**: Aggregated sales volume by year and month to evaluate time-series trends.
* **Window Functions & CTEs**: Segmented regional markets using Common Table Expressions and window functions (`RANK() OVER (PARTITION BY ...)`).

## How to Run
1. Open **DBeaver** and connect to your database engine (DuckDB or PostgreSQL).
2. Execute `sales_analysis.sql` to build the `Sales_data` table and import `sales_data_sample.csv`.
3. Run the analytical queries to explore the output tables.
