# Bank Customer EDA

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a banking customer dataset to uncover patterns, customer characteristics, income distribution, account relationships, and financial behavior.

The analysis uses Python data science libraries such as Pandas, NumPy, Matplotlib, and Seaborn to generate insights from customer banking data.

---

## Objectives

* Understand the structure and quality of the banking dataset.
* Analyze customer demographics and financial attributes.
* Categorize customers based on estimated income.
* Explore distributions of categorical and numerical variables.
* Identify relationships between financial products and account balances.
* Generate actionable business insights through visualizations.

---

## Dataset Features

The dataset contains information related to:

### Customer Information

* BRId
* GenderId
* IAId
* Nationality
* Occupation

### Banking Information

* Amount of Credit Cards
* Bank Loans
* Bank Deposits
* Checking Accounts
* Saving Accounts
* Foreign Currency Account
* Business Lending

### Financial Information

* Estimated Income
* Superannuation Savings
* Credit Card Balance

### Customer Segmentation

* Fee Structure
* Loyalty Classification
* Properties Owned
* Risk Weighting

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Analysis Performed

### 1. Data Understanding

* Dataset loading
* Shape inspection
* Data types analysis
* Summary statistics

### 2. Feature Engineering

Created an **Income Band** feature:

| Income Range      | Category |
| ----------------- | -------- |
| < 100,000         | Low      |
| 100,000 - 300,000 | Med      |
| > 300,000         | High     |

### 3. Univariate Analysis

* Income Band distribution
* Nationality distribution
* Occupation distribution
* Credit card ownership analysis
* Risk weighting analysis

### 4. Bivariate Analysis

* Category comparisons using count plots
* Relationship analysis across customer segments

### 5. Numerical Analysis

Distribution analysis of:

* Estimated Income
* Superannuation Savings
* Credit Card Balance
* Bank Loans
* Bank Deposits
* Checking Accounts
* Saving Accounts
* Foreign Currency Account
* Business Lending

### 6. Correlation Analysis

A correlation heatmap was generated to identify relationships among numerical banking variables.

---

## Key Insights

### Insight 1

Customers with high bank deposits tend to maintain higher balances in:

* Checking Accounts
* Saving Accounts
* Foreign Currency Accounts

### Insight 2

Income segmentation helps identify customer groups with different banking behaviors and financial profiles.

### Insight 3

Strong correlations among deposit-related accounts indicate opportunities for cross-selling banking products.

---

## Sample Visualizations

### Income Band Distribution

* Distribution of customers across income categories.

### Customer Category Analysis

* Comparison of occupations, nationalities, and loyalty classifications.

### Correlation Heatmap

* Visual representation of relationships among financial variables.

---

## How to Run

### Clone Repository

```bash
git clone [(https://github.com/ashish6644/bank-customer-segmentation)]
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
BankEDA.ipynb
```

---

## Future Improvements

* Customer segmentation using clustering techniques.
* Predictive modeling for customer risk assessment.
* Interactive dashboards using Power BI or Tableau.
* Customer churn prediction.
* Loan approval analysis.

---

## Author

Ashish Jaiswal

Aspiring Data Analyst | SQL | Python | Data Visualization | Machine Learning

---

## License

This project is open-source and available under the MIT License.
