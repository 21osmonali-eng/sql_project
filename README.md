# Retail Sales Analysis (SQL)

## Overview
A beginner SQL project that explores, cleans and analyzes retail sales data using PostgreSQL.

## Objectives
- Create a database and a `retail_sales` table
- Find and remove records with missing values
- Explore the data (sales count, unique customers, categories)
- Answer business questions with SQL

## Table Structure
| Column | Type | Description |
| --- | --- | --- |
| transaction_id | INT (PK) | Unique transaction ID |
| sale_date | DATE | Date of sale |
| sale_time | TIME | Time of sale |
| customer_id | INT | Customer ID |
| gender | VARCHAR(15) | Customer gender |
| age | INT | Customer age |
| category | VARCHAR(15) | Product category |
| quantity | INT | Units sold |
| price_per_unit | FLOAT | Price per unit |
| cogs | FLOAT | Cost of goods sold |
| total_sale | FLOAT | Total sale amount |

## Business Questions
1. Sales made on 2022-11-05
2. Clothing transactions with 4 or more items in November 2022
3. Total sales and orders per category
4. Average age of Beauty category customers
5. Transactions with total sale above 1000
6. Number of transactions by gender and category
7. Best-selling month of each year by average sale
8. Top 5 customers by total sales
9. Unique customers per category
10. Orders by shift: Morning (before 12), Afternoon (12–17), Evening (after 17)

## SQL Skills Used
Filtering, aggregate functions, `GROUP BY`, date and time functions, subqueries, window functions (`RANK`), CTEs and `CASE`.

## How to Run
1. Create the database and connect to it.
2. Run the `CREATE TABLE` statement from `sql_query_p1.sql`.
3. Import the sales data into `retail_sales`.
4. Run the queries one by one.
