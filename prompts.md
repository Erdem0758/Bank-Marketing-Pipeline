AI Use Log (prompts.md)

## Student 1: Data Engineering & Modeling (Tasks 1–3)

### 1. Data Profiling & Cleaning Pipeline (Task 1 & Task 2)
* **Tool Used:** Gemini
* **Prompt:** "Write Python code using pandas to load the UCI Bank Marketing dataset (`bank-full.csv`), profile missing/unknown values and duplicates, clean invalid ages and unknown demographics, prevent data leakage, log row removals, and run validation assertions."
* **AI Output:** Provided code blocks using `pd.read_csv(..., sep=';')`, duplicate/age/demographic filtering, dropping the `duration` column, row tracking table (`row_log`), and `assert` statements.
* **Modifications Made:** 
  * Adjusted relative file paths (`../data/raw/...`, `../data/staging/...`) to match the `notebooks/` directory structure.
  * Updated string column selection to `include=['object', 'str', 'string']` for Python 3.14 / latest pandas compatibility.
  * Kept `'unknown'` values in `poutcome` and `contact` as valid categories instead of dropping them to avoid losing over 80% of the dataset, filtering `'unknown'`` only in `job` and `education` (2,018 rows removed).
* **Verification:** Executed all `assert` checks (age range 18–120, valid target classes, zero NaN values, `duration` column excluded) and manually verified the row count reduction table (45,211 raw rows to 43,193 cleaned rows).

### 2. Baseline & Random Forest Modeling (Task 3)
* **Tool Used:** Gemini
* **Prompt:** "Build a scikit-learn pipeline that splits the curated dataset before preprocessing, trains a majority-class DummyClassifier baseline and a balanced RandomForestClassifier, compares them using Accuracy, F1-score, and ROC-AUC, and saves the trained model."
* **AI Output:** Generated a `train_test_split` with `stratify=y`, a `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`), pipelines for `DummyClassifier` and `RandomForestClassifier(class_weight='balanced')`, evaluation metrics, and `joblib.dump`.
* **Modifications Made:** Verified that `train_test_split` occurs strictly before `ColumnTransformer` fitting to prevent data leakage, and saved the trained pipeline to `../data/curated/rf_model.joblib` for Task 4 and Task 5.
* **Verification:** Compared test set results: DummyClassifier achieved 0.8838 accuracy but 0.0000 F1-score for the positive class, whereas RandomForest achieved 0.4348 F1-score and 0.7910 ROC-AUC. Confirmed that `rf_model.joblib` was created and loadable.
---


## Student 2: Explainable AI, Fairness & Privacy/Security (Tasks 4–5)
**Student:** Mehmet Talha Ayan — `5003250018`

> **Transparency note:** This section summarizes the prompts and AI-assisted work during development. The entries are reconstructed summaries, not claimed verbatim transcripts. Keep only statements that accurately reflect the work actually performed.

### 3. Explainability (Task 4 — XAI)

- **Prompt summary:** "Using our existing Bank Marketing Random Forest pipeline and curated dataset, help implement Task 4 explainability. Avoid unnecessary retraining or model changes. Calculate global feature importance (SHAP or permutation importance) and explain three individual test predictions, including at least one incorrect prediction. Explain the meaning and limitations of the explanations."
- **AI assistance/output:**
  - Helped structure global feature-importance analysis using the existing trained model and held-out test data.
  - Helped organize local explanations for individual predictions.
  - Helped explain positive and negative feature contributions relative to the predicted subscription class (`target = 1`).
  - Suggested explaining that feature contributions describe model behaviour and do not establish causation.
- **Modifications and decisions:**
  - Kept the project's target column, `target` (0 = no, 1 = yes).
  - Kept `duration` excluded because it would cause target leakage for a prediction made before a call.
  - Used the existing saved model and curated dataset paths rather than creating a separate modelling pipeline.
  - Feature names, importance values, individual prediction examples and plots in the final report must come from the executed notebook output and must not be guessed.
- **Verification:**
  - Ran the Task 4 notebook workflow in Google Colab and resolved execution issues with assistance from Colab AI.
  - Reviewed notebook outputs after execution.
  - Before final submission, verify that the committed `02_xai_and_ethics.ipynb` contains saved outputs for global importance and all three individual cases, including one incorrect case.

### 4. Fairness, Privacy and Security (Task 5)

- **Prompt summary:** "Help implement the Task 5 ethics and privacy analysis for our Bank Marketing project. Evaluate model performance across demographic groups, assess k-anonymity using quasi-identifiers, examine the effect of generalizing age, and prepare a pipeline threat map, datasheet and model card. Use the existing project data and model, and do not invent results."
- **AI assistance/output:**
  - Helped organize fairness evaluation by demographic groups and performance metrics.
  - Helped structure a k-anonymity check using quasi-identifiers and age generalization.
  - Helped outline privacy and security risks at different pipeline stages and possible mitigations.
  - Helped draft the datasheet, model card and threat-map documentation.
- **Modifications and decisions:**
  - Treated age, marital status and job as relevant demographic attributes for the project's analysis.
  - Treated demographic and employment fields as potential quasi-identifiers for the privacy assessment.
  - Kept measured fairness scores, group sizes, minimum k values and before/after model metrics dependent on actual notebook output.
  - The notebook version reviewed during preparation included age-band fairness analysis. Do not claim that separate marital-status and job fairness analyses are complete unless those calculations are added and run.
  - Age generalization alone must not be described as achieving a particular k value unless the computed equivalence-class counts confirm it.
- **Verification:**
  - Checked that the notebook uses the project's curated dataset and saved model.
  - Reviewed generated tables and documentation against assignment requirements.
  - Before submission, verify that the notebook reports actual group metrics, minimum k before and after generalization, and model-performance impact. Ensure the threat map, datasheet and model card files are present in the repository.

### 5. Notebook Migration from Google Colab to VS Code

- **Prompt summary:** "Adapt the Task 4 and Task 5 notebook so it can run locally in VS Code instead of relying on Google Colab upload paths. Use the project's relative folder structure and provide a requirements file and simple setup instructions."
- **AI assistance/output:**
  - Helped prepare a local notebook version using project-relative paths.
  - Prepared a `requirements.txt` file and a short VS Code setup guide.
  - Helped explain where to place the notebook and requirements file in the existing repository.
- **Modifications and decisions:**
  - Placed the Task 4/5 notebook at `notebooks/02_xai_and_ethics.ipynb`.
  - Placed `requirements.txt` in the repository root.
  - Preserved the existing `01_data_prep_and_modeling.ipynb` and other project files.
  - The local notebook depends on the curated data and model artefacts being available at the paths it expects.
- **Verification:**
  - Confirmed that `notebooks/02_xai_and_ethics.ipynb` and `requirements.txt` appear in the GitHub repository.
  - A GitHub file listing confirms upload only; it does not prove that the notebook runs successfully from a clean local VS Code environment. Run all cells locally and verify outputs before final submission.

### 6. General Responsible-Use Statement

AI tools were used as coding and documentation assistants. Project decisions, code review, execution, interpretation of results and final verification remain the responsibility of the team. AI-generated code and text were not treated as automatically correct. Numerical results and claims in the final report must be supported by the team's executed notebook outputs.
