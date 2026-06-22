# 🧠 Liver Cancer Classification using SVM

Machine Learning project for liver cancer detection using Support Vector Machines (SVM).

This project implements a binary classification system capable of predicting whether a patient is affected by liver disease based on biological and demographic features from the Indian Liver Patient Dataset (ILPD).

## 🚀 Key Features

* Complete data preprocessing pipeline

* Missing values handling

* Feature engineering

* Correlation analysis

* PCA visualization

* SVM optimization with GridSearchCV

* Stratified 5-Fold Cross Validation

* Precision-Recall analysis

* Model serialization with Joblib

## 📊 Dataset

| Property        | Value                               |
| --------------- | ----------------------------------- |
| Dataset         | Indian Liver Patient Dataset (ILPD) |
| Source          | UCI Machine Learning Repository     |
| Samples         | 583                                 |
| Features        | 9 selected features                 |
| Task            | Binary Classification               |
| Class imbalance | Yes (~75% positive class)           |
 

## 📈 Results

### Best Model Performance

Best Kernel

Sigmoid SVM

Test Accuracy

72.81%

Cross-Validation F1-Score

83.25%

Cross-Validation Accuracy

71.49%

Main Achievement

The model achieved excellent sensitivity by detecting almost all patients affected by liver disease, which is particularly important in medical diagnostic systems.

## 🔬 Methodology

* Data cleaning and preprocessing

* Missing values imputation using median

* Feature selection based on Pearson correlation

* Data standardization with StandardScaler

* Stratified train/test split (80/20)

* PCA for visualization

* GridSearchCV hyperparameter optimization

* 5-Fold Stratified Cross Validation

* Precision-Recall evaluation

## 🛠️ Technologies Used

Python, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn

## 👨‍💻 Author

Ziad Belabed

Master's Student in AI, Machine Learning & Data Science

