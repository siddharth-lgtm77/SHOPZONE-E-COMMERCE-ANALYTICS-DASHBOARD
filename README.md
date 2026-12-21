ShopZone | E-Commerce Sales Analytics Dashboard
Project Overview
ShopZone is an e-commerce sales analytics portfolio project built using Python, MySQL and Microsoft Power BI. The project focuses on organizing e-commerce data, analyzing sales and order performance, and presenting business insights through an interactive Power BI report.
This repository contains the Power BI report file: `shopzone_analytics.pbix`.
Project Objectives
Analyze e-commerce sales and revenue performance.
Understand revenue contribution by product category.
Compare sales across different sales channels.
Track monthly revenue trends.
Monitor order status and payment-method patterns.
Present key business metrics in an interactive dashboard.
Tools & Technologies
Python: Data cleaning and preparation
MySQL: Data storage and SQL-based analysis
Power BI: Data modeling, DAX measures and dashboard development
Excel / CSV: Dataset preparation and source files
Data Model
The report uses these ShopZone tables:
Table	Purpose
`shopzone customers`	Customer information and customer locations
`shopzone orders`	Order dates, sales channels and order statuses
`shopzone order_items`	Order line items, quantities and line totals
`shopzone payments`	Payment information and payment methods
`shopzone products`	Product details, categories and unit prices
Dashboard Contents
The uploaded Power BI file contains one report page, named Page 2, with the following visuals:
KPI Cards
Total Revenue
Total Orders
Total Customers
Average Order Value
Unit Price
Charts and Analysis
Revenue by Category: Donut chart showing category contribution to revenue.
Revenue by Category: Bar chart for comparing category revenue.
Monthly Revenue - 2025: Column chart showing revenue across months.
Order by Status: Column chart showing order counts by status.
Category by Payment Methods: Matrix comparing product categories and payment methods.
Interactive Filters
Month
City
Payment Method
The slicers are intended to help users explore the report using different time periods, customer locations and payment methods.
Key Business Questions
Which product categories contribute the most to revenue?
How does revenue change month by month?
Which sales channels generate revenue?
What is the distribution of orders across statuses?
How are payment methods distributed across product categories?
How do the dashboard KPIs change when filters are applied?
Important Metrics
Total Revenue: Sum of order-item line totals.
Total Orders: Number of orders, based on the report's order measure.
Total Customers: Customer count shown by the report.
Average Order Value (AOV): Average revenue per order, calculated using the report's AOV measure.
Unit Price: Product unit-price metric displayed on the report.
Use the definitions and DAX measures in the Power BI model when validating or explaining the displayed results.
Project Workflow
Collected the ShopZone e-commerce source datasets.
Cleaned and prepared the data using Python.
Imported the prepared data into MySQL.
Used SQL queries to explore sales, orders, customers, products and payments.
Connected the ShopZone tables to Power BI.
Built report visuals, KPI cards and slicers.
Designed the dashboard to support interactive business analysis.
How to Open the Dashboard
Download or clone this project.
Open `shopzone_analytics.pbix` using Microsoft Power BI Desktop.
If Power BI requests access to the data source, update the connection settings to match your MySQL environment.
Refresh the data after confirming that the required tables and relationships are available.
Use the Month, City and Payment Method slicers to explore the report.
Portfolio Summary
ShopZone | E-Commerce Sales Analytics Dashboard
Developed an end-to-end e-commerce analytics project using Python, MySQL and Power BI. Cleaned and prepared customer, order, order-item, payment and product datasets; stored the data in MySQL; and created an interactive Power BI dashboard to analyze revenue by category, monthly revenue trends, sales channels, order statuses and payment methods. Presented key performance indicators including total revenue, total orders, total customers and average order value.
Notes and Limitations
The README describes the visuals and fields identified in the supplied Power BI report.
The PBIX currently contains one report page. Additional pages can be added as the project expands.
Dashboard values may change when the data is refreshed or filters are applied.
Ensure the MySQL connection and data model relationships are correct before refreshing or publishing the report.
---
Project: ShopZone  
Project Type: E-Commerce Data Analytics  
Tools: Python | MySQL | Power BI
