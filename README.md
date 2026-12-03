# 🇺🇿 Uzbekistan Foreign Trade Analytics (PostgreSQL & Power BI)

### Page 1 — National Foreign Trade Performance
![National Foreign Trade Performance](page1.png)

### Page 2 — Trade Structure (Country, Product & Regional Breakdown)
![Trade Structure](page2.png)

## 📌 Project Overview
An end-to-end macroeconomic Business Intelligence dashboard built with **PostgreSQL (pgAdmin 4)** and **Microsoft Power BI** to analyze **Uzbekistan's Foreign Trade Performance** from **January 2023 to September 2026**. The solution tracks export/import dynamics, trade turnover, monthly trade balance surpluses/deficits, and structural breakdowns by country, product, and region.

## 📈 Key Macroeconomic Indicators (2023–2026)
* **Total Export:** $112,230.6 mln USD
* **Total Import:** $166,703.4 mln USD
* **Total Trade Turnover:** $278,934.0 mln USD
* **Net Trade Balance:** -$54,472.8 mln USD
* **Notable Surplus Months:** Positive monthly trade balances achieved in **Feb 2025 (+$258M)**, **Mar 2025 (+$457M)**, **Apr 2025 (+$195M)**, and **Apr 2026 (+$20M)**.

## 🏗️ Data Architecture & PostgreSQL Workflow
* **Database Setup (`pgAdmin 4`):** Structured and loaded multi-granular foreign trade datasets into **PostgreSQL**, enforcing clean schema types and date hierarchies.
* **Power BI Direct Integration:** Connected Power BI Desktop directly to PostgreSQL (`Get Data -> PostgreSQL database`) across four analytical fact tables:
  * `fact_national_trade` — Monthly national export, import, turnover, and balance metrics.
  * `fact_country_trade` — Bilateral trade volumes by partner countries.
  * `fact_product_trade` — Commodity and product-group export/import structure.
  * `fact_region_trade` — Regional trade distribution across Uzbekistan.

## 🛠️ Technical Skills & Features
* **PostgreSQL & pgAdmin 4:** Relational database ingestion, schema validation, and BI connector integration.
* **DAX & Time-Intelligence:** Calculated measures for Total Export, Total Import, Trade Turnover, Trade Balance, and conditional formatting (highlighting surplus vs. deficit months).
* **Interactive UX & Navigation:** Date-range timeline slicer (`2023–2026`) and seamless page navigation button (**Trade Structure**) connecting macro overview with granular breakdowns.

## 📂 Repository Structure
* `Uzbekistan_Foreign_Trade_Analytics.pbix` — Main two-page Power BI Desktop report.
* `fact_national_trade.csv`, `fact_country_trade.csv`, `fact_product_trade.csv`, `fact_region_trade.csv` — Source foreign trade datasets.
* `page1.png` — National Foreign Trade Performance view.
* `page2.png` — Trade Structure breakdown view.
