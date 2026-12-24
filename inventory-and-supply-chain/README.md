# Inventory and Supply Chain Dashboard

**By Manoj Yadav, Senior Power BI Developer**

Four-page supply chain dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up.

[View as PDF](inventory-and-supply-chain-dashboard.pdf) · [Download the Power BI project](inventory-and-supply-chain-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. Stock health

Days of cover vs target, and items that will run out first.

![Inventory and Supply Chain: Stock health](1-stock-health.png)

## 2. Supplier performance

Ranked scorecard for on-time delivery, quality and lead time.

![Inventory and Supply Chain: Supplier performance](2-supplier-performance.png)

## 3. Demand vs forecast

Forecast bias, and accuracy by warehouse and month.

![Inventory and Supply Chain: Demand vs forecast](3-demand-vs-forecast.png)

## 4. Purchase orders

Spend vs budget, and late orders ranked by days overdue.

![Inventory and Supply Chain: Purchase orders](4-purchase-orders.png)

## Data model

18 relationships and 113 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactStock["FactStock"]
  Date["Date"]
  Warehouse["Warehouse"]
  FactDemand["FactDemand"]
  FactSkuStatus["FactSkuStatus"]
  FactItem["FactItem"]
  FactOrders["FactOrders"]
  FactSupplier["FactSupplier"]
  Category["Category"]
  Stock_Status["Stock Status"]
  Item["Item"]
  Supplier["Supplier"]
  FactLateOrders["FactLateOrders"]
  Date -->|"Date"| FactStock
  Warehouse -->|"WarehouseId"| FactStock
  Date -->|"Date"| FactDemand
  Warehouse -->|"WarehouseId"| FactDemand
  Date -->|"Date"| FactSkuStatus
  Warehouse -->|"WarehouseId"| FactSkuStatus
  Date -->|"Date"| FactItem
  Warehouse -->|"WarehouseId"| FactItem
  Date -->|"Date"| FactOrders
  Warehouse -->|"WarehouseId"| FactOrders
  Date -->|"Date"| FactSupplier
  Warehouse -->|"WarehouseId"| FactSupplier
  Category -->|"CategoryId"| FactStock
  Stock_Status -->|"StatusId"| FactSkuStatus
  Item -->|"ItemId"| FactItem
  Supplier -->|"SupplierId"| FactSupplier
  Date -->|"Date"| FactLateOrders
  Warehouse -->|"WarehouseId"| FactLateOrders
```

## Open it in Power BI Desktop

1. Download the [project zip](inventory-and-supply-chain-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `Inventory and Supply Chain.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
