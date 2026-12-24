# E-commerce and Marketing Dashboard

**By Manoj Yadav, Senior Power BI Developer**

Four-page e-commerce dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up.

[View as PDF](e-commerce-and-marketing-dashboard.pdf) · [Download the Power BI project](e-commerce-and-marketing-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. Revenue and orders

Monthly revenue vs prior year with forecast, and top products.

![E-commerce and Marketing: Revenue and orders](1-revenue-and-orders.png)

## 2. Marketing channels

Spend, return on ad spend and customer acquisition cost by channel.

![E-commerce and Marketing: Marketing channels](2-marketing-channels.png)

## 3. Funnel and conversion

Session to purchase, and conversion by device and channel.

![E-commerce and Marketing: Funnel and conversion](3-funnel-and-conversion.png)

## 4. Customer retention

Cohort heatmap, new vs returning revenue and lifetime value.

![E-commerce and Marketing: Customer retention](4-customer-retention.png)

## Data model

11 relationships and 125 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactSales["FactSales"]
  Date["Date"]
  Channel["Channel"]
  FactTraffic["FactTraffic"]
  FactMarketing["FactMarketing"]
  Product["Product"]
  Device["Device"]
  FactCohort["FactCohort"]
  Cohort["Cohort"]
  Months_Since["Months Since"]
  Date -->|"Date"| FactSales
  Channel -->|"ChannelId"| FactSales
  Date -->|"Date"| FactTraffic
  Channel -->|"ChannelId"| FactTraffic
  Date -->|"Date"| FactMarketing
  Channel -->|"ChannelId"| FactMarketing
  Product -->|"ProductId"| FactSales
  Device -->|"DeviceId"| FactTraffic
  Channel -->|"ChannelId"| FactCohort
  Cohort -->|"CohortIndex"| FactCohort
  Months_Since -->|"No"| FactCohort
```

## Open it in Power BI Desktop

1. Download the [project zip](e-commerce-and-marketing-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `E-commerce and Marketing.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
