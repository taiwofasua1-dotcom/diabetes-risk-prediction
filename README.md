# Diabetes Risk Prediction

Predicting diabetes risk from clinical measurements (glucose, BMI, age, blood pressure, pedigree function).

## Why this project
As a dentist researching chairside AI for early detection of systemic disease, I wanted to test a screening model where missing a high-risk patient (false negative) is costlier than a false alarm.

## Approach
- Dataset: 768 patients, 35% diabetes prevalence
- Found missing values coded as 0 (Insulin missing in 374/768 records) and treated them as NaN
- Split train/test before median imputation to avoid data leakage
- Compared Logistic Regression vs Random Forest

## Results
- Logistic Regression: 5-fold CV recall 0.701, test accuracy 0.73, recall 0.70 at 0.5 threshold
- Random Forest: 5-fold CV recall 0.589, test accuracy 0.75, recall 0.57 at 0.5 threshold
- Lowering Logistic Regression threshold to 0.30 increased recall to 0.815 (10 missed diabetics), precision 0.587
- For screening, false negatives cost more than false positives, so 0.30 is the preferred threshold, with confirmatory testing for positive cases
- Top predictors: Glucose, BMI, Age, consistent with clinical expectations

## Methods
- Median imputation and scaling inside a scikit-learn Pipeline to prevent data leakage
- class_weight="balanced" to handle class imbalance
- Stratified train/test split and 5-fold stratified cross-validation
- Threshold tuning using precision-recall trade-off, not accuracy alone

## Limitations
- Pima Indians Diabetes dataset: women aged 21+ only, not generalisable to all populations
- No HbA1c, diet, medication, or family history beyond pedigree function
- Screening model only, not a diagnostic tool

## Tech
Python, pandas, scikit-learn, matplotlib
