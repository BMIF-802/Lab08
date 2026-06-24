# BMIF 802 - Lab 08: Regression Models

## Description

In this lab, you will work with a medical regression dataset based on diabetes patient measurements. The goal is to predict a continuous disease progression score measured one year after baseline.

This lab follows Lecture 8 on regression. It gives students practice with linear regression, regularized regression, polynomial regression, support vector regression, k-nearest neighbors regression, regression trees, gradient boosting, and a small Keras neural network for regression.

The dataset is included as `data/diabetes_regression.csv`.

## Learning objectives

By the end of this lab, you should be able to:

- Explain why this task is a regression problem rather than a classification problem.
- Separate features from a continuous target variable.
- Split data into training and testing sets.
- Train and evaluate multiple regression models.
- Use MAE, MSE, RMSE, and R2 to compare models.
- Interpret residual plots and predicted-vs-actual plots.
- Compare simple interpretable models with more flexible nonlinear models.
- Explain how Ridge and Lasso regularization affect regression coefficients.
- Build a simple neural network with Keras for a one-output regression task.

## Packages used

Students should use the same BMIF 802 Python environment. This lab uses:

- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn`
- `tensorflow` / `keras` for the neural network section

If TensorFlow is not installed, the neural network section can be skipped or installed with:

```bash
pip install tensorflow
```

## Lab checklist

Students should complete the following tasks:

- [ ] Load the dataset using pandas.
- [ ] Inspect the rows, columns, and basic summary statistics.
- [ ] Identify the feature columns and target column.
- [ ] Check for missing values and duplicate rows.
- [ ] Visualize the target distribution.
- [ ] Create at least a few scatter plots comparing features to the target.
- [ ] Split the data into training and testing sets.
- [ ] Create a simple baseline model that predicts the training target mean.
- [ ] Train and evaluate linear regression.
- [ ] Train and evaluate Ridge regression.
- [ ] Train and evaluate Lasso regression.
- [ ] Train and evaluate polynomial regression.
- [ ] Train and evaluate support vector regression.
- [ ] Train and evaluate k-nearest neighbors regression.
- [ ] Train and evaluate a regression tree.
- [ ] Train and evaluate gradient boosting regression.
- [ ] Train and evaluate a Keras artificial neural network for regression.
- [ ] Compare all models in a single table.
- [ ] Visualize residuals and predicted-vs-actual values for at least one model.
- [ ] Answer the reflection questions at the end of the notebook.
