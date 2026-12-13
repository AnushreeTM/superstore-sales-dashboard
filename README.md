# Superstore Sales Dashboard – Tableau

Interactive sales dashboard built in Tableau to analyse sales, profit and quantity performance, with a year-over-year comparison and a dynamic year selector.

## Dashboard Preview

![Sales Dashboard](images/sales_dashboard.png)

## Business Questions

1. How are sales, profit and quantity performing compared with the previous year?
2. Which months had the highest and lowest performance?
3. Which product subcategories drive the most sales and profit, and which are making a loss?
4. How do weekly sales and profit trend against the average?

## Dashboard Features

- **KPI cards** – Total Sales, Total Profit and Total Quantity with % change vs previous year (▲ / ▼)
- **Monthly trend lines** – current year vs previous year, with the highest and lowest months highlighted
- **Sales & Profit by Subcategory** – current vs previous year sales, profit/loss colouring, and a marker for subcategories where sales have declined
- **Weekly trends** – sales and profit by week, coloured above or below the average, with average reference lines
- **Dynamic year selector** – a parameter that updates the entire dashboard
- **Custom tooltips, show/hide filter panel and navigation buttons**

## Key Insights

- Sales grew by about 20% compared with the previous year, with profit up about 14% and quantity up about 27%.
- Phones and Chairs are the top-selling subcategories.
- Tables is the main loss-making subcategory.
- Machines, Envelopes and Fasteners saw sales decline compared with the previous year.

## Tools & Techniques

- **Tableau Public**
- Calculated fields and parameters
- LOD expressions (FIXED)
- Table calculations (WINDOW_MAX / WINDOW_MIN)
- Dual-axis charts and custom number formatting
- Dashboard containers, actions and navigation buttons

## Dataset

Superstore sales dataset (Orders, Customers, Products and Location tables) covering 2020–2023.

## Project Structure

    superstore-sales-dashboard/
    ├── README.md
    └── images/
        └── sales_dashboard.png
