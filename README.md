# Polar Sea Ice Prediction & Climate AI

**Climate Change AI · Final Project · 2024**

[**Explore the Jupyter notebook**](Polar_Sea_Ice_Prediction_mLSTM.ipynb) · [Climate dataset](Arctic_domain_mean_monthly_1979_2018.csv) · [Emissions records](emissions.csv)

## Overview

This project explores machine learning for polar sea ice prediction using historical climate observations from 1979–2018. It compares conventional and nonlinear predictive models and examines feature importance, explainability and the computational carbon footprint of selected methods.

## Analysis workflow

```mermaid
flowchart LR
  A[Historical climate variables] --> B[EDA and preprocessing]
  B --> C[Regression and ML models]
  C --> D[Predictive evaluation]
  C --> E[Feature importance and XAI]
  C --> F[Carbon emissions tracking]
```

## Selected notebook outputs

| Climate-variable correlations | XGBoost feature importance |
| --- | --- |
| ![Correlation heatmap](docs/images/correlation.png) | ![XGBoost feature importance](docs/images/xgboost-importance.png) |

These plots are extracted from the saved outputs of the original notebook, not newly executed experiments.

## Methods and scope

The notebook explores linear regression, logistic regression, random forest, XGBoost and neural networks, with SHAP/LIME explanations and emissions calculations. Inputs include sea surface temperature, salinity, wind, humidity, radiation and other climate variables. The historical experiment is exploratory; the notebook's split strategy and model comparisons should be reviewed before making operational forecasting claims.

## Repository guide

| File | Purpose |
| --- | --- |
| [Polar_Sea_Ice_Prediction_mLSTM.ipynb](Polar_Sea_Ice_Prediction_mLSTM.ipynb) | Data exploration, model fitting, interpretation and emissions analysis |
| [Arctic_domain_mean_monthly_1979_2018.csv](Arctic_domain_mean_monthly_1979_2018.csv) | Archived climate data |
| [emissions.csv](emissions.csv) | Archived emissions records |

Open the notebook in Jupyter. Imports include pandas, NumPy, scikit-learn, TensorFlow, XGBoost, seaborn, matplotlib, SHAP and LIME. Original package versions and end-to-end reproducibility have not been independently verified.
