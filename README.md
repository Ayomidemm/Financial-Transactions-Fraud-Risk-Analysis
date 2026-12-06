# Financial Transactions & Fraud Risk Analysis

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/Domain-Financial_Analytics-172554)
![Status](https://img.shields.io/badge/Status-Analysis_Completed-success)

## Project Overview

Financial institutions process thousands of transactions daily across different payment channels, customer accounts, and merchant categories. Understanding these transactions is essential for monitoring financial performance, evaluating operational efficiency, and identifying potential fraudulent activities.

The **Financial Transactions & Fraud Risk Analysis** project examines 50,069 financial transaction records to uncover patterns in transaction behaviour, assess financial performance, evaluate transaction processing outcomes, and investigate potential fraud indicators.

The project combines Microsoft Excel for data preparation, exploratory analysis, and summary reporting with Microsoft Power BI for analytical modelling, KPI development, and interactive dashboard visualisation.

The analysis is presented through two dashboard pages: Financial Overview and Fraud & Risk Analysis, providing different perspectives on the financial transaction system.

## Business Problem

Financial transaction records contain valuable information, but without structured analysis, it can be difficult for stakeholders to understand transaction performance, identify operational weaknesses, and monitor suspicious activities.

This project addresses the following business concerns:

- Limited visibility into overall transaction performance and financial activity.
- Difficulty identifying the most active transaction types and payment channels.
- Insufficient understanding of transaction success and failure patterns.
- Challenges in monitoring transaction fees and tax contributions.
- Difficulty identifying the distribution and monetary value of fraud-flagged transactions.
- Limited visibility into the relationship between transaction amounts and associated risk scores.

The objective is to transform raw transaction records into meaningful business intelligence that can support financial monitoring, operational evaluation, and risk investigation.

## Project Objectives

The analysis focuses on the following objectives:

1. Evaluate overall financial transaction performance using transaction volume, transaction value, fees, taxes, and average transaction amount.
2. Examine transaction activity across different transaction types, payment channels, and merchant categories.
3. Evaluate transaction processing efficiency by analysing successful, failed, and pending transactions.
4. Identify the distribution and monetary value of transactions flagged as fraudulent.
5. Examine transaction risk scores and their relationship with transaction amounts.
6. Develop interactive dashboards that communicate financial and operational insights.
7. Provide evidence-based observations and recommendations to support business decision-making.

## Dataset Overview

The dataset contains **50,069 financial transaction records** covering the years 2023–2026.

Each record provides information about the transaction, associated customer account, transaction date, payment channel, merchant category, monetary amounts, processing status, fraud indicator, and risk score.

### Dataset Attributes

| Column | Description |
|---|---|
| transaction_id | Unique identifier for each transaction. |
| account_id | Identifier of the account associated with the transaction. |
| customer_id | Identifier of the customer involved. |
| transaction_date | Date of the transaction. |
| reference_no | Transaction reference number. |
| transaction_type | Type of financial transaction. |
| channel | Payment channel used to initiate the transaction. |
| merchant_category | Category associated with the transaction. |
| amount | Monetary amount recorded for the transaction. |
| fee_amount | Transaction fee charged. |
| tax_amount | Tax associated with the transaction. |
| currency | Currency denomination of the transaction. |
| transaction_status | Transaction processing outcome: Success, Failed, or Pending. |
| is_fraud | Indicator showing whether a transaction has been flagged as fraudulent. |
| risk_score | Numerical score representing the assessed transaction risk. |

**Currency:** INR (Indian Rupee), as displayed in the dashboard.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, preparation, exploratory analysis, PivotTables, and summary reporting. |
| Microsoft Power BI | Data modelling, KPI development, interactive dashboards, and visualisation. |
| DAX | Creation of calculated measures and financial performance indicators. |
| GitHub | Project documentation, version control, and portfolio presentation. |

## Analytical Methodology

The project followed a structured data analytics workflow.

### 1. Data Understanding

- Examined the dataset structure and available attributes.
- Identified relevant financial and operational variables.
- Established the business questions guiding the analysis.

### 2. Data Cleaning and Preparation

- Reviewed transaction records for data quality issues.
- Prepared transaction dates and numerical fields for analysis.
- Examined transaction amounts, fees, and tax values.
- Standardised categorical fields.
- Reviewed transaction statuses and fraud indicators.
- Prepared the cleaned dataset for further analysis.

### 3. Exploratory Data Analysis (Excel)

Microsoft Excel was used to perform exploratory analysis and generate summary reports using PivotTables.

The analysis included:

- Total transaction amount by year and month.
- Total tax by year and month.
- Transaction amount by payment channel.
- Transaction amount by merchant category.
- Transaction status distribution.
- Transaction amount and count by transaction type.
- Top 10 customers by transaction amount and tax.
- Transaction fees by payment channel, merchant category, and transaction type.

### 4. Data Modelling and Visualisation (Power BI)

The prepared dataset was imported into Power BI for analytical modelling and dashboard development.

Calculated measures were developed to evaluate:

- Total transaction amount.
- Total transactions.
- Total customers and accounts.
- Average transaction amount.
- Total transaction fees and taxes.
- Successful and failed transactions.
- Fraud count and fraud rate.
- Fraudulent transaction amount.
- Average risk score.

Interactive year and channel slicers were incorporated to allow users to explore the results across different reporting periods and transaction channels.

## Dashboard Development

The Power BI report consists of two analytical pages.

### Page 1: Financial Overview

**Objective:** Evaluate the overall financial performance and transaction behaviour of the financial system.

**Key Performance Indicators:**

| KPI | Result |
|---|---:|
| Total Transactions | 50,069 |
| Total Amount | INR 456.14M |
| Total Customers | ~4K |
| Total Accounts | ~8K |
| Total Tax Amount | INR 130.95K |
| Total Fees | INR 727.09K |
| Average Transaction Amount | INR 9.11K |

**Visualisations:**

- Monthly Trends: Examines changes in transaction amounts across months.
- Transaction Status Distribution: Compares successful, failed, and pending transactions.
- Top 10 Customers: Identifies customers with the highest transaction amounts.
- Total Amount by Category: Compares transaction amounts across merchant categories.
- Total Amount by Channel: Examines the distribution of financial activity across payment channels.

![Financial Overview Dashboard](images/financial-overview.png)

### Page 2: Fraud & Risk Analysis

**Objective:** Examine fraud indicators, understand potential financial exposure, and investigate transaction risk patterns.

**Key Performance Indicators:**

| KPI | Result |
|---|---:|
| Total Transaction Amount | INR 456.14M |
| Fraud Amount | INR 5.98M |
| Fraud Count | 630 |
| Fraud Rate | 1.26% |
| Average Risk Score | 36.08 |
| Failed Transactions | 5,103 |

**Visualisations:**

- Monthly Fraud Trends: Examines the distribution of flagged transaction amounts across months.
- Fraud Count by Status: Analyses the status distribution of transactions flagged as fraudulent.
- Transaction Amount vs Risk Score: Explores the relationship between financial transaction amounts and risk scores.
- Fraud Amount by Merchant Category: Compares flagged transaction values across merchant categories.
- Fraud Amount by Channel: Examines the monetary value of flagged transactions across payment channels.

![Fraud and Risk Analysis Dashboard](images/fraud-risk-analysis.png)

## Key Findings and Analytical Insights

The following findings were identified from the Excel summary reports and Power BI dashboards.

### 1. Transaction Performance

- The dataset contains 50,069 financial transactions with a combined recorded transaction amount of approximately INR 456.14 million.
- The average transaction amount is approximately INR 9,110.
- Total recorded transaction fees amount to INR 727.09K, while total tax amounts to INR 130.95K.
- The analysis covers 4,000+ customers and approximately 8,000 accounts.

### 2. Transaction Processing Performance

The transaction status analysis revealed the following distribution:

| Transaction Status | Count | Percentage |
|---|---:|---:|
| Success | 42,930 | 85.74% |
| Failed | 5,103 | 10.19% |
| Pending | 2,036 | 4.07% |
| **Total** | **50,069** | **100%** |

Successful transactions account for the majority of recorded transactions. However, the 5,103 failed transactions and 2,036 pending transactions represent operational areas that may require further investigation.

### 3. Transaction Type Analysis

Loan EMI transactions recorded the highest total transaction amount, followed by Transfers and Deposits.

| Transaction Type | Transaction Amount | Transaction Count |
|---|---:|---:|
| Loan EMI | INR 131.15M | 9,140 |
| Transfer | INR 120.85M | 8,479 |
| Deposit | INR 68.82M | 4,970 |
| Investment | INR 49.19M | 3,568 |
| Card Payment | INR 26.87M | 5,329 |

These five transaction types account for a substantial proportion of the recorded transaction value.

### 4. Payment Channel Analysis

UPI recorded the highest transaction amount at approximately INR 66.09 million, followed by Branch transactions at INR 65.66 million and ATM transactions at approximately INR 65.33 million.

Net Banking recorded the lowest total among the seven channels, at approximately INR 64.37 million.

The relatively close transaction values across channels suggest that financial activity is distributed across multiple payment channels rather than being concentrated in a single channel.

### 5. Merchant Category Analysis

Rent recorded the highest transaction amount at approximately INR 34.66 million, followed by Salary at INR 34.37 million and Groceries at INR 33.89 million.

Travel recorded the lowest transaction amount among the listed merchant categories, at approximately INR 30.17 million.

### 6. Fraud and Risk Analysis

The fraud analysis identified:

- 630 transactions flagged as potentially fraudulent.
- An overall fraud flag rate of 1.26%.
- Approximately INR 5.98 million in transaction value associated with flagged records.
- An average risk score of 36.08.

The distribution of flagged transactions by processing status was:

| Transaction Status | Flagged Transactions |
|---|---:|
| Success | 548 |
| Failed | 62 |
| Pending | 20 |
| **Total** | **630** |

An important observation is that 548 flagged transactions were recorded with a successful processing status. This highlights the importance of investigating fraud indicators independently of transaction processing outcomes.

**Important:** The dataset's fraud indicator identifies flagged transactions. It does not independently establish confirmed fraud, actual financial loss, or fraudulent intent. The INR 5.98 million represents the recorded amount associated with flagged transactions, not a verified loss.

## Business Recommendations

Based on the observed results, the following recommendations are proposed:

**1. Improve Failed Transaction Monitoring**

Investigate the 5,103 failed transactions to identify recurring processing issues, payment channel weaknesses, and transaction types with elevated failure rates.

**2. Introduce Further Fraud Investigation**

Prioritise the review of the 630 flagged transactions, particularly those recorded as successful, to establish whether they represent genuine fraudulent activities.

**3. Strengthen Risk-Based Monitoring**

Use risk scores alongside transaction values, payment channels, customer history, and other relevant indicators to prioritise suspicious activities for review.

**4. Monitor Payment Channel Performance**

Continue evaluating transaction volumes, values, and failure rates across the seven payment channels to identify potential areas for operational improvement.

**5. Improve Financial Reporting**

Monitor transaction fees, tax contributions, and transaction trends regularly to support financial planning and performance evaluation.

**6. Investigate Merchant Category Patterns**

Review transaction activity across merchant categories to understand spending patterns and identify unusual concentrations of financial activity.

## Project Limitations and Considerations

- The analysis identifies patterns in the available transaction records and does not independently confirm fraudulent activities.
- Risk scores should be interpreted alongside additional transaction information rather than used as standalone fraud classifications.
- Negative transaction amounts require appropriate interpretation, as they may represent reversals, refunds, adjustments, or other transaction types.
- The monetary value associated with flagged transactions should not be interpreted as confirmed financial losses.
- Year-to-year comparisons should account for differences in reporting-period coverage, particularly for 2026.
- Currency consistency should be validated before combining monetary amounts.

## Repository Structure

```text
Financial-Transactions-Fraud-Analysis/
│
├── Data/
│   ├── Raw/
│   └── Cleaned/
│
├── Excel/
│   └── Finance_Transactions_Analysis.xlsx
│
├── PowerBI/
│   └── Finance_Transactions_Dashboard.pbix
│
├── images/
│   ├── financial-overview.png
│   └── fraud-risk-analysis.png
│
└── README.md
```

## Project Outcomes

This project demonstrates the application of data analytics techniques to financial transaction data, from initial data preparation and exploratory analysis to KPI development and interactive dashboard reporting.

It provides an analytical view of financial performance, transaction behaviour, payment channel activity, and potential fraud exposure.

The project also demonstrates how Excel and Power BI can be used together to transform raw transactional records into structured information that supports business intelligence and informed decision-making.

## Author

**[Your Name]**

Aspiring Data Analyst | Financial Analytics | Business Intelligence | Data Visualisation

**Tools:** Microsoft Excel | Power BI | DAX

[LinkedIn Profile](YOUR-LINKEDIN-LINK) | [GitHub Profile](YOUR-GITHUB-LINK)
