# Sales Forecasting with XGBoost - Corporación Favorita

This project aims to forecast product sales using historical data from Corporación Favorita, a large retail chain. It includes robust feature engineering, lag-based modeling, and predictive modeling with XGBoost.


Dataset

The dataset comes from a Kaggle competition: [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)

Files used:
- `train.csv`: historical unit sales per store and product family
- `test.csv`: dates and products for which sales are to be predicted
- `stores.csv`: metadata about stores (city, state, type)
- `oil.csv`: daily oil prices (economic indicator)
- `holidays_events.csv`: national, regional, and local holidays



 Project Goals

- Predict future product sales per store and product family
- Incorporate temporal, location-based, and holiday-based signals
- Use lag and rolling window statistics to capture sales trends
- Optimize performance using XGBoost



Feature Engineering

Features created:
- **Lag features**: `lag_1`, `lag_7`, and `rolling_mean_7` for previous sales
- **Datetime features**: `dayofweek`, `month`, `dayofmonth`, `weekofyear`, `quarter`, etc.
- **Holiday encoding**: Merged national, regional, and local holidays with priority logic
- **Categorical encoding**: One-hot encoding of `store type`, `city`, `state`, and `holiday_final`
- **Economic indicators**: Daily oil price included



Model used: `XGBoostRegressor`

- Log-transformed the target (`sales`) to reduce skew
- Split the data using a time-based cutoff (`2017-07-01`) for validation
- Evaluated performance using **Mean Squared Error (MSE)** on both log scale and original scale



Validation scores are one day ahead: the lag features use the previous day's actual sales. `train.csv` is not included in this repo; download it from Kaggle.
