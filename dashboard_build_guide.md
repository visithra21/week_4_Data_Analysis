# Dashboard Build Guide

## 1. Connect and prepare the data
1. Open Tableau Public and choose **Text file**.
2. Select `sales_dataset.csv`.
3. In the Data Source page, verify:
   - `Order Date` has the Date data type.
   - `Sales`, `Quantity`, and `Unit Price` are numeric.
   - `Order ID`, `Customer Name`, `City`, `Region`, `Category`, and `Product` are dimensions.
4. Open a new worksheet.

## 2. Create calculated fields
Create these fields using **Analysis → Create Calculated Field**:

**Average Order Value**
```tableau
{ FIXED [Order ID] : SUM([Sales]) }
```
Use this field carefully: it returns the order total at order level. To show the average order value in a KPI, use `AVG([Average Order Value])` in a view where each order is represented once. A simpler alternative is to build a separate order-level sheet using `Order ID` and `SUM(Sales)`, then show the average of those order totals.

**Sales per Unit**
```tableau
SUM([Sales]) / SUM([Quantity])
```

## 3. Build the worksheets
Create the following sheets:

1. **Total Sales KPI** — place `SUM(Sales)` on Text; format as currency.
2. **Total Orders KPI** — place `COUNTD(Order ID)` on Text.
3. **Units Sold KPI** — place `SUM(Quantity)` on Text.
4. **Monthly Sales Trend** — place `Order Date` on Columns (Month, continuous or discrete) and `SUM(Sales)` on Rows; use a line chart.
5. **Sales by Category** — place `Category` on Rows and `SUM(Sales)` on Columns; sort descending; use bars.
6. **Sales by Region** — place `Region` on Rows and `SUM(Sales)` on Columns; use bars. Optionally add `City` to Detail or Tooltip.
7. **Top Products** — place `Product` on Rows and `SUM(Sales)` on Columns; sort descending. Optionally apply a Top 5 filter by SUM(Sales).
8. **Customer Sales** — place `Customer Name` on Rows and `SUM(Sales)` on Columns; sort descending.

## 4. Assemble the dashboard
1. Choose **New Dashboard**.
2. Set a clear title: **Retail Business Performance Dashboard**.
3. Place the three KPI sheets across the top.
4. Add Monthly Sales Trend and Sales by Category in the middle.
5. Add Sales by Region, Top Products, and Customer Sales below.
6. Keep labels readable and use consistent number formatting.

## 5. Add interactivity
Add filters for:
- Order Date
- Region
- Category

For each filter, choose **Apply to Worksheets → All Using This Data Source** so the dashboard views respond together.

For chart interaction, use **Use as Filter** on the Category and Region charts, or add a dashboard filter action via **Dashboard → Actions**.

## 6. Add insight captions
After reviewing your actual Tableau results, write 2–3 evidence-based observations, for example:
- Which category has the highest sales?
- Which region contributes the most sales?
- Which month has the highest sales?
Do not fill in these findings until you have checked the Tableau results.

## 7. Publish and submit
1. Sign in to Tableau Public.
2. Choose **Server → Tableau Public → Save to Tableau Public** (menu wording may vary).
3. Give the workbook a descriptive title.
4. Copy the public workbook URL after publishing.
5. Upload this project folder to GitHub.
6. Submit the GitHub repository URL and Tableau Public workbook URL where the internship dashboard asks for links. The screenshot also mentions LinkedIn; submit that post URL if the dashboard requests it.

## Important
This guide and dataset prepare the project, but the interactive dashboard itself must be built and published in Tableau Public. The CSV is fictional sample data for demonstrating the required techniques.
