# Hotel Revenue Forecasting & Dynamic Pricing (Power BI)

## Overview
This project analyzes hotel booking demand to understand seasonality, forecast near-term demand, and evaluate dynamic pricing decisions. The dashboard is designed for revenue management and business stakeholders to monitor performance and identify revenue opportunities and cancellation risk.

## Tools
- Power BI (Power Query, DAX)
- Dataset: Hotel Booking Demand (CSV)

## Key Business Questions
- How do bookings, ADR, and revenue change by month/season?
- What does the next 6 months of demand look like (with uncertainty bands)?
- How does ADR move with demand (pricing alignment / elasticity signal)?
- Which channels/segments contribute high revenue but higher cancellation risk?

## Metrics Built (DAX)
- Net Bookings (non-cancelled)
- Total Revenue (cancellation-adjusted)
- ADR (Average Daily Rate)
- Occupancy Proxy (based on room nights / bookings logic)
- RevPAR (Revenue per Available Room proxy)
- Cancellation Rate

## Dashboard Pages
### 1) Executive Summary
KPIs (Revenue, ADR, Net Bookings, Cancellation Rate) + monthly trends and seasonality signals.

### 2) Forecast (6 Months)
Time-series forecast with confidence intervals to support budgeting, staffing, and pricing planning.

### 3) Drivers & Risk (Drill-through)
Breakdown by Room Type, Country, Distribution Channel, and Cancellation risk by channel.

## Business Takeaways
- Demand is strongly seasonal (summer peak).
- Peak-month revenue is price-led (ADR rises with demand).
- Cancellation risk increases in shoulder seasons and varies by channel.
- Opportunity: shift mix toward lower-cancellation channels and tighten policies during high-risk months.

## Files in This Repo
- `Hotel Revenue & Price Optimization (Forecasting).pbix` *(or link if you uploaded a PDF only)*
- `Hotel Revenue & Price Optimization (Forecasting).pdf` *(dashboard export)*
- `hotel_bookings.csv` *(optional — if allowed by dataset license; otherwise provide source link)*
- `README.md`

## How to Use
1. Download the `.pbix` file
2. Open in Power BI Desktop
3. If prompted, update the CSV file path in **Transform Data → Data Source Settings**
4. Refresh to reload data

## Screenshots
Add images here:
- `images/summary.png`
- `images/forecast.png`
- `images/revenue drivers.png`

## Contact
**Gargi Pathak**  

