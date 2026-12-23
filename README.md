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
- Random Forest accuracy: 0.74, recall at 0.5 threshold: 0.54
- Lowering threshold to 0.3 increased recall to 0.78, catching 13 extra diabetic patients at the cost of 18 extra false alarms
- Most important features: Glucose, BMI, Diabetes Pedigree Function, Age

## Limitations
Small dataset, high missingness in Insulin and SkinThickness, no external validation. Screening aid only, not a diagnostic tool.

Tools: Python, Pandas, scikit-learn, Matplotlib
