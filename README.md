# Retail Sales Analysis — Interactive Excel Dashboard

An end-to-end retail data analysis project built using **Microsoft Excel**, **Power Query**, **PivotTables**, and **Slicers** on the **Sample Superstore** dataset (9,994 rows). The project uncovers revenue drivers, profitability gaps, regional margin differences, and seasonal demand trends through an interactive executive dashboard.

---

## Project Overview

This workbook transforms raw transactional order data into a structured analytical pipeline:

1. **Data Cleaning & Transformation (Power Query):** Standardized data types, handled formatting, and engineered `Year`, `Month`, `Month Number`, and `Shipping Days`.
2. **KPI Modeling:** Computed headline business metrics using structured table references.
3. **Analytical Layer:** Built five core PivotTables covering Category/Sub-Category profitability, Regional performance, Monthly sales trends, Customer segments, and Top 10 products.
4. **Interactive Dashboard:** Connected five PivotCharts and four Slicers (`Region`, `Year`, `Category`, and `Segment`) for dynamic cross-filtering.

---

## Headline KPIs

| Metric | Value |
| :--- | ---: |
| **Total Sales** | $2,297,201 |
| **Total Profit** | $286,397 |
| **Profit Margin** | 12.47% |
| **Total Orders** | 5,009 |
| **Total Quantity Sold** | 37,873 |
| **Average Order Value** | $458.61 |

---

## Key Business Insights & Recommendations

1. **High Sales Do Not Guarantee Profitability (`Tables` & `Bookcases`)**
   * **Finding:** `Tables` generated over **$206,966** in sales yet incurred a net loss of **-$17,725**, while `Bookcases` lost **-$3,473** and `Supplies` lost **-$1,189**.
   * **Recommendation:** Audit discounting policies, shipping costs, and supplier pricing for Furniture—especially Tables and Bookcases—before scaling volume.

2. **Regional Margin Gap (`Central` vs. `West` & `South`)**
   * **Finding:** `West` leads in both Sales (**$725,458**) and Profit (**$108,418**). `Central` generated **$501,240** in sales (more than `South` at **$391,722**), yet earned less profit (**$39,706** vs. **$46,749** in `South`), resulting in a compressed **~7.9%** margin.
   * **Recommendation:** Investigate regional discounting behavior and product mix in the Central region.

3. **Strong Q4 Seasonality & Post-Holiday Dip**
   * **Finding:** Sales peak sharply in **November ($352,461)**, **December ($325,294)**, and **September ($307,650)**, while dropping to an annual low in **February ($59,751)**.
   * **Recommendation:** Build inventory buffers ahead of September–December and run targeted promotions in January–February to smooth out post-holiday demand.

4. **Customer Segment & Product Concentration**
   * **Finding:** `Consumer` drives just over half of total revenue (**$1,161,401** sales; **$134,119** profit), followed by `Corporate` (**$706,146** sales; **$91,979** profit) and `Home Office` (**$429,653** sales; **$60,299** profit; highest margin at **~14.0%**). The Top 10 products contribute **$244,620** (over 10% of total sales), led by the **Canon imageCLASS 2200 Advanced Copier** at **$61,600**.
   * **Recommendation:** Protect stock availability for top-selling copiers and Consumer buyers while expanding B2B/remote-work campaigns to grow the higher-margin Home Office segment.

---

## Dashboard Preview

![Dashboard Overview](Dashboard-Screenshots/dashboard-overview.png)

---

## Repository Structure

```text
Retail-Sales-Analysis/
│
├── Dataset/
│   └── Sample-Superstore.csv
│
├── Excel-Project/
│   └── Retail-Sales-Analysis.xlsx
│
├── Dashboard-Screenshots/
│   ├── dashboard-overview.png
│   └── dashboard-filtered.png
│
├── Documentation/
│   └── Business-Insights.docx
│
└── README.md
