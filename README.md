# 📊 Customer360: Know Your Best Customers

**Topic:** Identifying High-Value Customers: Customer Lifetime Value (CLV) Estimation, Retention Patterns and Profitability Segmentation.

**Domain:** Sales and Marketing Analytics using Statistical Modelling and Machine Learning.

**Dataset:** UCI Online Retail II Dataset, containing historical transactional data, customer IDs, purchase dates, quantities and transaction values.

**Objective:** Identify valuable customers, predict future customer spending and detect customers likely to stop purchasing.

**Techniques:** Linear Regression, Multiple Linear Regression, Ridge, LASSO and Random Forest.

| Phase | Focus | Notebook |
|---|---|---|
| 1 | Statistical modelling and validation (complete) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ihCp7MH0VzQOS9467DOAW5JWGtJ7iXlj?usp=sharing) |
| 2 | Regularization, ML models and comparison (in progress) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/Customer360/blob/main/notebooks/Customer360_Phase2.ipynb) |

## What I built
- Turned **1,067,371 raw transaction rows** into a clean **4,249-customer table** with 7 behavioural features (recency, frequency, monetary value, average order value, tenure, product variety, return rate).
- Created the prediction target with a **time-based split**: features from Dec 2009 to Nov 2010, target is each customer's spend in the following 12 months. No future data leaks into the features.
- Built and validated regression models to predict next-year spend. 36% of customers did not return, so churn is built into the target.

## Skills demonstrated

| Skill | Where it shows up |
|---|---|
| **Data cleaning and feature engineering** | Cancellations, missing customer IDs, non-product codes; RFM-style features built with pandas |
| **Avoiding data leakage** | Separate observation and prediction windows; one fixed, stratified 80/20 split with the test set untouched in Phase 1 |
| **Exploratory data analysis** | Skewness diagnosis (target skew 24.05 to -0.30 after `log1p`), correlation analysis, outlier checks |
| **Statistical modelling** | Simple and multiple linear regression with statsmodels |
| **Model diagnostics** | Shapiro-Wilk, Jarque-Bera, Breusch-Pagan, Durbin-Watson, VIF, residual and Q-Q plots |
| **Model validation** | 5- and 10-fold cross-validation, 1,000-resample bootstrap confidence intervals, robust (HC3) standard errors |
| **Communicating results** | Coefficients translated into plain-English % effects |
| **Machine learning** | Ridge, LASSO and Random Forest comparison (Phase 2, in progress) |

## Key results (Phase 1)
- **Multicollinearity found and fixed:** Monetary = Frequency x average order value, giving VIFs up to 231. Dropping Monetary brought every VIF below 3.3 with no loss of fit.
- **Final model:** R² of **0.345** on training data and **0.341** in 10-fold cross-validation, so it is not overfitting. Bootstrap 95% CI for R²: 0.319 to 0.372.
- **Stable estimates:** bootstrap confidence intervals closely match the classical ones for every coefficient.
- **Main drivers:** Frequency, average order value and Recency are all significant. Each extra 30 days of inactivity is associated with about **21% lower** next-year spend.
- **Honest limitations:** residuals are not normal and variance is not constant, partly because of the 36% zero-spend customers (a model on returning customers only reaches R² = 0.539). This is what motivates the Phase 2 models.

## Tech stack
Python, pandas, NumPy, statsmodels, scikit-learn, SciPy, matplotlib, seaborn, Google Colab

## Run it
Click a Colab badge above and run all cells. The data downloads automatically through `kagglehub` (a Kaggle API key may be needed in Colab Secrets).

**Dataset:** Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. [doi.org/10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D) (CC BY 4.0)
