# Amazon India Sales Analysis Dashboard (Excel)

## Author
**Nalinaksha Sarma**                                                                                           Data Analytics | Excel | SQL | Python | Power BI

## Project Overview
This project focuses on analyzing Amazon India sales data using Microsoft Excel to identify sales trends, evaluate business performance, and generate actionable insights through an interactive dashboard. PivotTables, PivotCharts, slicers, and data analysis techniques were used to explore different aspects of business performance.

## Dataset
The analysis is based on **10,000 sales records (rows)** across **13 different parameters (columns)** between **2024 to 2026**. 

## Tools & Technologies
- Microsoft Excel 2019
- PivotTables and PivotCharts
- Excel Slicers
- Data Cleaning and Data Analysis
- Interactive Dashboard Design

## Business Objectives
The project addresses four key business objectives:

1. **Overall Sales & Profit Performance** – Analyze total sales, profit, order volume, units sold, average order value, and profit margin.
2. **Category & Product Performance** – Identify top-performing product categories and products based on sales.
3. **Order Status Analysis** – Evaluate delivered, shipped, cancelled, and returned orders.
4. **Payment, Fulfillment & Geographic Analysis** – Examine sales and profit by payment method, fulfillment method, and state.

## Key Performance Indicators (KPIs)
| KPI | Result | Formula |
|---|---:|---:|
| Total Sales | ₹15.58 Crore | =sum[Total_sales_INR column] |
| Total Profit | ₹3.32 Crore | =sum[profit_INR column] |
| Total Orders | 10,000 | =counta[order_ID column] |
| Total Units Sold | 24,926 | =sum[quantity column] |
| Average Order Value | ₹15,578.99 | =average[total_sales_INR column] |
| Profit Margin | 21% | =Total Profit/Total Sales |

## Key Insights
- Electronics & Mobiles contributed approximately ₹12.36 Crore in sales, making it the leading category.
- 81.47% of orders were delivered, while 9.85% were returned or cancelled.
- Amazon FBA accounted for approximately 69% of fulfillment sales.
- Maharashtra recorded the highest sales at approximately ₹2.96 Crore, with 1,840 orders.
- UPI generated the highest profit among payment methods, at approximately ₹1.67 Crore.

## Business Recommendations
- Investigate product quality, packaging, and customer concerns to reduce returns in Electronics & Mobiles.
- Review cancellation patterns in Apparel & Fashion.
- Strengthen Amazon FBA operations and maintain efficient inventory levels.
- Maintain strong performance in Maharashtra, Karnataka, and Delhi while exploring growth opportunities in other states.

## Dashboard Preview

![Amazon India Sales Dashboard](screenshots/amazon-dashboard.png)

## Dashboard Features
- Interactive KPI cards
- Monthly and yearly slicers
- Category, payment method, fulfillment method, and order status filters
- Sales and profit analysis charts
- Top 10 products analysis
- Order status distribution
- State-wise sales map and order analysis

## Project Files
- [Amazon Sales Dashboard.xlsx](dashboard/Amazon%20Sales%20Dashboard.xlsx) – Excel workbook containing the sales data, analysis worksheets, PivotTables, and interactive dashboard.

## Conclusion
This project demonstrates practical Excel skills in data analysis, business reporting, PivotTable analysis, and interactive dashboard development. It translates raw sales data into meaningful business insights to support data-driven decision-making.
