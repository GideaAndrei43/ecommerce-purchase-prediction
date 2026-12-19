# ecommerce-purchase-prediction
End-to-end e-commerce purchase prediction using Python and machine learning. Compares 5 classifiers, optimizes decision thresholds, and analyzes customer behavior, achieving a 2.04× conversion lift. Features cross-validation, model evaluation, and data leakage analysis using Scikit-learn, XGBoost, Pandas, and NumPy.
# E-commerce Purchase Prediction

## Overview

This project predicts whether an e-commerce browsing session will result in a purchase using the Online Shoppers Purchasing Intention Dataset.

The goal is to compare machine learning models and identify browsing patterns associated with customer purchases.

## Dataset

The dataset contains 12,330 sessions and 18 variables describing browsing behavior, visitor type, traffic sources, and purchase outcomes.

After removing duplicates, 12,205 records were retained for analysis.

Source: [UCI Machine Learning Repository](https://doi.org/10.24432/C5F88Q)

## Methods

Five classification models were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Multilayer Perceptron (MLP)
- XGBoost

The workflow includes data cleaning, exploratory data analysis, statistical hypothesis testing, feature preprocessing, stratified cross-validation, hyperparameter tuning, and threshold optimization.

A separate experiment evaluates the impact of including `PageValues`.

## Results

Random Forest was selected based on validation Average Precision.

On the test set, the model achieved:

- F1-score: 0.4033
- ROC-AUC: 0.7612
- Recall: 54.90%
- Conversion lift: 2.04×

The selected segment had a conversion rate of 31.88%, compared with 15.62% across the entire test set.

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Scikit-learn, XGBoost, Jupyter Notebook.

## Limitations

The dataset does not establish whether all features are available before a purchase occurs. Results are predictive rather than causal, and the reported conversion lift does not guarantee improved sales from marketing interventions.

## Author

Developed as part of the Applied Data Analysis Master's program at the Bucharest University of Economic Studies, academic year 2026–2027.
