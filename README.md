# Sales data prepared in pandas

Task 1 of my Data Science and Analytics internship at Future Interns, January 2026.

I took four years of orders from a shop, prepared them in pandas and loaded them into Power BI. The preparation holds up. The dashboard has mistakes, and I list them below.

**The data:** the public Superstore sample, a made-up US retailer. 9,994 order lines from 5,009 orders, January 2014 to December 2017.

## What I did

In [`notebooks/sales_analysis.ipynb`](notebooks/sales_analysis.ipynb):

- read the file with the right text encoding and tidied the column names
- turned the order and ship dates into real dates
- added the year, quarter, month and month name
- worked out the profit margin on each line
- checked for duplicate rows (there were none) and missing values
- exported a 24-column table for Power BI

## What the data says

| Category | Sales | Profit | Margin |
|---|---:|---:|---:|
| Technology | $836,154 | $145,455 | 17.4% |
| Office Supplies | $719,047 | $122,491 | 17.0% |
| Furniture | $742,000 | $18,451 | 2.5% |
| **Total** | **$2,297,201** | **$286,397** | **12.5%** |

- **Furniture sells well and keeps almost nothing.** Tables alone lost $17,725.
- **Big discounts lose money.** Order lines discounted by more than 20% lost $135,376 between them.
- **The Central region is the weakest for profit,** with a 7.9% margin against 14.9% in the West.

I recalculated these figures from the data in December 2026. They are not read off the dashboard.

## What is wrong with the dashboard

`powerbi/Task1_Business_Sales_Performance.pbix` has several visuals I set up badly:

- "Profit by Region" and "Sales Trend" count order lines. They should add up money.
- "Category Performance" shows months, not categories.
- The Sales, Profit and Profit Margin cards show single rows, which is why Sales reads $0 or $1.
- The trend is sorted by size, so the months are out of order.

Please use the table above and not the screenshots in `visuals/`. The fix is to sum sales and profit in every visual, put category on the category chart, and sort the trend by month number.

## Files

| Path | What it is |
|---|---|
| `data/Sample - Superstore.csv` | The original data |
| `notebooks/sales_analysis.ipynb` | The pandas preparation |
| `powerbi/powerbi_sales_model.csv` | The prepared table |
| `powerbi/Task1_Business_Sales_Performance.pbix` | The dashboard, with the problems above |
| `visuals/` | Screenshots of that dashboard |

**Tools:** Python, pandas, NumPy, Power BI Desktop, VS Code

See it with my other data projects: [reilyn-naidoo.vercel.app/projects/data-analytics](https://reilyn-naidoo.vercel.app/projects/data-analytics)
