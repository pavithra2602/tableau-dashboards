# Retail Sales Performance Dashboard (Tableau)

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/pavithra.menon/viz/Retailsalesdashboard_17974852224080/Dashboard1)

![Dashboard](dashboard.png)

## Objective
Build an interactive dashboard that shows how a retail business performs across products, regions, cities, customers and discounts, so a manager can see where revenue and profit come from.

## Data
`../data/bi_ready_sales.csv`: 5,000 orders (2024-2025) joined with customer details (age group, gender).
Note: this dataset is synthetic, created for learning. The insights describe the simulated business, not a real company.

## What the dashboard includes
- 4 KPI cards: Total Revenue, Total Profit, Profit Margin, Orders
- Monthly revenue trend with a trend line
- Revenue by category and by city (12 cities)
- Region x Category profit heatmap
- Discount band vs profit margin
- Revenue by age group and gender
- Payment mode share
- Interactive Region and Category filters that update every chart, plus click-to-filter on the category chart

## Calculated fields
- `Margin %` = `SUM([profit]) / SUM([revenue])`
- `Discount Band` = `IF [discount] = 0 THEN "None" ELSEIF [discount] <= 0.1 THEN "Low" ELSE "High" END`

## Key insights
- Electronics generates about 58% of total revenue (around 1.5M of 2.6M).
- Higher discounts reduce profitability: margin is about 34% with no discount, about 29% with a low discount and about 21% with a high discount.
- Customers aged 50+ bring in the most revenue of any age group.
- Chennai is the top city by revenue, and Kolkata and Patna are among the lowest.
- Revenue is spread almost evenly across payment modes, at about 20% each.
- Overall profit margin is 29.6% on 2.6M revenue and 5,000 orders.

## Recommendations
- Review high-discount offers, because they cut margin by roughly 13 percentage points versus no discount.
- Focus marketing on the 50+ segment and on Electronics, the biggest revenue drivers.
- Investigate the lowest-revenue cities for growth opportunities.

## Tools
Tableau Public, Python (data generation)

**Author:** Pavithra Menon · pavithramenon2002@gmail.com
