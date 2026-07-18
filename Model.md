# Model Documentation

## Models Compared

| Model | Type | Configuration |
|---|---|---|
| Logistic Regression | Linear, interpretable baseline | `max_iter=1000`, trained on SMOTE-balanced data |
| Random Forest | Non-linear ensemble | `n_estimators=200`, `max_depth=12`, `min_samples_leaf=2`, `class_weight="balanced"`, trained on SMOTE-balanced data |

## Preprocessing Before Training

- `Amount` and `Time` scaled via `StandardScaler` (the `V1`-`V28` PCA features are already standardized by construction)
- Stratified 80/20 train/test split to preserve the real-world class ratio in the test set
- SMOTE applied to the training set only

## Evaluation Metrics Used and Why

| Metric | Why it matters here |
|---|---|
| Precision | How many flagged transactions are actually fraud — controls false-alarm burden on review teams |
| Recall | How much real fraud is caught — controls missed-fraud cost |
| F1-Score | Single balance point between precision and recall |
| ROC-AUC | Overall ranking quality, but can be misleadingly high under heavy imbalance |
| **PR-AUC** | The most honest single metric at this imbalance level — focuses purely on minority-class performance |

## Results (Synthetic Demonstration Run)

| Model | Precision | Recall | F1-Score | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.667 | 1.000 | 0.800 | 1.000 | 1.000 |
| Random Forest | 1.000 | 0.600 | 0.750 | 0.999 | 0.909 |

**Interpretation of this run:** Logistic Regression caught all synthetic fraud cases (recall=1.0) but with more false positives (precision=0.667); Random Forest was more conservative — every flagged transaction was truly fraud (precision=1.0), but it missed some fraud cases (recall=0.6). This is a textbook precision/recall trade-off, and which model is "better" depends entirely on whether the business cares more about catching fraud or avoiding false alarms.

**These numbers are from the synthetic fallback dataset built into the notebook.** Re-run with the real Kaggle `creditcard.csv` for genuine, reportable results — record them here once available.

## Key Learnings

- SMOTE must be applied after the train/test split, and only to the training portion, or evaluation metrics become artificially inflated.
- Random Forest with `class_weight="balanced"` on top of SMOTE-resampled data is a reasonable default combination, but the two techniques address the imbalance problem from different angles (resampling the data vs. weighting the loss) and worth understanding separately.
- PR-AUC is the metric to lead with when reporting results at this level of class imbalance — ROC-AUC alone can overstate model quality.
