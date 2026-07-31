# ⚡ Time Series Forecasting for Energy Consumption

Forecasted gas, electricity, and water consumption using time series analysis, comparing six forecasting approaches to identify the best-performing model for each variable.

---

## 🛠️ Tech Stack

- **Python**
- **statsmodels** — ARIMA, SARIMA, Holt-Winters, VAR, seasonal decomposition
- **pmdarima** — Auto-ARIMA
- **Pandas** — data preprocessing
- **Matplotlib** & **Seaborn** — data visualization

---

## 🔍 Process

**1. Exploratory Analysis**
- ACF/PACF analysis to determine candidate ARIMA orders
- ADF (Augmented Dickey-Fuller) testing for stationarity
- Correlation analysis confirming independence between variables
- Seasonal decomposition (trend, seasonal, residual) for each series

**2. Train-Test Split**
- Held out the last 60 months as test data for each series

**3. Models Built & Compared**
- Simple Moving Average (SMA)
- Holt-Winters Exponential Smoothing
- ARIMA (orders selected via ACF/PACF)
- Auto-ARIMA (stepwise search over p, d, q)
- SARIMA (12-month seasonal order)
- VAR (Vector Autoregression, capturing interdependencies across all three variables)

**4. Evaluation**
- Compared all models using RMSE, MAE, MAPE, R², AIC, and BIC
- Further hyperparameter-tuned the best model per variable

---

## 📊 Key Findings

| Variable | Best Model | Notes |
|---|---|---|
| Gas | SMA (3-month window) | Stable consumption (~31.6 tons); SMA stabilizes quickly |
| Electricity | SARIMA(0,1,2)×(1,0,1,12) | Strong seasonal cycles; forecast tracks historical pattern closely |
| Water | SARIMA(1,1,1)×(1,0,1,6) | More volatile; seasonal model captures variation better |

Generated 60-month forecasts with 95% confidence intervals for each variable using its best-performing model, retrained on the full dataset.

---

## 📁 Contents

- `energy_consumption_forecasting.ipynb` — full forecasting workflow (EDA, stationarity testing, model comparison, hyperparameter tuning, forecasting)

---

## 👤 Author

**Shriha**
