# WealthLens — Portfolio Analytics Dashboard (Power BI)

## Overview
WealthLens is a Power BI dashboard designed for Asset & Wealth Management teams to monitor portfolio performance, assess risk, and support advisor decision-making.

The dashboard translates financial data into actionable insights, helping advisors identify underperforming portfolios, evaluate risk exposure, and prioritize client engagement.

---

## Objective
The goal of this project was to:
- Analyze portfolio performance vs market benchmarks
- Evaluate risk-adjusted returns using Sharpe Ratio
- Identify high-risk clients based on volatility
- Provide clear, decision-driven insights for advisors
- Ensure data reliability through integrity checks

---

## Tools & Technologies
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Excel / CSV dataset

---

## Dataset
The dataset simulates a portfolio environment with the following fields:
- Client_ID
- Portfolio_Value
- Monthly_Return
- Volatility
- Benchmark_Return
- Data_Completeness
- Missing_Value_Rate

---

## Key Metrics (DAX)
- Total AUM → Total assets under management  
- Average Return → Portfolio performance  
- Average Risk (Volatility) → Risk exposure  
- Sharpe Ratio → Risk-adjusted return  
- Benchmark Return → Market comparison  
- Active Clients → Client coverage  

### Additional Logic
- Underperforming Portfolios → Return < Benchmark  
- High-Risk Clients → Volatility > threshold  

---

## DAX Implementation

### Core Measures
```DAX
Total AUM = SUM(Portfolio_Data[Portfolio_Value])

Average Return = AVERAGE(Portfolio_Data[Monthly_Return])

Average Risk = AVERAGE(Portfolio_Data[Volatility])

Benchmark Return = AVERAGE(Portfolio_Data[Benchmark_Return])

Active Clients = DISTINCTCOUNT(Portfolio_Data[Client_ID])

```

---

## Derived Metrics (DAX)

### Sharpe Ratio (Risk-Adjusted Return)
```DAX
Sharpe Ratio =
DIVIDE([Average Return] - 0.02, [Average Risk])

# Analytical Logic

## Underperforming Portfolios

```DAX
Underperforming Portfolios =
COUNTROWS(
    FILTER(
        Portfolio_Data,
        Portfolio_Data[Monthly_Return] < Portfolio_Data[Benchmark_Return]
    )
)
```

## High-Risk Clients

```DAX
High-Risk Clients =
COUNTROWS(
    FILTER(
        Portfolio_Data,
        Portfolio_Data[Volatility] > 0.18
    )
)
```

---

# Why DAX Matters

- Enables aggregation and transformation of financial data
- Supports conditional logic for business rules
- Converts raw metrics into decision-ready insights
- Updates dynamically with filters and visuals

---

# Dashboard Features

<img width="967" height="798" alt="Dashboard JPMC 2" src="https://github.com/user-attachments/assets/46621e18-fd82-4886-ba73-893c73804783" />


## 1. Portfolio Overview (KPI Layer)

- AUM
- Returns
- Risk
- Sharpe Ratio
- Client coverage
- Benchmark comparison

## 2. Risk & Return Analysis

- Compares performance vs risk
- Highlights risk-return tradeoff
- Identifies high-volatility clients

## 3. Benchmark Comparison

- Compares portfolio vs market performance
- Highlights underperformance trends

## 4. Insights & Recommendations

- Converts metrics into actionable advisor insights
- Suggests portfolio rebalancing

## 5. Client Segmentation

- High Net Worth
- Mass Affluent
- At-Risk

## 6. Advisor Action Queue

- Underperforming portfolios
- High-risk clients
- Follow-up priorities

## 7. Data Integrity Layer

- Data completeness
- Missing value rate
- Validation checks

---

# Insights Framework Page
<img width="1121" height="788" alt="Dashboard GUIDE JPMC 3" src="https://github.com/user-attachments/assets/48557c2d-1bfc-414a-80e2-ac3bb96ec5fb" />


A second page explains:

- Why each KPI exists
- How metrics connect to decisions
- How advisors use the dashboard

---

# Key Learnings

- Translating business problems into KPIs
- Using DAX for financial analysis
- Designing dashboards for decision-making
- Balancing analytics and UX

---

# How to Use

1. Open the `.pbix` file in Power BI Desktop
2. Navigate between:
   - WealthLens Dashboard
   - Insights Framework
3. Interact with visuals to explore insights

---

# Future Improvements

- Add slicers for dynamic filtering
- Integrate real-time financial data
- Add time-series trends
- Explore predictive risk modeling

---

# Author
Manasa Ramaka
Built as a portfolio project focused on **Data Analytics, Business Intelligence, and Wealth Management** use cases.
