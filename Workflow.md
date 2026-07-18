# Project Workflow

```
1. Load data (real Kaggle CSV if present, else synthetic fallback)
      ↓
2. EDA: class distribution, transaction amount by class
      ↓
3. Preprocessing: scale Amount + Time, stratified train/test split
      ↓
4. SMOTE: balance the training set only
      ↓
5. Train Logistic Regression
      ↓
6. Train Random Forest (class_weight="balanced")
      ↓
7. Evaluate both: Precision/Recall/F1/ROC-AUC/PR-AUC, confusion matrices, ROC & PR curves
      ↓
8. Compare models
      ↓
9. Feature importance (Random Forest)
```

## Reproducing This Workflow

```bash
pip install -r requirements.txt
jupyter lab credit_card_fraud_detection.ipynb
# Run all cells top to bottom
```

To use real data instead of the synthetic fallback, place `creditcard.csv` at `data/creditcard.csv` before running — see [`Dataset.md`](Dataset.md).
