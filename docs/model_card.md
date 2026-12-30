# Model Card

## Model details
- Model artifact: `rf_model.joblib`
- Model family: Pipeline
- Task: Binary classification
- Target: `target`
- Input features: age, job, marital, education, default, balance, housing, loan, contact, day, month, campaign, pdays, previous, poutcome

## Intended use
Academic evaluation and demonstration of explainability, fairness, privacy, and security methods.

## Evaluation
- Accuracy: 0.8790
- Precision: 0.4757
- Recall: 0.4004
- F1-score: 0.4348

## Fairness evaluation
Performance is compared across age groups. See the age-group fairness table in the notebook. Differences between groups should be investigated rather than assumed to be acceptable.

## Explainability
- Global: permutation feature importance.
- Local: SHAP explanations for two correct predictions and one incorrect prediction (where available).

## Limitations and risks
- Model explanations describe learned associations, not causal effects.
- The dataset may be imbalanced and may not represent present-day populations.
- Performance can differ across age groups.
- This model is for coursework and should not be used to make real financial or customer eligibility decisions.
