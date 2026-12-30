# QuickBasket Ops Review: Tableau Dashboard

A two-page interactive Tableau dashboard for QuickBasket, a grocery delivery business with 12 dark stores in Bengaluru, Delhi, Kolkata and Mumbai. It covers January 2025 to June 2026. This was a class project.

## Page 1: Sales and Customers

![Sales and Customers page](page1_sales_and_customers.jpg)

## Page 2: Delivery

![Delivery page](page2_delivery.jpg)

## Main findings

- **Sales are growing but below target.** H1 2026 Net Sales are up 55% on H1 2025, yet no month reached the combined target.
- **28% of delivered orders arrive late.** Bengaluru evenings are the weakest slot, with 29.3% on time.
- **The top seller has a delivery problem.** Whitefield Hub has the highest Net Sales, but only 17.7% of its orders are on time.
- **Late deliveries cost ratings.** Late orders average 3.60 stars, against 4.26 for on-time orders.
- **Repeat customers matter most.** They bring 74.4% of Net Sales.
- **Staples has the lowest margin (12.0%)**, even though its discount is only 4.3%.

## Key numbers

| Net Sales | Profit Margin | Delivered Orders | Avg Order Value | On-Time % | Avg Rating |
|---|---|---|---|---|---|
| Rs 18.7 lakh | 22.7% | 5,551 | Rs 337 | 71.6% | 4.07 |

## What you can do in the dashboard

- Filter by city, category and month
- Rank stores by Net Sales, Profit, Orders or On-Time %, and choose how many to show
- Click a store on the map to see its sales against target
- Hover over a city in Orders by Delay to highlight it in the map and heatmap
- Move between pages with the side panel buttons

## Tableau features used

- Relationships between the Orders, Stores and Targets tables, so monthly targets are not counted twice
- FIXED level of detail (LOD) calculations for customer type, order frequency and city averages
- Table calculations for store rank, share of orders and month-on-month growth
- Parameters, dashboard filter and highlight actions, and navigation buttons

## How to open it

1. Download [`QuickBasket_Dashboard.twbx`](https://github.com/SwastikaGhosal2040/QuickBasket-Tableau-Dashboard/raw/main/QuickBasket_Dashboard.twbx).
2. Open it in Tableau Desktop 2026.2 or later. The data is packed inside the file.
