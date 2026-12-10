# 📊 Mutual Fund Analytics: Risk, Returns, Cost Efficiency & Investor Decision Support

An end-to-end data analytics and business intelligence project analyzing **814 Indian mutual fund schemes** across Equity, Debt, Hybrid, Solution Oriented, and Other categories.

Developed as an independent capstone assessment for **Niveshbay**, this project uses Python, PostgreSQL, and Power BI to transform raw mutual fund data into actionable insights and an interactive retail investor fund screener.

---

## 🎯 1. Business Problem

Retail investors often evaluate mutual funds using isolated performance indicators, such as recent returns or star ratings. However, these metrics alone do not provide a complete picture of a fund's performance.

Investment decisions also require consideration of:

- Risk and return trade-offs.
- Volatility and downside-risk measures.
- Expense ratios and cost efficiency.
- Fund size and historical performance.
- Consistency across investment horizons.
- Minimum SIP requirements and affordability.

**Project Objective:**  
To evaluate mutual funds across risk, returns, cost efficiency, and accessibility, helping investors compare schemes using multiple performance indicators rather than relying on a single metric.

### Key Analytical Objectives

1. **Risk-Return Analysis:** Evaluate volatility, Beta, Sharpe Ratio, Sortino Ratio, and risk classifications across fund categories.
2. **Cost Efficiency:** Investigate whether higher expense ratios translate into better benchmark-relative Alpha.
3. **Rating & Performance Analysis:** Compare 3-Star and 5-Star schemes and examine return distributions across investment horizons.
4. **AMC Performance:** Identify AMCs with relatively strong risk-adjusted performance, considering only those managing at least 10 schemes.
5. **Retail Accessibility:** Identify risk-adjusted performing Equity and Hybrid schemes with minimum SIP requirements of ₹100–₹500.

---

## 🛠️ 2. Technology Stack

| Tool | Purpose |
|---|---|
| Python | Data cleaning, preprocessing, feature engineering, and EDA |
| Pandas & NumPy | Data manipulation and numerical analysis |
| Matplotlib & Seaborn | Exploratory data visualizations |
| PostgreSQL | Structured data storage and business analysis |
| SQL | CTEs, window functions, aggregations, and percentile analysis |
| Power BI | Interactive dashboards and investor-focused fund screening |

### Project Workflow

```text
Raw Mutual Fund Dataset
       │
       ▼
Python – Data Preparation & EDA
       │
       ├── Missing-value treatment
       ├── Data type standardization
       ├── Duplicate and consistency checks
       ├── Feature engineering
       └── Exploratory visualizations
       │
       ▼
PostgreSQL – Analytical Queries
       │
       ├── Business question analysis
       ├── Category-wise benchmarking
       ├── Risk-return comparisons
       ├── AMC performance ranking
       └── Cost and SIP accessibility analysis
       │
       ▼
Power BI – Interactive Dashboard
       │
       ├── Market Overview
       └── Retail Investor Fund Screener
       │
       ▼
Actionable Findings & Recommendations
```

---

## 📂 3. Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Indian Mutual Fund Schemes |
| Total Records | 814 |
| Original Features | 20 |
| Fund Categories | 5 |
| Data Type | Structured financial data |

### Key Dataset Attributes

- **Fund Information:** Scheme Name, AMC Name, Fund Manager, Category, Sub-category.
- **Investment Requirements:** Minimum SIP, Minimum Lumpsum.
- **Cost & Scale:** Expense Ratio, Fund Size (AUM), Fund Age.
- **Risk Metrics:** Standard Deviation, Beta, Sharpe Ratio, Sortino Ratio.
- **Performance Metrics:** Alpha, 1-Year Returns, 3-Year Returns, 5-Year Returns.
- **Classification:** Risk Level and Star Rating.

### Data Preparation

The raw dataset was processed using Python before analytical queries were performed.

Key preparation activities included:

- Standardizing missing values and data types.
- Investigating zero and null values.
- Checking repeated scheme names and potential duplicates.
