# Vehicle Sales & Profit Performance Analysis (Microsoft Excel)

## Project Overview
This project is a hands-on data cleaning, analysis, and visualization exercise built in **Microsoft Excel** to sharpen spreadsheet modeling, PivotTable aggregation, and dashboard reporting skills. Starting with raw sales records, the dataset was cleaned, standardized, and analyzed to track multi-year sales volume and profitability across **5 vehicle models** and **10 dealership locations** from **2018 to 2022**.

**Author:** Aphelele  

---

## Dataset Summary
* **Timeframe:** January 2018 – December 2022 (5 years)
* **Dimensions:** `Year`, `Month`, `Date`, `Model`, `Dealer ID`
* **Metrics:** `Quantity Sold`, `Profit`
* **Models Analyzed:** Salish, Beaufort, Labrador, Hudson, and Champlain
* **Dealerships Analyzed:** 10 Dealer IDs (`1212`, `1215`, `1217`, `1222`, `1224`, `1288`, `1301`, `1336`, `1401`, `1402`)

---

## Data Preparation & Cleaning
Before building PivotTables and visualizations, the raw dataset was prepared and validated in Excel:
* **Data Standardization:** Standardized date formats (`Year`, `Month`, `Date`), text casing for vehicle models, and numeric currency/integer formatting for `Profit` and `Quantity Sold`.
* **Quality Checks & Validation:** Checked for and resolved missing values, duplicate entries, and inconsistent formatting across dealership IDs and monthly records to ensure accurate aggregations.

---

## Key Analytical Insights

### 1. Overall Profitability & Model Performance
* **Total Portfolio Profit (2018–2022):** **$78,252,816.25** across all 5 models.
* **Top Revenue Driver:** **Salish** is the highest-performing model, generating **$34,585,858.75** (44.2% of total profit).
* **Model Profit Ranking:**
  1. **Salish:** $34,585,858.75
  2. **Beaufort:** $13,234,423.00
  3. **Labrador:** $12,370,998.00
  4. **Hudson:** $11,465,761.75
  5. **Champlain:** $6,595,774.75

### 2. Dealership Performance (2018–2022)
* **Top Performing Dealers:** Dealer **1288** and Dealer **1301** consistently lead all locations in both unit volume and total profit generation.
* **Lowest Volume Dealers:** Dealers **1222** and **1402** record the lowest cumulative unit sales and profits across all model lines.
* **Steady Year-over-Year Growth:** Every dealership demonstrated consistent upward profit growth from 2018 through 2022.

### 3. Seasonality & Monthly Trends
* **Peak Sales Months:** Profitability consistently peaks in **May**, **November**, and **July** across all vehicle models.
* **Seasonal Slowdowns:** Performance dips noticeably every year during **August** and **December**.

---

## Excel Skills & Techniques Demonstrated
* **Data Cleaning & Wrangling:** Auditing raw records, standardizing date/number formats, and ensuring data integrity prior to analysis.
* **Multi-Dimensional PivotTables:** Summarizing profit and quantity sold across Model, Dealer ID, Year, and Month hierarchies.
* **Time-Series & Seasonality Analysis:** Tracking annual growth trajectories (2018–2022) and recurring monthly fluctuations.
* **Data Visualization & Dashboarding:** Creating clean, comparative charts in Excel to highlight top-performing models, dealer rankings, and seasonal trends.

---

## Repository Structure
* [`CarSalesByModelEnd.xlsx`](CarSalesByModelEnd.xlsx) — Cleaned dataset, PivotTables, and Excel visual charts.
* `README.md` — Project overview, data cleaning steps, and analytical summary.

