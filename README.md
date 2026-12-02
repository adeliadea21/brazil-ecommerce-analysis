# project-bootcamp-ecommerce-sql

# 🛍️ E-Commerce Product Performance & Customer Geographic Analysis Using SQL



📌 Project Overview
This project analyzes e-commerce transaction data using SQL to understand product category performance and customer distribution across geographic regions.

Using the Olist e-commerce dataset, the analysis explores product revenue, customer locations, monthly revenue, order statuses, and the leading product categories in different states.

The goal is to turn transactional data into business insights that can support product strategy, regional marketing, and more targeted business decisions.
🎯 Project Objectives
- 🔍 Identify the product categories that generate the highest revenue.
- 📍 Analyze customer distribution across Brazilian states.
- 📊 Explore monthly revenue and order volume.
- 📦 Understand the distribution of order statuses.
- 🗺️ Identify the leading product category in selected customer regions.
- 💡 Translate query results into practical business recommendations.
📂 Dataset Description
The project uses four Olist dataset tables:
Table	Description
olist_customers_dataset	Customer identifiers and geographic information, including city and state.
olist_products_dataset	Product identifiers, category names, and product attributes.
olist_orders_dataset	Order identifiers, customer relationships, order statuses, and order timestamps.
olist_order_items_dataset	Products included in each order, seller information, item prices, and freight values.


🔗 Table Relationships
The tables are connected through primary and foreign key relationships:
- olist_orders_dataset.customer_id → olist_customers_dataset.customer_id
- olist_order_items_dataset.order_id → olist_orders_dataset.order_id
- olist_order_items_dataset.product_id → olist_products_dataset.product_id
The olist_order_items_dataset table uses a composite primary key consisting of order_id and order_item_id.
🛠️ Tools & Technologies
Tool	Purpose
🐘 PostgreSQL	Relational database management and SQL analysis.
💻 SQL	Data exploration, cleaning, transformation, joins, aggregations, and analytical queries.
🗄️ DBeaver	Database query and management environment.


🔄 Project Workflow
1. 🧭 Data Exploration
- Inspected table structures, column names, and data types using information_schema.columns.
- Reviewed relationships between customers, orders, order items, and products.
- Checked primary key duplication across the four tables.
- Checked columns for missing values using conditional aggregation.
- Reviewed table row counts to understand the data volume.
2. 🔑 Database Structure & Relationships
- Defined primary keys for customer and product tables.
- Defined a composite primary key for order items.
- Added foreign key constraints to connect orders with customers, and order items with orders and products.
- Used JOIN statements to combine information from multiple tables.
3. 🧹 Data Cleaning & Transformation
The SQL script includes the following preparation steps:
- Replaced missing product category names with Unassigned.
- Replaced missing product name length, description length, and photo quantity values with 0.
- Converted order date-related columns into TIMESTAMP.
- Converted customer ZIP code prefixes into VARCHAR(5) while preserving leading zeros.
- Converted selected product attribute columns from floating-point values into integers.
- Checked descriptive statistics for price and freight_value, including minimum, average, median, maximum, and standard deviation.
4. 📊 Advanced SQL Analysis
The project includes analytical queries to investigate:
- Top 5 product categories by revenue.
- Top 5 customer states by customer count.
- Monthly revenue and total delivered orders.
- Order status distribution and percentage.
- Top-performing product category by revenue within each customer state.
SQL techniques used include:
- SELECT, WHERE, and ORDER BY
- GROUP BY and aggregate functions
- JOIN
- CASE WHEN
- UNION ALL
- Subqueries
- Common Table Expressions (CTEs)
- Window functions, including ROW_NUMBER()
- Date functions, including DATE_TRUNC()
- Statistical functions, including PERCENTILE_CONT() and STDDEV()
📈 Key Findings & Insights
1. 💰 Top 5 Product Categories by Revenue
The analysis identifies the five product categories with the highest revenue.
Rank	Product Category	Total Revenue (R$)
1	beleza_saude	1,258,662.10
2	relogios_presentes	1,204,992.20
3	cama_mesa_banho	1,036,944.60
4	esporte_lazer	988,029.44
5	informatica_acessorios	911,938.44


💡 Key Insight:

beleza_saude (Health & Beauty) is the highest-revenue category, followed by relogios_presentes (Watches & Gifts). Both categories generate revenue above R$1.2 million, indicating strong sales performance in these product areas.
2. 📍 Customer Distribution by State
The analysis identifies the five states with the highest customer counts.
Rank	State	Total Customers
1	SP	41,746
2	RJ	12,852
3	MG	11,635
4	RS	5,466
5	PR	5,045


💡 Key Insight:

São Paulo (SP) has the largest customer base, with 41,746 customers. The top three states—SP, RJ, and MG—account for a combined 66,233 customers.

This concentration suggests that these states are important markets for customer acquisition, marketing campaigns, and operational planning.
3. 🗺️ Leading Product Category by State
The regional analysis identifies the highest-revenue product category in each of the five states shown below.
State	Leading Product Category	Total Orders	Total Revenue (R$)
SP	cama_mesa_banho	4,347	472,251.00
RJ	relogios_presentes	789	174,895.00
MG	beleza_saude	990	154,324.00
RS	cama_mesa_banho	537	60,040.70
PR	esporte_lazer	420	57,653.20


💡 Key Insight:

The leading product category differs across states:
- SP and RS are led by cama_mesa_banho.
- RJ is led by relogios_presentes.
- MG is led by beleza_saude.
- PR is led by esporte_lazer.
This suggests that product preferences and category performance vary by region. Regional marketing strategies can therefore be tailored to the leading categories in each market.
4. 📅 Monthly Revenue & Order Status Analysis
The SQL script also includes queries to:
- Calculate monthly revenue from delivered orders.
- Count distinct orders for each month.
- Summarize order statuses and calculate their percentage of all orders.
These queries provide a foundation for monitoring sales performance over time and understanding the order fulfillment distribution.

The presentation does not include the resulting monthly revenue or order-status figures, so no numerical findings are stated here.
💼 Business Recommendations
Based on the findings, the following recommendations can be considered:
1. 🎯 Prioritize High-Revenue Categories
- Maintain product availability for beleza_saude and relogios_presentes.
- Review sales trends and inventory needs for the five highest-revenue categories.
- Evaluate promotional opportunities for categories with strong revenue contributions.
2. 📍 Focus on High-Customer Regions
- Prioritize customer acquisition and retention activities in SP, RJ, and MG.
- Consider regional campaigns based on customer concentration.
- Align operational and distribution planning with demand in high-customer areas.
3. 🛍️ Personalize Regional Promotions
- Promote cama_mesa_banho to customers in SP and RS.
- Highlight relogios_presentes in RJ.
- Feature beleza_saude in MG.
- Consider promoting esporte_lazer in PR.
These recommendations use the leading category identified in each state as a starting point for regional campaign testing.
4. 🚚 Monitor Order Fulfillment
- Track monthly order volume and revenue.
- Monitor the proportion of delivered, cancelled, and other order statuses.
- Use order status trends to identify potential fulfillment issues.
- Review delivery performance before making logistics changes.
📁 Repository Structure
E-Commerce-SQL-Analysis/
│
├── projectsql_adel.sql
├── E-Commerce-SQL-Analysis.pdf
└── README.md
🚀 How to Run This Project
1. Prepare the database

Import the required Olist CSV datasets into PostgreSQL and create the following tables:
- olist_customers_dataset
- olist_products_dataset
- olist_orders_dataset
- olist_order_items_dataset
2. Open the SQL file

Open projectsql_adel.sql using DBeaver or another PostgreSQL-compatible SQL editor.

3. Run the queries

Execute the SQL statements in sequence. The script covers database constraints, data exploration, data quality checks, cleaning, data type transformations, and advanced analysis.

4. Review the results

Inspect the query outputs to explore product revenue, customer distribution, monthly performance, order statuses, and regional product categories.
🎓 Key Takeaways
This project demonstrates how SQL can be used to explore relational e-commerce data and extract business insights from multiple connected tables.

The analysis identifies Health & Beauty (beleza_saude) as the highest-revenue product category and São Paulo (SP) as the state with the largest customer base. It also shows that the leading product category varies across states, highlighting the value of regional analysis.

By applying SQL joins, aggregations, subqueries, CTEs, and window functions, this project demonstrates how database analysis can support product strategy, regional marketing, and operational decision-making.
👩‍💻 Author
Adelia Ekarle

🎓 Informatics Engineering Graduate
📊 Data Analyst Enthusiast

🔗 GitHub: @adeliadea21
⭐ If you find this project interesting, feel free to explore the repository!
