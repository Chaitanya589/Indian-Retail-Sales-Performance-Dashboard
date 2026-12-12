# Indian Retail Sales Performance Dashboard (Excel BI)

An end-to-end **Indian Retail Sales Business Intelligence Workbook** built in **Microsoft Excel** to analyze revenue, profitability, product mix, customer segments, regional performance, and order operations across **January 2023 – July 2025** (Currency: INR ₹).

This portfolio project demonstrates structured data auditing, data cleaning, dynamic `SUMIFS`/`COUNTIFS`/`AVERAGEIFS` modeling, interactive executive dashboarding, and formula-driven strategic recommendations.

---

## Dashboard Screenshots

### 1. Executive Dashboard
![Executive Dashboard](Screenshots/DashBoard.png)

### 2. Data Quality & Reconciliation Report
![Data Quality Report](Screenshots/Data%20Quality%20Report.png)

### 3. Executive Insights
![Executive Insights](Screenshots/Insights.png)

### 4. Strategic Recommendations
![Strategic Recommendations](Screenshots/Recommendations.png)

---

## Executive KPI Snapshot (Jan 2023 – Jul 2025)

| Metric | Value | Notes |
|---|---|---|
| **Total Revenue** | ₹2,49,261.75 | Valid Delivered orders (`111` orders) |
| **Total Profit** | ₹79,923.70 | Net profit after cost, discount, GST & shipping |
| **Profit Margin %** | 32.1% | Exceeds baseline (`31.7%`) |
| **Total Orders / Units** | 111 Orders / 196 Units | Deduplicated by `Order_ID` |
| **Average Order Value (AOV)** | ₹2,245.60 | Net revenue per delivered order |
| **Return Rate %** | 3.4% | Well below the `10.0%` SLA target (`4` of `117` valid orders) |
| **Avg Delivery Time & CSAT** | 4.1 Days / 4.4★ | Strong fulfillment performance across 38 cities |

---

## Workbook Architecture (7 Worksheets)

| # | Worksheet | Layer | Purpose |
|---|---|---|---|
| 1 | `Start_Here` | Navigation | Project overview, clickable tab index, KPI methodology, and filter instructions |
| 2 | `Raw_Data` | Data Layer | Unmodified source dataset (`120` raw records, `39` columns) preserved for auditability |
| 3 | `Cleaned_Data` | Data Layer | Deduplicated, standardized, analysis-ready dataset (`117` valid records, `43` columns) |
| 4 | `Data_Quality_Report` | Audit & QA | Formula-driven reconciliation of `Raw_Data` vs. `Cleaned_Data` (`DQ-01` to `DQ-08`) |
| 5 | `Pivot_Analysis` | Calculation | Dynamic `SUMIFS`/`COUNTIFS`/`AVERAGEIFS` calculation engine linked to dashboard filters |
| 6 | `Dashboard` | Presentation | Single-page 16:9 interactive dashboard with 7 filters, 8 KPI cards, and 6 charts |
| 7 | `Insights_Recommendations` | Insights & Action | Formula-driven business insights and a 6-point prioritized strategic action plan |

---

## Dashboard Visuals & Interactivity

- **7 Interactive Filters:** `Year`, `Quarter`, `Month`, `Region`, `State`, `Category`, and `Sales Channel` (select `All` in any dropdown to reset).
- **6 Embedded Charts:**
  1. Monthly Sales and Profit Trend (INR)
  2. Region-wise Sales & Profit Performance (INR)
  3. Category-wise Sales Contribution (%)
  4. Top 10 Products by Revenue (INR)
  5. Sales Channel Analysis (Revenue Share)
  6. Profitability Analysis: Category Profit Margin (%)

---

## Key Business Insights

- **Regional Leaders:** **North** leads revenue (`₹75,302`, `30.2%` share), while **East** achieves the highest profit margin (`35.5%`). The top 3 states (**Maharashtra, Gujarat, Madhya Pradesh**) account for `39.4%` of total revenue.
- **Category & Product Mix:** **Electronics** drives `32.2%` of revenue (`₹80,324` at `26.5%` margin), whereas **Fashion & Apparel** delivers the highest margin (`39.4%`) and **Grocery & Staples** the lowest (`21.2%`). The top 10 SKUs generate `58.7%` of total revenue, led by *Mi 20000mAh Power Bank 3i* (`12.6%`).
- **Channel & Retention Dynamics:** **Online** dominates with `52.1%` of revenue (`₹1,29,937`), while **Mobile App** contributes `13.5%`. With `100%` repeat orders across `40` active customers and a `-15.1%` YoY revenue dip, new-customer acquisition is the primary growth lever.

---

## Repository Structure

```text
Indian-Retail-Sales-Performance-Dashboard/
├── Indian Retail Sales Performance Dashboard.xlsx

Author
Chaitanya Vijay Patil

GitHub: https://github.com/Chaitanya589