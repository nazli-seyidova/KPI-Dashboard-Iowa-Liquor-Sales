# IOWA-Liquor-Sales-Data-Analysis(Interactive Dashboard creation using BigQuery)
## Introduction
Casey’s General Store, one of the largest convenience store chains in Iowa are looking to track their liquor sales with a Looker Studio Dashboard.

HQ are looking for a KPI dashboard to track monthly Sales, Profit, and Bottle Profit with comparison to the previous month, the previous year and a predefined target that can be set at the dashboard level.

The Sales&Marketing team are looking for a dashboard to drill in to Sales, Profit, and Bottle Cost on a more granular level with the ability to see on store, item, vendor, and category level per period. They are also interested in Charting sales on a Map of IOWA and having a mechanism to see Profit V Target profit on a Vendor, Category, and Item level.

##Dataset Used
- <a href= "https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Portfolio%20Project%201%20-%20Google%20Sheets%20-%20data.csv">Dataset</a>
## Process
•	Verify data for any missing values and anomalies , and sort out the same.

•	Made sure data is consistent and clean with respect to data types, data format and values used.

•	Used calculated fields to create new fields in charts.

•	Custom columns and conditional logic.

•	Created report according to the questions asked.

## Tools Used
•	Bigquery

•	SQL

•	Looker Studio

## Questions(The detailed table)

•	List top 10 items contributing to the sales in winter season

•	Total highest selling category

•	Which category is contributing the highest to the profit


## Questions(KPIs)

•	Compare total sales year on year with the previous year period.

•	Compare total profit period on period with the previous period.

•	Has the average profit per bottle in 1 March – 1 April, 2025 declined compared to the average bottle profit in the previous period?

•	Did we achieve the target sales volume this year? What percentage of our target did we reach, or by how much did we fall short?

## Dashboard
- <a href= "https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/IOWA_Liquor_Sales.pdf">Dashboard</a>

## Slide 1: Sales Dashboard Overview

  <img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Detailed%20table%20dash.PNG" width="100%" alt="Table dash" />
  <img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Table%20dash.PNG" width="100%" alt="Detailed table dashboard" />
</p>

Did we achieve the targeted profit by the stores? How far are we from reaching the target, or by how much have we exceeded it?

  <img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Table_Geo_Chart.PNG" width="100%" alt="Table dash" />

## Slide 2: KPIs
<table>
  <tr>
    <th align="center">Compare total sales year on year with the previous year period</th>
    <th align="center">Compare total profit period on period with the previous period</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Sales%20KPI.PNG" width="400" height="180" alt="Table dash" /></td>
    <td align="center"><img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Profit%20KPI.PNG" width="400" height="180" alt="Detailed table dashboard" /></td>
  </tr>
</table>


<table>
  <tr>
    <th align="center">•	Has the average profit per bottle in 1 March – 1 April, 2025 declined compared to the average bottle profit in the previous period?</th>
    <th align="center">•	Did we achieve the target sales volume in 2025? What percentage of our target did we reach, or by how much did we fall short compared to the previous period(or the previous year)?</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Bottle%20Profit%20KPI.PNG" width="400" height="180" alt="Table dash" /></td>
    <td align="center"><img src="https://github.com/nazli-seyidova/KPI-Dashboard-Iowa-Liquor-Sales/blob/main/Sales%20KPI_2.PNG" width="400" height="180" alt="Detailed table dashboard" /></td>
  </tr>
</table>
