# ShopZone – E-Commerce Sales Analytics

An end-to-end e-commerce data analytics portfolio project using **Python, MySQL, and Microsoft Power BI**. ShopZone explores customer, order, product, and payment data to understand sales performance and present business metrics through an interactive dashboard.

## Project Objectives

- Clean and prepare raw e-commerce datasets.
- Store structured data in a MySQL database.
- Use SQL to answer business questions about sales and customers.
- Build an interactive Power BI dashboard.
- Communicate findings through KPIs, charts, and filters.

## Tools and Technologies

| Tool | How it was used |
|---|---|
| Python | Data cleaning and preparation |
| Pandas and NumPy | Handling missing values, duplicates, and data transformations |
| MySQL | Storing datasets and querying business data |
| SQL | Revenue, order, customer, product, and payment analysis |
| Power BI | Data modelling and interactive dashboard |
| DAX | KPI and measure calculations |

## GitHub Repository Structure

```text
ShopZone/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── customers.csv
│   │   ├── orders_raw.csv
│   │   ├── order_items_raw.csv
│   │   ├── payments.csv
│   │   └── products.csv
│   │
│   └── cleaned/
│       ├── customers_cleaned.csv
│       ├── orders_cleaned.csv
│       ├── order_items_cleaned.csv
│       ├── payments_cleaned.csv
│       └── products_cleaned.csv
│
├── python/
│   └── data_cleaning.py
│
├── sql/
│   └── shopzone_analysis_queries.sql
│
├── powerbi/
│   └── shopzone_analytics.pbix
│
└── screenshots/
    └── dashboard.png
```

*Add the matching files to these folders when uploading the project. The tree above is a suggested repository layout; files that are not included in your upload still need to be added by you.*

## Dataset Overview

The project uses five related datasets:

| Dataset / Table | Description |
|---|---|
| `customers` | Customer details and location information |
| `orders` | Order dates, order status, sales channel, and shipping information |
| `order_items` | Products, quantities, discounts, and line totals for each order |
| `payments` | Payment amounts, payment methods, and payment status |
| `products` | Product names, categories, prices, and profit information |

The cleaned dataset contains **250 customers, 1,500 orders, 3,023 order items, 1,500 payment records, and 20 products**.

## Project Workflow

1. **Data collection:** Started with five raw CSV datasets.
2. **Data cleaning with Python:** Checked missing values, removed duplicate records, standardized inconsistent values, and corrected invalid order-item records.
3. **Database preparation:** Imported the cleaned datasets into the MySQL database named `shopzone`.
4. **SQL analysis:** Queried the database to explore revenue, category performance, monthly orders, customer contribution, order statuses, and payment methods.
5. **Power BI development:** Connected the ShopZone tables, created measures, and designed report visuals.
6. **Dashboard reporting:** Used KPI cards, charts, and slicers to make the results easier to explore.

## Power BI Dashboard

The supplied Power BI report includes KPI cards and visuals for:

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value (AOV)
- Revenue by product category
- Monthly revenue trends
- Order status distribution
- Category and payment-method comparison

The report also includes slicers for **Month, City, and Payment Method**.

## Selected Business Results

The project analysis produced the following results:

- Total revenue: **₹21,859,174.30**
- Total orders: **1,500**
- Total customers: **250**
- Total order-item records: **3,023**
- Total products: **20**

Revenue by category:

| Category | Revenue (INR) |
|---|---:|
| Fashion | ₹6,985,612.75 |
| Beauty | ₹6,108,973.15 |
| Electronics | ₹4,580,516.25 |
| Home | ₹4,184,072.15 |

These are results from the project dataset and may differ if the data or report filters are changed.

## How to Open the Power BI Report

1. Install or open **Microsoft Power BI Desktop**.
2. Open `powerbi/shopzone_analytics.pbix`.
3. If prompted, update the MySQL connection details to match your local setup.
4. Confirm that the `shopzone` database and required tables are available.
5. Refresh the report to load the latest data.
6. Use the Month, City, and Payment Method slicers to explore the dashboard.

## Key Skills Demonstrated

- Data cleaning and data wrangling
- Python programming with Pandas and NumPy
- SQL querying and relational database management
- Data modelling and DAX measures
- KPI development and dashboard design
- Business analysis and data visualization

## Portfolio Summary

ShopZone demonstrates an end-to-end data analytics workflow, from cleaning raw e-commerce data with Python and organizing it in MySQL to analyzing business performance with SQL and presenting results in Power BI. The project highlights practical skills in data preparation, database querying, KPI development, and interactive reporting.

## Notes

- This is a portfolio and learning project.
- Do not upload passwords, database credentials, or other private connection details to GitHub.
- If the CSV files contain personal or sensitive information, replace them with anonymized sample data or omit them before making the repository public.
- Keep the `.pbix` file in the `powerbi/` folder. Large files may require Git Large File Storage (Git LFS).

---
**Project:** ShopZone  
**Domain:** E-Commerce Analytics  
**Tools:** Python | MySQL | SQL | Power BI
