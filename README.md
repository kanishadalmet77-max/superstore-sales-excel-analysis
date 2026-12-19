# superstore-sales-excel-analysis
Excel sales and profit analysis of a 9,994-row Superstore dataset using SUMIFS, COUNTIFS, interactive XLOOKUP order lookup, and regional performance charts.

# Superstore Sales & Profit Analysis (Excel)

Day 1 milestone of my Data Analytics roadmap—cleaning, summarizing, and visualizing a 9,994-row retail dataset in Microsoft Excel.

## Key Features
- **Regional Performance Summary:** Calculated total revenue, Technology category sales, Technology order counts, and total profit across West, East, Central, and South regions using `SUMIFS` and `COUNTIFS`.
- **Interactive Order Lookup Tool:** Built an `XLOOKUP` query tool with data validation dropdowns to retrieve Customer Name, Product Name, Sales, and Profit by Order ID (`CA-2011-115812`, etc.).
- **Data Visualization:** Created a clustered column chart comparing regional sales and profit performance.

## Key Takeaway
While **West** ($725,457.82) and **East** ($678,781.24) generate comparable top-line revenue, **West** converts that into **$108,418.45** in profit versus **East's $91,522.78**, highlighting stronger profit margin efficiency in the West region.

## Dashboard Preview
![Regional Sales and Profit Performance](dashboard_preview.png)

## Interactive Pivot Dashboard Update (v2)
- Added a `Pivot_Dashboard` worksheet breaking down **Category Sales by Region** (`$2,297,201` total sales across Central, East, South, and West).
- Included interactive **Segment** (Consumer, Corporate, Home Office) and **Ship Mode** (First Class, Same Day, Second Class, Standard Class) slicers for dynamic filtering.
- Key takeaway: **Technology** leads overall category sales (`$836,154`), with **West** (`$725,458`) and **East** (`$678,781`) driving the bulk of regional revenue.

![Category Sales by Region Pivot Dashboard](pivot_dashboard.png)
