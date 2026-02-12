# 🩸 Blood Donation Prediction – Machine Learning Project

## 📌 Project Overview

Blood transfusion saves millions of lives every year. Ensuring a sufficient blood supply is a major challenge for healthcare organizations.

This project aims to build a predictive machine learning model to identify whether a blood donor is likely to donate again in March 2007 based on historical donation data.

The dataset was collected from a mobile blood donation vehicle in Taiwan.

---

## 🎯 Problem Statement

1. Perform complete Exploratory Data Analysis (EDA)
2. Build predictive models to classify whether a donor will donate again
3. Compare multiple machine learning models
4. Select the best model for production

---

## 📂 Dataset Information

The dataset contains the following features:

- Months since Last Donation
- Number of Donations
- Total Volume Donated
- Months since First Donation
- Made Donation in March 2007 (Target Variable)

Target:
- 1 → Donated
- 0 → Did Not Donate

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

- Checked missing values
- Analyzed class distribution
- Generated correlation heatmap
- Identified feature importance

Key Insight:
- Donation recency and frequency strongly influence future donation behavior.
- Dataset is imbalanced (more non-donors than donors).

---

## 🤖 Machine Learning Models Implemented

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

Class balancing techniques were applied to improve minority class prediction.

---

## 📈 Model Performance

| Model | Accuracy (Approx) |
|--------|----------------|
| Logistic Regression | ~73% |
| Decision Tree | ~70% |
| Random Forest | **~77% (Best)** |
| SVM | ~75% |
| KNN | ~72% |

Random Forest achieved the highest performance.

ROC-AUC Score: ~0.78

---

## 🏆 Final Model

**Random Forest Classifier**

Reasons:
- Handles feature interactions well
- Reduces overfitting
- Performs better on imbalanced datasets
- Provides stable performance

---

## 🚧 Challenges Faced

- Class imbalance in dataset
- Limited number of features
- Risk of overfitting in tree models

Solutions:
- Used stratified train-test split
- Applied class_weight balancing
- Evaluated models using ROC-AUC

---

## 📌 Conclusion

The Random Forest model successfully predicts repeat blood donation behavior with reliable performance. This model can help healthcare organizations identify potential repeat donors and optimize blood collection strategies.

---

## 👩‍💻 Author

Deepa Tigalannavar  
Final Year Computer Science Engineering Student  
Machine Learning & Data Science Enthusiast  

