# Energy Efficiency Prediction Using Linear Regression

A machine learning project using the UCI Energy Efficiency dataset to predict building heating load through linear regression.

## Overview

The project explores the fundamentals of supervised learning by implementing linear regression from scratch using NumPy and comparing it with Scikit-learn's implementation.

The target variable is **Heating Load (Y1)**, predicted using eight building design features.

## Approach

- Explored and preprocessed the dataset.
- Applied standardisation to numerical features and one-hot encoding to categorical features.
- Implemented linear regression using NumPy and batch gradient descent.
- Compared the implementation with Scikit-learn's `LinearRegression`.
- Evaluated model performance using MAE, MSE, RMSE and R².
- Examined residuals to understand prediction errors.

## Dataset

- **Source:** [UCI Machine Learning Repository – Energy Efficiency](https://archive.ics.uci.edu/dataset/242/energy+efficiency)
- **Observations:** 768
- **Features:** 8
- **Target:** Heating Load (Y1)

## Technologies

Python · NumPy · Pandas · Matplotlib · Scikit-learn · Jupyter Notebook



## Future Scope

Explore additional regression techniques, regularisation and prediction of Cooling Load (Y2).

## Acknowledgement

Dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/242/energy+efficiency).

AI tools were used as supplementary assistance for debugging, code review and refactoring. The implementation, experimentation and analysis were carried out by the author, with AI assistance used to improve code organisation and clarity.