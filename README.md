# Titanic Survival Prediction

## Overview
A binary classification exercise using passenger attributes to predict the historical survival label. The improved notebook compares Logistic Regression and Random Forest with preprocessing isolated inside scikit-learn pipelines.

## Notebooks
- [Original notebook](Titanic%20Survival%20Prediction.ipynb) — initial cleaning and classifier experiments.
- [Professional evaluation notebook](Titanic_Classification_Professional.ipynb) — stratified holdout, training-only imputation and encoding, Logistic Regression and Random Forest comparison, accuracy, precision, recall, F1, ROC-AUC, and confusion matrix.

## Dataset
Place a Kaggle-style Titanic passenger CSV named `Titanic.csv` beside the notebook. The target may be named `Survived` or `survived`. Passenger identifiers, names, ticket numbers, and cabin text are excluded from this baseline.

## Run
Open the professional notebook in Jupyter or Colab, install the dependencies, and execute all cells.

## Limitations
Results depend on the dataset version and split. This is a historical educational classification task; associations are not causal explanations.
