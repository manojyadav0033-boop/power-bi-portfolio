# Sales Performance Dashboard

**By Yadav Manoj, Senior Power BI Developer**

Four-page executive sales dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up.

[View as PDF](sales-performance-dashboard.pdf) · [Download the Power BI project](sales-performance-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. Overview

KPI cards with sparklines, revenue vs target vs prior year, region mix and pipeline funnel.

![Sales Performance: Overview](1-overview.png)

## 2. Products and regions

Revenue heatmap and margin trend with forecast.

![Sales Performance: Products and regions](2-products-and-regions.png)

## 3. Sales team

Rep leaderboard, win rate vs attainment and target bullets.

![Sales Performance: Sales team](3-sales-team.png)

## 4. Customers

New vs returning, segments, top customers and average order value trend.

![Sales Performance: Customers](4-customers.png)

## Data model

10 relationships and 126 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactSales["FactSales"]
  Date["Date"]
  Region["Region"]
  Product["Product"]
  FactRegionMonth["FactRegionMonth"]
  FactRep["FactRep"]
  Sales_Rep["Sales Rep"]
  Customer["Customer"]
  Segment_Share["Segment Share"]
  Date -->|"Date"| FactSales
  Region -->|"RegionId"| FactSales
  Product -->|"ProductId"| FactSales
  Date -->|"Date"| FactRegionMonth
  Region -->|"RegionId"| FactRegionMonth
  Date -->|"Date"| FactRep
  Sales_Rep -->|"RepId"| FactRep
  Region -->|"RegionId"| Sales_Rep
  Region -->|"RegionId"| Customer
  Region -->|"RegionId"| Segment_Share
```

## Open it in Power BI Desktop

1. Download the [project zip](sales-performance-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `Sales Performance.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
