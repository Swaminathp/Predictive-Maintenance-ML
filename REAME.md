# Predictive Maintenance using Machine Learning

## Project Overview

This project predicts machine failures using Machine Learning techniques on the AI4I 2020 Predictive Maintenance dataset.

The objective is to identify machine failures before they occur so that preventive maintenance can be scheduled, reducing downtime and maintenance costs.

---

## Dataset

- Dataset: AI4I 2020 Predictive Maintenance Dataset
- Total Records: 10,000
- Target Variable:
  - Machine Failure (0 = No Failure, 1 = Failure)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Workflow

1. Data Cleaning
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. One-Hot Encoding
5. Train-Test Split
6. Logistic Regression
7. Decision Tree
8. Random Forest
9. Hyperparameter Tuning using GridSearchCV
10. Model Evaluation
11. Model Saving using Joblib

---

## Models Used

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## Hyperparameter Tuning

GridSearchCV was used with:

- 5-Fold Cross Validation
- Scoring Metric: Recall

Best Parameters:

- max_depth = 15
- min_samples_leaf = 1
- min_samples_split = 2
- n_estimators = 300

---

## Final Model Performance

| Metric | Score |
|---------|------:|
| Accuracy | 98% |
| Precision | 91% |
| Recall | 59% |
| F1-Score | 71% |

The tuned Random Forest model reduced False Negatives and improved Recall compared to the default model, making it more suitable for predictive maintenance where missing a machine failure is costly.

---

## Repository Structure

```
data/
models/
notebooks/
reports/
src/

README.md
requirements.txt
.gitignore
```

---

## Future Improvements

- ROC-AUC comparison
- XGBoost implementation
- Model deployment using Flask or FastAPI
- Interactive dashboard using Power BI

---

## Author

Swaminath Potdar