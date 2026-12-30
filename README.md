# Customer Shopping Behavior Analysis

An end-to-end data analytics project examining customer purchasing patterns, product performance, and revenue drivers using **Python**, **PostgreSQL**, and **Power BI**.

## Dashboard Preview

![Customer Behavior Dashboard](dashboard.png)

## Project Overview

This project analyzes retail transaction data to understand customer demographics, subscription impact, discount sensitivity, and category-wise sales performance. The workflow covers data cleaning and exploratory data analysis in Python, business-driven SQL querying in PostgreSQL, and interactive visualization in Power BI.

## Tools & Technologies

* **Python (Jupyter Notebook):** Data cleaning, missing value handling, feature engineering, and database ingestion (`pandas`, `sqlalchemy`, `psycopg2`).
* **PostgreSQL:** Writing analytical SQL queries using aggregations, CTEs, and window functions to answer business questions.
* **Power BI:** Building an interactive executive dashboard to track KPIs, sales trends, and customer segments.

## Repository Structure

| File | Description |
| :--- | :--- |
| `customer_shopping_behavior.csv` | Raw retail dataset containing customer demographics and purchase details |
| `Customer_Shopping_Behavior_Analysis.ipynb` | Python notebook for data preprocessing, EDA, and loading data into PostgreSQL |
| `customer_behavior_sql_queries.sql` | SQL script answering key business questions on revenue, discounts, and segments |
| `customer_behavior_dashboard.pbix` | Interactive Power BI dashboard file |
| `dashboard.png` | Static preview of the final Power BI dashboard |

## Key Analytical Focus Areas

* **Revenue & Sales Breakdown:** Analyzing total revenue and sales volume across product categories, seasons, and age groups.
* **Customer Segmentation:** Categorizing customers into New, Returning, and Loyal segments based on purchase history.
* **Subscription & Discount Impact:** Comparing average spend and total revenue between subscribed and non-subscribed customers, as well as discount-heavy products.
* **Product & Shipping Trends:** Identifying top-rated products, most purchased items per category, and preferred shipping types.

## How to Run This Project

1. **Clone the repository:** Run `git clone https://github.com/AyamRaturi/customer-behavior-analysis.git` in your terminal.
2. **Run the Python Notebook:** Open `Customer_Shopping_Behavior_Analysis.ipynb` in Jupyter Notebook, update your local PostgreSQL credentials in the connection cell, and run all cells to clean the data and load it into PostgreSQL.
3. **Execute SQL Queries:** Open `customer_behavior_sql_queries.sql` in pgAdmin 4 to run the business analysis queries.
4. **View Dashboard:** Open `customer_behavior_dashboard.pbix` in Power BI Desktop to explore the interactive visuals.

## Author

**Ayam Raturi**  
[GitHub](https://github.com/AyamRaturi) | [LinkedIn](https://www.linkedin.com/in/ayamraturi)
