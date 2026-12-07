# AI Prompt Log — Mehmet Talha Ayan (Tasks 4–5)

**Project:** AIDE2107 — End-to-End AI Pipeline on Bank Marketing Data  
**Repository:** https://github.com/Erdem0758/Bank-Marketing-Pipeline  
**Responsible work:** Task 4 (Explainability / XAI) and Task 5 (Fairness, privacy, security and documentation)

> **Transparency note:** This log summarizes the prompts and AI-assisted work used during development. The entries below are reconstructed summaries, not claimed verbatim transcripts. Only retain an entry if it accurately reflects work actually performed by the team.

## 1. Task 4 — Explainability (XAI)

### Prompt summary
“Using our existing Bank Marketing Random Forest pipeline and curated dataset, help implement Task 4 explainability. Do not retrain or change the model unnecessarily. Calculate global feature importance (SHAP or permutation importance) and explain three individual test predictions, including at least one incorrect prediction. Explain what the explanations mean and their limitations.”

### AI assistance / output
- Helped structure the explainability workflow around the already-trained Random Forest model and held-out test data.
- Suggested global feature-importance analysis and local explanations for individual predictions.
- Helped describe positive and negative feature contributions in relation to the predicted subscription class (`target = 1`).
- Suggested discussing that feature contributions describe model behaviour and do not establish causation.

### Manual changes and decisions
- Kept the project's existing target column, `target` (0 = no, 1 = yes).
- Kept `duration` excluded because it would cause target leakage for a prediction made before a call.
- Used the existing saved model and curated data paths rather than creating a separate modelling pipeline.
- Any feature names, importance values, individual prediction examples and explanation plots in the final report must be copied from the executed notebook output; they must not be guessed.

### Verification
- Ran the Task 4 notebook workflow in Google Colab and resolved execution issues with assistance from Colab AI.
- Reviewed the notebook outputs after execution.
- Final verification still requires checking that the committed `02_xai_and_ethics.ipynb` contains saved outputs for the global importance analysis and all three individual cases, including one incorrect case.

## 2. Task 5 — Fairness, privacy and security

### Prompt summary
“Help implement the Task 5 ethics and privacy analysis for our Bank Marketing project. Evaluate model performance across demographic groups, assess k-anonymity using quasi-identifiers, examine the effect of generalizing age, and prepare a pipeline threat map, datasheet and model card. Use the existing project data and model, and do not invent results.”

### AI assistance / output
- Helped organize fairness evaluation by demographic groups and performance metrics.
- Helped structure a k-anonymity check using quasi-identifiers and age generalization.
- Helped outline privacy and security risks at different pipeline stages and possible mitigations.
- Helped draft the datasheet, model card and threat-map documentation.

### Manual changes and decisions
- Treated age, marital status and job as relevant demographic/sensitive attributes for the project's analysis.
- Treated demographic and employment fields as potential quasi-identifiers for the privacy assessment.
- Kept measured fairness scores, group sizes, minimum k values and before/after model metrics dependent on actual notebook output.
- The currently observed notebook version includes age-band fairness analysis. Do not claim that separate marital-status and job fairness analyses are complete unless those calculations are added and run.
- Age generalization alone must not be described as achieving a particular k value unless the computed equivalence-class counts confirm it.

### Verification
- Checked that the notebook uses the project's curated dataset and saved model.
- Reviewed the generated tables and documentation against the assignment requirements.
- Before submission, verify that the notebook reports the actual group metrics, minimum k before and after generalization, and model-performance impact. Ensure the threat map, datasheet and model card files are present in the repository.

## 3. Moving the notebook from Colab to VS Code

### Prompt summary
“Adapt the completed Task 4 and Task 5 notebook so it can run locally in VS Code instead of relying on Google Colab upload paths. Use the project's relative folder structure and provide a requirements file and simple setup instructions.”

### AI assistance / output
- Helped prepare a local notebook version using project-relative paths.
- Prepared a `requirements.txt` file and a short VS Code setup guide.
- Helped explain where to place the notebook and requirements file in the existing repository.

### Manual changes and decisions
- Placed the Task 4/5 notebook at `notebooks/02_xai_and_ethics.ipynb`.
- Placed `requirements.txt` in the repository root.
- Preserved the teammate's existing `01_data_prep_and_modeling.ipynb` and other project files.
- The local notebook still depends on the required curated data and model artefacts being available at the paths it expects.

### Verification
- Confirmed on GitHub that `notebooks/02_xai_and_ethics.ipynb` and `requirements.txt` appear in the repository.
- A GitHub file listing confirms upload only; it does not prove that the notebook runs successfully from a clean local VS Code environment. Run all cells locally and verify the outputs before final submission.

## 4. General responsible-use statement

AI tools were used as coding and documentation assistants. The project decisions, code review, execution, interpretation of results and final verification remain the responsibility of the team. AI-generated code and text were not treated as automatically correct. Numerical results and claims in the final report must be supported by the team's executed notebook outputs.
