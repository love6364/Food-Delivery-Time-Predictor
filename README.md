# 🚚 Food Delivery Time Predictor  
### End-to-End Machine Learning Project with Deployment

---

## 📌 Business Problem

In the online food delivery industry, accurate Estimated Time of Arrival (ETA) prediction is essential for maintaining customer satisfaction and improving operational efficiency. Inaccurate delivery time estimates can result in delayed orders, poor customer experience, inefficient courier assignment, and increased operational costs.

Delivery duration depends on multiple dynamic factors such as distance, traffic conditions, weather, food preparation time, vehicle type, and courier experience. Estimating delivery time without a data-driven approach can lead to inconsistent and unreliable predictions.

To address this problem, I developed a regression-based Machine Learning model that predicts delivery time based on these key operational factors.

Since real-time live data integration was not available, I designed a Streamlit-based application where users manually input delivery conditions. The trained model then processes these inputs and predicts the estimated delivery time in minutes.


---

## 🧠 Solution Approach

This project follows a complete Machine Learning lifecycle:

- Data Cleaning & Preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature Engineering  
- Categorical Encoding  
- Model Training & Evaluation  
- Model Selection  
- Deployment using Streamlit  

---

## 📊 Dataset Overview

The dataset contains operational delivery information:

| Feature | Description |
|----------|------------|
| Distance_km | Distance between restaurant and customer |
| Weather | Weather condition during delivery |
| Traffic_Level | Traffic condition (Low, Medium, High, Jam) |
| Time_of_Day | Morning, Afternoon, Evening, Night |
| Vehicle_Type | Bike, Car, Scooter, etc. |
| Preparation_Time_min | Time taken to prepare food |
| Courier_Experience_yrs | Years of courier experience |
| Delivery_Time_min | Target variable |

**Target Variable:**  
`Delivery_Time_min`

---

## 🔍 Exploratory Data Analysis (EDA)

### Key Insights:

- Delivery time strongly correlates with distance and preparation time.
- Traffic level significantly increases delivery duration.
- Courier experience slightly reduces overall time.
- Weather impacts delivery variability.

### Visualizations Performed:

- Histogram of delivery time  
- Correlation heatmap  
- Boxplots (Traffic vs Delivery Time)  
- Count plots (Weather & Traffic distribution)  

---

## ⚙️ Feature Engineering

- One-Hot Encoding applied to categorical features:
  - Weather
  - Traffic Level
  - Time of Day
  - Vehicle Type

- Numerical features scaled and aligned properly.

This ensured compatibility with ML models and improved prediction stability.

---

## 🤖 Models Trained

Multiple regression models were trained and compared:

| Model | MAE (minutes) |
|--------|---------------|
| Linear Regression | **5.32** |
| Random Forest Regressor | 6.81 |
| Support Vector Regressor | 7.40 |
| K-Nearest Neighbors | 7.65 |

---

## 🏆 Best Model: Linear Regression

### Why it performed best:

- Relationship between distance & time is largely linear
- Lower variance compared to complex models
- Better generalization on unseen test data

---

## 📈 Model Evaluation Metrics

### Primary Metric Used:
**Mean Absolute Error (MAE)**

### Why MAE?

- Easy to interpret
- Represents average prediction error in minutes
- Suitable for regression time estimation problems

### Final Performance:
The model predicts delivery time with an average error of:

> **±5.32 minutes**

---

## 🖥 Deployment – Streamlit Application

A fully interactive web app was built using Streamlit.

### User Inputs:

- Distance (km)
- Preparation Time
- Courier Experience
- Weather Condition
- Traffic Level
- Time of Day
- Vehicle Type

### Output:

- Estimated Delivery Time (in minutes)
  
## 📸 Application Preview

![Food Delivery App](0.png)
