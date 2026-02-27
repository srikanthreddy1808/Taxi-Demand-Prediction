# 🚕 Taxi Driver Demand Prediction (Time Series ML Project)

## 📌 Overview

Ride-sharing platforms like Uber and Lyft rely heavily on predicting driver demand to reduce customer waiting time and optimize driver allocation.

In this project, I built a machine learning model that predicts **hourly taxi demand** using historical NYC Yellow Taxi trip data. The raw trip-level dataset was transformed into a time-series forecasting problem and solved using ensemble regression models.

---

## 🎯 Problem Statement

Given historical taxi trip data, predict the number of taxi rides (driver demand) for the next hour.

This helps in:
- Efficient driver allocation
- Reducing passenger waiting time
- Managing surge pricing
- Improving operational planning

---

## 📊 Dataset Used

- **NYC Yellow Taxi Trip Data**
- Multiple monthly datasets combined (2015–2016)
- Original data contained millions of trip-level records

Since the dataset was trip-based, I aggregated it into **hourly demand counts** to convert it into a time-series forecasting problem.

---

## 🔄 Project Workflow

### 1️⃣ Data Preprocessing
- Loaded large CSV files efficiently
- Extracted pickup datetime column
- Converted to datetime format
- Resampled data into hourly demand

### 2️⃣ Feature Engineering
- Extracted time-based features:
  - Hour
  - Day of week
  - Month
  - Year
- Created lag features (previous 24 hours demand)
- Converted time-series into supervised learning format

### 3️⃣ Model Building
Trained and compared:
- 🌲 Random Forest Regressor
- 🚀 XGBoost Regressor

### 4️⃣ Model Evaluation
Used:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

---

## 🧠 Why Tree-Based Models?

Instead of classical ARIMA, I used Random Forest and XGBoost because:

- They handle non-linear patterns well
- They capture interaction between time and lag features
- They perform better on large-scale real-world data

---

## 📈 Results

The model successfully learned:

- Daily demand patterns
- Weekly trends
- Seasonal effects
- Short-term demand dependencies

Predicted demand closely follows actual demand trends in the test data.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- XGBoost
- Statsmodels

---

## 🚀 Key Learnings

- Converting time-series problems into supervised learning
- Importance of lag features in forecasting
- Handling large real-world datasets
- Comparing ensemble regression models
- Evaluating model performance properly

---

## 🔮 Future Improvements

- Hyperparameter tuning
- TimeSeries cross-validation
- Adding rolling mean features
- Incorporating weather & holiday data
- Deploying model using FastAPI

---

## 👨‍💻 Author

Built as part of hands-on Machine Learning practice to understand real-world time-series forecasting and demand prediction systems.

---

⭐ If you found this project interesting, feel free to explore the notebook and experiment with improvements!
