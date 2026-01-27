# Customer Shopping Behavior Analysis – End-to-End Analytics Pipeline

## Project Overview

This project is a complete analytics pipeline that analyzes customer shopping behavior for a fictitious e-commerce business.

The goal is to help stakeholders understand **revenue drivers**, **demographics**, **discount effectiveness**, **shipping efficiency**, **customer loyalty**, and **top-performing products and categories** using Python, MySQL, and Power BI.

## Data Source

**Source data** provided as a CSV file: `customer_shopping_behavior.csv` with **500+ transactions**.

**Key fields include**: 
- `customer_id`
- `age`
- `gender`
- `category`
- `item_purchased`
- `purchase_amount`
- `review_rating`
- `shipping_type`
- `discount_applied`
- `subscription_status`
- `previous_purchases`
- `frequency_of_purchases`

Data is first loaded and cleaned in Python, then stored in a **MySQL database (shopping_db)** as a single fact table named `shopping_behavior` for downstream SQL and Power BI analysis.

## Data Preparation

**Cleaned the raw CSV data using Pandas**:

- Inspecting schema, handling missing values (e.g., imputing review ratings by category median), and standardizing column names to snake_case.
- Removing redundant columns that do not add analytical value, such as deprecated promo-code fields.

**Engineered new features to enrich analysis**:

- Created age buckets (**Teen, Young Adult, Adult, Senior**) from the numeric age field.
- Converted textual purchase frequencies (**Weekly, Monthly, Annually, etc.**) into numeric days for easier interpretation of buying patterns.

**Performed ETL from Python into MySQL**:

- Loaded the transformed dataset into a `shopping_behavior` table in the `shopping_db` database using SQLAlchemy, establishing a clean analytical layer for SQL and BI tools.

## Analytical Layer (SQL)

Designed **10 focused SQL analyses** to answer key business questions around:

- **Revenue and average purchase amount** by gender, age group, category, and shipping type.
- **Customer segmentation** into New, Returning, and Loyal groups based on previous purchases.
- **Discount usage patterns**, including which products rely most on discounts and which discounted orders still exceed average spend.
- **Subscription behavior** among repeat buyers and overall revenue contribution by subscribers vs non-subscribers.

**Used** window functions, common table expressions (CTEs), and conditional aggregations to keep the logic reusable, expressive, and ready for direct consumption in Power BI.

## Power BI Dashboard

Built a **single-page interactive Customer Behavior Dashboard** on top of the MySQL `shopping_behavior` table.

**Defined core measures** such as Total Revenue, Number of Customers, Total Purchases, Average Purchase Amount, and Average Review Rating using DAX and built-in aggregations.

**Key visuals include**:

- **KPI cards** for high-level metrics (customers, revenue, purchases, average purchase, average rating).
- **Bar chart** for Orders by Product to highlight top-selling items.
- **Pie chart** for Sale by Age Category and **donut chart** for Sale by Category to show revenue distribution across demographics and product groups.
- **Bar chart** for Orders by Shipping Type to compare performance of Express, Standard, 2-Day, Next Day Air, Free Shipping, and Store Pickup.
- **Added slicers** for Gender, Subscription Status, and Discount Applied so users can quickly filter the entire dashboard and explore behavior for specific customer segments.
  
![Dashboard Preview](https://github.com/Nags-Analytics-007/Customer_Behavior/blob/main/Screenshot_customer_behavior_PBI.png)
