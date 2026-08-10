# 📦 SAP Procurement KPI Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/SAP-Procurement-0FAAFF?style=for-the-badge&logo=sap&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-Measures-E65532?style=for-the-badge&logo=powerbi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge"/>
</p>

<p align="center">
  An interactive Power BI dashboard built to monitor and analyze <strong>SAP Procurement KPIs</strong> — tracking purchase orders, vendor performance, spend analytics, and procurement cycle efficiency across the organization.
</p>

---

## 📌 Table of Contents

- [Overview](#overview)
- [Key KPIs Tracked](#key-kpis-tracked)
- [Dashboard Pages](#dashboard-pages)
- [Data Model](#data-model)
- [DAX Measures](#dax-measures)
- [Project Structure](#project-structure)
- [How to Open](#how-to-open)
- [Data Sources](#data-sources)
- [Requirements](#requirements)

---

## 🔍 Overview

This report was developed as part of an internship project to provide procurement stakeholders with a clear, real-time view of **SAP-sourced procurement data**. The dashboard consolidates purchase order data, vendor master records, and goods receipt data into a single, unified analytical view.

Key goals of this dashboard:
- **Monitor procurement cycle times** from PO creation to goods receipt
- **Identify top vendors** by spend, volume, and on-time delivery
- **Track open PO values** and pending deliveries
- **Analyze spend by category**, department, and time period

---

## 📊 Key KPIs Tracked

| KPI | Description |
|---|---|
| **Total PO Value** | Aggregated value of all purchase orders in the selected period |
| **Open PO Value** | Value of purchase orders not yet goods-receipted |
| **PO Count** | Total number of purchase orders raised |
| **Avg. PO Cycle Time** | Average days from PO creation to goods receipt |
| **On-Time Delivery Rate** | % of POs received on or before the scheduled delivery date |
| **Vendor Count** | Number of unique vendors engaged |
| **Spend by Category** | Breakdown of spend across material/service categories |
| **PO Value by Month** | Monthly trend of procurement spend |
| **Top 10 Vendors by Spend** | Ranked vendor list by total PO value |
| **GR/IV Match Rate** | Goods Receipt vs. Invoice Verification matching rate |

---

## 📋 Dashboard Pages

| Page | Description |
|---|---|
| 🏠 **Overview** | High-level procurement summary — total spend, PO count, open POs, and trend charts |
| 🏭 **Vendor Analysis** | Vendor scorecards — top vendors, on-time delivery, spend concentration |
| 🗂️ **Category Spend** | Spend breakdown by material group, cost center, and department |
| ⏱️ **Cycle Time Analysis** | PO-to-GR lead time trends, bottleneck identification |
| 📅 **Monthly Trends** | Month-over-month spend and volume comparisons |

---

## 🗄️ Data Model

```
┌─────────────────────────────────────────────────────────┐
│                     FACT TABLE                          │
│                                                         │
│  Fact_PurchaseOrders                                    │
│    ├── PO_Number (PK)                                   │
│    ├── Vendor_ID  ──────────────→ Dim_Vendors           │
│    ├── Material_Group_ID ───────→ Dim_MaterialGroups    │
│    ├── Plant_ID ────────────────→ Dim_Plants            │
│    ├── Cost_Center_ID ──────────→ Dim_CostCenters       │
│    ├── PO_Date ─────────────────→ Dim_Date              │
│    ├── Delivery_Date                                    │
│    ├── GR_Date                                          │
│    ├── PO_Quantity                                      │
│    └── PO_Value (USD)                                   │
│                                                         │
│  Fact_GoodsReceipts                                     │
│    ├── GR_Number (PK)                                   │
│    ├── PO_Number  ──────────────→ Fact_PurchaseOrders   │
│    ├── GR_Date                                          │
│    └── GR_Quantity                                      │
└─────────────────────────────────────────────────────────┘
```

### Dimension Tables

| Table | Description |
|---|---|
| `Dim_Vendors` | Vendor master — name, category, region, payment terms |
| `Dim_MaterialGroups` | Material/service category hierarchy |
| `Dim_Plants` | Plant and location master |
| `Dim_CostCenters` | Cost center and department mapping |
| `Dim_Date` | Date table with Year, Quarter, Month, Week |

---

## 📐 DAX Measures

See [`docs/DAX_Measures.md`](docs/DAX_Measures.md) for the full measures reference.

### Core Measures (Summary)

```dax
-- Total PO Value
Total PO Value = SUM(Fact_PurchaseOrders[PO_Value])

-- Open PO Value (POs without a matching GR)
Open PO Value =
CALCULATE(
    SUM(Fact_PurchaseOrders[PO_Value]),
    ISBLANK(Fact_PurchaseOrders[GR_Date])
)

-- On-Time Delivery Rate
On-Time Delivery Rate =
DIVIDE(
    COUNTROWS(FILTER(Fact_PurchaseOrders, Fact_PurchaseOrders[GR_Date] <= Fact_PurchaseOrders[Delivery_Date])),
    COUNTROWS(FILTER(Fact_PurchaseOrders, NOT ISBLANK(Fact_PurchaseOrders[GR_Date])))
)

-- Average PO Cycle Time (Days)
Avg Cycle Time (Days) =
AVERAGEX(
    FILTER(Fact_PurchaseOrders, NOT ISBLANK(Fact_PurchaseOrders[GR_Date])),
    DATEDIFF(Fact_PurchaseOrders[PO_Date], Fact_PurchaseOrders[GR_Date], DAY)
)
```

---

## 📁 Project Structure

```
SAP Procurement/
│
├── KPI-FIRST TASK.pbix          ← Main Power BI report file
│
├── docs/
│   ├── DAX_Measures.md          ← Full DAX measures documentation
│   └── Data_Dictionary.md       ← Column and table definitions
│
├── screenshots/
│   ├── overview.png             ← Dashboard overview page
│   ├── vendor_analysis.png      ← Vendor scorecard page
│   └── category_spend.png       ← Category spend breakdown
│
├── .gitignore                   ← Git ignore rules
└── README.md                    ← This file
```

---

## 🚀 How to Open

1. **Install Power BI Desktop** (free) from [Microsoft Store](https://aka.ms/pbidesktop) or [powerbi.microsoft.com](https://powerbi.microsoft.com/desktop/)
2. **Clone or download** this repository
3. **Open** `KPI-FIRST TASK.pbix` in Power BI Desktop
4. If prompted, **update the data source connection** to point to your SAP system or sample data file
5. Click **Refresh** to load the latest data

> **Note:** The `.pbix` file may contain embedded sample data for demonstration purposes. To connect to live SAP data, configure the data source credentials under **Home → Transform Data → Data Source Settings**.

---

## 🗃️ Data Sources

| Source | Type | Description |
|---|---|---|
| SAP ECC / S/4HANA | Direct Query / Export | Purchase Orders (ME21N/ME23N) |
| SAP MM | Export (Excel/CSV) | Goods Receipts (MIGO) |
| Vendor Master | Excel | Vendor information (XK03) |
| Cost Center Master | Excel | Cost center hierarchy (KS03) |

> For demo/testing purposes, the report may use anonymized Excel exports in place of live SAP connections.

---

## ⚙️ Requirements

| Requirement | Version |
|---|---|
| Power BI Desktop | June 2024 or later |
| Windows | 10 / 11 (64-bit) |
| RAM | 4 GB minimum, 8 GB recommended |
| SAP Access (optional) | SAP GUI / RFC connection for live data |

---

## 👤 Author

Muhammad Izaan Ul Haque
Github handle: m-Izaan1

**Internship Project**
- Developed as part of an SAP Procurement analytics internship task
- Report file: `KPI-FIRST TASK.pbix`

---

## 📄 License

This project is for educational and internship demonstration purposes only.
Data used in this report is either sample/anonymized or sourced from internal SAP systems under appropriate access permissions.
