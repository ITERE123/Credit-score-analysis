# Customer Credit Scores Analysis

Exploratory data analysis of credit card customer data, calculating FICO-style credit scores and examining how income category relates to creditworthiness.

## Background

A FICO score is a widely used credit scoring model developed by the Fair Isaac Corporation, ranging from 300–850, that lenders use to assess whether a person qualifies for credit. Credit scores are based on a customer's credit history — including number of accounts, total debt, and repayment history.

## Objectives

1. Explore the distribution and attributes of customer features through data visualizations
2. Calculate customers' FICO scores
3. Illustrate the relationship between income category and FICO scores

## Data

The dataset ("Credit Card Customers Prediction") contains 10,127 entries across 23 columns, including:
- **Demographics**: age, gender, marital status, income category
- **Relationship data**: card type, months on book, inactive periods
- **Spending behavior**: total revolving balance, credit limit, average open-to-buy, quarter-over-quarter transaction change, average utilization ratio

Source: [Kaggle – Credit Card Customers Prediction](https://www.kaggle.com/datasets/whenamancodes/credit-card-customers-prediction)

## Methodology

- **Exploratory Data Analysis**: distributions of average credit utilization ratio, credit limit, and total revolving balance
- **Correlation analysis**: scatter and bar plots of key numeric relationships (e.g. utilization ratio vs. credit limit)
- **FICO score calculation**: a weighted formula applied to the dataset combining payment history (35%), credit utilization (30%), length of credit history (15%), amounts owed/open-to-buy (10%), and credit mix (10%)
- **Segmentation**: comparing calculated FICO score distributions across income categories

## Key Findings

- The strongest correlation in the dataset was between customer age and length of relationship with the bank (0.79); the weakest was between credit limit and utilization ratio (-0.48), implying that lower credit limits are associated with higher utilization ratios
- Men generally carry higher revolving balances per education level, highest among Post-Graduate and lowest among Graduate customers
- Income category influences FICO scores: customers earning $120K+ were concentrated in the 700–780 score range, while the lowest income bracket (<$40K) showed the widest spread, with high counts at both the low and high ends of the score distribution (likely influenced by class imbalance in the data)

## Tools & Libraries

- Python
- pandas, numpy
- matplotlib, seaborn, plotly

## Disclaimer

This is a personal data analytics practice project. The views expressed are the author's own and do not reflect the official policy of any institution. This analysis is for informational purposes only.

## Author

Owen
