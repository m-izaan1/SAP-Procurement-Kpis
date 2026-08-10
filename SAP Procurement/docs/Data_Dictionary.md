# 📖 Data Dictionary — SAP Procurement KPI Dashboard

This document defines all tables, columns, and fields used in the `KPI-FIRST TASK.pbix` data model.

---

## 📋 Table of Contents

- [Fact Tables](#fact-tables)
  - [Fact_PurchaseOrders](#fact_purchaseorders)
  - [Fact_GoodsReceipts](#fact_goodsreceipts)
- [Dimension Tables](#dimension-tables)
  - [Dim_Vendors](#dim_vendors)
  - [Dim_MaterialGroups](#dim_materialgroups)
  - [Dim_Plants](#dim_plants)
  - [Dim_CostCenters](#dim_costcenters)
  - [Dim_Date](#dim_date)

---

## 🧮 Fact Tables

### Fact_PurchaseOrders

The primary fact table containing one row per purchase order line item.

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `PO_Number` | Text | Unique Purchase Order number (PK) | EKKO-EBELN |
| `PO_Item` | Integer | Line item number within the PO | EKPO-EBELP |
| `Vendor_ID` | Text | Vendor account number (FK → Dim_Vendors) | EKKO-LIFNR |
| `Material_Group_ID` | Text | Material group code (FK → Dim_MaterialGroups) | EKPO-MATKL |
| `Plant_ID` | Text | Plant code (FK → Dim_Plants) | EKPO-WERKS |
| `Cost_Center_ID` | Text | Cost center (FK → Dim_CostCenters) | EKKN-KOSTL |
| `PO_Date` | Date | Date the PO was created | EKKO-BEDAT |
| `Delivery_Date` | Date | Agreed delivery / scheduled goods receipt date | EKPO-EINDT |
| `GR_Date` | Date | Actual goods receipt date (null if not yet received) | MKPF-BUDAT |
| `PO_Quantity` | Decimal | Ordered quantity | EKPO-MENGE |
| `GR_Quantity` | Decimal | Goods receipted quantity | MSEG-MENGE |
| `PO_Value` | Decimal | Net purchase order value (local currency) | EKPO-NETWR |
| `Currency` | Text | Currency code (e.g. USD, EUR) | EKKO-WAERS |
| `PO_Status` | Text | Status: Open / Partially Received / Closed | Calculated |
| `Company_Code` | Text | SAP company code | EKKO-BUKRS |

---

### Fact_GoodsReceipts

Contains individual goods receipt movements linked to purchase orders.

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `GR_Number` | Text | Material document number (PK) | MKPF-MBLNR |
| `GR_Year` | Integer | Fiscal year of the GR | MKPF-MJAHR |
| `PO_Number` | Text | Related PO number (FK → Fact_PurchaseOrders) | MSEG-EBELN |
| `PO_Item` | Integer | Related PO line item | MSEG-EBELP |
| `GR_Date` | Date | Posting date of the goods receipt | MKPF-BUDAT |
| `GR_Quantity` | Decimal | Quantity received | MSEG-MENGE |
| `Movement_Type` | Text | SAP movement type (e.g. 101 = GR for PO) | MSEG-BWART |
| `Plant_ID` | Text | Receiving plant | MSEG-WERKS |

---

## 📐 Dimension Tables

### Dim_Vendors

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `Vendor_ID` | Text | Vendor account number (PK) | LFA1-LIFNR |
| `Vendor_Name` | Text | Vendor company name | LFA1-NAME1 |
| `Vendor_Country` | Text | Country code of the vendor | LFA1-LAND1 |
| `Vendor_Region` | Text | Region / state | LFA1-REGIO |
| `Vendor_Category` | Text | Vendor classification (Strategic / Preferred / Spot) | Custom |
| `Payment_Terms` | Text | Payment terms code | LFB1-ZTERM |
| `Currency` | Text | Vendor default currency | LFB1-WAERS |
| `Is_Active` | Boolean | Whether the vendor is currently active | Custom |

---

### Dim_MaterialGroups

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `Material_Group_ID` | Text | Material group code (PK) | T023-MATKL |
| `Material_Group` | Text | Material group description | T023T-WGBEZ |
| `Category_L1` | Text | Top-level spend category | Custom Hierarchy |
| `Category_L2` | Text | Sub-category | Custom Hierarchy |

---

### Dim_Plants

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `Plant_ID` | Text | Plant code (PK) | T001W-WERKS |
| `Plant_Name` | Text | Plant description | T001W-NAME1 |
| `Country` | Text | Plant country | T001W-LAND1 |
| `Company_Code` | Text | Assigned company code | T001W-BUKRS |

---

### Dim_CostCenters

| Column | Data Type | Description | SAP Source Field |
|---|---|---|---|
| `Cost_Center_ID` | Text | Cost center number (PK) | CSKS-KOSTL |
| `Cost_Center_Name` | Text | Cost center description | CSKT-KTEXT |
| `Department` | Text | Owning department | Custom |
| `Company_Code` | Text | Controlling area / company code | CSKS-BUKRS |

---

### Dim_Date

Standard date dimension table generated in Power Query.

| Column | Data Type | Description |
|---|---|---|
| `Date` | Date | Calendar date (PK) |
| `Year` | Integer | Calendar year (e.g. 2025) |
| `Quarter` | Integer | Quarter number (1–4) |
| `Quarter_Label` | Text | Quarter label (e.g. Q1 2025) |
| `Month_Number` | Integer | Month number (1–12) |
| `Month_Name` | Text | Month name (e.g. January) |
| `Month_Short` | Text | Short month name (e.g. Jan) |
| `Week_Number` | Integer | ISO week number |
| `Day_of_Week` | Integer | Day number (1 = Monday) |
| `Day_Name` | Text | Day name (e.g. Monday) |
| `Is_Weekend` | Boolean | True if Saturday or Sunday |
| `Is_Working_Day` | Boolean | True if a working/business day |
| `Fiscal_Year` | Integer | Fiscal year (if different from calendar year) |
| `Fiscal_Period` | Integer | Fiscal period (1–12 or 1–16 depending on fiscal calendar) |

---

*Last Updated: 2026*
*Report: KPI-FIRST TASK.pbix*
