# Retail-Transactions-Dashboard

# 🛒 Online Retail Transactions Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Records](https://img.shields.io/badge/Clean%20Records-397%2C884-0284C7?style=for-the-badge)
![Revenue](https://img.shields.io/badge/Revenue-£8.91M-00695C?style=for-the-badge)


![Retail Transactions Dashboard](Retail%20Transactions%20Dashboard.jpeg)

> Data Analytics Portfolio · K.S. · Tool: Power BI Desktop

---

## 📌 Project Overview

Processed 541,909 raw retail transaction records through a 5-step Power Query ETL pipeline — removing 9,288 cancelled orders, 135,080 null-customer rows, 10,624 negative quantity rows, and 2,517 zero-price rows — retaining 397,884 clean records (73.4% retention rate). • Created a Revenue column (Quantity × UnitPrice) in Power Query, corrected 2 data type errors, engineered 5 DAX measures, and built a 12-visual interactive dashboard. • Analyzed £8,911,407 total revenue across 5,167,812 units, 4,338 customers, and 3,665 products — identifying UK at 82.01% revenue dominance, November 2011 peak of £1,161,817, and Q4 seasonality generating 35.4% of annual revenue in just 3 months.

---

## 🎯 Problem Statement

An online UK retailer's 2010–2011 transactional Excel file contained 541,909 raw records with significant data quality issues — cancelled orders mixed with genuine sales, transactions with no customer attribution, negative quantities from returns, zero-price test entries, and no pre-calculated revenue column — leaving a £8.91M revenue portfolio entirely unanalyzed with no dashboard visibility.

---

## 🎯 Objectives

- Execute 5-step ETL in Power Query removing 144,025 invalid/dirty records
- Engineer Revenue column (Quantity × UnitPrice) as Power Query calculated column
- Create 5 DAX measures for Revenue, Quantity, Customers, Products, Avg Order Value
- Build 12-visual dashboard covering KPIs, country, products, trend, map, and table
- Enable cross-filtering via Country slicer and InvoiceDate range slider
- Surface UK concentration risk, Q4 seasonal patterns, and top product insights

---

## 📁 Dataset

| Attribute | Detail |
|-----------|--------|
| **Name** | Online Retail Dataset |
| **Source** | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) |
| **Format** | Microsoft Excel Workbook (.xlsx) |
| **Raw Records** | 541,909 rows · 8 columns |
| **Clean Records** | 397,884 rows · 9 columns (after ETL + Revenue column) |
| **Date Range** | December 1, 2010 – December 9, 2011 |
| **Geography** | 38 countries worldwide |

### Columns (After ETL)

| Column | Type | Description |
|--------|------|-------------|
| InvoiceNo | Text | Unique invoice — C-prefix = cancelled (removed) |
| StockCode | Text | Product code — numeric and alphanumeric mix |
| Description | Text | Product name — 3,665 unique products |
| Quantity | Whole Number | Units per line — negatives removed |
| InvoiceDate | Date | Transaction date (changed from Date/Time) |
| UnitPrice | Decimal | Price per unit in GBP — zeros removed |
| CustomerID | Text | Unique customer ID — nulls removed |
| Country | Text | Customer country — 38 unique, UK = 82.01% |
| Revenue | Decimal | **Calculated:** Quantity × UnitPrice |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | ETL, calculated column, DAX, full dashboard |
| **Power Query Editor** | 5-step cleaning + Revenue column creation |
| **DAX** | 5 calculated measures |
| **Excel (.xlsx)** | Raw source format |
| **JSON Theme** | Digital Commerce — teal/navy branded theme |

---

## ⚙️ ETL Process — Power Query (9 Steps)

```
Step 01 → Get Data → Excel Workbook → selected 'Online Retail' sheet
Step 02 → Clicked 'Transform Data' (NOT Load)
Step 03 → InvoiceNo → Text Filters → Does Not Begin With → 'C'
          Removed 9,288 cancelled orders
Step 04 → CustomerID dropdown → unchecked 'null'
          Removed 135,080 anonymous transactions
Step 05 → Quantity → Number Filters → Greater Than → 0
          Removed 10,624 return/adjustment rows
Step 06 → UnitPrice → Number Filters → Greater Than → 0
          Removed 2,517 zero-price test entries
Step 07 → StockCode type → Text (fixed mixed alignment)
          InvoiceDate type → Date (removed time component)
Step 08 → Add Column → Custom Column → Revenue = [Quantity] * [UnitPrice]
          Changed Revenue type → Decimal Number
Step 09 → Home → Close & Apply
          Loaded 397,884 clean rows — 0 errors, 0 nulls
```

### Data Cleaning Summary

| Issue | Rows Removed | Method |
|-------|-------------|--------|
| Cancelled orders (C-prefix) | 9,288 | Text Filter on InvoiceNo |
| Null CustomerID | 135,080 | Dropdown uncheck null |
| Negative Quantity | 10,624 | Number Filter > 0 |
| Zero UnitPrice | 2,517 | Number Filter > 0 |
| **Total removed** | **~144,025** | **5 filter steps** |
| **Retained** | **397,884 (73.4%)** | **Clean dataset** |

---

## 📐 DAX Measures Created

```dax
Total Revenue = SUM('Online Retail'[Revenue])
-- Result: £8,911,407.90

Total Quantity = SUM('Online Retail'[Quantity])
-- Result: 5,167,812

Unique Customers = DISTINCTCOUNT('Online Retail'[CustomerID])
-- Result: 4,338

Unique Products = DISTINCTCOUNT('Online Retail'[StockCode])
-- Result: 3,665

Avg Order Value = DIVIDE([Total Revenue], DISTINCTCOUNT('Online Retail'[InvoiceNo]))
-- Result: £480.87
```

---

## 📊 Dashboard Visuals (12 Visuals)

| # | Visual | Fields | Insight |
|---|--------|--------|---------|
| 1 | KPI Card | Total Revenue | £8,911,407.90 |
| 2 | KPI Card | Total Quantity | 5,167,812 |
| 3 | KPI Card | Unique Customers | 4,338 |
| 4 | KPI Card | Unique Products | 3,665 |
| 5 | Clustered Bar | Country vs Revenue | UK dominates £7.31M (82.01%) |
| 6 | Line Chart | InvoiceDate vs Revenue | Nov 2011 peak £1.16M |
| 7 | Donut Chart | Country vs Revenue | UK 82% vs rest 18% |
| 8 | Map Visual | Country → Revenue | Global heat map |
| 9 | Table | Description, Revenue, Quantity | Top products ranked |
| 10 | Bar Chart | Description vs Revenue | Top 10 by revenue |
| 11 | Slicer | Country | Cross-filters all visuals |
| 12 | Slicer | InvoiceDate (Between) | Date range slider |

---

## 📈 Key Insights & Results

### Revenue & Volume
- **£8,911,407.90** total revenue · **5,167,812** units · **18,532** invoices
- **£480.87** avg order value · **£3.12** avg unit price · **13.0** avg units per line

### Country Analysis — UK Dominance
- 🇬🇧 **UK — £7,308,391 (82.01%)** — single-market dependency risk
- 🇳🇱 Netherlands — £285,446 (3.20%) · 🇮🇪 EIRE — £265,546 (2.98%)
- 🇩🇪 Germany — £228,867 (2.57%) · 🇫🇷 France — £209,024 (2.35%)
- **Germany & France represent best international expansion opportunity** — largest customer bases outside UK (94 and 87 customers respectively)

### Seasonal Trend
- **Peak: November 2011 — £1,161,817** (Christmas surge)
- **Trough: February 2011 — £447,137** (post-Christmas collapse)
- **Sep–Nov 2011 = £3,153,973 (35.4% of annual revenue in 3 months)**
- Q4 concentration demands inventory and staffing preparation from August

### Top Products

| Rank | Product | Revenue | Units | Orders |
|------|---------|---------|-------|--------|
| 1 | Paper Craft Little Birdie | £168,469 | 80,995 | 1 (bulk) |
| 2 | Regency Cakestand 3 Tier | £142,593 | 11,352 | 1,703 |
| 3 | White Hanging Heart T-Light Holder | £100,448 | 37,446 | 1,971 |
| 4 | Jumbo Bag Red Retrospot | £85,221 | 46,181 | 1,600 |
| 5 | Medium Ceramic Top Storage Jar | £81,417 | 18,001 | 1,242 |

---

## 📊 KPI Summary

| KPI | Value | KPI | Value |
|-----|-------|-----|-------|
| Total Revenue | **£8,911,407.90** | Avg Order Value | **£480.87** |
| Total Quantity | **5,167,812** | Avg Unit Price | **£3.12** |
| Unique Customers | **4,338** | Unique Invoices | **18,532** |
| Unique Products | **3,665** | Countries | **38** |
| #1 Country | UK £7,308,391 (82%) | #2 Country | Netherlands £285,446 |
| #1 Product | Paper Craft £168,469 | Peak Month | Nov 2011 £1,161,817 |
| Raw Records | 541,909 | Clean Records | 397,884 (73.4%) |

---

## ⚡ Challenges & Solutions

**Challenge 1 — 144,025 Dirty Rows Mixed With Valid Sales**
26.6% of raw records were invalid — cancelled orders, null customers, returns, test entries. • Applied 4 sequential Power Query filters in order — each operating on the already-filtered result — cleanly isolating 397,884 valid records.

**Challenge 2 — No Revenue Column in Dataset**
SUM-based DAX measures impossible without a numeric revenue field. • Used Add Column → Custom Column in Power Query: `[Quantity] * [UnitPrice]` → changed type to Decimal Number — created after all cleaning to ensure only valid rows multiplied.

**Challenge 3 — StockCode Mixed Alignment (Wrong Type)**
Mixed left/right alignment indicated 'Any' type — text and numeric codes treated inconsistently. • Changed to Text type → all values left-aligned consistently, preventing grouping mismatches.

**Challenge 4 — All Revenue Visuals Showing Error**
Revenue column retained 'Any' type after Close & Apply — SUM() failed on non-numeric type. • Returned to Power Query → changed Revenue column type to Decimal Number → all 6 error visuals instantly populated.

**Challenge 5 — KPI Cards Showing 9M Not £8,911,407**
Power BI new Card visual defaults to 'Auto' display units — abbreviating exact figures. • Format pane → Callout → Value → Display units → None — applied to each of 4 cards.

---

## 🎓 Skills Learned

- **Multi-Step ETL Pipeline** — 4 sequential filters each building on prior result; importance of filter order
- **Power Query Calculated Column** — Row-level Revenue = Quantity × UnitPrice; column vs measure distinction
- **DISTINCTCOUNT()** — Unique customer/product counting vs COUNT() vs COUNTROWS()
- **DIVIDE()** — Safe division preventing zero-denominator errors for Avg Order Value
- **Data Type Debugging** — 'Any' type on Revenue caused ALL revenue visuals to fail; column type = critical
- **Concentration Risk Analysis** — UK at 82% = strategic insight, not just a chart observation
- **Seasonality Pattern Recognition** — Q4 = 35.4% of revenue; operational implication for inventory planning

---

## 🎨 Custom Theme

`Digital_Commerce_Retail_Theme.json` — Apply via **View → Themes → Browse for themes**

| Element | Color | Meaning |
|---------|-------|---------|
| Canvas | `#F0F7FF` — Light Blue | Clean retail feel |
| Visual BG | `#FFFFFF` — White | Crisp, readable |
| Borders | `#00897B` — Teal | Digital commerce accent |
| KPI Numbers | `#00695C` — Deep Teal | Brand consistency |
| Title BG | `#00695C` — Deep Teal | Professional header |
| Data Color 1 | `#00897B` — Teal | Primary series |
| Data Color 2 | `#F4511E` — Orange | Highlight/contrast |

---

## 📂 Repository Structure

```
online-retail-dashboard/
│
├── 📊 Online_Retail_Dashboard.pbix              # Power BI dashboard file
├── 📁 Dataset/
│   └── Online_Retail.xlsx                       # Raw source data (UCI)
├── 📁 Theme/
│   └── Digital_Commerce_Retail_Theme.json
├── 📄 Online_Retail_Portfolio_Documentation.pdf
└── 📄 README.md
```

---

## 🚀 How to Use

```
1. Download Online_Retail.xlsx from UCI link above
2. Open Online_Retail_Dashboard.pbix in Power BI Desktop
3. Update data source path if prompted → click Refresh
4. Apply theme: View → Themes → Browse → select JSON file
5. Use Country slicer to isolate specific markets (e.g. UK only)
6. Use InvoiceDate slider to focus on specific time periods
7. Click any country bar to cross-filter all visuals simultaneously
```

---

