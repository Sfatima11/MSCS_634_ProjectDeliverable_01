# MSCS 634 Project Deliverable 1

## Data Collection, Cleaning, and Exploration

This repository contains Deliverable 1 of the **Advanced Data Mining for Data-Driven Insights and Predictive Modeling** project.

## Dataset

The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset**, originally published through the UCI Machine Learning Repository and distributed with scikit-learn.

- Records: 569
- Original predictor attributes: 30
- Outcome: malignant or benign diagnosis
- Domain: healthcare
- Missing values: none in the included dataset copy

The dataset satisfies the project requirement of at least 500 records and 8–10 attributes. It was selected because it can support classification, clustering, regression experiments, and association-rule mining in later deliverables.

## Repository contents

- `MSCS_634_ProjectDeliverable_1.ipynb` — complete and executed Jupyter Notebook
- `breast_cancer_wisconsin.csv` — original project dataset copy
- `breast_cancer_wisconsin_cleaned.csv` — cleaned dataset created by the notebook
- `README.md` — project summary and instructions
- `requirements.txt` — required Python packages

## Major steps completed

1. Loaded the dataset with Pandas.
2. Inspected dimensions, data types, descriptive statistics, and class counts.
3. Checked missing values.
4. Checked and removed exact duplicate rows if present.
5. Standardized diagnosis labels.
6. Validated logical ranges and diagnosis codes.
7. Identified potential outliers with the IQR method.
8. Explored distributions, class balance, group differences, feature relationships, and correlations.
9. Exported a cleaned dataset for later project phases.

## Key findings

- No missing values or exact duplicate rows were found.
- Benign records are more common than malignant records, creating moderate class imbalance.
- Malignant tumors generally have larger radius, perimeter, and area measurements.
- Several predictors are strongly correlated, which may create multicollinearity.
- Some variables are right-skewed and contain legitimate extreme observations.
- Future models should use stratified splitting, feature scaling, and multiple evaluation metrics.

## Challenges and solutions

### No missing values
The assignment requires missing-value handling. The notebook explicitly checks every column and explains why imputation is not performed when no values are missing.

### Potential outliers
The IQR method identifies potential outliers. They are documented rather than automatically deleted because extreme medical measurements may represent valid cases.

### Highly correlated predictors
Correlation analysis shows overlapping size-related features. Future work should evaluate regularization, feature selection, or dimensionality reduction.

### Class imbalance
The classes are not equally represented. Future classification work should use stratified train/test splitting and metrics such as recall, F1 score, confusion matrix, and ROC-AUC.

## How to run

1. Download or clone the repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open `MSCS_634_ProjectDeliverable_1.ipynb`.
4. Run all cells from top to bottom.

## Dataset citation

Breast Cancer Wisconsin (Diagnostic) [Dataset]. UCI Machine Learning Repository.  
DOI: 10.24432/C5DW2B

## Ethical note

This analysis is for educational purposes. It is not a medical diagnostic system. Healthcare models should be evaluated for privacy, bias, fairness, and generalizability before real-world use.
