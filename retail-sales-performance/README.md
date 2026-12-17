# Tableau Dashboard: Retail Sales Performance

_Author: Pavithra Menon_

> **Important:** Tableau workbooks (`.twb/.twbx`) can only be created inside Tableau itself.
> This folder gives you the dataset, the exact build spec and the calculated fields so you can build it in ~60-90 minutes,
> then **publish it to Tableau Public** and paste the link below. A live link + screenshot is what recruiters actually look at.

**Live dashboard:** _paste your Tableau Public link here_
**Screenshot:** save as `dashboard.png` in this folder and embed: `![Dashboard](dashboard.png)`

## Data
Connect Tableau to `../data/bi_ready_sales.csv` (Text file connector). Tableau Public is free.

## Calculated fields
```
Profit Margin     = SUM([profit]) / SUM([revenue])
Avg Order Value   = SUM([revenue]) / COUNTD([order_id])
Is Loss Order     = IF [profit] < 0 THEN "Loss" ELSE "Profit" END
Revenue vs LY     = SUM([revenue]) / LOOKUP(SUM([revenue]), -12) - 1      // table calc on monthly view
Discount Band     = IF [discount] = 0 THEN "None" ELSEIF [discount] <= 0.1 THEN "Low" ELSE "High" END
```

## Worksheets to build (8)
| # | Sheet | How |
|---|---|---|
| 1 | KPI cards | 4 text tables: Revenue, Profit, Margin, Orders |
| 2 | Monthly revenue trend | `order_date` (Month, continuous) on Columns, `SUM(revenue)` on Rows, add trend line |
| 3 | Revenue by category | Horizontal bars sorted descending, colour by `Profit Margin` |
| 4 | Region map | Filled map using `region`/`city`, size = revenue |
| 5 | Region x Category heatmap | Highlight table, colour = profit |
| 6 | Discount vs margin | Bar: `Discount Band` vs `Profit Margin` |
| 7 | Customer age group | Stacked bar: `age_group` split by `gender` |
| 8 | Payment mode share | Donut/pie |

## Dashboard assembly
1. New Dashboard -> size **Automatic** (or 1200x800) -> add KPI row on top, trend below, 2x2 grid of the rest.
2. Add **filters**: Year, Region, Category (apply to all worksheets: "Apply to worksheets > All using this data source").
3. Add **dashboard actions**: Use the Category chart as a filter for the others.
4. Add a title, consistent colour palette (use 1 colour family + 1 highlight) and tooltips.
5. File -> Save to Tableau Public.

## Insights to write up (3-5 bullets, based on YOUR findings)
- Which category/region drives profit vs only revenue?
- Seasonality (Q4)?
- Effect of discounts on margin?
