# Car Sales Dashboard — Power BI

A two-page Power BI report built on a car sales dataset, made to answer the questions a sales team actually asks: which customers and models matter, how regions perform, and where pricing can be adjusted.

![Overview page](screenshots/dashboard-overview.png)

## Report pages

**Overview**

- KPI cards for YTD Total Sales, YTD Average Sales and YTD Cars Sold, each with its month-over-month change and the MTD figure
- YTD sales weekly trend (line chart)
- YTD total sales by body style and by colour (donut charts)
- YTD cars sold by dealer region (map)
- Company-wise sales trend table: average price, cars sold, total sales and percentage of YTD total
- Slicers for body style, dealer name, transmission and engine

![Details page](screenshots/dashboard-details.png)

**Details**

- A car-level table (Car_Id, date, customer, dealer, company, colour, model, total sales) under the same KPI header, so any summary number can be traced back to the rows behind it

## Files

- `car-sales-dashboard.pbix` — the Power BI Desktop file
- `screenshots/` — captures of both report pages

## Tools

Power BI Desktop: data cleaning and shaping, a data model with related tables, DAX measures for the KPI cards, and the report layout.

## Notes

The `.pbix` is the working file, so the screenshots are here to show the result without opening Power BI.
