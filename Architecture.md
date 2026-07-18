# System Architecture

## Pipeline Overview

```
[Transaction Data: real CSV or synthetic fallback]
      → [Preprocessing: scale Amount + Time, stratified split]
      → [SMOTE: balance training set only]
      → [Logistic Regression] + [Random Forest (class_weight=balanced)]
      → [Evaluation: Precision/Recall/F1/ROC-AUC/PR-AUC + confusion matrices]
      → [Feature Importance]
```

## Components

| Component | Responsibility |
|---|---|
| Data Loader | Loads `data/creditcard.csv` if present, else generates a structurally-matching synthetic dataset |
| Preprocessing | Scales `Amount`/`Time`, stratified train/test split |
| SMOTE | Oversamples the minority (fraud) class in the training set only |
| Logistic Regression | Interpretable linear baseline |
| Random Forest | Non-linear ensemble, `class_weight="balanced"` |
| Evaluation | Full imbalanced-classification metric suite |

## Design Decisions

- **Why a synthetic fallback dataset instead of requiring a Kaggle download upfront:** makes the repo immediately runnable and verifiable by anyone reviewing it, while still being built to seamlessly use the real dataset the moment it's provided — no code changes required.
- **Why SMOTE on training data only:** oversampling before the train/test split would leak synthetic minority-class information into the test set, inflating evaluation metrics artificially. Splitting first and resampling only the training portion avoids this.
- **Why compare two models instead of picking one:** shows the precision/recall trade-off concretely rather than asserting one model is simply "better" — the right choice depends on business priorities (catching more fraud vs. fewer false alarms).
