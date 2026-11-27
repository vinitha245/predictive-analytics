# Predictive Analytics Using Historical Data

Forecasting monthly sales from historical data using regression models (Python, scikit-learn).

## Files
- `Predictive_Analytics.ipynb`: full analysis with outputs and charts
- `historical_sales.csv`: sample monthly sales data (Jan 2022 to Oct 2026)

## Approach
1. Clean the data (duplicates, missing values, outliers)
2. Explore trend and seasonality
3. Feature engineering: time index and month indicators
4. Train and compare Seasonal Naive baseline, Linear Regression and Random Forest
5. Evaluate with MAE, RMSE, MAPE and R2 on the last 12 months (time-based split)
6. Forecast the next 6 months with the best model

## Result
Linear Regression (trend + seasonality) was the most accurate: MAPE about 3.9%, R2 about 0.76 on unseen months.

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn
