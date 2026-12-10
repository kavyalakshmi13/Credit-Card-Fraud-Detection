# Credit-Card-Fraud-Detection
Credit Card Fraud Detection using Python, Machine Learning, Logistic Regression, Random Forest, and Hyperparameter Tuning.
# Credit Card Fraud Detection Using Machine Learning

## Project Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning algorithms. The dataset contains highly imbalanced transaction records.

## Dataset Information
- Total records after cleaning: 283,726
- Total features: 30 input features
- Genuine transactions: 283,253
- Fraudulent transactions: 473
- Missing values: 0
- Duplicate records after cleaning: 0

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Fraud Transaction Analysis
5. Data Visualization
6. Feature Correlation Analysis
7. Train-Test Split
8. Feature Scaling
9. Logistic Regression
10. Random Forest Classifier
11. Hyperparameter Tuning
12. Model Evaluation and Comparison

## Models Used
- Logistic Regression
- Random Forest
- Tuned Random Forest

## Final Model Performance

**Best Model: Tuned Random Forest**

| Metric | Score |
|---|---:|
| Precision | 0.96 |
| Recall | 0.73 |
| F1-Score | 0.83 |
| PR-AUC | 0.8118 |

## Key Findings
- The dataset is highly imbalanced.
- Random Forest performed better than Logistic Regression.
- Hyperparameter tuning improved PR-AUC from 0.7960 to 0.8118.
- The tuned model identified 69 out of 95 fraud transactions in the test dataset.

## Conclusion
This project demonstrates the application of Machine Learning for credit card fraud detection. The Tuned Random Forest model achieved the best PR-AUC among the three evaluated models.

## Author
Kavyalakshmi S
