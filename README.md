# Employee-Performance-Prediction
## Introduction
This project focuses on predicting employee performance using machine learning, based on previous year HR data and visual analysis.

## Problem Statement
The objective is to identify employees who are likely to perform well and be promoted, helping organizations make better and faster HR decisions.
•	First, I applied different data scaling techniques such as **StandardScaler, MinMaxScaler, MaxAbsScaler, and RobustScaler.**
•	Next, I built baseline machine learning models for binary classification using boosting algorithms like XGBoost, CatBoost, and LightGBM to improve prediction accuracy
•	Finally, I compared model performance to select the best combination. 

And the best results were achieved using:
•	**Scaler**: RobustScaler 
•	**Model**: CatBoost 
•	**Accuracy**: 81.15% 

This combination performed well because:
•	RobustScaler handles outliers effectively, which is common in HR datasets. 
•	CatBoost is powerful for categorical data and reduces the need for heavy preprocessing. 

## Conclusion
In conclusion, using RobustScaler with CatBoost provides a reliable approach for predicting employee performance, works well with real-world HR needs.

