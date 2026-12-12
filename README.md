# Vidhan-GridGPT-Test
Explainable Electricity Demand Forecasting using Time-Series Foundation Models

 1. Project Overview

GridGPT-Forecast is an AI-based electricity demand forecasting project. It uses Machine Learning and Time-Series Foundation Models to predict future electricity consumption.

The main goal is to compare traditional machine learning models with advanced time-series foundation models and understand their forecasting performance.

## 2. Problem Statement

Electricity demand changes over time due to factors such as weather, time of day, weekdays, and seasonal patterns.

Accurate electricity demand forecasting helps power companies plan electricity generation, distribution, and resource management.

This project explores AI-based approaches to improve electricity demand forecasting.

## 3. Objectives

- Analyze historical electricity consumption data.
- Perform data preprocessing and exploratory data analysis.
- Build a baseline forecasting model.
- Implement and compare multiple forecasting models.
- Evaluate model performance using MAE and RMSE.
- Explain important prediction factors using SHAP.

## 4. Models Used

The following models are explored:

1. Random Forest
2. XGBoost
3. Chronos-2
4. TimesFM 2.5

## 5. Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Chronos-2
- TimesFM 2.5

## 6. Dataset

The project uses a public hourly electricity consumption time-series dataset.

The dataset contains historical electricity demand observations with timestamps.

Data preprocessing and feature engineering are performed before model training.

## 7. Feature Engineering

The following features are used:

- Hour
- Day of Week
- Month
- Lag 1
- Lag 24
- Lag 168
- Rolling Mean (24 hours)

These features help models learn daily and weekly electricity consumption patterns.

## 8. Model Evaluation

Model performance is evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Gives more importance to larger prediction errors.

Lower MAE and RMSE values indicate better prediction accuracy.

Final model comparisons will use the same forecasting horizon and test period to ensure fair evaluation.

## 9. Explainability

SHAP (SHapley Additive exPlanations) is used to understand the contribution of different input features to the XGBoost model predictions.

Important features identified in the preliminary analysis include:

- Lag 24
- Lag 168
- Lag 1
- Hour
- Rolling Mean 24

## 10. Project Structure

```text
Vidhan-GridGPT-Test/
│
├── GridGPT_Forecast.ipynb
├── README.md
└── requirements.txt
```

## 11. How to Run

1. Open the notebook in Google Colab.
2. Install the required Python libraries.
3. Download and load the electricity consumption dataset.
4. Run the preprocessing and feature engineering cells.
5. Train the forecasting models.
6. Evaluate model performance.
7. Analyze model explanations using SHAP.

## 12. Expected Outcomes

- Forecast future electricity demand.
- Compare traditional ML models with time-series foundation models.
- Understand important factors affecting electricity consumption.
- Explore explainable AI for energy forecasting.

## 13. Future Improvements

- Include weather-related information.
- Improve forecasting accuracy.
- Explore additional time-series foundation models.
- Evaluate performance across multiple forecasting horizons.
- Develop an interactive electricity demand forecasting dashboard.

## 14. Author

**Vidhan Sharma**

B.Tech – Artificial Intelligence  
SAGE University, Indore

GitHub: https://github.com/vidhansharma2006

---

**Project:** GridGPT-Forecast  
**Domain:** Artificial Intelligence and Machine Learning  
**Project Type:** Electricity Demand Forecasting
