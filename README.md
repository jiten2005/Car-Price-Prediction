# Car Price Prediction Using Machine Learning

## 1. Project Overview

Car Price Prediction is a machine learning project that predicts the selling price of used cars based on different vehicle characteristics.

The project uses regression algorithms to learn relationships between car features and their selling prices.

## 2. Problem Statement

Predicting the correct selling price of a used car can be difficult because prices depend on several factors, including brand, manufacturing year, kilometres driven, fuel type, transmission, mileage and engine capacity.

This project develops a machine learning model to estimate used-car selling prices using historical vehicle data.

## 3. Objectives

- Analyze used-car dataset characteristics.
- Clean and preprocess the dataset.
- Perform Exploratory Data Analysis (EDA).
- Select important features for prediction.
- Train multiple regression models.
- Compare model performance.
- Predict the selling price of a new car.

## 4. Dataset Description

**Dataset:** Car Details v3

**Source:** [Kaggle – Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

The dataset contains information about used cars, including:

- Car name and brand
- Manufacturing year
- Selling price
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Owner information
- Mileage
- Engine capacity
- Maximum power
- Number of seats

Original dataset: 8,128 records and 13 columns.

After removing duplicate records, 6,926 records remained.

## 5. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 6. Methodology

1. Data loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Feature engineering
5. Feature selection
6. Train-test splitting
7. Model training
8. Model evaluation
9. Performance visualization
10. New car price prediction
11. Model saving

## 7. Machine Learning Algorithms

The following regression algorithms were implemented:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## 8. Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The best-performing model is selected based on the evaluation results.

## 9. Project Files

- `Car details v3.csv` – Dataset
- `Car_Price_Prediction.ipynb` – Complete notebook and source code
- `car_price_prediction_model.pkl` – Saved trained model
- `model_comparison_results.csv` – Model evaluation results

## 10. How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload `Car_Price_Prediction.ipynb` and `Car details v3.csv`.
4. Run all notebook cells.
5. View the model comparison and predicted selling price.

## 11. Conclusion

This project demonstrates how machine learning regression algorithms can be applied to used-car price prediction.

Different models are trained and evaluated to identify a suitable model for estimating car selling prices.

The project provides practical experience in data preprocessing, exploratory data analysis, feature engineering, model training and evaluation.
