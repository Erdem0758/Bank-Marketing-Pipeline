# AI Use Log (prompts.md)

## Student 1: Data Engineering & Modeling (Tasks 1–3)

### 1. Data Profiling & Cleaning Pipeline (Task 1 & Task 2)
* **Tool Used:** Gemini
* **Prompt:** "Write Python code using pandas to load the UCI Bank Marketing dataset (`bank-full.csv`), profile missing/unknown values and duplicates, clean invalid ages and unknown demographics, prevent data leakage, log row removals, and run validation assertions."
* **AI Output:** Provided code blocks using `pd.read_csv(..., sep=';')`, duplicate/age/demographic filtering, dropping the `duration` column, row tracking table (`row_log`), and `assert` statements.
* **Modifications Made:** 
  * Adjusted relative file paths (`../data/raw/...`, `../data/staging/...`) to match the `notebooks/` directory structure.
  * Updated string column selection to `include=['object', 'str', 'string']` for Python 3.14 / latest pandas compatibility.
  * Kept `'unknown'` values in `poutcome` and `contact` as valid categories instead of dropping them to avoid losing over 80% of the dataset, filtering `'unknown'` only in `job` and `education` (2,018 rows removed).
* **Verification:** Executed all `assert` checks (age range 18–120, valid target classes, zero NaN values, `duration` column excluded) and manually verified the row count reduction table (45,211 raw rows to 43,193 cleaned rows).

### 2. Baseline & Random Forest Modeling (Task 3)
* **Tool Used:** Gemini
* **Prompt:** "Build a scikit-learn pipeline that splits the curated dataset before preprocessing, trains a majority-class DummyClassifier baseline and a balanced RandomForestClassifier, compares them using Accuracy, F1-score, and ROC-AUC, and saves the trained model."
* **AI Output:** Generated a `train_test_split` with `stratify=y`, a `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`), pipelines for `DummyClassifier` and `RandomForestClassifier(class_weight='balanced')`, evaluation metrics, and `joblib.dump`.
* **Modifications Made:** Verified that `train_test_split` occurs strictly before `ColumnTransformer` fitting to prevent data leakage, and saved the trained pipeline to `../data/curated/rf_model.joblib` for Task 4 and Task 5.
* **Verification:** Compared test set results: DummyClassifier achieved 0.8838 accuracy but 0.0000 F1-score for the positive class, whereas RandomForest achieved 0.4348 F1-score and 0.7910 ROC-AUC. Confirmed that `rf_model.joblib` was created and loadable.



