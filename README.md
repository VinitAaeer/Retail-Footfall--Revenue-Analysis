# Retail Footfall & Revenue Dashboard (Excel)

A personal portfolio project. A 3-page Excel dashboard that shows why a retail business lost revenue even though customer visits stayed the same, and what to do about it.

Dataset: [add your dataset source here]

## Business problem

Revenue fell about 18% over the last 6 months compared with the 6 months before. Footfall (store visits) did not fall. The business did not know why sales dropped or where to act first.

## Goal

Find out what caused the drop (visitors, conversion or bill size), find where it hurts most, and suggest actions with an estimated impact.

## Key findings

- Revenue fell about 18% while footfall stayed flat (+0.9%). Footfall is not the problem.
- Customers spend less per bill (average order value down by ₹205). This causes about 71% of the revenue loss.
- Discounts went up by about 5.7 pp. This cut gross margin by about 5.2 pp, mostly in Electronics.
- Sales dropped in every region. West (-22%) and East (-20%) are the worst.
- Action 1: capping the Electronics discount at 15% adds about ₹15.8 L profit.
- Action 2: bundles and add-ons at checkout add about ₹31.1 L revenue. These are estimates.

## Dashboard pages

| Page | What it shows |
|---|---|
| What Happened | 6 KPI cards (Revenue, Footfall, Conversion, Average Order Value, Gross Margin, Average Discount), revenue bridge, revenue vs footfall trend, 4 key messages |
| Why It Happened | Discount and margin by category, monthly trend, region and store comparison |
| What to do | 4 recommended actions with owner, timing and estimated impact |

Region, Category and Month filters are synced on all pages. Store and Sub-category filters are on the Why It Happened page.

Screenshots: [What Happened](images/what-Happened.png) · [Why It Happened](images/why-it-happened.png) · [What to do](images/what-to-do.png)

## How it was built

- Data model: a star schema with two fact tables (`Fact_Sales`, `Fact_Footfall`) and three dimension tables (`Dim_Date`, `Dim_Store`, `Dim_Product`).
- Extra tables: measure tables (Prior 6M and Current 6M, KPI cards, Revenue bridge, Action impact), assumption tables (AOV Recovery, Conversion Recovery, Gap Recovery, Discount Cap, Bridge Steps), and a colour table for the red/green KPI arrows.
- DAX: revenue, footfall, conversion, average order value, discount %, margin %, current vs prior period, revenue bridge, action impact, colour rules.
- Revenue bridge: Revenue = Footfall × Conversion × Average Order Value, so the drop is split into three effects.
- Report: 3 pages with synced slicers.

## How to open

1. Download `Footfalldash final.xlsx`.
2. Open it in Excel workbook.
3. If asked, go to Home > Transform data and point the data source to your local file, then Close & Apply.

## Limitations

- Two fixed 6-month periods are compared. Seasonality is not adjusted.
- Footfall is counted per store, so Footfall and Conversion do not change with Category. Read them with Category = All.
- Action impacts are estimates based on my assumptions, not forecasts.
- The data is aggregated, so single bills and customers cannot be analysed.

## Tools
 Power Query, Power pivot, DAX,Pivot Tables,Pivot Charts 

## Author

Vinit Vijay Aaeer | www.linkedin.com/in/vinitaaeer
