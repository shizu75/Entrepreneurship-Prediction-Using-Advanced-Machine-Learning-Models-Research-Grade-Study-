# Entrepreneurship Prediction Using Advanced Machine Learning Models (Research-Grade Study)

## Overview
This project presents a **comprehensive, research-grade machine learning pipeline** to analyze and predict **entrepreneurial inclination among female students** using structured socio-economic and academic data. The study emphasizes **statistical rigor, model comparison, interpretability, and robustness**, aligning with expectations of **top-tier academic institutions**.

The work integrates **exploratory data analysis (EDA)**, **statistical diagnostics**, **feature engineering**, **multi-model supervised learning**, **hyperparameter optimization**, and **explainable AI (XAI)** using SHAP.

---

## Dataset Description
- **Source:** Entrepreneurship Survey Dataset  
- **Population Studied:** Female students only  
- **Target Variable:** `Entrepreneurship` (Yes / No → Binary Classification)  
- **Removed Identifier:** `Student_ID`  
- **Categorical Variables:** Gender, Field_of_Study, Current_Job_Level  
- **Numerical Variables:** Salary, academic and socio-economic indicators  

---

## Data Preprocessing & Filtering
- Filtered dataset to include **only female participants**
- Removed redundant columns and reset indices
- Handled:
  - Missing values (validated absence)
  - Duplicate records
  - Outliers using **IQR (Whisker Method)** on salary
- Applied **winsorization** to control extreme values
- Converted categorical variables using **One-Hot Encoding**
- Standardized features using **StandardScaler**
- Target encoded as binary (Yes → 1, No → 0)

---

## Exploratory Data Analysis (EDA)
- Distribution analysis (histograms)
- Correlation matrix with heatmap visualization
- Boxplots for numerical features
- Skewness analysis with interpretive categorization
- Gender-based and entrepreneurship-based distributions

---

## Statistical Diagnostics
- **Variance Inflation Factor (VIF)** analysis to detect multicollinearity
- Feature-wise skewness categorization:
  - Approximately Normal
  - Moderate Skew
  - High Positive / Negative Skew

---

## Train–Validation–Test Strategy
- Data split:
  - Training set
  - Validation set
  - Test set
- Stratified sampling to preserve class balance

---

## Machine Learning Models Implemented
Each model underwent **manual hyperparameter exploration**, tracked using:
- Training vs Validation Loss
- Training vs Validation Accuracy
- Overfitting gap (loss difference)

### Models Included:
1. Logistic Regression  
2. Decision Tree  
3. Random Forest  
4. K-Nearest Neighbors (KNN)  
5. Support Vector Machine (SVM)  
6. XGBoost  
7. Naive Bayes  
8. Multilayer Perceptron (MLP)  
9. AdaBoost  

---

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Log Loss
- ROC–AUC Curve
- Confusion Matrix

All evaluations were performed on **held-out test data** to ensure generalization.

---

## Model Selection Criteria
The best-performing model was selected based on:
1. Highest validation accuracy  
2. Lowest validation loss  
3. Minimal train–validation loss gap (overfitting control)

---

## Explainable AI (XAI)
To ensure interpretability and research transparency:
- **SHAP (SHapley Additive exPlanations)** applied to:
  - Logistic Regression
  - Tree-based models (Decision Tree, Random Forest, XGBoost)
  - Kernel-based models where applicable
- Visualizations:
  - SHAP summary plots
  - Beeswarm plots
- Insights into feature importance and decision impact

---

## Visualization Suite
- Correlation heatmaps
- Feature-wise boxplots
- Loss and accuracy curves
- ROC curves
- Confusion matrices
- SHAP explainability plots

---

## Key Research Contributions
- End-to-end **comparative modeling framework**
- Robust **manual hyperparameter optimization**
- Integration of **statistical diagnostics + ML**
- Strong emphasis on **interpretability and explainability**
- Suitable for:
  - Academic research portfolios
  - MS / PhD applications
  - Policy-driven socio-economic modeling
  - Entrepreneurship analytics

---

## Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- XGBoost, LightGBM  
- SHAP  
- Statsmodels  

---

## Reproducibility & Research Standards
- Deterministic seeds used where applicable
- Clear modular functions for evaluation
- Transparent model comparison strategy
- Extendable to cross-country or gender-comparative studies

---

## Potential Extensions
- Causal inference analysis
- Fairness and bias auditing
- Longitudinal entrepreneurship prediction
- Bayesian modeling approaches
- Deployment as a decision-support system

---

## Final Note
This repository is intentionally designed to meet **research-grade academic standards**, emphasizing **methodological depth, interpretability, and rigor** rather than shallow benchmarking. It is suitable for submission as part of a **serious research or graduate-level portfolio**.
