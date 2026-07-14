# Superstore Sales & Profit Analytics Dashboard

An interactive Power BI dashboard analyzing sales, profit, and returns 
performance using the Kaggle "Sample Superstore" dataset.

## Preview
![Dashboard Screenshot](dashboard_preview.png)

## Data Source
Kaggle: Sample Superstore Dataset (`Sample - Superstore.xls`)
- **Orders** — 21 columns covering order details, geography, category, sales, profit, discount
- **People** — maps Region to Regional Manager
- **Returns** — flags returned Order IDs

## Data Model
Built a relational model connecting the three tables via Order ID and Region, 
rather than working off a single flat file.

## Dashboard Features
- KPI cards: Total Sales, Total Profit, % Returned Orders — each with 
  comparison vs PY (Previous Year)
- Sales vs Previous Year trend line (2020–2023)
- Profit by Product, using a diverging color scale to flag loss-making products
- Profit by State (geo map)
- Sales by Segment (donut chart)

## Key Insights
- Sales grew 47.16% vs PY ($1.58M → $2.33M); Profit grew 48.85% vs PY 
  ($196.37K → $292.30K)
- % Returned Orders improved vs PY, dropping from 8.74% to 5.79% (-2.95% vs PY)
- **Tables** (Furniture category) is the biggest red flag — negative profit 
  despite steady sales, pointing to a pricing or discounting issue
- **Copiers** (Technology) is the strongest profit driver

## Tools
Power BI Desktop, Excel

## Files
- `Superstore Analytics Dashboard.pbix` — Power BI file
- `Sample - Superstore.xls` — source data
- `dashboard_preview.png` — dashboard screenshot
