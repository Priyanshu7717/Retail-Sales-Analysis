# Retail Sales Analysis

## Project Overview
This project focuses on analyzing retail order data to understand sales performance, customer behavior, product performance, and order operations.

The goal is to convert raw retail data into meaningful business insights using Python, SQL, and Power BI.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Jupyter Notebook
- VS Code

## Project Structure
```text
Retail_Sales_Analysis/
│
├── data/
│   ├── raw/
│   │   └── retail_orders_raw_dataset.csv
│   └── processed/
│       └── retail_orders_cleaned.csv
│
├── notebooks/
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_EDA.ipynb
│   └── 04_Data_Visualization.ipynb
│
├── images/
├── dashboard/
│   └── Retail_Sales_Dashboard.pbix
├── reports/
│   └── Business_Insights_Report.md
│
├── README.md
└── requirements.txt
```

## Data Cleaning
- Removed duplicate records.
- Handled missing values in City, Payment_Method, and Sales_Channel.
- Standardized order status values.
- Converted columns to appropriate data types.
- Retained missing Delivery_Days values where they were not applicable.

## Exploratory Data Analysis
Performed analysis to understand:
- Sales and revenue performance.
- City-wise revenue.
- Category-wise and product-wise performance.
- Monthly revenue trends.
- Order status distribution.
- Payment method distribution.
- Product-wise return and cancellation rates.
- Average delivery time across cities.

## Power BI Dashboard
Created an interactive-style dashboard containing:
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Order Status Distribution
- City-wise Revenue
- Category-wise Revenue
- Monthly Revenue Trend
- Product-wise Revenue
- Payment Method Distribution
- Product-wise Return Rate
- Product-wise Cancellation Rate
- City-wise Average Delivery Days

## Business Insights
The analysis helps understand:
- Which cities and product categories contribute to revenue.
- How orders are distributed across different statuses.
- Which products have higher return and cancellation rates.
- How delivery time varies across cities.
- How sales performance changes over time.

## Key Metric
Revenue is calculated for delivered orders using:

`Revenue = Quantity × Unit_Price × (1 - Discount_Percent / 100)`

## Conclusion
This project demonstrates an end-to-end retail data analysis workflow, from raw data cleaning and exploratory analysis to data visualization and dashboard development.

It helped develop practical skills in data preparation, analysis, visualization, and communicating business insights.