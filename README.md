# Banking Customer Risk & Deposit Analysis

## 📌 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on banking data to identify high-risk vs. low-risk customer segments.
The goal is to assist financial institutions in minimizing loan defaults and optimizing deposit growth through data-driven insights.

## 🎯 Key Objectives
* **Risk Mitigation:** Distinguish customer patterns that lead to loan defaults.
* **Behavioral Analysis:** Explore the relationship between income, account balances, and credit usage.
* **Strategic Growth:** Provide recommendations for loan approvals and cross-selling financial products.

## 📊 Dashboards & Visualizations
Below are the key visual insights derived from the analysis:

### 1. Home Dashboard
Provides a high-level overview of customer demographics and overall financial health.
![Home Dashboard](Dashboard_Screenshots/Home_Dashboard.png)

### 2. Loan Analysis
Detailed breakdown of credit risk, loan distribution, and repayment capabilities.
![Home Dashboard](Dashboard_Screenshots/Loan_Analysis.png)

### 3. Deposit Analysis
Insights into saving patterns and product holding behavior across different segments.
![Home Dashboard](Dashboard_Screenshots/Deposit_Analysis.png)

## 🛠️ Tech Stack
* **Language:** Python (Pandas, NumPy)
* **Visualization:** Matplotlib, Seaborn, and Dashboarding tools.
* **Environment:** Jupyter Notebook (`.ipynb`)

## 🔍 Key Insights from EDA
* **Correlation:** No significant multicollinearity (all correlations < 0.9), ensuring robust modeling conditions.
* **Product Synergy:** A positive correlation (0.46) between Checking and Savings accounts suggests high cross-selling potential.
* **Risk Drivers:** Customer financial behavior is additive; identifying low-risk segments involves looking at the cumulative balance across multiple account types.

Author - Rakesh Bera
