# Telco Customer Churn Prediction

An end-to-end Data Science project that predicts which telecom customers are likely to leave (churn), so the business can act before they do.

## Problem
Customer churn is costly. Keeping an existing customer is cheaper than acquiring a new one. This project builds a model to flag high-risk customers.

## Dataset
Telco Customer Churn (7,043 customers, 20 features) - contract type, tenure, services, charges and churn label.

## Approach
1. Data cleaning (fixed `TotalCharges` data type, removed ID column)
2. Exploratory Data Analysis (6 charts with insights)
3. One-hot encoding and feature scaling
4. Stratified train/test split (80/20)
5. Trained Logistic Regression and Random Forest (class-weight balanced)
6. Evaluated with Accuracy, F1-score, confusion matrix and feature importance

## Key Findings
- About 26% of customers churned
- Month-to-month contracts, short tenure, fiber optic internet and high monthly charges are the strongest churn signals

## Results
| Model | Accuracy | F1-Score |
|-------|----------|----------|
| Logistic Regression | 0.74 (74%) | 0.61 (61%) |
| Random Forest | Not evaluated separately | Not evaluated separately |

## Business Recommendations
- Offer discounts for longer contracts
- Run onboarding and retention campaigns for new customers
- Review fiber optic pricing and service quality

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab

## How to Run
Open `Telco_Churn_Prediction.ipynb` in Google Colab and run all cells.

## Author
Yoga Chandraa V - B.Tech AI & Data Science
