# Myntra Sales & Product Analytics Dashboard | Power BI

An interactive Power BI project that explores Myntra-style ecommerce sales, order trends, product inventory, brand performance, and customer order outcomes through a visually engaging two-page dashboard.

## Dashboard Preview

### Sales Overview
![Myntra Sales Overview Dashboard](Screen Shorts/sales_overview.png)

### Product Analysis
![Myntra Product Analysis Dashboard](Screen Shorts/sales_overview.png)

> **Tip:** Upload the two dashboard preview images to the root of your GitHub repository using the filenames `sales_overview.webp` and `product_analysis.webp` so the images render correctly.

---

## Project Overview

This project presents ecommerce order and product data in an interactive Power BI report. It brings sales performance and product-level analysis together so users can explore key business metrics, compare categories and brands, review city-tier results, and understand inventory and order status.

The report is organized into two pages:

- **Sales Overview** — focuses on order and revenue KPIs, city-tier distribution, category performance, and brand-wise order comparison.
- **Product Analysis** — focuses on product distribution, size-wise inventory, brand revenue performance, city-tier revenue analysis, top products, and order-status distribution.

## Dashboard Pages & Visuals

### 1. Sales Overview

| Visual / KPI | What it shows |
|---|---|
| Total Orders | Overall order count |
| Total Revenue | Revenue generated from orders |
| Orders by City Tier | Order share across Tier 1, Tier 2, and Tier 3 cities |
| Orders by Category | Order volume by product category |
| Orders by Brand | Brand-wise order comparison |
| Brand, Category, and City Tier slicers | Interactive filters to explore selected segments |

### 2. Product Analysis

| Visual / KPI | What it shows |
|---|---|
| Product Distribution | Product mix across categories |
| Size-Wise Inventory | Inventory quantity by size |
| Brand Performance (Revenue) | Revenue comparison across brands |
| City Tier Analysis (Revenue) | Revenue by city tier |
| Top 10 Products by Revenue | Highest-revenue products with brand, category, orders, and revenue |
| Order Status Distribution | Delivered, cancelled, returned, and shipped order breakdown |
| Total Products | Product count KPI |
| Total Orders | Order count KPI |

## Key Features

- Two-page Power BI dashboard with a consistent Myntra-inspired pink and purple theme.
- KPI cards for order and revenue performance.
- Interactive slicers for brand, category, and city tier.
- Category and brand comparisons using charts.
- Product inventory analysis by size.
- Revenue analysis by brand and city tier.
- Top 10 product revenue table.
- Order-status distribution analysis.
- Dashboard navigation between Sales Overview and Product Analysis.
- Data labels, chart titles, and formatted revenue/order values for easier reading.

## Dataset Files

This repository project uses the following CSV datasets:

| File | Description |
|---|---|
| `myntra_orders_master.csv` | Main order-level dataset containing 180,000 records and 18 fields |
| `myntra_summer_orders.csv` | Seasonal summer orders dataset |
| `myntra_winter_orders.csv` | Seasonal winter orders dataset |
| `myntra_festive_orders.csv` | Festive-season orders dataset |
| `myntra_product_catalog.csv` | Product catalog with SKU, brand, category, base price, size inventory, and season |
| `myntra_web_catalog.csv` | Product web catalog with SKU, product details, ratings, and review counts |

### Main Order Fields

The order datasets include:

`Order_ID`, `SKU`, `Brand_Name`, `Product_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Return_Flag`, `Quantity`, `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue`, and `Payment_Mode`.

### Product Catalog Fields

The product catalog includes SKU and product information, brand, gender, category, product name, base price, inventory columns by size (`XS`, `S`, `M`, `L`, `XL`), and season.

### Web Catalog Fields

The web catalog includes SKU, product name, brand, category, web rating, and review count.

> The datasets are project datasets provided with this dashboard. Treat the figures as dataset-based analysis, not as official live Myntra business reporting.

## Tools & Technologies

- **Microsoft Power BI Desktop** — dashboard development and visualization
- **CSV datasets** — data source files
- **Power Query** — data loading and transformation within Power BI
- **DAX** — KPI and analytical measures
- **Data visualization** — cards, bar charts, column charts, donut charts, and tables

## How to Open the Project

1. Download or clone this repository.
2. Install **Power BI Desktop**.
3. Open `myntra_project.pbix`.
4. If Power BI prompts you to update data source paths, browse to the CSV files included in the repository.
5. Select **Refresh** to load the data.
6. Use the report slicers and page navigation buttons to explore the dashboard.

## Repository Structure

```text
Myntra-Sales-Product-Analytics/
│
├── myntra_project.pbix
├── myntra_orders_master.csv
├── myntra_summer_orders.csv
├── myntra_winter_orders.csv
├── myntra_festive_orders.csv
├── myntra_product_catalog.csv
├── myntra_web_catalog.csv
├── sales_overview.webp
├── product_analysis.webp
└── README.md
```

## Business Questions Explored

- How many orders and how much revenue are represented in the dataset?
- Which product categories generate the most orders?
- Which brands lead in order volume and revenue?
- How are orders and revenue distributed across city tiers?
- How is product inventory distributed across sizes?
- Which products contribute the most revenue?
- What is the distribution of delivered, shipped, cancelled, and returned orders?

## Author

**Vishakha Maisuriya**

- GitHub: [vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)

## Disclaimer

This is a portfolio and data-analytics project built using the included datasets. It is not affiliated with Myntra and does not represent official company data or live business performance.
