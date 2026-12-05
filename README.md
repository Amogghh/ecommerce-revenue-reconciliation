# E-Commerce Payment Reconciliation & Revenue Leakage Analysis

## Project Overview
An end-to-end data analysis project reconciling 150,000+ raw e-commerce order, payment gateway, and refund records to identify unbilled orders, duplicate refunds, and abnormal discount overrides.

## Tech Stack
* **Database & Querying:** PostgreSQL / MySQL (CTEs, Window Functions, Joins)
* **Data Cleaning & Anomaly Detection:** Python (Pandas, NumPy, Z-Score Statistical Analysis)
* **Visualization:** Power BI, Microsoft Excel

## Key Findings
* Resolved timestamp mismatches and missing transaction IDs across order and settlement logs.
* Flagged abnormal refund spikes and discount overrides, uncovering **₹3.5 Lakh+ in simulated revenue leakage**.
* Built an executive Power BI dashboard tracking Net Revenue, Refund Rates, and Gateway Failure Trends.

## Dashboard Preview
![Power BI Dashboard](dashboard_preview.png)
