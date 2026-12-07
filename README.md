# SWYNEX-Exploratory-Data-Analysis

# Retail Sales Exploratory Data Analysis (EDA)

## Overview
This project performs data cleaning (Task 1) and exploratory data analysis (Task 2) on a retail sales dataset containing **12,575 transactions** across **11 columns**. The goal is to uncover revenue drivers, customer purchasing behavior, channel performance, and time-based sales trends.

## Tools & Libraries
* **Language:** Python
* **Libraries:** `pandas`, `matplotlib`, `seaborn`
* **Environment:** Visual Studio Code / Jupyter Notebook

## Dataset Summary
* **Total Records:** 12,575 rows × 11 columns
* **Total Revenue:** 1,617,605.0
* **Average Order Value (Mean):** 128.64
* **Median Order Value:** 108.50 (Range: 5.0 – 410.0)
* **Average Quantity per Order:** 5.56 units
* **Note on 2025 Data:** The dataset includes partial records for 2025 (213 transactions), which is accounted for when comparing annual totals.

## Key Insights
* **Category Performance:** Revenue is well distributed across all 8 product categories, led by **Butchers (215,930.0)** and **Electric Household Essentials (211,951.0)**, with **Milk Products (187,815.5)** at the lower end.
* **Sales Channels:** **Online (822,432.0)** slightly outperforms **In-Store (795,173.0)** in total revenue, showing strong demand across both channels.
* **Payment Preferences:** Usage is nearly split three ways across **Cash (4,310)**, **Digital Wallet (4,144)**, and **Credit Card (4,121)**.
* **Yearly Trends (2022–2024):** Annual revenue remained steady between **510.7k** and **547.1k**, peaking in **2024 (547,123.5)** across **4,241** orders. Average order value stayed consistent at **~128–129**, indicating that yearly revenue changes are driven by transaction volume rather than basket size.
* **Monthly Trends (2022):** Sales peaked in **January (55,298.5)** before settling into a steady **40k–47k** range for the rest of the year, with secondary highs in **September (47,307.0)** and **July (46,858.5)**.

## Visualizations
* **Total Revenue by Category:** Horizontal bar chart comparing revenue across product categories.
* **Monthly Sales Trend:** Line chart tracking monthly revenue fluctuations from 2022 to early 2025.
* **Transactions by Payment Method:** Bar chart showing transaction counts per payment type.
* **Total Spent Distribution & Outliers:** Boxplot highlighting order spread, median, interquartile range, and high-value orders.

## Project Structure
```text
├── cleaned_retail_sales.csv
├── retail_sales_eda.ipynb
└── README.md
