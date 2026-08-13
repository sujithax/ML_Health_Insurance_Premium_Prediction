# ML_Health_Insurance_Premium_Prediction
Health Insurance Premium Prediction — A machine learning project using Linear Regression to predict health insurance charges based on customer characteristics such as age, BMI, smoking status, gender, number of children, and region. Three regression models were built and compared using MSE and R² to identify the model with the best performance.


## Project Overview

This project focuses on predicting health insurance premiums using machine learning techniques. The model analyzes personal and demographic factors such as age, BMI, gender, number of children, smoking status, and region to understand their relationship with insurance charges.

The project demonstrates the complete machine learning workflow, including data loading, exploratory data analysis, data preprocessing, model development, and performance evaluation.

## Objective

The main objective of this project is to build a predictive model that can estimate health insurance charges based on individual characteristics.

The project also aims to identify important factors that influence insurance pricing and compare model performance using appropriate regression evaluation metrics.

## Dataset

The dataset contains **1,338 records and 7 features**.

### Features

| Feature | Description |
|---|---|
| `age` | Age of the insured individual |
| `sex` | Gender of the individual |
| `bmi` | Body Mass Index |
| `children` | Number of dependent children |
| `smoker` | Smoking status |
| `region` | Geographic region |
| `charges` | Annual health insurance charges |

The target variable for prediction is `charges`.

The dataset contains both numerical and categorical variables and has no missing values. 

## Project Workflow

The project follows these major steps:

1. **Data Loading**
   - Loaded the insurance dataset using Pandas.
   - Dataset was accessed from Google Drive in Google Colab.

2. **Data Exploration**
   - Examined dataset shape and structure.
   - Inspected the first and last records.
   - Checked data types and missing values.
   - Generated descriptive statistics.

3. **Exploratory Data Analysis**
   - Analyzed numerical and categorical variables.
   - Studied relationships between customer characteristics and insurance charges.
   - Used visualizations to understand patterns in the data.

4. **Data Preprocessing**
   - Separated independent variables and target variable.
   - Split the dataset into training and testing sets.
   - Applied preprocessing techniques for numerical and categorical features.

5. **Model Development**
   - Built Linear Regression models using different feature combinations.
   - Compared the predictive performance of the models.

6. **Model Evaluation**
   - Evaluated models using:
     - Mean Squared Error (MSE)
     - R² Score

## Machine Learning Models

### Model 1 – Age Only

The first Linear Regression model uses only `age` as the predictor.

**Test R² Score:** 0.0970

### Model 2 – Age and BMI

The second Linear Regression model uses `age` and `bmi` as predictors.

**Test R² Score:** 0.1403

Adding BMI improved the model compared with using age alone.

## Model Evaluation

| Model | Test MSE | Test R² |
|---|---:|---:|
| Linear Regression – Age Only | 154,521,871.27 | 0.0970 |
| Linear Regression – Age + BMI | 147,103,370.92 | 0.1403 |

The comparison shows that including BMI provides better predictive performance than using age alone.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Key Concepts Covered

- Data Cleaning and Exploration
- Exploratory Data Analysis (EDA)
- Feature Selection
- Categorical Data Handling
- Train-Test Split
- Linear Regression
- Mean Squared Error (MSE)
- R² Score
- Model Comparison
- Predictive Analytics

## Key Insights

- Age has a positive relationship with insurance charges in the developed Linear Regression model.
- BMI also contributes to predicting insurance charges.
- The model using both age and BMI performs better than the model using age alone.
- Insurance pricing can be analyzed using demographic and health-related attributes to support data-driven decision making.
