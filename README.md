# Loan Approval Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning to predict whether a loan application is likely to be approved or rejected based on applicant information.

## Problem Statement
Financial institutions need to evaluate loan applications efficiently. This project builds a classification model to predict loan approval status using applicant details.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Handling missing values using imputers
4. Encoding categorical variables
5. Feature scaling
6. Train-test splitting
7. Random Forest model training
8. Hyperparameter tuning using GridSearchCV
9. Model evaluation
10. Prediction on unseen test data

## Model Performance

**Algorithm:** Random Forest Classifier

- Test Accuracy: 85.37%
- Best Cross-Validation F1 Score: 87.00%
- Cross-validation: 5-fold

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| N (Rejected) | 0.95 | 0.55 | 0.70 |
| Y (Approved) | 0.83 | 0.99 | 0.90 |

## Important Features
The most influential features in the model include:
- Credit History
- Applicant Income
- Loan Amount
- Coapplicant Income
- Property Area

## Project Files
- `Loan_Approval_Prediction.ipynb` – Complete project notebook
- `loan_approval_pipeline.pkl` – Trained machine learning pipeline
- `loan_predictions.csv` – Predictions for the supplied test dataset

## Limitations
- The model has lower recall for rejected applications than approved applications.
- Predictions on the supplied test dataset cannot be accuracy-validated because its actual labels are unavailable.
- Feature importance indicates model influence, not causation.
- This project is for educational purposes and should not be used as the sole basis for real lending decisions.

## Conclusion
This project demonstrates an end-to-end Machine Learning workflow, including preprocessing, model training, hyperparameter tuning, evaluation, and prediction.

**Developed as a Machine Learning portfolio project.**
