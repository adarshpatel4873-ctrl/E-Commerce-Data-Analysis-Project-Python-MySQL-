# E-Commerce Data Analysis (Python + MySQL)

A Jupyter Notebook (`project.ipynb`) project that ingests e-commerce CSV datasets into a MySQL database (`pythonprojectB4`) using `pandas` and `pymysql`, then runs SQL queries and generates KPI cards and charts with `matplotlib` and `seaborn`.

## Overview

The notebook is organized into two main stages:
1. **Data Ingestion (ETL to MySQL)**: Reads CSV files from a local folder, normalizes column names, infers basic SQL column types (`BIGINT`, `DOUBLE`, `BOOLEAN`, `DATETIME`, `TEXT`), creates tables if they do not exist, and inserts rows into MySQL.
2. **SQL Queries & Visualizations**: Executes analytical queries against the MySQL tables and renders visual summaries (KPI text cards, bar charts, line charts, a pie chart, and a boxplot).

## Datasets & Tables Expected

The ingestion script looks for the following CSV files and maps each to a MySQL table of the same name:

* `customers.csv` -> `customers`
* `geolocation.csv` -> `geolocation`
* `order_items.csv` -> `order_items`
* `orders.csv` -> `orders`
* `payments.csv` -> `payments`
* `products.csv` -> `products`
* `sellers.csv` -> `sellers`

*(Note: In the notebook's recorded run output, `products.csv` was missing from the configured directory, causing the import loop to stop before `products` and `sellers`.)*

## Analytics & Charts Included

* **Unique Customer Cities**: Queries distinct `customer_city` values from `customers` and displays the count on a KPI figure.
* **2017 Order Count**: Counts `order_id` records in `orders` where `YEAR(order_purchase_timestamp) = 2017` and displays the total on a KPI figure.
* **Total Sales per Category**: Joins `order_items` and `products` on `product_id`, aggregates `SUM(oi.price)` by `product_category`, and plots the top 10 categories using `matplotlib` and `seaborn`.
* **Installment Orders Percentage**: Computes the percentage of distinct orders in `payments` with `payment_installments > 1` and renders a KPI card.
* **Customers by State**: Groups `customer_id` counts by `customer_state` in `customers` and plots a bar chart.
* **Monthly Orders in 2018**: Groups 2018 orders by month number and month name in `orders` and plots order volume across months using `matplotlib` and `seaborn`.
* **Category Revenue Share & Distribution**: Uses a CTE and window function (`SUM(revenue) OVER ()`) to calculate each category's percentage of total sales, plotting a pie chart for the top 5 categories and a boxplot of total sales.

## Prerequisites & Setup

* **Python 3** with Jupyter Notebook / JupyterLab
* **MySQL Server** running locally with a database named `pythonprojectB4`
* **Python Packages**:
  * `pandas`
  * `numpy`
  * `pymysql`
  * `mysql-connector-python` / `mysql`
  * `matplotlib`
  * `seaborn`

### Configuration Notes

Before running `project.ipynb` in your environment, update the hardcoded values in the notebook cells to match your setup:
* **CSV folder path**: `folder_path` currently points to `C:/Users/mrada/OneDrive/Desktop/wwe`.
* **MySQL credentials & database**: `host`, `user`, `password`, and `database` (`pythonprojectB4`) are specified directly in the connection calls—consider moving credentials to environment variables or a local config file before sharing code publicly.
* Ensure all 7 CSV files are placed in `folder_path` (including `products.csv` and `sellers.csv`) so the full ingestion loop completes.

## How to Run

1. Start your MySQL service and create the `pythonprojectB4` database if it does not already exist.
2. Place the CSV dataset files in your target folder and update `folder_path` and MySQL connection parameters in `project.ipynb`.
3. Open `project.ipynb` in Jupyter or VS Code and run the cells sequentially from top to bottom.
