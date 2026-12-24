# HR Analytics Dashboard

**By Manoj Yadav, Senior Power BI Developer**

Four-page HR dashboard in Power BI, built on a star-schema model with DAX. MTD, QTD and YTD switch with synced filters.

> Sample data only. All names and figures are made up.

[View as PDF](hr-analytics-dashboard.pdf) · [Download the Power BI project](hr-analytics-power-bi-project.zip) · [Read the DAX](measures.dax)

## 1. Headcount

Monthly headcount vs plan and prior year, by department and location.

![HR Analytics: Headcount](1-headcount.png)

## 2. Attrition

Rolling 12-month rate vs target, exit reasons, and a department by tenure heatmap.

![HR Analytics: Attrition](2-attrition.png)

## 3. Hiring funnel

Application to joining, open roles and time to hire vs a 30-day target.

![HR Analytics: Hiring funnel](3-hiring-funnel.png)

## 4. Diversity and tenure

Gender balance, age profile and women in leadership vs target.

![HR Analytics: Diversity and tenure](4-diversity-and-tenure.png)

## Data model

17 relationships and 120 DAX measures. Arrows run from each lookup table to the tables it filters.

```mermaid
flowchart LR
  FactHeadcount["FactHeadcount"]
  Date["Date"]
  Department["Department"]
  FactHiring["FactHiring"]
  FactLeavers["FactLeavers"]
  FactLocation["FactLocation"]
  FactAge["FactAge"]
  FactTenure["FactTenure"]
  Reason["Reason"]
  Location["Location"]
  Age_Band["Age Band"]
  Tenure_Band["Tenure Band"]
  FactLeadership["FactLeadership"]
  Leadership_Level["Leadership Level"]
  Date -->|"Date"| FactHeadcount
  Department -->|"DepartmentId"| FactHeadcount
  Date -->|"Date"| FactHiring
  Department -->|"DepartmentId"| FactHiring
  Date -->|"Date"| FactLeavers
  Department -->|"DepartmentId"| FactLeavers
  Date -->|"Date"| FactLocation
  Department -->|"DepartmentId"| FactLocation
  Date -->|"Date"| FactAge
  Department -->|"DepartmentId"| FactAge
  Date -->|"Date"| FactTenure
  Department -->|"DepartmentId"| FactTenure
  Reason -->|"ReasonId"| FactLeavers
  Location -->|"LocationId"| FactLocation
  Age_Band -->|"AgeBandId"| FactAge
  Tenure_Band -->|"TenureBandId"| FactTenure
  Leadership_Level -->|"LevelId"| FactLeadership
```

## Open it in Power BI Desktop

1. Download the [project zip](hr-analytics-power-bi-project.zip) and extract it to `C:\Power BI Portfolio`.
2. Open `HR Analytics.pbip` in Power BI Desktop.
3. Click **Refresh** to load the sample data.

If you extract it somewhere else, go to **Transform data > Edit parameters** and set `DataFolder` to your `Data` folder, ending with a backslash.

[Back to all dashboards](../README.md)
