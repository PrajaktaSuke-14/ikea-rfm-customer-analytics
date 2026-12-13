# IKEA Customer Analytics & RFM Segmentation Dashboard

**Designed By:** Prajakta Suke

## Project Overview

This is an end-to-end **Customer Analytics and RFM Segmentation** dashboard designed to analyze customer purchasing behavior, revenue contribution, and churn trends. The project transforms raw retail transaction data into an interactive, decision-ready Power BI report so business teams can identify high-value customers and retain customers at risk of churning.

> **Disclaimer:** This project is created strictly for educational and portfolio purposes using a public retail dataset. It is not affiliated with, endorsed by, or representative of IKEA.

## Data Source

* **Dataset:** **Online Retail II** (UCI Machine Learning Repository, donated by Daqing Chen)

* **Details:** Contains real, anonymized transactional data from a UK-based online retail store covering **December 2009 to December 2011** (over 1 million raw transaction records across invoices, product descriptions, quantities, prices, customer IDs, and countries).

## Tools & Tech Stack

| Tool | Role in Project | 
| ----- | ----- | 
| **SQL Server & SSMS** | Importing raw data, handling mixed date formats, removing duplicates, and data validation | 
| **Python (pandas) & Jupyter Notebook** | Calculating Recency, Frequency, and Monetary (RFM) metrics, scoring customers (1–5), segmenting customers, and adding a churn flag | 
| **Power BI Desktop & DAX** | Building the data model, writing DAX measures, and designing a 3-page interactive dashboard | 

## Project Workflow

1. **Data Cleaning & Preparation (SQL):** Imported the raw transaction sheets into SQL Server, standardized data types and date formats, removed duplicate rows, and filtered out invalid records to create a clean dataset.

2. **RFM Analysis & Customer Segmentation (Python):** Calculated **Recency** (days since last purchase), **Frequency** (number of purchases), and **Monetary** value (total spend) for each customer using `pandas`. Scored each metric on a 1–5 scale and grouped customers into six actionable segments (`Champions`, `Loyal`, `At Risk`, `New`, `Needs Attention`, and `Lost`), along with a churn status flag.

3. **Interactive Dashboard Design (Power BI):** Connected the processed dataset to Power BI, created custom DAX measures for key KPIs, and built a three-page interactive dashboard with slicers and page navigation.

## Dashboard Structure

1. **Page 1 – Home & Key Metrics Glossary:**

   * Navigation cards to move directly to **Business Overview** and **RFM Analysis**.

   * **Key Metrics Glossary** clearly defining *Churned %*, *Recency (R)*, *Frequency (F)*, *Monetary (M)*, and *Customer Value*.

2. **Page 2 – Business Overview:**

   * Headline KPIs: **Total Customers (6K)**, **Total Revenue (\$17M)**, **Churned % (37%)**, and **Avg Customer Value (3K)**.

   * Visual breakdowns of Total Customers by Segment, Month, Quarter, and Year, plus Customer Retention by Segment.

   * Interactive filters for Month, Quarter, Year, Country, Segment, and Churn Status (`IsChurned`), along with a "Clear all slicers" button.

3. **Page 3 – RFM Analysis:**

   * **Segment Performance Summary** table displaying Total Customers, Total Revenue, and average R, F, and M scores for every segment.

   * **Segment by Avg Customer Value** bar chart comparing customer worth across segments.

   * **Churned % Trends** across Month, Quarter, and Year.

## Key Metrics & Insights

### Headline KPIs

* **Total Customers:** 6K

* **Total Revenue:** \$17M

* **Overall Churned %:** 37%

* **Average Customer Value:** 3K

### RFM Segment Performance Summary

| Segment | Total Customers | Total Revenue | Avg R Score | Avg F Score | Avg M Score | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Champions** | 1,290 | \$11,823,432 | 4.70 | 4.88 | 4.84 | 
| **Loyal** | 1,413 | \$2,710,457 | 3.47 | 4.00 | 3.90 | 
| **Lost** | 2,159 | \$1,251,361 | 1.56 | 2.20 | 2.62 | 
| **At Risk** | 553 | \$1,131,861 | 2.00 | 3.99 | 3.90 | 
| **New** | 274 | \$336,218 | 4.43 | 2.00 | 2.66 | 
| **Needs Attention** | 192 | \$121,474 | 3.00 | 2.00 | 2.74 | 

### Key Takeaways

* **High Revenue Concentration:** **Champions** (1,290 customers) generate over **\$11.8M** in revenue with the highest average customer value (**9.2K**), making them the most valuable segment to retain.

* **Largest Churned Group:** The **Lost** segment has the highest customer count (**2,159**), showing a strong need for early re-engagement campaigns.

* **Recoverable Revenue in At Risk:** **553 At Risk** customers have strong historical frequency (`Avg F = 3.99`) and spend (`Avg M = 3.90`) but low recency (`Avg R = 2.00`), representing **\$1.13M** in recoverable revenue.

* **Churn Trends Over Time:** Yearly churn rose from **20.5% (2009)** to **34.1% (2010)** and then improved significantly to **16.8% (2011)**. Quarterly churn peaks in **Qtr 1 (24.3%)** and is lowest in **Qtr 3 (17.5%)**.

## Business Recommendations

1. **Retain Champions & Loyal Customers:** Introduce VIP loyalty rewards, exclusive offers, and early access to keep top-performing customers engaged.

2. **Re-engage At Risk Customers:** Send targeted win-back emails and personalized discounts before they transition into the *Lost* segment.

3. **Convert New & Needs Attention Buyers:** Run onboarding follow-ups and bundle offers to encourage repeat purchases.

4. **Target Peak Churn Quarters:** Strengthen customer retention campaigns ahead of **Qtr 1** and **Qtr 4**, where churn rates spike.

## Future Improvements

* **Country & Product-Level Breakdown:** Add dedicated visuals to analyze which countries and product categories contribute the most to revenue and churn.

* **Dynamic Churn Thresholds:** Introduce interactive parameters to compare customer churn across different inactivity windows (e.g., 60, 90, and 120 days) and seasonal periods.

* **Segment-Specific Action Tracking:** Expand the dashboard with clear retention playbooks and campaign tracking metrics for each RFM segment.

* **Automated Data Refresh:** Streamline the SQL and Python data pipeline so the dashboard can be easily refreshed as new transactional data becomes available.

## Credits & Acknowledgment

* **Reference:** Guided Analytics Project Tutorial by **Mansi Goel**.

* **Independent Execution:** SQL queries, Python RFM segmentation, and the Power BI dashboard were independently built by **Prajakta Suke**, with intermediate steps learned and resolved through self-study and AI.