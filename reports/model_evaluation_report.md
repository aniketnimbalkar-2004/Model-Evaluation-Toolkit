# Model Evaluation Toolkit – Final Report

## 1. Project Overview

This project demonstrates a complete machine learning model evaluation workflow using the Adult Income Classification dataset.

The objective is to evaluate classification models using cross-validation and multiple performance metrics, including confusion matrix, ROC-AUC, and Precision-Recall analysis.

## 2. Dataset Information

- Dataset: Adult Income Dataset
- Original records: 32,561
- Original features: 14
- Target variable: `income`
- Classes: `<=50K` and `>50K`
- Duplicate records removed: 24
- Final records: 32,537

## 3. Data Preprocessing

The following preprocessing techniques were applied:

- Removed duplicate records.
- Separated input features and target variable.
- Encoded the target variable using LabelEncoder.
- Split data into 80% training and 20% testing.
- Used stratified sampling to maintain class distribution.
- Applied median imputation and StandardScaler to numerical features.
- Applied most-frequent imputation and OneHotEncoder to categorical features.
- Used Scikit-learn pipelines to prevent data leakage during cross-validation.

## 4. Machine Learning Models

Two classification algorithms were implemented:

1. Logistic Regression
2. Random Forest Classifier

## 5. Cross-Validation Results

Stratified 5-Fold Cross-Validation was performed.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy Mean | 0.8520 | 0.8169 |
| Accuracy Std | 0.0048 | 0.0041 |
| Precision Mean | 0.7354 | 0.5805 |
| Recall Mean | 0.6023 | 0.8670 |
| F1 Mean | 0.6622 | 0.6953 |

## 6. Test Set Evaluation

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 0.8525 | 0.8096 |
| Precision | 0.7379 | 0.5707 |
| Recall | 0.6014 | 0.8469 |
| F1-Score | 0.6627 | 0.6819 |
| ROC-AUC | 0.9020 | 0.9089 |
| Average Precision | 0.7653 | 0.7819 |

## 7. Confusion Matrix Results

### Logistic Regression

- True Negative: 4605
- False Positive: 335
- False Negative: 625
- True Positive: 943

### Random Forest

- True Negative: 3941
- False Positive: 999
- False Negative: 240
- True Positive: 1328

## 8. ROC-AUC Analysis

- Logistic Regression ROC-AUC: 0.9020
- Random Forest ROC-AUC: 0.9089

Both models demonstrated strong ability to distinguish between the two income classes.

## 9. Precision-Recall Analysis

- Logistic Regression Average Precision: 0.7653
- Random Forest Average Precision: 0.7819

Random Forest achieved a higher Average Precision score.

## 10. Final Conclusion

Logistic Regression achieved higher overall test accuracy and precision.

Random Forest achieved higher recall, F1-score, ROC-AUC, and Average Precision.

Therefore, Random Forest performed better when identifying the positive income class, while Logistic Regression provided better overall accuracy and precision.

The final model selection depends on the application requirements and the importance of false positives versus false negatives.

## 11. Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub