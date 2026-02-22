# Heart Disease Severity Prediction

## Overview
This project explores **heart disease severity prediction** using the **Cleveland Heart Disease dataset**.  
The primary goal is not to achieve high accuracy but to **compare different machine learning models** and understand which performs better for this dataset.

## Objective
- Perform a **basic comparison** of models on the Cleveland dataset.  
- Focus on **Random Forest** and **Linear Regression**.  
- Evaluate which model is more suitable for predicting heart disease severity.

## Dataset
- **Source**: Cleveland Heart Disease dataset (UCI Machine Learning Repository).  
- **Description**: Contains patient records with attributes such as age, sex, chest pain type, resting blood pressure, cholesterol levels, fasting blood sugar, ECG results, maximum heart rate, exercise-induced angina, ST depression, slope, number of major vessels, and thalassemia.  
- **Target Variable**: Heart disease severity (0–4 scale, where 0 = no disease and 4 = severe disease).

## Models Compared
1. **Random Forest**
2. **Linear Regression**
3. 
## Workflow
- Data preprocessing (handling missing values, encoding categorical features, normalization).  
- Splitting dataset into training and testing sets.  
- Training Random Forest and Linear Regression models.  
- Comparing performance using basic evaluation metrics (e.g., mean squared error, R² score).  

## Results
- This project does **not focus on accuracy numbers**.  
- Instead, it highlights **relative performance** and **suitability of models** for the dataset.  
- Random Forest generally captures complex patterns better, while Linear Regression serves as a simple baseline.

## Future Work
- Extend comparison to other models (Logistic Regression, SVM, Neural Networks).  
- Perform hyperparameter tuning for Random Forest.  
- Explore feature importance to identify key predictors of heart disease severity.  
- Visualize model comparisons with plots for better interpretability.

## Conclusion
This project provides a **basic comparison framework** for heart disease severity prediction using the Cleveland dataset.  
It demonstrates how different models behave on the same dataset and sets the foundation for deeper exploration.
