# Smartphone Usage Behavior and Addiction Tendency Analysis

## 📖 Project Introduction
This project analyzes the association between smartphone usage behavior and phone addiction based on mobile log data from 7,500 users. Through data cleaning, exploratory analysis, and machine learning modeling, it reveals key behavioral characteristics of addicted users and builds high-accuracy prediction models.

## 🎯 Analysis Objectives
- Identify core behavioral characteristics of smartphone addiction.
- Compare addiction differences across age and gender groups.
- Build and compare multiple machine learning models to predict user addiction risk.

## 📊 Data Description
- **Data Volume**: 7,500 user records, 16 fields.
- **Key Fields**: Daily/weekend screen time, social media usage time, gaming time, sleep duration, number of notifications, app opens per day, etc.
- **Data Preprocessing**: Missing value imputation, age grouping correction, etc.

## 📈 Key Findings
- **Addiction Rate**: The addiction rate in the sample is **70.8%**.
- **Screen Time**: Addicted users have an average daily screen time (8.5h) that is **3.3 hours** higher than non-addicted users (5.2h).
- **High-Risk Group**: The 26–30 age group has the highest addiction rate.
- **Key Features**: Daily and weekend screen time are the most important features for predicting addiction.
- **Model Performance**: The LightGBM model achieves an AUC of **0.988** on the test set.

## 🛠 Tech Stack
- **Language**: Python 3.12.4
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-learn, XGBoost, LightGBM