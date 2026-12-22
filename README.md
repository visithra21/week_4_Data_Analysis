# Tableau Public – Business Intelligence Dashboard

## Project overview
This learning project uses a fictional retail order-line dataset to build an interactive business intelligence dashboard in Tableau Public. It supports sales, customer, product-category, and regional analysis.

## Files
- `sales_dataset.csv` — prepared dataset for Tableau.
- `dashboard_build_guide.md` — step-by-step instructions, calculated fields, recommended charts, and dashboard layout.
- `README.md` — project overview and data notes.

## Dataset fields
| Field | Description |
|---|---|
| Order ID | Unique order identifier; repeated where an order contains multiple products. |
| Order Date | Date the order was placed. |
| Customer Name | Fictional customer name. |
| City | Customer city. |
| Region | Broad sales region label. |
| Category | Product category. |
| Product | Product name. |
| Quantity | Units purchased on this order line. |
| Unit Price | Price per unit. |
| Sales | Quantity multiplied by unit price. |

## Data notes
- All records and names are fictional and created for practice.
- Each row represents one order line, not one whole order.
- `Sales` is calculated as `Quantity * Unit Price`.
- The dataset contains no returns, taxes, shipping, discounts, or profit/cost information. Do not claim to analyse profit or net revenue.

## How to use
1. Open Tableau Public.
2. Connect to `sales_dataset.csv`.
3. Check that `Order Date` is a Date and `Sales`, `Quantity`, and `Unit Price` are numeric.
4. Follow `dashboard_build_guide.md` to create worksheets, filters, and the dashboard.
5. Publish the completed workbook to Tableau Public.
6. Save the published Tableau URL and GitHub repository URL for the internship dashboard submission.
