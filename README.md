# Smart Machines ML – Predictive Maintenance

**Predicting industrial machine failures using sensor telemetry and XGBoost.**

---

## Project Overview

This project demonstrates an end-to-end **machine learning pipeline** for predictive maintenance of industrial machines. Using real sensor data, the goal is to predict when a machine will fail, helping reduce downtime and maintenance costs.

The pipeline includes:

1. **Data preprocessing**  
   - Drop identifiers and leakage columns  
   - One-hot encode categorical features (`Type`)  
   - Clean column names for ML compatibility  

2. **Exploratory Data Analysis (EDA)**  

3. **Model training**  
   - XGBoost classifier trained on sensor readings and machine type  

4. **Evaluation**  
   - Accuracy, ROC AUC, confusion matrix  
   - Feature importance analysis  

---

## Dataset

- **Source:** AI4I 2020 Predictive Maintenance Dataset  
- **Features:**  
  - Sensors: `Torque_Nm`, `Air_temperature_K`, `Process_temperature_K`, `Rotational_speed_rpm`, `Tool_wear_min`  
  - Machine type: `Type_M`, `Type_L` (one-hot encoded)  
- **Target:** `Machine failure` (0 = no failure, 1 = failure)  

---

## Results

**Model Performance:**

- **Accuracy:** 0.986  
- **ROC AUC:** 0.971  
- **Confusion Matrix:**

