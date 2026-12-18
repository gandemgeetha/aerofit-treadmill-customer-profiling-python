# AeroFit Treadmill Customer Profiling

## Problem
AeroFit sells three treadmills (KP281 entry level, KP481 mid-level,
KP781 advanced). Who buys each one, and how can new customers be
pointed to the right machine from the first conversation?

## Dataset
180 customers: Product, Age, Gender, Education, MaritalStatus,
Usage (times per week), Fitness (1 to 5), Income, Miles (per week).

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn

## Methods
Data checks (shape, types, missing values, IQR outliers), univariate
and bivariate analysis, correlation heatmap and pair plot, customer
profile per product, two-way contingency tables with marginal and
conditional probabilities

## Key Insights
- KP281 and KP481 buyers look almost the same; KP781 buyers are
  clearly different (average income ~$75k vs ~$46-49k)
- Fitness and income predict the product best: P(KP781 | Fitness = 5)
  is 93.5%, and all customers earning above $80k bought the KP781
- KP781 is a men's product today: 82.5% of buyers are male, and only
  9.2% of women buy it
- Age and marital status add almost nothing

## Recommendations
Ask two questions (fitness 1-5, weekly usage) to guide the
recommendation, target KP781 at fitness-focused higher-income buyers,
open KP781 up to women, and give KP481 a clearer reason to exist.

## Files
- AeroFit_Case_Study.pdf: full report with code, charts and insights

## Author
Geetha 
