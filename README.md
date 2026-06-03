# Mental Health Workplace Analysis

This repository contains a data science notebook for exploring and modeling workplace mental health data.

## Project Overview

The notebook `mental_health_workplace.ipynb` performs a structured end-to-end analysis of the `mental_health_workplace.csv` dataset, including:

- Data loading and schema inspection
- Missing value handling and cleansing of categorical text fields
- Exploratory data analysis (EDA) and visualization
- Outlier capping for modeling stability
- Categorical encoding and dataset preparation
- Baseline multiclass modeling for mental health condition prediction
- Binary burnout risk modeling with logistic regression and tuned random forest

## Key Findings

- Remote workers generally show lower burnout risk and stronger work-life balance.
- Burnout risk is positively associated with weekly work hours and overtime.
- Mental health conditions such as burnout and multiple conditions correlate with reduced job satisfaction and increased absenteeism.
- The final modeling focus is on a binary burnout target: `burnout_risk_score >= 6.0`.
- The tuned Random Forest model is the recommended final workflow.

## Files

- `mental_health_workplace.ipynb` - Main analysis notebook.
- `mental_health_workplace.csv` - Dataset used in the notebook.

## Getting Started

### Requirements

- Python 3.9+
- Recommended libraries:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `jupyter` or `notebook`


## Notebook Structure

1. **Data Collection & Dataset Understanding**
   - Load CSV
   - Inspect columns, types, missing values, duplicates
   - View sample records

2. **Data Cleaning & Preprocessing**
   - Replace placeholder values with true missing markers
   - Standardize text fields
   - Fill numeric missing values using median or mean
   - Fill categorical missing values with mode
   - Drop irrelevant identifier columns and duplicates

3. **Exploratory Data Analysis (EDA)**
   - Identify patterns and outliers
   - Visualize distributions and correlations
   - Summarize relationships between burnout, work model, and mental health

4. **Outlier Handling & Modeling Preparation**
   - Apply IQR-based capping on numeric features
   - Prepare data for machine learning with encoding

5. **Modeling**
   - Baseline classification for mental health condition
   - Create a binary burnout risk target
   - Compare logistic regression and random forest models
   - Tune the best-performing random forest model

6. **Final Workflow**
   - Present the recommended burnout prediction path
   - Summarize final metrics and next steps

## Notes

- The notebook is designed for exploration and reproducibility rather than production deployment.
- If you want to extend the project, the next steps include feature engineering, cross-validation with more folds, and model explainability.

## Contact

For questions or improvements, open an issue or review the notebook comments directly.
