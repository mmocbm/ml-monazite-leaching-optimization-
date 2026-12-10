# ML-Based Optimization of Leaching Parameters

This repository contains the code and results for predicting and optimizing monazite leaching process parameters using machine learning models.

## Repository Structure

- **XGBR** — XGBoost Regressor models (Base, Optuna-tuned, PSO-optimized)
- **RFR** — Random Forest Regressor models (Base, Optuna-tuned, PSO-optimized)
- **CBR** — CatBoost Regressor models (Base, Optuna-tuned, PSO-optimized)
- **SHAP Analysis** — SHAP-based model interpretability (feature importance, dependence and partial dependence plots)
- **GUI** — Simple Streamlit app for interactive prediction using the optimized model

Each model folder contains Jupyter notebooks, cross-validation metrics, and optimization results. The dataset (`Leaching_Parameters_2025_10_01.csv`) is included in each folder.

## Requirements

- Python 3.x
- Jupyter Notebook
- Key libraries: XGBoost, scikit-learn, CatBoost, Optuna, SHAP, Streamlit

See `XGBR/Base/conda_environment.yml` for the full environment used.
