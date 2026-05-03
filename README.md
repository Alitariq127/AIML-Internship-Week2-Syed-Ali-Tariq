# AIML-Internship-Week2-[YourName]

**AI/ML Internship Program — Week 2 of 8**
Data Analysis with NumPy & Pandas
Instructor: Zain Ul Abideen | Digitech Offerings

---

## Overview

This repository contains the complete Week 2 submission for the Digitech Offerings AI/ML Internship Program. The task involved performing a comprehensive Exploratory Data Analysis (EDA) on the Titanic passenger dataset using NumPy and Pandas, covering data cleaning, feature engineering, statistical analysis, and professional visualization.

---

## Dataset

| Property | Detail |
|---|---|
| Name | Titanic — Machine Learning from Disaster |
| Source | Kaggle / Seaborn built-in |
| Rows | 891 passengers |
| Columns | 12 original features |
| Target | `Survived` (0 = No, 1 = Yes) |

---

## Top 3 Survival Insights

**1. Sex is the strongest predictor of survival.**
Female passengers survived at 74.2% vs 18.9% for males — a 55 percentage point gap driven by the "women and children first" maritime evacuation protocol.

**2. Passenger class created a survival hierarchy.**
1st-class passengers survived at 63.0% vs 24.2% for 3rd-class. Socioeconomic status determined physical deck position and therefore proximity to lifeboats. The combined effect is striking: 1st-class females survived at ~97% while 3rd-class males survived at only ~13%.

**3. Traveling alone was a disadvantage.**
Solo passengers survived at 30.4% vs 50.6% for those with family aboard, suggesting that social bonds facilitated coordinated action during the evacuation.

---

## Repository Structure

```
AIML-Internship-Week2-[YourName]/
│
├── Week2_Titanic_Analysis.ipynb   # Complete notebook — all 16 steps
├── titanic_cleaned.csv            # Final ML-ready cleaned dataset
├── titanic_dashboard.png          # 6-chart EDA dashboard
└── README.md                      # This file
```

---

## Dashboard Preview

![Titanic EDA Dashboard](titanic_dashboard.png)

---

## What Was Covered

**Part A — NumPy & Data Loading**
NumPy broadcasting, boolean masking, and fancy indexing warm-up exercises. Full dataset inspection including shape, dtypes, missing value counts, and column descriptions.

**Part B — Data Cleaning & Feature Engineering**
Professional missing value handling (group-level median imputation for Age, mode for Embarked, binary indicator for Cabin). IQR-based outlier detection with Winsorization for Fare. Seven engineered features: `family_size`, `is_alone`, `fare_per_person`, `title`, `age_group`, `deck`, `fare_bin`. Categorical encoding (binary, one-hot, ordinal) and StandardScaler normalization.

**Part C — GroupBy & Statistical Analysis**
Multi-factor survival rate analysis using GroupBy, advanced `agg()` with custom functions, `transform()` for group-broadcast features, pivot tables with heatmap visualization, and a full correlation matrix with multicollinearity detection.

**Part D — Dashboard & Report**
Pure NumPy statistical computation and z-score verification. A 6-chart professional dashboard (saved at dpi=150). A complete 7-section written analysis report covering data quality, feature engineering rationale, key findings, visualization insights, feature selection recommendation, and reflection.

---

## Tools & Libraries

| Library | Version | Purpose |
|---|---|---|
| NumPy | 1.24+ | Array computing, broadcasting, linear algebra |
| Pandas | 2.0+ | Data loading, cleaning, GroupBy, merging |
| Matplotlib | 3.7+ | Core plotting |
| Seaborn | 0.12+ | Statistical visualizations |
| Missingno | 0.5+ | Missing data visualization |
| Scikit-learn | 1.3+ | StandardScaler |

---

## How to Run

1. Open `Week2_Titanic_Analysis.ipynb` in [Google Colab](https://colab.research.google.com)
2. Run all cells top to bottom (`Runtime → Run all`)
3. The notebook loads the Titanic dataset automatically via `seaborn.load_dataset('titanic')` — no file upload required
4. Output files (`titanic_cleaned.csv`, `titanic_dashboard.png`) are saved to the Colab working directory

---

## Submission Details

| Field | Detail |
|---|---|
| Student | [Syed Ali Tariq] |
| Program | Digitech Offerings AI/ML Internship |
| Week | 2 of 8 |
| Instructor | Zain Ul Abideen |
| Deadline | 3rd May 2026 |
