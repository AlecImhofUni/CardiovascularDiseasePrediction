# Cardiovascular Risk Prediction – GENERAL vs LAB features

This project investigates how much predictive performance is lost when we do **not** use laboratory tests and rely only on easily obtainable, non-invasive information.

Concretely, we compare:

- **GENERAL model**: age, sex, BMI and simple lifestyle variables (smoking, alcohol use, physical activity).
- **FULL model**: GENERAL + lab measurements (blood pressure, cholesterol, glucose).
- A **two-stage triage strategy**: use GENERAL as a cheap first screening, then apply FULL only to higher-risk patients to decide who should get lab tests.

## Our notebook
- `ML_project_final.ipynb`  
  Final Jupyter notebook:
  - data loading and preprocessing,
  - model training and hyperparameter tuning,
  - evaluation (AUROC, AUPRC, Brier score, calibration),
  - two-stage triage experiments.
 
## Data
We use the public, anonymised **Cardiovascular Disease dataset** from Kaggle:

- Each row = one patient.
- Target variable: `cardio` (1 = cardiovascular disease, 0 = no disease).
- Predictors: demographics, lifestyle, blood pressure and lab measurements.
