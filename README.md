# [Project Name] — Product Data Cleaning in Excel

![Excel](https://img.shields.io/badge/Tool-Excel-217346?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Dataset](https://img.shields.io/badge/Domain-Products%20%26%20Catalog-blue?style=flat-square)

A structured summary of the data cleaning and standardization steps performed on a business product dataset in Microsoft Excel before analysis or reporting.

---

## Dashboard Summary

| Metric | Before Cleaning | After Cleaning | Notes |
| :--- | :--- | :--- | :--- |
| **Total Rows** | `[e.g., 5,420]` | `[e.g., 5,185]` | Removed `[e.g., 235]` exact duplicates / invalid rows |
| **Columns** | `[e.g., 14]` | `[e.g., 15]` | Added `[e.g., Unit_Price_Clean]` or `[e.g., Stock_Status]` |
| **Missing Values** | `[e.g., 312 cells]` | `[e.g., 0 critical]` | Filled or flagged blanks in key product fields |
| **Formatting Issues** | `[e.g., Mixed case & spaces]` | `Standardized` | Trimmed whitespace, unified casing, fixed dates/prices |

---

## Dataset Overview

* **Source File:** `[e.g., raw_products_data.xlsx or products_export.csv]`
* **Cleaned File:** `[e.g., cleaned_products_data.xlsx]`
* **Key Product Fields:**
  * `Product_ID` / `SKU` — unique product identifier
  * `Product_Name` — item title and description
  * `Category` / `Subcategory` — product classification
  * `Price` / `Cost` — unit pricing and margin fields
  * `Stock_Quantity` / `Status` — inventory counts and availability

---

## Data Cleaning Steps

1. **Removed Duplicate Records:** Checked `Product_ID` / `SKU` (and full-row combinations) using **Data > Remove Duplicates** to prevent double-counting items.
2. **Trimmed Whitespace & Fixed Casing:** Cleaned leading/trailing/double spaces with `=TRIM(...)` and standardized text casing (`=PROPER(...)` or `=UPPER(...)` for SKU codes).
3. **Handled Missing & Blank Values:** Audited blanks with filters and formulas (`=IF(ISBLANK(...), "Unknown", ...)`), filling known values from reference lists or flagging incomplete records.
4. **Standardized Numbers, Prices & Dates:** Removed currency symbols/text clutter, converted text numbers to numeric values, checked for negative/zero anomalies, and formatted dates consistently (`YYYY-MM-DD`).
5. **Normalized Categories:** Merged spelling variants and typos in product categories so rollups and PivotTables group accurately.
6. **Validated Results:** Used **Conditional Formatting**, **Data Validation**, and **PivotTables** to verify no stray categories, broken SKUs, or unexpected outliers remained.

---

## Repository Structure

```text
├── raw/
│   └── [raw_products_data.xlsx]        # Original unmodified dataset
├── cleaned/
│   └── [cleaned_products_data.xlsx]    # Final cleaned workbook
├── screenshots/
│   └── [cleaning_summary.png]          # Optional visual or PivotTable snapshot
└── README.md
