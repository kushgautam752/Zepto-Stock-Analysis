
# Zepto Data Analytics Using SQL

## Project Overview

This project focuses on analyzing Zepto product and inventory data using SQL. The objective is to explore product information, perform data cleaning, and generate meaningful business insights through SQL queries.

The analysis covers product pricing, discounts, stock availability, inventory weight, and estimated revenue across different product categories.

## Project Objectives

- Explore product and category information.
- Identify products that are in stock and out of stock.
- Detect duplicate product names.
- Clean and prepare product pricing data.
- Analyze discount percentages and product prices.
- Calculate estimated revenue by category.
- Evaluate inventory weight and product value.

## Tools & Technologies

- **SQL** – Data exploration, cleaning, and analysis.
- **PostgreSQL** – Database management and query execution.

## Project Workflow

### 1. Database Creation

- Created the `zepto` table.
- Defined columns for product details, pricing, discounts, stock availability, and inventory quantities.
- Used appropriate data types and a primary key.

### 2. Data Exploration

- Counted total records in the dataset.
- Retrieved sample product records.
- Identified unique product categories.
- Compared in-stock and out-of-stock products.
- Identified product names appearing multiple times.

### 3. Data Cleaning

- Identified products with zero MRP or selling price.
- Removed records with zero MRP.
- Converted product prices from paise to rupees.
- Prepared the data for further analysis.

### 4. Data Analysis

The project answers the following business questions:

| No. | Business Question |
|---|---|
| 1 | What are the top 10 best-value products based on discount percentage? |
| 2 | Which high-MRP products are currently out of stock? |
| 3 | What is the estimated revenue for each product category? |
| 4 | Which products have an MRP above ₹500 and a discount below 10%? |
| 5 | Which 5 categories offer the highest average discount? |
| 6 | What is the price per gram for products weighing at least 100 grams? |
| 7 | How can products be classified into Low, Medium, and Bulk weight categories? |
| 8 | What is the total inventory weight for each category? |

## SQL Concepts Used

- CREATE TABLE
- SELECT and DISTINCT
- WHERE and ORDER BY
- GROUP BY and HAVING
- Aggregate Functions (COUNT, SUM, AVG)
- UPDATE and DELETE
- CASE WHEN
- ROUND()
- Subqueries and filtering
- Primary Keys

## Key Business Insights

This project demonstrates how SQL can help businesses:

- Understand product pricing and discount strategies.
- Identify inventory availability issues.
- Evaluate category-wise estimated revenue.
- Compare product value based on price and weight.
- Analyze inventory distribution across categories.
- Identify products with high prices and low discounts.

## Project Files

```text
Zepto-SQL-Analytics/
│
├── README.md
└── Zepto SQL Analytics.sql
```

## How to Run the Project

1. Download the SQL file from this repository.
2. Open PostgreSQL or pgAdmin.
3. Create or select a database.
4. Import the Zepto dataset into the `zepto` table.
5. Execute the SQL queries to explore and analyze the data.

## Conclusion

This project demonstrates practical SQL skills in data exploration, data cleaning, and business analysis. It uses SQL queries to transform raw product and inventory data into useful insights that can support business decision-making.


GitHub: [@kushgautam752](https://github.com/kushgautam752)
