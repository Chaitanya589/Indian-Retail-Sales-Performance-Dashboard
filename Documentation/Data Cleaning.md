# Data Cleaning & Quality Audit – Indian Retail Sales

## 1. Record Reconciliation Summary

All transformations are documented and reconciled on the `Data_Quality_Report` worksheet comparing `Raw_Data` against `Cleaned_Data`:

| Metric | Raw_Data | Cleaned_Data | Difference / Notes |
|---|---:|---:|---|
| Total Records | 120 | 117 | -3 exact duplicate rows removed |
| Unique `Transaction_ID`s | 117 | 117 | 100% unique primary keys |
| Duplicate Records | 3 | 0 | Removed `ORD-10005`, `ORD-10045`, `ORD-10088` |
| Delivered Orders (Sales KPIs) | 113 | 111 | -2 duplicate delivered orders removed |
| Returned Orders | 4 | 4 | Preserved for Return Rate % denominator |
| Cancelled Orders | 1 | 1 | Excluded from revenue/profit |
| Pending / Shipped Orders | 1 | 1 | Excluded from delivered revenue |

## 2. Data Quality Rules Applied (`DQ-01` to `DQ-08`)

| Issue ID | Category | Fields Affected | Resolution Applied |
|---|---|---|---|
| **DQ-01** | Duplicate Records | `Transaction_ID`, `Order_ID` | Removed 3 exact duplicate rows (`ORD-10005`, `ORD-10045`, `ORD-10088`). |
| **DQ-02** | Missing Values | `Customer_Email`, `Customer_Phone`, `Delivery_Date`, `Rating` | Imputed missing email/phone from master records; converted `"TBD"` delivery dates to blank for unfulfilled orders. |
| **DQ-03** | Casing & Whitespace | `Customer_Name`, `City`, `State`, `Category` | Applied `TRIM()` and `PROPER()` (e.g., `"  bengaluru "` → `"Bengaluru"`, `"rohan verma"` → `"Rohan Verma"`). |
| **DQ-04** | Typos & Variants | `City`, `State`, `Category`, `Order_Status`, `Gender`, `Payment_Method` | Standardized typos (e.g., `"Delivred"` → `"Delivered"`, `"Electronix"` → `"Electronics"`, `"M"` → `"Male"`, `"upi"` → `"UPI"`). |
| **DQ-05** | Date Standardization | `Order_Date`, `Ship_Date`, `Delivery_Date` | Enforced ISO `YYYY-MM-DD` format and verified chronological sequence (`Order <= Ship <= Delivery`). |
| **DQ-06** | Numeric & Currency | `Quantity`, `Unit_Price_INR`, `Total_Sales_INR`, `Profit_INR` | Standardized numeric types and reconciled delivered revenue & profit totals. |
| **DQ-07** | Range & Format Checks | `Discount_Pct`, `Rating`, `Pincode` | Verified discounts (`0–50%`), ratings (`1–5`), and 6-digit Indian pincodes. |
| **DQ-08** | Referential Integrity | `Product_ID`, `Customer_ID`, Geography | Verified 100% match across `38` SKUs and `40` unique customers. |

## 3. Engineered Helper Columns in `Cleaned_Data`

Four analytical columns were added to support dynamic slicing and SLA tracking (`39` → `43` columns):
- `Order_Year`
- `Order_Quarter`
- `Order_Month` (`YYYY-MM`)
- `Delivery_Days` (`Delivery_Date - Order_Date`)