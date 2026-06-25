# AI Assignment 7 - Boston Housing Regression

## Project Overview

This project demonstrates a supervised machine learning regression model for predicting house prices using the Boston Housing dataset. A Random Forest Regressor was used to train the model and predict house values based on different housing features.

---

## Dataset

- **Dataset:** Boston Housing Dataset
- **Source:** Scikit-learn (loaded using OpenML because `load_boston()` has been removed from recent versions of Scikit-learn)

### Target Variable

- **MEDV** – Median value of owner-occupied homes (in $1,000s)

---

## Project Workflow

- Import required Python libraries
- Load and prepare the dataset
- Perform Exploratory Data Analysis (EDA)
- Check for missing values
- Create scatter plot visualizations
- Build a reusable plotting function
- Split the dataset into training and testing sets
- Train a Random Forest Regressor
- Perform parameter tuning
- Evaluate the model using RMSE and R²
- Predict house prices for new data

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Model Performance

| Metric | Value |
|---------|------:|
| RMSE | **2.91** |
| R² Score | **0.8844** |

The model achieved good prediction performance, explaining approximately **88%** of the variation in house prices.

---

## Repository Contents

- `assignment_7_MohammedHarkan.ipynb`
- `assignment 7 MohammedHarkan.ipynb - Colab.pdf`

---

## Author

**Mohammed Harkan**

Business Intelligence Analyst Student
