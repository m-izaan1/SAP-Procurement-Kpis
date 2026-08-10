# 📐 DAX Measures Reference — SAP Procurement KPI Dashboard

This document contains all DAX measures used in the `KPI-FIRST TASK.pbix` report, organized by category.

---

## 📋 Table of Contents

- [Core Procurement Measures](#core-procurement-measures)
- [Vendor Performance Measures](#vendor-performance-measures)
- [Time Intelligence Measures](#time-intelligence-measures)
- [Cycle Time Measures](#cycle-time-measures)
- [Category Spend Measures](#category-spend-measures)

---

## 🏗️ Core Procurement Measures

### Total PO Value
```dax
Total PO Value = 
SUM(Fact_PurchaseOrders[PO_Value])
```
**Description:** Sum of all purchase order values in the current filter context.

---

### Open PO Value
```dax
Open PO Value = 
CALCULATE(
    SUM(Fact_PurchaseOrders[PO_Value]),
    ISBLANK(Fact_PurchaseOrders[GR_Date])
)
```
**Description:** Total value of purchase orders that have not yet been goods-receipted.

---

### PO Count
```dax
PO Count = 
DISTINCTCOUNT(Fact_PurchaseOrders[PO_Number])
```
**Description:** Number of unique purchase orders raised.

---

### Goods Receipted PO Value
```dax
GR PO Value = 
CALCULATE(
    SUM(Fact_PurchaseOrders[PO_Value]),
    NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
)
```
**Description:** Total PO value that has been confirmed via goods receipt.

---

### Open PO Value %
```dax
Open PO Value % = 
DIVIDE([Open PO Value], [Total PO Value], 0)
```
**Description:** Percentage of total PO value that remains open (not goods-receipted).

---

## 🏭 Vendor Performance Measures

### Vendor Count
```dax
Vendor Count = 
DISTINCTCOUNT(Fact_PurchaseOrders[Vendor_ID])
```
**Description:** Number of unique vendors in the current filter context.

---

### On-Time Delivery Rate
```dax
On-Time Delivery Rate = 
DIVIDE(
    COUNTROWS(
        FILTER(
            Fact_PurchaseOrders,
            Fact_PurchaseOrders[GR_Date] <= Fact_PurchaseOrders[Delivery_Date]
                && NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
        )
    ),
    COUNTROWS(
        FILTER(
            Fact_PurchaseOrders,
            NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
        )
    ),
    0
)
```
**Description:** Percentage of closed POs where goods were received on or before the agreed delivery date.

---

### Late Deliveries
```dax
Late Deliveries = 
COUNTROWS(
    FILTER(
        Fact_PurchaseOrders,
        Fact_PurchaseOrders[GR_Date] > Fact_PurchaseOrders[Delivery_Date]
            && NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
    )
)
```
**Description:** Count of purchase orders where the goods receipt date exceeded the delivery date.

---

### Top Vendor Spend Concentration
```dax
Top 5 Vendor Spend % = 
VAR Top5Vendors =
    TOPN(5, VALUES(Dim_Vendors[Vendor_Name]), [Total PO Value])
RETURN
    DIVIDE(
        CALCULATE([Total PO Value], KEEPFILTERS(Dim_Vendors[Vendor_Name] IN Top5Vendors)),
        [Total PO Value],
        0
    )
```
**Description:** Percentage of total spend concentrated in the top 5 vendors (supply chain risk indicator).

---

## 📅 Time Intelligence Measures

### PO Value MoM Change
```dax
PO Value MoM Change = 
VAR CurrentMonth = [Total PO Value]
VAR PreviousMonth = CALCULATE([Total PO Value], DATEADD(Dim_Date[Date], -1, MONTH))
RETURN
    DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0)
```
**Description:** Month-over-month percentage change in total PO value.

---

### PO Value YTD
```dax
PO Value YTD = 
TOTALYTD([Total PO Value], Dim_Date[Date])
```
**Description:** Year-to-date cumulative purchase order value.

---

### PO Value PYTD
```dax
PO Value PYTD = 
CALCULATE(
    TOTALYTD([Total PO Value], Dim_Date[Date]),
    SAMEPERIODLASTYEAR(Dim_Date[Date])
)
```
**Description:** Prior year year-to-date PO value for YoY comparison.

---

### YoY Growth
```dax
YoY Growth = 
DIVIDE([PO Value YTD] - [PO Value PYTD], [PO Value PYTD], 0)
```
**Description:** Year-over-year growth rate of procurement spend.

---

## ⏱️ Cycle Time Measures

### Avg Cycle Time (Days)
```dax
Avg Cycle Time (Days) = 
AVERAGEX(
    FILTER(
        Fact_PurchaseOrders,
        NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
    ),
    DATEDIFF(
        Fact_PurchaseOrders[PO_Date],
        Fact_PurchaseOrders[GR_Date],
        DAY
    )
)
```
**Description:** Average number of days from purchase order creation to goods receipt.

---

### Max Cycle Time (Days)
```dax
Max Cycle Time (Days) = 
MAXX(
    FILTER(Fact_PurchaseOrders, NOT ISBLANK(Fact_PurchaseOrders[GR_Date])),
    DATEDIFF(Fact_PurchaseOrders[PO_Date], Fact_PurchaseOrders[GR_Date], DAY)
)
```
**Description:** Longest observed PO-to-GR cycle time.

---

### POs Over 30 Days
```dax
POs Over 30 Days = 
COUNTROWS(
    FILTER(
        Fact_PurchaseOrders,
        NOT ISBLANK(Fact_PurchaseOrders[GR_Date])
            && DATEDIFF(Fact_PurchaseOrders[PO_Date], Fact_PurchaseOrders[GR_Date], DAY) > 30
    )
)
```
**Description:** Number of purchase orders that took longer than 30 days from PO to GR.

---

## 🗂️ Category Spend Measures

### Spend by Material Group
```dax
Spend by Material Group = 
CALCULATE(
    [Total PO Value],
    ALLEXCEPT(Dim_MaterialGroups, Dim_MaterialGroups[Material_Group])
)
```
**Description:** Total PO value filtered to a specific material group, used in category breakdown visuals.

---

### Top Category Name
```dax
Top Category = 
FIRSTNONBLANK(
    TOPN(1, VALUES(Dim_MaterialGroups[Material_Group]), [Total PO Value]),
    1
)
```
**Description:** Returns the name of the material group with the highest procurement spend.

---

## 🔣 Formatting Helpers

### PO Value (Formatted)
```dax
PO Value Display = 
VAR Val = [Total PO Value]
RETURN
    SWITCH(
        TRUE(),
        Val >= 1000000, FORMAT(Val / 1000000, "#,##0.0") & "M",
        Val >= 1000,    FORMAT(Val / 1000, "#,##0.0") & "K",
        FORMAT(Val, "#,##0")
    )
```
**Description:** Smart number formatting — displays values as K (thousands) or M (millions) for card visuals.

---

*Last Updated: 2026*
*Report: KPI-FIRST TASK.pbix*
