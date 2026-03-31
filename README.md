**🚢 Titanic Survival Prediction**
**📌 Overview**

This project predicts whether a passenger survived the Titanic disaster using machine learning classification models. It analyzes historical passenger data to identify survival patterns and build predictive models.

**🎯 Problem Statement**

The goal is to:

Predict survival (Survived / Not Survived)
Understand key factors influencing survival
Build an accurate classification model
**📊 Dataset**
Titanic dataset (commonly from Kaggle)
Features include:
Age
Gender
Passenger class (Pclass)
Fare
Embarked location
**🏗️ Project Architecture**
Raw Data (Titanic Dataset)
        ↓
Data Preprocessing
(Missing Values, Cleaning)
        ↓
Feature Engineering
(Encoding, New Features)
        ↓
Train-Test Split
        ↓
Model Training
(Logistic Regression / Random Forest)
        ↓
Model Evaluation
(Accuracy, Precision, Recall)
        ↓
Prediction Output
(Survived / Not Survived)
**⚙️ Approach**
1. Data Preprocessing
Handled missing values (Age, Embarked)
Dropped irrelevant columns (Cabin, Ticket)
2. Feature Engineering
Converted categorical features:
Gender → numerical
Embarked → encoded
Created new features if needed
3. Train-Test Split
Split dataset into training and testing sets
4. Model Training
Used classification models:
Logistic Regression
Random Forest
5. Model Evaluation
Evaluated using:
Accuracy
Precision
Recall
Confusion Matrix
**📈 Results**
Achieved good prediction accuracy
Identified key survival factors:
Gender (female survival higher)
Passenger class
Fare
**🚀 Features**
End-to-end ML pipeline
Real-world historical dataset
Feature engineering
Model comparison
**🛠️ Tech Stack**
Python
Pandas, NumPy
Scikit-learn
Matplotlib, Seaborn
**▶️ How to Run**
pip install -r requirements.txt
python main.py
