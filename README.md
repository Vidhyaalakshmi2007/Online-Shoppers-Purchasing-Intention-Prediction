# Online-Shoppers-Purchasing-Intention-Prediction
Machine learning project to predict online shoppers' purchasing intention using classification algorithms.
# Online Shoppers Purchasing Intention Prediction

## Project Overview
This project uses machine learning to predict whether an online shopper will make a purchase based on their browsing behaviour during a session.

## Dataset
**Source:** UCI Machine Learning Repository

**Dataset:** Online Shoppers Purchasing Intention Dataset

**Dataset Link:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

The original dataset contains 12,330 records and 18 columns. The target variable is `Revenue`, which indicates whether a purchase was made.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting

## Project Workflow
1. Dataset loading
2. Data cleaning
3. Exploratory Data Analysis
4. Data preprocessing
5. Model training
6. Model evaluation and comparison
7. Hyperparameter tuning using GridSearchCV
8. Feature importance analysis
9. Final prediction and model saving

## Final Model
Gradient Boosting was selected as the final model based on the evaluation results.

- Accuracy: 90.60%
- Precision: 73.17%
- Recall: 62.89%
- F1-score: 67.64%
- ROC-AUC: 93.38%

## Project Files
- `Online_Shoppers_Intention.ipynb` – Complete project implementation and analysis.
- `online_shoppers_intention.py` – Python source code.
- `README.md` – Project description and documentation.
