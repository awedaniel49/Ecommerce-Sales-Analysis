# Ecommerce-Sales-Analysis

## 📌 Project Overview

The dataset used in this project contains over 500k+ ecommerce transaction records from a retail business, capturing detailed information about customer purchases over time.
📊 Dataset Characteristics
Total Records: 541,910 (before cleaning)
Final Records: 536,641 (after cleaning)
Columns: 9

🧾 Key Features Include:

Invoice number (transaction ID)

Stock code (product identifier)

Product description

Quantity purchased

Invoice date

Unit price

TotalSales (calculated column)

Customer ID

Country

---

## Dashboard preview

![Dashboard preview](https://github.com/awedaniel06/Ecommerce-Sales-Analysis/blob/main/Ecommerce%20Dashboard.png)

-----

## 🎯 Business Objective

Ecommerce platforms generate large volumes of transactional data daily, but without proper cleaning and structuring, meaningful insights remain hidden.

This project is designed to answer:

What drives revenue growth across time and regions?

Which products contribute most to business performance?

How concentrated is customer value distribution?

What is the financial impact of order cancellations?





---

## 🧰 Tools & Technologies

Microsoft Excel

Power BI



---

## 🧹 Data Cleaning & Preparation

A structured data cleaning pipeline was implemented to ensure accuracy, consistency, and analytical readiness.


---

1. Duplicate Removal

Initial records: 541,910

Duplicates removed: 5,269

Final dataset: 536,641 rows


Impact: Eliminates inflated metrics and ensures transactional integrity.


---

2. Missing Value Treatment

Blank rows removed

Missing Customer IDs replaced with "N/A"


Impact: Preserves valid transactions while enabling complete revenue tracking.


---

3. Invoice Consistency (StockCode Handling)

Invoices with multiple StockCodes identified

Retained record with highest quantity per invoice

Final rows: 531,385


Impact: Resolves transaction-level inconsistency while minimizing data loss.


---

4. Returns & Negative Quantities

Negative quantities identified

Invoice prefix "C" indicates cancellations/returns


Impact: Retains business-critical return behavior for accurate financial analysis.


---

5. Data Transformation (Modeling Layer)

Standardized column formatting

Removed extra spaces in text fields

Built Fact–Dimension model (Country & Product tables)

Created Year feature from transaction date


Impact: Enables scalable Power BI modeling and time-series analysis.


---

## 📊 Dashboard Summary Metrics

KPI	Value

Revenue	$9.71M

Orders	25.9K

Customers	4,373

Quantity Sold	5M+ Units

Cancelled Orders	3,836

Cancelled Quantity	275K



---

## 📈 Key Business Insights

Revenue Performance

Revenue shows stable performance in 2010 followed by strong growth in 2011, indicating business expansion and increased demand.


---

Data Quality Insight

A visible decline in late 2011 is likely influenced by incomplete data capture, not actual performance decline.

Key Learning: Data validation is essential before drawing business conclusions.


---

Geographic Concentration Risk

Revenue is heavily concentrated in the United Kingdom, with limited contribution from other regions.

Business Risk: Overdependence on a single market.


---

Product Performance Distribution

A small group of products contributes disproportionately to total revenue, confirming a Pareto distribution (80/20 rule).


---

Customer Concentration

Revenue is driven by a small set of high-value customers.

Risk: Customer churn could significantly impact total revenue.


---

Cancellation Impact

3,836 cancelled orders

275K cancelled units


This represents operational inefficiency and potential revenue leakage.


---

## 💡 Strategic Recommendations

Reduce order cancellation rates by improving inventory management, order processing, and fulfillment accuracy.

Improve customer data collection systems to reduce missing Customer IDs and enable stronger segmentation and retention analysis.

Diversify revenue streams by expanding sales into additional international markets to reduce dependency on the UK.

Strengthen inventory planning strategies by closely monitoring top-performing products to prevent stockouts and inefficiencies.

Develop targeted customer retention strategies focused on high-value customers to improve long-term profitability.

---

## 🚀 Business Impact

This project demonstrates a complete end-to-end analytics pipeline:

Raw Data → Cleaning → Transformation → Visualization → Insights

It showcases proficiency in:

Data Cleaning & Wrangling

Analytical Thinking

Business Intelligence Development

Dashboard Design (Power BI)

Data Storytelling

---

## ⚠️ Limitations
Data Completeness: Some time periods (especially late 2011) may contain incomplete records, which can affect trend accuracy.

Customer Identification: Missing Customer IDs were labeled as “N/A”, which limits full customer-level behavioral analysis.

Data Inconsistencies: Multiple StockCodes within a single invoice required assumptions during cleaning, which may introduce slight aggregation bias.

Cancellation Interpretation: Negative quantities were retained as valid returns/cancellations, but separating operational errors from true returns is not always precise.

External Factors Not Included: The dataset does not include marketing, pricing strategy, or economic conditions, which may influence sales trends.
