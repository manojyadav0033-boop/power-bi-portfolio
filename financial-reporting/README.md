# Financial Reporting Dashboard

**By Manoj Yadav, Senior Power BI Developer**

Four-page finance dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up.

[View as PDF](financial-reporting-dashboard.pdf) · [Download the Power BI project](financial-reporting-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. P&L summary

Full statement with budget, variance and prior year, plus EBITDA margin trend.

![Financial Reporting: P&L summary](1-pl-summary.png)

## 2. Budget vs actual

EBITDA bridge showing what moved profit, and variance by business unit.

![Financial Reporting: Budget vs actual](2-budget-vs-actual.png)

## 3. Cash flow

Closing cash vs minimum cash policy, cash bridge and net cash flow with forecast.

![Financial Reporting: Cash flow](3-cash-flow.png)

## 4. Cost centres

Actual vs budget, cost by category and a variance heatmap.

![Financial Reporting: Cost centres](4-cost-centres.png)

## Data model

9 relationships and 129 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactPL["FactPL"]
  Date["Date"]
  Business_Unit["Business Unit"]
  Account["Account"]
  FactCash["FactCash"]
  CashOpening["CashOpening"]
  FactCostCentre["FactCostCentre"]
  Cost_Centre["Cost Centre"]
  Date -->|"Date"| FactPL
  Business_Unit -->|"BUId"| FactPL
  Account -->|"AccountId"| FactPL
  Date -->|"Date"| FactCash
  Business_Unit -->|"BUId"| FactCash
  Business_Unit -->|"BUId"| CashOpening
  Date -->|"Date"| FactCostCentre
  Business_Unit -->|"BUId"| FactCostCentre
  Cost_Centre -->|"CostCentreId"| FactCostCentre
```

## Open it in Power BI Desktop

1. Download the [project zip](financial-reporting-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `Financial Reporting.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
