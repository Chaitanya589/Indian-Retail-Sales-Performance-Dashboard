# Data Model & Workbook Architecture – Indian Retail Sales Performance Dashboard

## 1. Overview

This workbook uses a **4-layer Excel Business Intelligence architecture** (Raw Data → Cleaned Flat Fact Table → Dynamic Calculation Engine → Executive Presentation). Rather than relying on manual static summaries, every KPI card, chart, and insight is formula-driven and linked to the 7 interactive filter dropdowns on the `Dashboard` tab.

---

## 2. Layered Workbook Architecture

```text
[ Raw_Data (120 rows, 39 cols) ]
              │
              ▼  (Deduplication, Standardization & Feature Engineering)
[ Cleaned_Data (117 rows, 43 cols) ] ──────► [ Data_Quality_Report ]
              │
              ▼  (Dynamic SUMIFS / COUNTIFS / AVERAGEIFS + 7 Dashboard Filters)
[ Pivot_Analysis (Calculation Engine) ]
              │
              ├──────────────────────────────► [ Dashboard (8 KPIs, 6 Charts) ]
              └──────────────────────────────► [ Insights_Recommendations ]