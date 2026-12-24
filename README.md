# 📊 HR Analytics Dashboard in Power BI

Turning 1,470 employee records into a one-page view of who is leaving and from where.

## 📊 Project Overview

| Details | Information |
|---|---|
| Project Type | Power BI dashboard (HR analytics) |
| Dataset | 1,470 employee records, 24 columns |
| Tools | Power BI, Excel |
| Dashboard | 6 KPI cards |
| Charts | 6 visuals (column, area, donut, bar, matrix, funnel) |
| Filters | 4 slicers (Education, Gender, Marital Status, Business Travel) |
| Button | Clear all slicers |

## 🖼️ Dashboard Preview

![Dashboard](dashboard.png)

## Key KPIs

![KPI cards](kpi.png)

| Total Employees | Active | Attrition | Attrition Rate | Avg Age | Avg Monthly Pay |
|---|---|---|---|---|---|
| 1,470 | 1,233 | 237 | 16.12% | 37 | 6,503 |

## Slicers and Charts

**Slicers** (the Education slicer sits at the top of the dashboard)

![Slicers](slicers.png)

**Charts**

![Charts](charts.png)

## 📌 Executive Summary & Business Value

The dashboard brings the main attrition measures together on one page, so HR can compare groups and decide where to look first.

- R&D has the most leavers (133, or 56%), followed by Sales (92) and HR (12).
- Sales Representatives have the highest attrition rate by job role (39.76%), then Laboratory Technicians (23.94%) and Human Resources (23.08%).
- Life Sciences (89) and Medical (63) have the most leavers by education field.
- Attrition counts peak around ages 29 to 31.

## 🏗️ Workflow

```
+----------------+      +----------------------+      +-----------------------+
|  Excel data    | ---> |  Power BI model and  | ---> | Interactive dashboard |
|  (HR records)  |      |  measures            |      | (cards, charts,       |
+----------------+      +----------------------+      |  slicers)             |
                                                      +-----------------------+
```

## 📁 Repository Structure

```
├── HR_Analytics_Dashboard_PowerBi_Project.pbix   # Power BI dashboard
├── Company_Data_PowerBi_Project.xlsx             # Source data
├── HR_Analytics_Dashboard.pptx                   # Presentation
├── dashboard.png, kpi.png, slicers.png, charts.png
└── README.md
```

## 🚀 Setup

1. Download the repository.
2. Open the `.pbix` file in Power BI Desktop (Windows).
3. Use the slicers to filter, and **Clear all slicers** to reset.
4. If a refresh fails, update the Excel file path under **Transform data > Data source settings**.

## 🔒 Data Privacy

Confirm that the HR data is safe to share before publishing it.
