# Port Operations Dashboard

**By Manoj Yadav, Senior Power BI Developer**

Four-page port operations dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up, and nothing here comes from a real port.

[View as PDF](port-operations-dashboard.pdf) · [Download the Power BI project](port-operations-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. Overview

Throughput vs target and prior year, cargo mix and five terminal cards.

![Port Operations: Overview](1-overview.png)

## 2. Throughput trends

Monthly volume by terminal and service line.

![Port Operations: Throughput trends](2-throughput-trends.png)

## 3. Berth and productivity

Berth time heatmap, and berth time vs crane productivity.

![Port Operations: Berth and productivity](3-berth-and-productivity.png)

## 4. Delays

Hours lost by root cause and the longest vessel delays.

![Port Operations: Delays](4-delays.png)

## Data model

17 relationships and 121 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactPort["FactPort"]
  Date["Date"]
  Terminal["Terminal"]
  FactCargo["FactCargo"]
  FactService["FactService"]
  FactBerth["FactBerth"]
  FactDelay["FactDelay"]
  FactVessel["FactVessel"]
  Cargo["Cargo"]
  Service_Line["Service Line"]
  Day["Day"]
  Cause["Cause"]
  Date -->|"Date"| FactPort
  Terminal -->|"TerminalId"| FactPort
  Date -->|"Date"| FactCargo
  Terminal -->|"TerminalId"| FactCargo
  Date -->|"Date"| FactService
  Terminal -->|"TerminalId"| FactService
  Date -->|"Date"| FactBerth
  Terminal -->|"TerminalId"| FactBerth
  Date -->|"Date"| FactDelay
  Terminal -->|"TerminalId"| FactDelay
  Date -->|"Date"| FactVessel
  Terminal -->|"TerminalId"| FactVessel
  Cargo -->|"CargoId"| FactCargo
  Service_Line -->|"ServiceId"| FactService
  Day -->|"DayNo"| FactBerth
  Cause -->|"CauseId"| FactDelay
  Cause -->|"CauseId"| FactVessel
```

## Open it in Power BI Desktop

1. Download the [project zip](port-operations-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `Port Operations.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
