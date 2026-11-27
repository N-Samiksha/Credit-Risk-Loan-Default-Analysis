# Credit-Risk-Loan-Default-Analysis
End-to-end Credit Risk &amp; Loan Default Analysis dashboard built in Power BI using Power Query and DAX.

# Credit Risk & Loan Default Analysis — Power BI Dashboard

An end-to-end credit risk and portfolio analytics dashboard built in **Microsoft Power BI** to examine loan default drivers, portfolio exposure, and borrower risk profiles across loan grades, loan purposes, and home ownership categories.

![Dashboard Preview](dashboard_preview.png)

## Project Overview
This project analyzes consumer credit data (~32,581 initial rows cleaned down to ~28,495 valid records) to help identify high-risk borrower segments while balancing overall lending volume.

## Key Metrics & Insights
* **Overall Default Rate:** **21.66%** across the cleaned portfolio
* **Total Loan Volume:** **$276M** in total disbursed loan amount
* **Default Escalation by Loan Grade (`A`–`G`):** Default rates climb steeply from Grade `A` (~10%) to Grades `D`–`G` (59% to 98%), while total loan volume is concentrated in Grades `A` and `B`
* **Loan Demand by Intent:** **Education**, **Medical**, and **Venture** lead total borrowing volume, followed by **Personal** and **Debt Consolidation**
* **Risk by Home Ownership:** Borrowers who **Rent** show noticeably higher default rates compared to borrowers who **Own** their homes or hold a **Mortgage**

## Data Cleaning & Transformation (Power Query)
* Removed duplicate rows and records missing critical fields (`person_emp_length`, `loan_int_rate`)
* Filtered out invalid outliers, including unrealistic borrower ages (`> 90` years) and impossible employment lengths (`> 50` years)
* Standardized numeric, percentage, and categorical data types

## DAX Measures Used
```dax
Total Loans = COUNTROWS(credit_risk_dataset)

Defaulted Loans = CALCULATE(COUNTROWS(credit_risk_dataset), credit_risk_dataset[loan_status] = 1)

Default Rate = DIVIDE([Defaulted Loans], [Total Loans], 0)

Total Loan Amount = SUM(credit_risk_dataset[loan_amnt])

Tools Used
Power BI Desktop (Data Modeling, KPI Cards, Bar/Column Charts, Line Trend Analysis, Donut Charts)

Power Query (Data Cleaning, Deduplication, Outlier Filtering)

DAX (Calculated Measures)
