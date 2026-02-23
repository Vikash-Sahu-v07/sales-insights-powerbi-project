# sales-insights-powerbi-project
Sales Insights Dashboard built using Power BI.  Includes data cleaning, DAX measures, and interactive KPI analysis.
# 📊 Sales Insights Data Analysis Project (Power BI)

## 📌 Project Overview
This project focuses on building an interactive Sales Insights Dashboard using Power BI to help stakeholders monitor revenue performance, sales quantity, customer contributions, and regional trends.  

The objective was to transform raw transactional data into meaningful business insights through data cleaning, modeling, and visualization.

---

## 🏢 Business Problem
The Sales Director was facing challenges in:
- Lack of real-time visibility into sales performance
- Manual Excel-based reporting
- Inconsistent and unreliable sales data
- Difficulty identifying top customers and markets

This dashboard provides a centralized, data-driven solution to support strategic decision-making.

---

## 🛠 Tools & Technologies Used
- Power BI (Data Visualization)
- Power Query (Data Cleaning & Transformation)
- DAX (Data Analysis Expressions)
- MySQL (Database for transactional data)

---

## 🧹 Data Cleaning & Transformation
Performed the following data preparation steps:

- Removed invalid and negative sales records
- Standardized currency values (handled INR & USD inconsistencies)
- Filtered irrelevant market entries
- Renamed transformation steps for clarity and documentation
- Validated data consistency before modeling

---

## 📐 Data Modeling
- Established relationships between fact and dimension tables
- Created base measures using DAX:
  - Total Revenue
  - Total Sales Quantity
- Implemented dynamic filtering using slicers (Year & Month)

Example DAX Measure:

```DAX
Revenue = SUM(transactions[sales_amount])
```

---

## 📊 Dashboard Features

### 🔹 KPI Cards
- Total Revenue
- Total Sales Quantity

### 🔹 Revenue Analysis
- Revenue by Market
- Revenue by Customer
- Top 5 Customers
- Top 5 Products

### 🔹 Time-Based Analysis
- Revenue Trend Line (Year-over-Year Analysis)
- Monthly Filtering using Slicers

---

## 📈 Key Insights Generated
- Identified top revenue-generating customers
- Highlighted underperforming markets
- Analyzed revenue growth trends across years
- Provided interactive filtering for business decision-making

---

## 🎯 Business Impact
This dashboard enables:
- Faster data-driven decisions
- Improved visibility into sales performance
- Identification of growth opportunities
- Reduction in manual reporting effort

---

## 📷 Dashboard Preview
(Add your screenshots here)

---

## 🚀 Project Outcome
Successfully built a fully interactive Power BI dashboard simulating a real-world business scenario, applying industry-standard data cleaning, modeling, and visualization techniques.

---

## 📁 Files Included
- Sales-Insights-Dashboard-PowerBI.pbix
- Dashboard Screenshots
- Project Documentation

---

## 👤 Author
Vikash Sahu  
Aspiring Data Analyst | Skilled in Power BI, SQL, and Data Analysis
<img width="1838" height="1063" alt="image" src="https://github.com/user-attachments/assets/a82e34cf-9055-4ba4-b0b4-edd634b88be8" />
