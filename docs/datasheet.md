# Dataset Datasheet

## Dataset
- Name: Bank Marketing (curated project dataset)
- Source: UCI Bank Marketing dataset, as used in this project repository.
- Rows: 43193
- Columns: 16
- Target: `target` (binary classification).
- Missing values: 0

## Purpose
The dataset is used for an academic binary classification project to study bank marketing campaign outcomes.

## Preprocessing
- The curated dataset from the project repository is used.
- The target column is `target`.
- The feature `duration` is not present in the model inputs; it is excluded to avoid using information that would not be available before or during the marketing call outcome.

## Sensitive and identifying information
- Age is examined as a demographic attribute for fairness analysis.
- Age, job, marital status, and education are treated as potential quasi-identifiers when combined.
- The dataset is not assumed to be anonymous merely because direct identifiers are absent.

## Limitations
- Dataset patterns may not represent current customers or other banks.
- Class imbalance can affect model performance, especially recall.
- Results should be interpreted for educational analysis, not as a basis for real customer decisions.
