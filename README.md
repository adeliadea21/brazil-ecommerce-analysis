# 🛍️ E-Commerce Data Analysis: Product Performance & Customer Geographic Analysis Using SQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge&logo=databricks&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-2E8B57?style=for-the-badge)

## 📌 Project Overview

This project focuses on analyzing e-commerce transaction data using **PostgreSQL** to evaluate product category performance and understand customer distribution across different geographic regions in Brazil.

Using the **Olist E-Commerce Dataset**, this analysis explores product revenue, customer demographics by state, monthly sales performance, order status distribution, and regional product preferences.

The objective is to transform raw transactional data into meaningful business insights that can help companies optimize product strategies, improve regional marketing campaigns, and support data-driven decision-making.

## 🎯 Business Objectives

The analysis aims to answer the following business questions:

- 💰 Which product categories generate the highest revenue?
- 📍 Which Brazilian states have the largest customer populations?
- 📅 How does revenue and order volume change over time?
- 📦 What is the distribution of order statuses?
- 🗺️ Which product categories perform best in different geographic regions?
- 💡 How can regional customer behavior support more effective marketing strategies?

## 📂 Dataset Description

This project uses four relational tables from the Olist E-Commerce Dataset.

| Dataset | Description |
|---|---|
| `olist_customers_dataset` | Contains customer identifiers and geographic information, including city and state. |
| `olist_products_dataset` | Contains product identifiers, category names, and product attributes. |
| `olist_orders_dataset` | Contains order information, customer relationships, order statuses, and timestamps. |
| `olist_order_items_dataset` | Contains products included in each order, seller information, item prices, and freight values. |

### 🔗 Database Relationships

The four tables are connected through primary key and foreign key relationships.

**Table Relationships:**

- `olist_orders_dataset.customer_id` → `olist_customers_dataset.customer_id`
- `olist_order_items_dataset.order_id` → `olist_orders_dataset.order_id`
- `olist_order_items_dataset.product_id` → `olist_products_dataset.product_id`

The `olist_order_items_dataset` table uses a composite primary key consisting of `order_id` and `order_item_id`.

These relationships allow transaction data to be combined with customer and product information for more comprehensive analysis.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🐘 PostgreSQL | Relational database management and SQL analysis. |
| 💻 SQL | Data exploration, cleaning, transformation, and analytical queries. |
| 🗄️ DBeaver | Database management and SQL query execution. |

## 🔄 Project Workflow

The project consists of four main analytical stages.

### 1. 🔍 Data Exploration

The initial stage focuses on understanding the database structure and assessing data quality.

Activities performed:

- Inspected table structures, column names, and data types using `information_schema.columns`.
- Identified relationships between customers, orders, products, and order items.
- Checked primary key duplication across all four tables.
- Checked missing values across relevant columns using `CASE WHEN`.
- Reviewed the total number of records in each table.
- Examined descriptive statistics for numerical columns.

**Result:**

No duplicate primary key records were identified in the four analyzed tables.

### 2. 🔑 Database Structure & Relationships

To establish a consistent relational database structure, primary and foreign key constraints were implemented.

Activities performed:

- Defined primary keys for customer and product tables.
- Created a composite primary key for the order items table.
- Established foreign key relationships between customers and orders.
- Connected orders with order items.
- Connected order items with products.
- Used `JOIN` statements to combine information from multiple tables.

### 3. 🧹 Data Cleaning & Transformation

Data cleaning and transformation were performed to improve data consistency and prepare the tables for analysis.

The following steps were implemented:

| Column / Data | Transformation |
|---|---|
| `product_category_name` | Replaced missing values with `Unassigned`. |
| `product_name_lenght` | Replaced missing values with `0`. |
| `product_description_lenght` | Replaced missing values with `0`. |
| `product_photos_qty` | Replaced missing values with `0`. |
| Order date columns | Converted from character data into `TIMESTAMP`. |
| `customer_zip_code_prefix` | Converted into `VARCHAR(5)` while preserving leading zeros. |
| Product attribute columns | Converted selected floating-point columns into integers. |

**Additional Data Exploration:**

Descriptive statistics were calculated for:

- `price`
- `freight_value`

Statistical measurements included:

- Minimum value
- Average value
- Median value
- Maximum value
- Standard deviation

These measurements help understand the distribution and variability of product prices and shipping costs.

### 4. 📊 Advanced SQL Analysis

After completing data preparation, several analytical queries were developed to answer the business questions.

The analysis covers:

| Analysis | Objective |
|---|---|
| Top 5 Product Categories | Identify the highest-revenue product categories. |
| Customer Distribution by State | Identify regions with the largest customer populations. |
| Monthly Revenue Trend | Examine monthly revenue and delivered order volume. |
| Order Status Breakdown | Understand order status distribution and percentages. |
| Regional Product Performance | Identify the highest-revenue product category in each state. |

**SQL Techniques Applied:**

- `SELECT`, `WHERE`, `ORDER BY`
- `GROUP BY` and aggregate functions
- `INNER JOIN`
- `CASE WHEN`
- `UNION ALL`
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions (`ROW_NUMBER()`)
- Date Functions (`DATE_TRUNC()`)
- Statistical Functions (`PERCENTILE_CONT()`, `STDDEV()`)

## 📈 Key Findings & Business Insights

### 1. 💰 Top 5 Product Categories by Revenue

The analysis identifies the five product categories that generate the highest revenue.

| Rank | Product Category | Total Revenue (R$) |
|---:|---|---:|
| 🥇 1 | `beleza_saude` | 1,258,662.10 |
| 🥈 2 | `relogios_presentes` | 1,204,992.20 |
| 🥉 3 | `cama_mesa_banho` | 1,036,944.60 |
| 4 | `esporte_lazer` | 988,029.44 |
| 5 | `informatica_acessorios` | 911,938.44 |

**💡 Key Insights:**

- Health & Beauty (`beleza_saude`) is the highest-revenue category, generating approximately R$1.26 million.
- Watches & Gifts (`relogios_presentes`) ranks second, with revenue exceeding R$1.20 million.
- Home & Bedding (`cama_mesa_banho`) ranks third, generating more than R$1.03 million.

The results indicate strong revenue performance in personal care, gifts, and home-related product categories.

### 2. 📍 Customer Distribution by State

The analysis identifies the five Brazilian states with the highest number of customers.

| Rank | State | Total Customers |
|---:|:---:|---:|
| 🥇 1 | SP | 41,746 |
| 🥈 2 | RJ | 12,852 |
| 🥉 3 | MG | 11,635 |
| 4 | RS | 5,466 |
| 5 | PR | 5,045 |

**💡 Key Insights:**

- São Paulo (SP) dominates the customer distribution with 41,746 customers.
- Rio de Janeiro (RJ) ranks second with 12,852 customers.
- Minas Gerais (MG) ranks third with 11,635 customers.
- The three largest customer markets (SP, RJ, and MG) account for a combined **66,233 customers**.

This concentration indicates that southeastern Brazil, particularly São Paulo, is an important market for customer acquisition, retention, and distribution planning.

### 3. 🗺️ Top Product Category by Geographic Region

The regional analysis identifies the highest-revenue product category in each of the five selected states.

| State | Leading Product Category | Total Orders | Total Revenue (R$) |
|:---:|---|---:|---:|
| SP | `cama_mesa_banho` | 4,347 | 472,251.00 |
| RJ | `relogios_presentes` | 789 | 174,895.00 |
| MG | `beleza_saude` | 990 | 154,324.00 |
| RS | `cama_mesa_banho` | 537 | 60,040.70 |
| PR | `esporte_lazer` | 420 | 57,653.20 |

**💡 Key Insights:**

Product category performance differs across geographic regions:

- 🏠 **SP & RS:** Home & Bedding (`cama_mesa_banho`) generates the highest revenue.
- ⌚ **RJ:** Watches & Gifts (`relogios_presentes`) leads the market.
- 💄 **MG:** Health & Beauty (`beleza_saude`) is the leading category.
- ⚽ **PR:** Sports & Leisure (`esporte_lazer`) performs best.

These findings suggest that customer purchasing patterns and category performance vary across regions.

Understanding these differences can help businesses develop more relevant and targeted regional marketing strategies.

### 4. 📅 Monthly Revenue & Order Status Analysis

The project also includes queries to evaluate sales performance over time and monitor order fulfillment.

**Monthly Revenue Analysis:**

- Calculate monthly revenue from delivered orders.
- Count the number of distinct orders per month.
- Compare monthly revenue performance.

**Order Status Analysis:**

- Calculate the total number of orders for each status.
- Determine the percentage contribution of each order status.
- Identify the distribution of delivered, cancelled, and other orders.

These analyses provide a foundation for monitoring sales performance and understanding order fulfillment.

*Note: Numerical results for monthly revenue and order status are not included in the project presentation.*

## 💼 Business Recommendations

Based on the findings, several business strategies can be considered.

### 1. 🎯 Optimize High-Revenue Product Categories

Focus on categories that contribute the most revenue.

Recommended actions:

- Prioritize inventory availability for Health & Beauty and Watches & Gifts.
- Monitor demand for the five highest-revenue product categories.
- Develop targeted promotional campaigns for high-performing categories.
- Evaluate opportunities to expand products within these categories.

### 2. 📍 Prioritize High-Potential Geographic Markets

São Paulo, Rio de Janeiro, and Minas Gerais represent the largest customer markets.

Recommended actions:

- Prioritize customer acquisition and retention campaigns in SP, RJ, and MG.
- Consider regional promotional campaigns based on customer concentration.
- Optimize distribution planning according to regional demand.
- Monitor customer growth across different states.

### 3. 🛍️ Implement Regional Marketing Strategies

Different states demonstrate different leading product categories.

Recommended actions:

- **SP & RS:** Promote Home & Bedding (`cama_mesa_banho`).
- **RJ:** Highlight Watches & Gifts (`relogios_presentes`).
- **MG:** Feature Health & Beauty (`beleza_saude`).
- **PR:** Promote Sports & Leisure (`esporte_lazer`).

For example, the company could feature home-related products on the main website banner for customers located in SP and RS.

This approach can help make promotional campaigns more relevant to regional customer preferences.

### 4. 🚚 Improve Order Fulfillment Monitoring

Order status analysis can support operational improvements.

Recommended actions:

- Monitor monthly order volume and revenue.
- Track the percentage of delivered and cancelled orders.
- Identify potential order fulfillment issues.
- Evaluate delivery performance before implementing logistics changes.

## 📁 Repository Structure

```text
E-Commerce-SQL-Analysis/
│
├── projectsql_adel.sql
├── E-Commerce-SQL-Analysis.pdf
└── README.md
```

## 🚀 How to Run This Project

Follow these steps to reproduce the SQL analysis.

**1. Prepare the Database**

Import the required Olist CSV datasets into PostgreSQL and create the following tables:

```sql
olist_customers_dataset
olist_products_dataset
olist_orders_dataset
olist_order_items_dataset
```

**2. Open the SQL File**

Open `projectsql_adel.sql` using DBeaver or another PostgreSQL-compatible SQL editor.

**3. Execute the SQL Queries**

Run the SQL statements in sequence.

The script includes:

- Primary and foreign key creation.
- Database exploration.
- Data quality checks.
- Missing value handling.
- Data type transformations.
- Descriptive statistics.
- Advanced SQL analysis.

**4. Review the Results**

Explore the query outputs to understand:

- Product category revenue.
- Customer distribution by state.
- Monthly revenue performance.
- Order status distribution.
- Regional product category performance.

## 🎓 Key Takeaways

This project demonstrates how SQL can be used to transform relational e-commerce data into actionable business insights.

The analysis highlights three important findings:

1. **Product Performance:** Health & Beauty (`beleza_saude`) is the highest-revenue product category, generating approximately R$1.26 million.

2. **Customer Geography:** São Paulo (SP) has the largest customer population, with 41,746 customers.

3. **Regional Preferences:** The leading product categories differ across states, suggesting opportunities for more personalized regional marketing strategies.

By combining database exploration, data cleaning, relational joins, aggregations, CTEs, and window functions, this project demonstrates how SQL can support product performance analysis, customer geographic analysis, and business decision-making.

---

## 👩‍💻 Author

**Adelia Ekarle**

🎓 Informatics Engineering Graduate

📊 Data Analyst Enthusiast

💡 Interested in Data Analytics, Business Intelligence, and Data-Driven Decision Making.

🔗 GitHub: [@adeliadea21](https://github.com/adeliadea21)

---

⭐ If you find this project interesting, feel free to explore the repository!
