# Sales Trend Visualization

Data analytics intern task: analyze sales data and visualize trends over time, by region, and by category.

## Files

| File | Description |
|---|---|
| `sales_raw.csv` | Sample transaction-level sales dataset (2024–2025) |
| `sales_trend_analysis.py` | Python script: loads data, computes summaries, generates charts |
| `Sales_Trend_Visualization.xlsx` | Excel version: raw data, monthly summary, region/category summary, native Excel charts |
| `chart1_monthly_revenue_trend.png` | Line chart — monthly revenue trend |
| `chart2_monthly_units.png` | Bar chart — monthly units sold |
| `chart3_revenue_by_region.png` | Horizontal bar chart — revenue by region |
| `chart4_category_share.png` | Pie chart — revenue share by category |
| `chart5_region_category_heatmap.png` | Heatmap — revenue by region × category |

## Dataset

`sales_raw.csv` is a synthetic dataset built to mimic realistic retail sales behavior:

- **Date**: Jan 1, 2024 – Dec 31, 2025 (daily transactions)
- **Region**: North, South, East, West
- **Category**: Electronics, Apparel, Home & Kitchen, Beauty, Sports
- **Units Sold**, **Unit Price**, **Revenue** (= Units × Price)

Built-in patterns for a realistic trend story:
- Seasonal spike in November–December (holiday demand)
- Seasonal dip in February
- ~12% year-over-year growth from 2024 to 2025

Replace this file with real sales data (same column names) to re-run the analysis on actual numbers.

## How to run (Python)

Requirements: `pandas`, `matplotlib`, `seaborn`

```bash
pip install pandas matplotlib seaborn
python sales_trend_analysis.py
```

This prints a summary (total revenue, best/worst month, top region, top category, YoY growth) to the console and saves 5 chart images to the working directory.

## How to use (Excel)

Open `Sales_Trend_Visualization.xlsx`:
- **Raw Data** — transaction-level records
- **Monthly Summary** — month-by-month Revenue/Units/AOV (formula-driven) with trend charts
- **Region & Category** — revenue breakdowns with bar and pie charts

All values are formulas, so editing the Raw Data tab automatically updates every summary and chart.

## Key findings (from the sample data)

- Total revenue: **$1,068,738** across **15,554 units**
- Best month: **Nov 2025** ($64,523) | Worst month: **Feb 2025** ($29,300)
- Top region: **North** ($281,667) | Top category: **Electronics** ($558,275)
- YoY growth: **+6.8%** (2024 → 2025)

## Next steps

- Swap in real sales data and re-run
- Add product-level or customer-level drill-downs
- Build a one-page summary deck or report from the key findings above
