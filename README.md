\# Customer Analytics and RFM Segmentation



\*\*An End-to-End Customer Analytics Project Using SQL, Excel and Power BI\*\*



\## Project Overview



This project focuses on analyzing online retail transaction data to understand customer purchasing behavior, identify valuable customer segments, and generate actionable business insights.



The project uses SQL Server for data preparation and cleaning, Excel for data handling, and Power BI for interactive data visualization and customer segmentation.



RFM (Recency, Frequency, Monetary) analysis is used to evaluate customer purchasing patterns and classify customers into meaningful segments.



\## Business Problem



Online retailers generate large volumes of transactional data, but understanding customer purchasing behavior is essential for making effective business decisions.



Businesses need to identify:



\- Who are their most valuable customers?

\- Which customers purchase frequently?

\- Which customers have not purchased recently?

\- Which customers are at risk of becoming inactive?

\- How can customer retention and engagement be improved?



This project addresses these questions through data analytics and RFM-based customer segmentation.



\## Project Objectives



\- Combine and prepare transactional data from multiple datasets.

\- Perform data cleaning and data quality validation using SQL.

\- Identify and handle missing values and duplicate records.

\- Analyze customer purchasing behavior.

\- Calculate Recency, Frequency and Monetary metrics.

\- Segment customers based on RFM scores.

\- Develop an interactive Power BI dashboard.

\- Generate business insights and recommendations.



\## Dataset Description



\*\*Dataset:\*\* Online Retail II



The dataset contains historical online retail transactions covering two periods:



\- 2009–2010

\- 2010–2011



The transactional data includes fields such as:



\- Invoice

\- StockCode

\- Description

\- Quantity

\- InvoiceDate

\- Price

\- Customer\_ID

\- Country



The original datasets are included in compressed GZIP format inside the `Dataset` folder.



\## Tools \& Technologies



| Tool | Purpose |

|---|---|

| SQL Server | Data cleaning, transformation and validation |

| Microsoft Excel | Dataset handling |

| Power BI | Dashboard development and visualization |

| DAX | Analytical calculations and RFM metrics |

| Git \& GitHub | Version control and project documentation |



\## Data Cleaning and Preparation



SQL Server was used to prepare the transactional data.



The workflow included:



1\. Creating the analytical database.

2\. Combining both yearly datasets using UNION ALL.

3\. Converting invoice dates and prices into appropriate data types.

4\. Identifying missing customer IDs.

5\. Checking negative and zero quantities.

6\. Identifying missing product descriptions.

7\. Detecting exact duplicate records.

8\. Removing duplicate records.

9\. Creating the final cleaned transaction table.

10\. Validating the final dataset.



\## RFM Analysis Methodology



RFM analysis evaluates customer behavior using three dimensions.



\### Recency (R)

Measures how recently a customer made a purchase.



\### Frequency (F)

Measures how frequently a customer purchases.



\### Monetary (M)

Measures the total monetary value of customer purchases.



These metrics are used to calculate RFM scores and understand customer purchasing behavior.



\## Customer Segmentation



RFM analysis is used to classify customers into meaningful groups, such as:



\- Champions

\- Loyal Customers

\- Potential Loyalists

\- New Customers

\- At Risk Customers

\- Customers Needing Attention

\- Hibernating Customers



The segmentation helps businesses understand customer value and prioritize retention strategies.



\## Power BI Dashboard



An interactive dashboard was developed to visualize customer analytics and RFM segmentation.



\### Dashboard Screenshots



\*\*Dashboard Overview\*\*



!\[Dashboard Overview](Images/IKEA%20Overview%20Page.png)



\*\*RFM Segmentation\*\*



!\[RFM Analysis](Images/IKEA%20RFM.png)



\*\*Dashboard Home Page\*\*



!\[Dashboard Home](Images/IKEA%20Home%20Page.png)



\## Key Business Insights



The dashboard supports analysis of:



\- Customer purchasing behavior.

\- Customer value distribution.

\- Recency, Frequency and Monetary patterns.

\- Customer segment distribution.

\- High-value and potentially inactive customers.



\*Specific numerical findings and business insights will be documented after validating the dashboard results.\*



\## Business Recommendations



Based on the RFM segmentation framework:



\- Reward Champions with loyalty benefits and exclusive offers.

\- Encourage Loyal Customers through personalized engagement.

\- Convert Potential Loyalists into repeat customers.

\- Re-engage At Risk Customers through targeted campaigns.

\- Use win-back campaigns for Hibernating Customers.

\- Monitor customer retention and purchasing trends regularly.



\## Project Folder Structure



```text

Customer-Analytics-and-RFM-Segmentation/

│

├── Dataset/

│   ├── RetailCleaned.csv.gz

│   ├── online\_retail\_II page 1.csv.gz

│   └── online\_retail\_II page 2.csv.gz

│

├── SQL/

│   ├── 01\_Data\_Import\_and\_Combination.sql

│   ├── 02\_Data\_Quality\_Checks.sql

│   ├── 03\_Data\_Cleaning\_and\_Deduplication.sql

│   └── 04\_Final\_Data\_Validation.sql

│

├── PowerBI/

│   ├── Customer-Analytics-Dashboard.pbix

│   └── Customer-Analytics-Theme.json

│

├── Images/

│   ├── IKEA Home Page.png

│   ├── IKEA Logo.png

│   ├── IKEA Overview Page.png

│   └── IKEA RFM.png

│

├── Business-Requirements.docx

├── .gitignore

└── README.md

```



\## How to Use This Project



1\. Clone or download this repository.

2\. Extract the compressed datasets using 7-Zip or another GZIP-compatible utility.

3\. Import the original transaction data into SQL Server.

4\. Execute the SQL scripts in the documented order.

5\. Open the Power BI dashboard using Microsoft Power BI Desktop.

6\. Explore customer analytics and RFM segmentation.



\## Author



\*\*Sai Rishikale\*\*



GitHub: \[SaiRishikale](https://github.com/SaiRishikale)



\---



\*This project was developed as an end-to-end Data Analytics portfolio project to demonstrate SQL-based data preparation, customer analytics, RFM segmentation and Power BI dashboard development.\*

