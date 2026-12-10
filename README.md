# ML-Based Optimization of Leaching Parameters

This repository contains the code and results for predicting and optimizing monazite leaching process parameters using machine learning models.

## Repository Structure

- **XGBR** — XGBoost Regressor models (Base, Optuna-tuned, PSO-optimized)
- **RFR** — Random Forest Regressor models (Base, Optuna-tuned, PSO-optimized)
- **CBR** — CatBoost Regressor models (Base, Optuna-tuned, PSO-optimized)
- **SHAP Analysis** — SHAP-based model interpretability (feature importance, dependence and partial dependence plots)
- **GUI** — Simple Flask web app for interactive prediction using the optimized model

Each model folder contains Jupyter notebooks, cross-validation metrics, and optimization results. The dataset (`Leaching_Parameters_2025_10_01.csv`) is included in each folder.

## Requirements

Python 3.12.4 (Anaconda) on Windows 10.

Key packages used (with versions for reproduction):

| Package | Version |
|---|---|
| numpy | 1.26.4 |
| pandas | 2.2.2 |
| scipy | 1.13.1 |
| scikit-learn | 1.4.2 |
| catboost | 1.2.8 |
| xgboost | 2.1.1 |
| optuna | 4.5.0 |
| mealpy | 3.0.1 |
| shap | 0.46.0 |
| openpyxl | 3.1.2 |
| matplotlib | 3.8.4 |
| flask | — (GUI only, see `GUI/requirements.txt`) |
| jupyter / notebook | 1.0.0 / 7.0.8 |

Full environment details are available in `XGBR/Base/environment_report.txt` and `XGBR/Base/conda_environment.yml`.
