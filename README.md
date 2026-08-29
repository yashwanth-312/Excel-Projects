# 📊 Excel Projects

**A growing collection of interactive Excel dashboards — turning raw, order-level data into decision-ready insights using PivotTables, PivotCharts, and Slicers.**

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![PivotTables](https://img.shields.io/badge/Feature-PivotTables%20%26%20Slicers-217346)
![Projects](https://img.shields.io/badge/Projects-2-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 About This Repository

This repository is a portfolio of **Excel-based data analysis dashboards**. Each project takes a raw transactional dataset and turns it into a fully interactive dashboard — using PivotTables, PivotCharts, and Slicers — so business questions can be answered at a glance instead of by manually digging through spreadsheets.

Every project lives in its own folder with the source dataset, the finished dashboard workbook, and a detailed written report.

> 🆕 New dashboards get added here over time — see the [table of contents](#-projects) below.

---

## 📂 Projects

| # | Project | Domain | Records | Timeframe | Highlights |
|---|---|---|---|---|---|
| 1 | [**US Sales Analysis Dashboard**](#1-us-sales-analysis-dashboard) | Retail (Furniture, Office Supplies, Technology) | 9,994 orders | 2014–2017 | Revenue trends, profit margins, top states & customers, loss-making products |
| 2 | [**Vrinda Store Sales Analysis Dashboard**](#2-vrinda-store-sales-analysis-dashboard) | E-commerce Apparel | 31,047 orders | 2022 | Seasonal demand, gender/age demographics, channel & regional performance |

---

## 🗃️ Repository Structure

```
Excel Projects/
│
├── US_Sales_Analysis/
│   ├── US_SALES_FINAL_PROJECT.xlsx
│   └── US_Sales_Analysis_Report_Excel.docx
│
├── Vrinda_Store_Sales_Analysis/
│   ├── Vrinda_Store_Data_Analysis.xlsx
│   └── Vrinda_Store_Sales_Analysis_Report_2022.docx
│
└── README.md   ← you are here
```

> As new projects are added, each gets its own subfolder (workbook + report) and a new entry in the [Projects table](#-projects) and sections below.

---

## 1. US Sales Analysis Dashboard

**An interactive dashboard analyzing 4 years of U.S. retail sales to reveal revenue trends, profitability, top regions, top customers, and underperforming products.**

### Dataset
| Field | Description |
|---|---|
| **Order Date** | Date of each transaction (2014–2017) |
| **Customer Name** | 793 unique customers |
| **State** | Sales data across 49 U.S. states |
| **Category / Sub-Category** | Furniture, Office Supplies, Technology (17 sub-categories) |
| **Product Name** | Individual product sold |
| **Sales / Quantity / Profit** | Transaction-level financial metrics |

📦 **9,994** order-level records | 📅 **2014–2017**

### Key Findings

**Sales & Profit Trend** — Sales grew steadily from 2014–2017, with a sharp jump between 2016–2017. Profit grew too, but far more slowly — a sign of **shrinking profit margins** despite rising revenue.

**Category Performance** — **Technology** (Phones, Machines) and **Office Supplies** (Binders, Storage, Accessories) post the highest sales. **Tables** and **Bookcases** show high sales but low profit — a red flag for pricing/discounting strategy.

**Top States** — **California** and **New York** lead by a wide margin, followed by Texas, Washington, and Pennsylvania. Profit doesn't scale proportionally with sales everywhere.

**Top Customers** — **Sean Miller** tops sales, followed by **Tamara Chand** and **Raymond Buch**. Sean Miller's high sales don't translate to high profit, while Tamara Chand and Raymond Buch deliver strong profit *and* sales.

**Loss-Making Products** — The **Cubify CubeX 3D Printer (Double Head)** posted the largest loss (~**-$8,880**), followed by the **Lexmark MX611dhe Printer** (**-$4,590**) and another CubeX variant (**-$3,840**).

### Dashboard Interactivity
Three slicers — 🗓️ **Year**, 🗺️ **State**, 🏷️ **Category** — are linked via Report Connections, updating all five charts simultaneously.

### Files
- [`US_SALES_FINAL_PROJECT.xlsx`](./US_Sales_Analysis/US_SALES_FINAL_PROJECT.xlsx) — full dashboard with PivotTables, charts & slicers
- [`US_Sales_Analysis_Report_Excel.docx`](./US_Sales_Analysis/US_Sales_Analysis_Report_Excel.docx) — detailed written report

---

## 2. Vrinda Store Sales Analysis Dashboard

**An interactive dashboard analyzing 31,000+ e-commerce apparel orders to reveal seasonal trends, customer behavior, and channel performance.**

### Dataset
| Field | Description |
|---|---|
| **Order ID / Cust ID** | Unique order and customer identifiers |
| **Gender / Age / Age Group** | Customer demographics (Teenager, Adult, Senior) |
| **Date / Month** | Order timing |
| **Status** | Delivered, Cancelled, Returned, Refunded |
| **Channel** | Amazon, Flipkart, Myntra, Ajio, Meesho, Nalli, Others |
| **Category / SKU / Size / Qty** | Product details |
| **Amount** | Order value |
| **Ship City / State / Postal Code / Country** | Shipping details |

📦 **31,047** order-level records | 📅 Full year **2022**

### Key Findings

**Monthly Trend** — **March 2022** was the peak month (₹19,28,066 in sales, 2,819 orders). Sales held strong Jan–Aug, declined steadily Sep–Nov (lowest: 2,383 orders), with a slight uptick in December.

**Gender Split** — **Women** account for **21,553 orders (69%)** vs. **9,494 (31%)** for men.

**Order Fulfillment** — **92.3%** of orders were **Delivered** successfully. Returns (1,045) outnumber Cancellations (844) and Refunds (517), together under 8% of total orders.

**Top States** — **Maharashtra** leads (₹29,90,221), followed by **Karnataka** (₹26,46,358) and **Uttar Pradesh** (₹21,04,659).

**Age & Gender** — **Adults** place the most orders (15,543); women outnumber men in **every** age group, most notably Adults (10,740 vs. 4,803).

**Sales Channels** — **Amazon** dominates with **11,016 orders** — 1.5x its nearest competitor, **Myntra** (7,254).

**Top Categories** — **"Set"** (12,391 orders) and **Kurta** (10,446) together make up nearly **73%** of all orders.

### Dashboard Interactivity
Slicers for **Month, Gender, Status, State, and Channel** are connected via Report Connections — one click filters every chart on the Dashboard sheet.

### Files
- [`Vrinda_Store_Data_Analysis.xlsx`](./Vrinda_Store_Sales_Analysis/Vrinda_Store_Data_Analysis.xlsx) — full dashboard with PivotTables, charts & slicers
- [`Vrinda_Store_Sales_Analysis_Report_2022.docx`](./Vrinda_Store_Sales_Analysis/Vrinda_Store_Sales_Analysis_Report_2022.docx) — detailed written report

---

## 🛠️ Tools & Techniques Used (Across Projects)

| Feature | Purpose |
|---|---|
| **PivotTable** | Summarize raw transactional data by time, category, region, customer, product |
| **PivotChart** | Visualize summaries (Line, Column, Bar, Pie, 3D Column) |
| **Slicers** | Interactive, real-time filtering across all charts |
| **Report Connections** | Link slicers across multiple PivotTables simultaneously |
| **Currency Formatting** | Clear $/₹ display for financial figures |
| **Chart Titles & Labels** | Easy interpretation of each visualization |

---

## 🚀 How to Use Any Dashboard

1. Open the relevant project's `.xlsx` file in Microsoft Excel (2016+ recommended for full Slicer support)
2. Navigate to the **Dashboard** sheet
3. Use the slicers to filter by time period, region, category, or channel
4. Refer to the accompanying `.docx` report for detailed findings and methodology

---

## 👤 Author

**Yashwanthkumar SV**

---

⭐ If you found these projects useful, consider starring the repo — more dashboards coming soon!
