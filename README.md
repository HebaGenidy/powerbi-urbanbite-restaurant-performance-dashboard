# 🍔 UrbanBite — Restaurant Performance Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence%20%26%20KPIs-84CC16?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-1A2E05?style=for-the-badge)
![UI/UX](https://img.shields.io/badge/UI%2FUX-Dark%20Mode%20Executive-0B0F08?style=for-the-badge)

An interactive **Power BI Executive Dashboard** analyzing the operational and financial performance of the **UrbanBite** restaurant chain from **January 1, 2024 to December 31, 2025**, covering **20.41M** in total revenue, **40,945 orders**, and **183,917 units sold** across 6 branches.

---

## 📋 Table of Contents
- [Business Problem & Objectives](#-business-problem--objectives)
- [Executive KPIs Snapshot](#-executive-kpis-snapshot)
- [Key Business Insights](#-key-business-insights)
- [Strategic Recommendations](#-strategic-recommendations)
- [Data Modeling & Technical Stack](#-data-modeling--technical-stack)

---

## 🎯 Business Problem & Objectives

Multi-branch restaurant operations require continuous visibility into top-line growth, gross margin stability, channel mix, and item-level demand. This dashboard was built to answer key management questions:

1. **Year-over-Year Growth:** How did 2025 revenue, order volume, and gross profit perform compared to 2024?
2. **Branch & Channel Efficiency:** Which branches drive the highest revenue, and how do *Dine-In*, *Delivery*, and *Takeaway* channels compare?
3. **Menu Profitability & Seasonality:** Which food categories and individual menu items generate the most revenue, and when do seasonal demand peaks occur?

---

## 📊 Executive KPIs Snapshot

| Metric | Value | YoY Performance |
| :--- | :--- | :--- |
| **Total Revenue** | **20.41M** (`20,405,723.75`) | ▲ **+107.2% vs LY** |
| **Total Orders** | **40,945** | ▲ **+109.9% vs LY** |
| **Gross Profit** | **12.03M** | ▲ **+105.2% vs LY** |
| **Gross Margin (GM %)** | **59.0%** | ▼ **-0.6 pp vs LY** |
| **Delivery Share** | **35.3%** | ▲ **+4.9 pp vs LY** |
| **YTD vs Last Year Total** | **113%** | Strong Top-Line Momentum |
| **Average Order Value (AOV)** | **498.4** | ▼ **-1.3% vs LY** |

*(Tip: Upload your dashboard screenshot to an `assets/` folder in this repository and display it here using `![UrbanBite Dashboard](assets/urbanbite_dashboard.png)`.)*

---

## 🔍 Key Business Insights

1. **Strong YoY Expansion with Slight Margin Compression:** Total revenue more than doubled (**+107.2% YoY**) alongside a **+109.9%** surge in order volume, while Gross Margin dipped slightly by **-0.6 percentage points** (`59.0%`) due to rising delivery volume (**+4.9 pp** delivery share).
2. **Summer Seasonal Peak (July – August):** Monthly revenue trends across both 2024 and 2025 show consistent mid-year spikes peaking in **July (~2.0M+)** and **August (~2.1M+)**, driven by summer dining and coastal traffic.
3. **Branch Performance Hierarchy:** **UrbanBite New Cairo** leads all 6 locations in revenue, followed by **Zamalek**, **Mohandessin**, **Sheikh Zayed**, and **Gleem**, while **UrbanBite Sahel** operates as a high-impact seasonal branch.
4. **Core Menu Revenue Drivers:** **Burgers (30.95% / 6.32M)** and **Grills (29.50% / 6.02M)** account for over **60% of total revenue**, followed by **Sandwiches (15.41% / 3.14M)**. At the item level, **Classic Beef Burger** (`1.93M` across `10,863` units) and **Cheese Burger** (`1.90M` across `9,626` units) lead top-line sales.
5. **Channel Mix Dynamics:** **Dine-In** remains the primary revenue generator (~9M+), followed closely by **Delivery** (~7M+) and **Takeaway** (~4M).

---

## 💡 Strategic Recommendations

* **Protect Gross Margin on Delivery Orders:** Introduce minimum order thresholds or bundled delivery combos to offset delivery packaging/commission costs and recover the `-0.6 pp` margin dip.
* **Boost Average Order Value (AOV):** Implement cross-sell prompts pairing high-volume items (*Chicken Shawarma Wrap* — `10,721` units) with high-margin sides and desserts (*Drinks* & *Desserts* currently represent ~13% combined).
* **Summer Inventory & Staffing Readiness:** Scale kitchen capacity, supply chain stock, and delivery fleet coverage ahead of the **July–August peak** across urban and Sahel branches.

---

## 🛠️ Data Modeling & Technical Stack

* **Power Query (ETL):** Cleaned, standardized, and structured multi-branch transactional data, menu items, and calendar attributes (`01 Jan 2024 – 31 Dec 2025`).
* **DAX Calculations:** Engineered custom measures for `Total Revenue`, `Gross Profit`, `Gross Margin %`, `Delivery Share %`, `Average Order Value`, `Last Year (LY)` comparisons, and `YTD vs LY %`.
* **UI/UX Visualization:** Built a sleek high-contrast **Dark Mode & Lime Green** executive layout featuring custom KPI cards with trend indicators, branch/channel bar charts, category donut breakdown, item-level performance table, and YoY monthly comparison lines.

