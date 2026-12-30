# ecommerce-sales-analytics

## Project Overview
Interactive E-Commerce Sales Dashboard and data analytics project featuring KPIs, monthly revenue trends, category breakdowns, SQL queries, and Python EDA.

## Key Metrics
- **Total Revenue:** 48,60,000 INR
- **Total Profit:** 11,66,400 INR
- **Profit Margin:** 24%
- **Total Orders:** 2,430

## Folder Structure
```
ecommerce-sales-analytics/
├── data/
├── sql/
├── python/
├── dashboard/
└── README.md
```

## Core Power BI DAX Measures
```dax
Total Revenue = SUM(Sales[Revenue])

Profit Margin = DIVIDE(SUM(Sales[Profit]), [Total Revenue], 0)

Average Order Value = DIVIDE([Total Revenue], DISTINCTCOUNT(Sales[Order_ID]), 0)

MoM Revenue Growth = 
VAR PreviousMonthRevenue = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, MONTH))
RETURN
DIVIDE([Total Revenue] - PreviousMonthRevenue, PreviousMonthRevenue, 0)
```
