# Assignment 5 – Breast Cancer Classification Using Ensemble Methods

## Project Overview
This project applies Supervised Machine Learning techniques to classify breast cancer tumors as Benign or Malignant.

## Dataset
- **Dataset Name:** Breast Cancer Wisconsin (Diagnostic)
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data
- **Number of Rows:** 569
- **Original Number of Columns:** 33
- **Columns After Cleaning:** 32
- **Features Used:** 30
- **Target:** Diagnosis (Benign / Malignant)

## Data Preprocessing
- Removed the empty column (`Unnamed: 32`).
- Removed the ID column.
- Converted diagnosis labels into numerical values.
- Split the dataset into 80% training and 20% testing.
- Applied StandardScaler.

## Machine Learning Models
1. Logistic Regression
2. Random Forest (Bagging)
3. AdaBoost (Boosting)

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.49% |
| Random Forest | 97.37% |
| AdaBoost | 98.25% |

## Conclusion
AdaBoost achieved the highest accuracy among the three models with 98.25%, followed by Random Forest and Logistic Regression.

## Tools and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
