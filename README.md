# 🌫️ AQI Forecasting — Kanpur, India

### Understanding Air Quality Patterns & Predicting Future AQI

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Forecasting-orange" />
  <img src="https://img.shields.io/badge/Location-Kanpur%2C%20India-green" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 📌 About the Project

How does air quality change over time, and can historical pollution data help predict future AQI?

This project explores daily air quality data from **Kidwai Nagar, Kanpur**, using exploratory data analysis, time-series techniques, and machine learning.

The goal is to identify pollution patterns, understand the relationship between pollutants and AQI, and compare different forecasting models.

## 📊 Project Highlights

| Metric | Result |
|---|---:|
| Historical observations | 850 days |
| Data period | Sep 2021 – Dec 2023 |
| Monitoring station | Kidwai Nagar, Kanpur |
| Best model | XGBoost |
| Test RMSE | **26.48** |
| Test R² | **0.716** |

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-learn` · `Statsmodels` · `XGBoost`

## 🔍 What I Explored

- **Exploratory Data Analysis:** AQI trends, distribution, monthly patterns and pollutant relationships.
- **Time-Series Analysis:** Rolling statistics and the Augmented Dickey-Fuller test.
- **Feature Engineering:** AQI lags, pollutant lags, rolling averages and calendar features.
- **Forecasting:** Naive, ARIMA, SARIMA, Random Forest and XGBoost.
- **Model Evaluation:** MAE, MSE, RMSE and R².
- **Model Interpretation:** Feature importance and actual-versus-predicted comparisons.

## 📈 Key Visualizations

### 1. Historical AQI Trend
[Daily AQI Trend](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/Rolling_mean_std.png)

### 2. AQI Distribution
[AQI Distribution](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/AQI_Distribution.png)

### 3. Monthly AQI Pattern
[Monthly AQI](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/Average_aqi_by_month.png)

### 4. Pollutant Correlation
[Pollutant Correlation](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/Pollutant_correlation.png)

### 5. Actual vs Predicted AQI
[Actual vs Predicted](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/Actual_vs_predicted.png
)

### 6. Feature Importance
[Feature Importance](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/feature_importance.png)

## 🏆 Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| XGBoost | **19.30** | **26.48** | **0.716** |
| Random Forest | 19.60 | 27.38 | 0.696 |
| Naive | 20.41 | 29.54 | 0.647 |
| ARIMA | 51.31 | 67.75 | -0.859 |
| SARIMA | 51.57 | 68.04 | -0.875 |

**XGBoost performed best** on the held-out test data, achieving the lowest RMSE among the compared models.

## 💡 Key Insights

- PM10 (0.960) and PM2.5 (0.947) showed the strongest positive correlations with AQI.
- AQI showed seasonal variation, with higher monthly averages around November–January.
- Previous-day AQI was the most important Random Forest feature.
- XGBoost performed better than the Naive baseline, although the improvement was relatively modest.
- ARIMA and SARIMA struggled to capture the patterns in the test period.

## 🔮 7-Day Forecast

The selected XGBoost model generated a forecast for **1–7 January 2024**, following the final historical observation.

[AQI Forecast](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/616619f7dccc200d18e127d645ace78a7a5167f3/Plots/Historical_and_forecast.png)

*Note: This is a historical notebook forecast, not a live AQI prediction. Future pollutant lag values were held at their last observed values.*

## 📄 Project Documentation

For a detailed explanation of every chart, including its meaning, how to read it, and what the results indicate:

📘 **[Read the Chart Interpretation Guide](https://github.com/arsalanmohd13482-blip/AQI-Prediction/blob/261f52700503b4d58b08ac4a51e80eda2af43ee8/Plots/AQI_Kanpur_Chart_Interpretation_Guide.pdf)**

## 📁 Repository Structure

```text
AQI-Forecasting-Kanpur/
│
├── 📓 AQI_Forecasting_Kanpur_Kidwai_Nagar.ipynb
├── 📄 README.md
│
├── 📂 plots/
│   ├── daily_aqi_trend.png
│   ├── aqi_distribution.png
│   ├── avg_aqi_by_month.png
│   ├── pollutant_correlation.png
│   ├── actual_vs_predicted.png
│   └── ...
│
└── 📂 docs/
    └── AQI_Kanpur_Chart_Interpretation_Guide.pdf
```

## 🎯 What I Learned

This project strengthened my understanding of time-series analysis, feature engineering, regression-based forecasting, model evaluation, and interpreting machine-learning results.

More importantly, it helped me understand that building a forecasting model is not just about achieving a good score — it is also about understanding the data, evaluating the limitations, and explaining the results.

---

<p align="center">
  **Exploring Data. Understanding Patterns. Building Predictions.** 🌱
</p>
