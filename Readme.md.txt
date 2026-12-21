# Banking Loan Portfolio & Risk Analysis

## Project Overview
An interactive Power BI dashboard developed to analyse a banking loan portfolio, monitor outstanding balances, identify overdue accounts and assess high-risk loans.

The project uses a synthetic dataset containing 1,500 loan records to demonstrate practical banking analytics and risk-monitoring capabilities.

## Business Objectives
- Analyse total loan disbursement and outstanding balances.
- Monitor loan distribution across different categories.
- Identify overdue loans and regional repayment patterns.
- Identify high-risk loans using credit score and days-past-due criteria.
- Compare portfolio performance across regions and employment types.

## Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning and Validation
- Data Modelling
- Data Visualization
- Banking and Credit Risk Analysis

## Dataset
The dataset contains 1,500 loan records and 19 columns, including:
- Loan and customer identifiers
- Application and disbursement dates
- Loan type and region
- Employment type and age
- Annual income and credit score
- Loan amount, interest rate and EMI
- Outstanding amount and days past due
- Loan status and collateral flag

**Note:** The dataset is synthetic and intended for educational and portfolio demonstration purposes.

## Data Cleaning & Validation
Data preparation was performed in Power Query.

Key activities:
- Checked duplicate Loan IDs and Customer IDs.
- Reviewed missing values and data quality.
- Replaced 18 blank Employment Type values with `Unknown`.
- Retained 84 null Last Payment Date values where applicable.
- Checked column data types.
- Validated numeric ranges, negative values and errors.
- Confirmed 1,500 records after cleaning.

## DAX Measures
The dashboard includes measures for:
- Total Loan Disbursed
- Total Outstanding Balance
- Total Loans
- Overdue Loans
- Overdue Loan %
- Average Loan Amount
- Average Outstanding Balance
- High-Risk Loans
- High-Risk Loan %
- Active Loans
- Closed Loans
- Defaulted Loans
- Outstanding Ratio %
- Overdue Outstanding Amount
- Average Credit Score

### High-Risk Loan Definition
For this project, a loan is classified as high-risk if either condition is met:
- Days Past Due greater than 60
- Credit Score below 600

This is a project-specific analytical definition, not a universal banking standard.

## Dashboard Features
- Six KPI cards for portfolio monitoring.
- Loan disbursement analysis by loan type.
- Outstanding balance analysis by region.
- Loan status distribution.
- Overdue loan analysis by region.
- High-risk loan analysis by loan type.
- Interactive slicers for Region, Loan Type, Loan Status and Employment Type.

## Key Business Insights

1. Home loans have the highest total loan disbursement.
2. North region has the highest outstanding loan balance.
3. South region has the highest number of overdue loans.
4. Personal loans have the highest number of high-risk cases.
5. Active loans account for approximately 91.93% of the portfolio.

## Key KPI Results

| Metric | Result |
|---|---:|
| Total Loans | 1,500 |
| Total Loan Disbursed | Approximately ₹2 billion |
| Total Outstanding Balance | ₹824.63 million |
| Overdue Loans | 146 |
| Overdue Loan % | 9.73% |
| High-Risk Loans | 127 |
| High-Risk Loan % | 8.47% |
| Active Loans | 1,379 |
| Closed Loans | 94 |
| Defaulted Loans | 27 |

## Business Recommendations
- Monitor home-loan exposure due to its high disbursement.
- Strengthen outstanding-balance monitoring in the North region.
- Improve repayment follow-ups in the South region.
- Review borrower credit profiles and repayment capacity for personal loans.
- Monitor overdue and high-risk accounts regularly.

## Project Structure

```text
Banking_Loan_Risk_Analysis/
│
├── Dataset/
│   └── banking_loan_portfolio_risk_dataset.csv
│
├── PowerBI/
│   └── Banking_Loan_Risk_Analysis.pbix
│
├── Documentation/
│   └── Business_Insights/
│       └── Business_Insights.docx
│
├── Screenshots/
│
└── README.md
```

## Conclusion
This project demonstrates practical skills in data cleaning, validation, DAX calculations, Power BI dashboard development and banking portfolio risk analysis. It provides an interactive approach to understanding loan exposure and identifying areas requiring closer monitoring.