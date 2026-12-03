# PowerBI-PROJECTS

A collection of interactive Power BI dashboards built to analyze business performance across insurance, retail e-commerce, and digital payments. Each `.pbix` file is included in this repository for full interactive exploration in Power BI Desktop.

---

## 1. Prism Insurance — Policy & Claims Analytics
**File:** `01 - Prism Insurance - Policy & Claims Analytics.pbix`

![Prism Insurance Executive Overview](images/01 - PrismInsurance_Overview.png)

* **Objective:** Track policyholder demographics, active vs. inactive policy distribution, and claim settlement outcomes across policy types.
* **Key Metrics & Insights:**
  * Monitored **$5.98M** in total premiums across **10.004K** policyholders (`58.13%` active) and **$16.91M** in total claim payouts.
  * Travel policies generated the highest premium volume (**$2.48M**), while Adult policyholders accounted for the highest claim amount (**$8.8M**).
* **Power BI Features:** Custom KPI cards, multi-field slicers, conditional matrix formatting, and demographic segmentation.

---

## 2. Retail Sales & Profitability Analysis
**File:** `02 - Retail Sales-Profitability Analysis.pbix`

![Retail Sales Overview](images/02 - Retail_Sales_Overview.png)

* **Objective:** Evaluate multi-year revenue trends, promotional discount effectiveness, and product-level profit margins across cities.
* **Key Metrics & Insights:**
  * Analyzed **3.51K** orders and **2020–2024** net sales performance alongside profit-vs-sales correlation.
  * Identified top revenue/profit drivers (led by Apple iPhone 14 at **$21.4M** sales / **$2.14M** profit) versus low-margin items.
* **Power BI Features:** Star schema data modeling (`Fact Table` with Customer, Product, Promotion, and Date dimensions), DAX measures, and custom visual interactions.

---

## 3. UPI Digital Payments & Transaction Analytics (2024)
**File:** `03 - UPI Digital Payments & Transaction Analytics.pbix`

![UPI Digital Payments Trends](images/03 - UPI-Payments_Trends.png)

* **Objective:** Analyze monthly transaction volumes and account balances across banks, cities, devices, and payment methods in 2024.
* **Key Metrics & Insights:**
  * Tracked monthly transaction fluctuations across 2024, highlighting peak activity in May (**1,707K**) and October (**1,691K**).
* **Power BI Features:** Interactive **Bookmarks** to switch dynamically between Line/Column charts for Amounts and Balances, plus **Synced Slicers** across report pages.
