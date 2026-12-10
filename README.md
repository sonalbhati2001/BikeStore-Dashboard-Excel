# 🚲 Bike Sales Analysis Dashboard

An interactive Microsoft Excel analytics project and executive dashboard built on a relational bike-store dataset (`BikeStores` schema) covering sales, customers, stores, staff, products, and inventory from **2016 to 2018**.

![Excel](https://img.shields.io/badge/Microsoft_Excel-2013%2B-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Focus-Sales_%26_Inventory_Analytics-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dashboard Preview](#-dashboard-preview)
- [Key Metrics & Insights](#-key-metrics--insights)
- [Workbook Structure & Data Model](#-workbook-structure--data-model)
- [Dashboard Features](#-dashboard-features)
- [How to Use](#-how-to-use)
- [Notes on the Data](#-notes-on-the-data)

---

## 🎯 Project Overview

This workbook consolidates operational data from **3 bike retail stores**, **9 brands**, and **7 bicycle categories** into a unified data analysis model and interactive Excel dashboard (`DASHBOARD` sheet). It enables stakeholders to track revenue, unit volume, quarterly performance, store contribution, brand/category mix, and top customer activity.

---

## 🖼️ Dashboard Preview

> *Add a screenshot of the `DASHBOARD` sheet to your repository (e.g., `assets/dashboard.png`) and update the path below:*

```markdown
![Bike Sales Analysis Dashboard](screenshot/dashboard.png)
```

---

## 📊 Key Metrics & Insights

### Headline KPIs (2016–2018)
| Metric | Value |
| :--- | ---: |
| **Total Sales** *(displayed in `₹` format on `Sheet1`)* | **8,578,988.88** |
| **Total Quantity Sold** | **7,078 units** |
| **Total Customers** | **1,445** |
| **Total Orders** | **1,615** |
| **Order Line Items** | **4,722** |
| **Products Cataloged** | **321** |

### Sales by Store
| Store | Location | Total Sales | Share |
| :--- | :--- | ---: | ---: |
| **Baldwin Bikes** | Baldwin, NY | 5,826,242.21 | 67.91% |
| **Santa Cruz Bikes** | Santa Cruz, CA | 1,790,145.91 | 20.87% |
| **Rowlett Bikes** | Rowlett, TX | 962,600.76 | 11.22% |

### Sales by Category
| Category | Total Sales | Share |
| :--- | ---: | ---: |
| **Mountain Bikes** | 3,030,775.71 | 35.33% |
| **Road Bikes** | 1,852,555.60 | 21.60% |
| **Cruisers Bicycles** | 1,109,151.04 | 12.93% |
| **Electric Bikes** | 1,020,236.85 | 11.89% |
| **Cyclocross Bicycles** | 799,874.60 | 9.32% |
| **Comfort Bicycles** | 438,506.87 | 5.11% |
| **Children Bicycles** | 327,888.21 | 3.82% |

### Sales by Brand
| Brand | Total Sales |
| :--- | ---: |
| **Trek** | 5,129,381.61 |
| **Electra** | 1,344,143.79 |
| **Surly** | 1,063,135.82 |
| **Sun Bicycles** | 381,919.69 |
| **Haro** | 207,096.69 |
| **Heller** | 193,798.71 |
| **Pure Cycles** | 166,164.00 |
| **Ritchey** | 88,498.82 |
| **Strider** | 4,849.75 |

### Yearly & Quarterly Performance
| Year | Total Sales | Quantity Sold | Peak Quarter |
| :---: | ---: | ---: | :--- |
| **2016** | 2,709,484.47 | 2,663 | Q3 (779,267.65 / 743 units) |
| **2017** | 3,845,515.02 | 3,099 | Q1 (1,013,872.37 / 788 units) |
| **2018** | 2,023,989.39 | 1,316 | Q1 (1,056,944.36 / 691 units) |

> **Note:** Peak annual performance occurred in **2017** (`3,845,515.02` in sales across `3,099` units), while **Trek** alone accounted for **59.79%** of total revenue.

---

## 🗂️ Workbook Structure & Data Model

The Excel workbook consists of **11 worksheets** split across `sales`, `production`, analysis pivot tables, and the final dashboard:

| Sheet Name | Rows (excl. header) | Description |
| :--- | :---: | :--- |
| `sales stores` | 3 | Store directory (`store_id`, `store_name`, contact info, address) |
| `sales staffs` | 10 | Staff roster and manager hierarchy (`staff_id`, `store_id`, `manager_id`, `active`) |
| `sales orders` | 1,615 | Order headers (`order_id`, `customer_id`, `order_status`, `order_date`, `required_date`, `shipped_date`, `store_id`, `staff_id`) |
| `sales order_items` | 4,722 | Line-item transactions (`order_id`, `item_id`, `product_id`, `quantity`, `list_price`, `discount`, `sales`) |
| `sales customers` | 1,445 | Customer profiles across CA, NY, and TX |
| `production stocks` | 939 | Store-level product inventory quantities (`store_id`, `product_id`, `quantity`) |
| `production products` | 321 | Product catalog (`product_id`, `product_name`, `brand_id`, `category_id`, `model_year`, `list_price`) |
| `production categories` | 7 | Product category lookup table |
| `production brands` | 9 | Brand lookup table |
| `Sheet1` | — | Supporting PivotTables, KPI totals, and summary charts |
| `DASHBOARD` | — | Interactive executive dashboard with KPIs, charts, slicers, and timeline |

---

## 🧩 Dashboard Features

The `DASHBOARD` sheet includes:
- **KPI Summary Cards** highlighting Total Sales, Total Quantity, and Total Customers.
- **Top 10 Customers Table** showing sales, quantity purchased, and order counts (led by *Sharyn* at `41,584.81` and *Ashanti* at `38,639.80`).
- **Interactive Visualizations:**
  - *Sales by Category* (Bar Chart)
  - *Sales by Store* (Pie Chart)
  - *Quantity & Sales Trend* (Bar Chart)
  - *Sales by Brand* (Pie Chart)
- **Interactive Controls:**
  - **3 Slicers** for dynamic cross-filtering across charts and tables.
  - **1 Timeline Filter** for date-range slicing by year, quarter, or month.

---

## 🚀 How to Use

1. **Download / Clone** this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. **Open the `.xlsx` workbook** in **Microsoft Excel 2013 or later** (required for full Slicer and Timeline functionality).
3. Navigate to the **`DASHBOARD`** tab.
4. Use the **Slicers** and **Timeline** to filter metrics by period, store, brand, or category.
5. If you modify the source sheets, click **`Data` → `Refresh All`** to update all PivotTables and charts.

---

## 📝 Notes on the Data

- **Gross vs. Net Sales:** In `sales order_items`, the `sales` column is calculated as `quantity × list_price` (gross sales prior to applying the `discount` column).
- **Currency Formatting:** Underlying store locations are in the US (`CA`, `NY`, `TX`), while the summary KPI cells on `Sheet1` use Indian Rupee (`₹`) display formatting.
- **2018 Partial Year Volume:** Order volume drops sharply in Q3–Q4 2018 (`24` and `20` units respectively), reflecting fewer recorded transactions later in 2018.

---

## 📄 License

This project is open for educational and portfolio use. Add a `LICENSE` file (e.g., MIT) if you plan to distribute it.