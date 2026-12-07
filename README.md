# AIDE2107 Term Project: End-to-End AI Pipeline on Bank Marketing Data

## Group Members
- **Erdem Canruh** – Student ID: `5003250009` (Data Engineering, Preprocessing & Modeling)
- **Mehmet Talha Ayan** – Student ID: `5003250018` (Explainable AI, Fairness & Privacy/Security)

## Project Overview
This project implements an end-to-end machine learning pipeline using the **UCI Bank Marketing (`bank-full.csv`)** dataset to predict whether a client will subscribe to a term deposit (`y`: yes/no). In addition to predictive modeling, the pipeline evaluates model explainability (XAI), demographic fairness across sensitive attributes (`age`, `marital`, `job`), $k$-anonymity re-identification risks, and KVKK compliance.

## Repository Structure
- `README.md`
- `prompts.md` (Log of AI tool usage)
- `data/raw/bank-full.csv` (Original unchanged dataset)
- `data/staging/bank_cleaned.csv` (Cleaned intermediate dataset)
- `data/curated/bank_curated.csv` (Final modeling dataset)
- `data/curated/rf_model.joblib` (Trained Random Forest pipeline)
- `notebooks/01_data_prep_and_modeling.ipynb` (Tasks 1–3: Extract, Transform/Load, Modeling)
- `notebooks/02_xai_and_ethics.ipynb` (Tasks 4–5: XAI, Fairness, k-Anonymity)
- `docs/` (`datasheet.md`, `model_card.md`, `threat_map.md`)

## How to Run the Notebooks
1. **Install Dependencies:** Run `pip install pandas numpy scikit-learn joblib shap matplotlib` in your terminal or notebook environment.
2. **Run Data Preparation & Modeling (Tasks 1–3):** Open and run all cells in `notebooks/01_data_prep_and_modeling.ipynb`. This reads `data/raw/bank-full.csv`, outputs cleaned files to `data/staging/` and `data/curated/`, and saves the trained model (`rf_model.joblib`).
3. **Run Explainability & Ethics Analysis (Tasks 4–5):** Open and run all cells in `notebooks/02_xai_and_ethics.ipynb`. This loads `bank_curated.csv` and `rf_model.joblib` to generate SHAP explanations, fairness metrics, and $k$-anonymity evaluations.