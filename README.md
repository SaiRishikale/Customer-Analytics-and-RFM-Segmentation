# 🛒 Customer Analytics & RFM Segmentation

### An End-to-End Retail Customer Analytics Project Using SQL Server & Power BI

![Project](https://img.shields.io/badge/Project-Customer%20Analytics-blue)
![SQL](https://img.shields.io/badge/SQL-SQL%20Server-red)
![Power BI](https://img.shields.io/badge/Visualization-Power%20BI-yellow)
![Analysis](https://img.shields.io/badge/Analysis-RFM%20Segmentation-green)

---

## 📌 Project Overview

This project focuses on analyzing retail transaction data to understand customer purchasing behavior, evaluate business performance, identify valuable customer segments, and analyze customer churn.

Using SQL Server and Power BI, the project transforms raw retail transaction data into meaningful business insights through data cleaning, data validation, customer segmentation, and interactive dashboard development.

The project applies **RFM Analysis (Recency, Frequency, Monetary)** to segment customers based on their purchasing behavior and identify opportunities for customer retention and business growth.

## 🎯 Business Objectives

- Analyze overall customer and revenue performance.
- Understand customer purchasing behavior.
- Identify high-value and low-engagement customers.
- Segment customers using RFM methodology.
- Analyze customer churn patterns.
- Evaluate customer performance across countries.
- Support data-driven customer retention strategies.

## 📂 Dataset Description

**Dataset:** Online Retail II

The project uses retail transaction data containing customer purchases across different invoices, products, dates, and countries.

The dataset contains more than **1 million transaction records**.

Key data fields include:

- Invoice Number
- Stock Code
- Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

**Note:** Raw and cleaned datasets are excluded from this repository because of their large file sizes.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server | Data extraction, cleaning, transformation and validation |
| Microsoft Excel | Initial data inspection and data handling |
| Power BI | Interactive dashboard development |
| DAX | Business metrics and analytical calculations |
| Git & GitHub | Version control and project documentation |

## ⚙️ Project Workflow

### 1. Data Import & Combination

- Imported the retail transaction datasets.
- Combined the available dataset files.
- Prepared the data for further analysis.

### 2. Data Quality Checks

- Identified duplicate records.
- Checked missing and invalid values.
- Examined data consistency.
- Validated important transaction fields.

### 3. Data Cleaning & Deduplication

- Standardized data formats.
- Handled missing and inconsistent records.
- Removed duplicate transactions.
- Prepared the cleaned dataset for analysis.

### 4. Final Data Validation

- Validated the cleaned dataset.
- Checked data consistency.
- Verified the final output before dashboard development.

## 📊 RFM Analysis Methodology

RFM Analysis is used to understand customer purchasing behavior through three dimensions.

| Metric | Meaning | Business Interpretation |
|---|---|---|
| Recency (R) | How recently a customer purchased | Recent customer activity |
| Frequency (F) | How frequently a customer purchased | Customer purchase engagement |
| Monetary (M) | How much a customer spent | Customer revenue contribution |

Each customer receives RFM scores based on these three metrics.

The combined RFM scores are used to classify customers into six segments.

### 👥 Customer Segmentation

The project identifies six customer segments:

1. **Champions** – Highest-value and highly engaged customers.
2. **Loyal** – Customers with consistent purchasing behavior.
3. **At Risk** – Customers showing signs of reduced engagement.
4. **Needs Attention** – Customers requiring targeted engagement.
5. **New** – Recently acquired customers.
6. **Lost** – Customers who have stopped purchasing.

## 📈 Power BI Dashboard

The project includes two interactive Power BI dashboard pages.

### 1. Business Overview Dashboard

Provides an overview of business performance through:

- Total Customers
- Total Revenue
- Customer Churn Percentage
- Average Customer Value
- Customer Distribution by Segment
- Customer Retention by Segment
- Monthly, Quarterly and Yearly Customer Trends

![Business Overview Dashboard](Images/IKEA%20Overview%20Page.png)

### 2. RFM Analysis Dashboard

Provides detailed customer segmentation and purchasing behavior analysis through:

- Country Performance Summary
- Total Customers and Revenue by Country
- Average Recency Score
- Average Frequency Score
- Average Monetary Score
- Customer Segment Analysis
- Customer Churn Trends

![RFM Analysis Dashboard](Images/IKEA%20RFM.png)

## 💡 Key Business Insights

Based on the completed analysis:

- Analyzed **5,881 customers** across six customer segments.
- Identified Champions as approximately **22% of customers**.
- Champions contributed approximately **68% of total revenue**.
- Observed an overall customer churn percentage of approximately **50.9%**.
- Identified customer purchasing and churn patterns across different time periods.
- Analyzed country-level customer performance and customer value.

## 🚀 Business Recommendations

Based on the analytical findings:

- **Retain Champions:** Introduce loyalty programs and exclusive benefits to retain high-value customers.
- **Engage Loyal Customers:** Encourage repeat purchases through personalized offers.
- **Reactivate At-Risk Customers:** Develop targeted campaigns to bring inactive customers back.
- **Improve New Customer Retention:** Encourage second purchases through onboarding offers.
- **Investigate Customer Churn:** Identify factors contributing to customer inactivity and improve retention strategies.
- **Optimize Customer Engagement:** Use RFM segments to create targeted marketing strategies.

## 📁 Project Structure

```text
Customer-Analytics-and-RFM-Segmentation/
│
├── Dataset/
│   └── (Raw and cleaned datasets - excluded from GitHub)
│
├── Images/
│   ├── IKEA Home Page.png
│   ├── IKEA Logo.png
│   ├── IKEA Overview Page.png
│   └── IKEA RFM.png
│
├── PowerBI/
│   ├── Customer-Analytics-Dashboard.pbix
│   └── Customer-Analytics-Theme.json
│
├── SQL/
│   ├── 01_Data_Import_and_Combination.sql
│   ├── 02_Data_Quality_Checks.sql
│   ├── 03_Data_Cleaning_and_Deduplication.sql
│   └── 04_Final_Data_Validation.sql
│
├── Business-Requirements.docx
├── README.md
└── .gitignore
```

## ▶️ How to Use This Project

1. Clone or download this GitHub repository.
2. Obtain the Online Retail II dataset and place the required source files in the `Dataset` folder.
3. Open SQL Server Management Studio (SSMS).
4. Execute the SQL scripts in the numbered order.
5. Review the data quality and validation results.
6. Open the Power BI dashboard file from the `PowerBI` folder.
7. Refresh the data source connections according to your local dataset location.
8. Explore the Business Overview and RFM Analysis dashboard pages.

**Note:** Update the dataset paths and SQL Server connections according to your local environment before executing the project.

## 👨‍💻 Author

**Brahmendra Sai Rishi Kale**

Aspiring Data Analyst | SQL | Power BI | Excel | Python

📍 Hyderabad, India

🔗 GitHub: [SaiRishikale](https://github.com/SaiRishikale)

---

⭐ If you find this project useful, feel free to explore the repository and its SQL scripts and Power BI dashboards.

**Thank you for visiting!**