# Supply Chain Demand Forecasting and Inventory Optimization


Project Overview

This project focuses on improving retail supply chain efficiency through demand forecasting, statistical product segmentation, and inventory optimization. Using the M5 Forecasting dataset, the project analyzes historical sales data from the CA_1 store in California to forecast product demand and develop cost-effective inventory replenishment strategies.

The objective is to minimize inventory operating costs and stockouts while maintaining a high product availability (service level).


Objectives


Analyze historical retail sales patterns and identify demand trends.

Segment products using ABC-XYZ analysis.

Develop and compare statistical and machine learning forecasting models.

Calculate Economic Order Quantity (EOQ), Safety Stock, and Reorder Point (ROP).

Optimize inventory replenishment policies to reduce costs while maintaining service levels.


Dataset

Source: M5 Forecasting - Accuracy (Kaggle)

The project uses the M5 retail sales dataset, focusing on:


Dataset


Description

sales_train_validation.csv - Historical daily product sales

calendar.csv - Dates, weekdays, events and holidays

sell_prices.csv - Product selling prices across stores and weeks


Tools & Technologies


Programming: Python

Libraries: Pandas, NumPy, Matplotlib, Scikit-learn

Statistical Analysis: ADF Test, ACF, PACF, Time Series Decomposition

Forecasting: Exponential Smoothing, SARIMA, XGBoost

Inventory Management: EOQ, Safety Stock, Reorder Point

Environment: Google Colab 



Project Workflow

1. Data Preprocessing

   Loaded and integrated sales, calendar, and price datasets.

   Transformed sales data from wide format to long format.

   Converted date variables and handled missing values.

   Selected the top 10 products based on historical sales.


3. Exploratory Data Analysis (EDA)

   Analyzed daily and weekly sales trends.

   Examined demand variability and seasonality.

   Applied ADF testing to assess stationarity.

   Used ACF and PACF to examine autocorrelation patterns.

   Performed time-series decomposition.

   Applied ABC-XYZ analysis for product classification.



5. Demand Forecasting

   Developed and compared four forecasting approaches:

   Model

   Description

   Baseline - Historical weekly demand benchmark

   Exponential Smoothing - Captures trend and weekly seasonality

   SARIMA - Models temporal dependence and seasonality

   XGBoost - Captures nonlinear patterns using lag and calendar features


   Evaluation Metrics:

   MAE (Mean Absolute Error)

   RMSE (Root Mean Squared Error)

   WAPE (Weighted Absolute Percentage Error)

   The best-performing model was selected based on validation performance.



7. Inventory Management

   Calculated key inventory parameters:

   EOQ: Determines the optimal replenishment quantity by balancing ordering and holding costs.

   Safety Stock: Provides additional inventory to accommodate demand variability.

   Reorder Point: Identifies when replenishment should be initiated based on lead-time demand and safety stock.


9. Inventory Optimization

   Developed a simulation-based inventory optimization approach to identify cost-effective replenishment policies.

   Tuned Safety Stock and Reorder Point using different service-factor values.

   Generated future demand forecasts and inventory replenishment recommendations.


Key Results


Products analyzed: 10

Average baseline cost: 117

Average optimized cost: 107

Average cost reduction (%): 10.64

Average optimized service level (%): 99.50

Average baseline service level (%): 99.50


Conclusion

This project demonstrates an end-to-end analytical approach to retail supply chain planning by integrating statistical analysis, time-series forecasting, and inventory optimization. It provides a framework for improving demand visibility, making data-driven replenishment decisions, and balancing inventory costs with product availability.


Author

Susmita Barman
