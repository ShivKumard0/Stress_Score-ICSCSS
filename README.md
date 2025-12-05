# Stress Score Detection using Sensor Data

This project demonstrates how to calculate a **stress score** using synthetic biomedical sensor data and evaluate predictive models (XGBoost and Support Vector Regression) for stress assessment.  

## Description
We generate synthetic data from clinically inspired baseline values:
- **HRV** (Heart Rate Variability)  
- **EDA** (Electrodermal Activity)  
- **EEG Alpha/Beta Waves**  
- **SpO2** (Oxygen Saturation)  
- **BP** (Blood Pressure)  

A manual formula computes a *Stress Score*.  
We then train:
- **XGBoost Regressor**  
- **Support Vector Regressor (SVR)**  

to predict stress scores and compare their performance using **R² Score** and **MAE**.  

## Results
- Both XGBoost and SVR achieve high accuracy.
- R² and MAE plots compare manual vs. model predictions.

## Visualizations
- Model accuracy (R² score) comparison  
- Prediction error (MAE) comparison  

## Getting Started

