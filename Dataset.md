# Dataset Documentation

## Source

[Credit Card Fraud Detection (Kaggle, ULB Machine Learning Group)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## Structure (Real Dataset)

| Attribute | Value |
|---|---|
| Total transactions | 284,807 |
| Fraudulent transactions | 492 (0.172%) |
| Features | `Time`, `V1`–`V28` (PCA-anonymized), `Amount` |
| Target Variable | `Class` (0 = normal, 1 = fraud) |
| Time span | 2 days of European cardholder transactions, September 2013 |

`V1`–`V28` are the result of a PCA transformation applied by the dataset creators for confidentiality — the original feature meanings are not disclosed. `Time` (seconds elapsed since the first transaction) and `Amount` are the only untransformed features.

## How to Use the Real Dataset

1. Download `creditcard.csv` from the Kaggle link above (requires a free Kaggle account)
2. Place it at `data/creditcard.csv` in this repo
3. Re-run the notebook — it automatically detects and loads the real file instead of the synthetic fallback

## About the Synthetic Fallback

If `data/creditcard.csv` is not present, the notebook generates a synthetic dataset with:
- The same 28 PCA-style feature columns, plus `Time` and `Amount`
- A matching ~0.17% fraud rate
- Partial, noisy separability between classes (not perfectly separable) so results are illustrative of real imbalanced-classification behavior — not artificially perfect

This exists purely so the pipeline is verifiably runnable without a Kaggle download; it is **not** a substitute for the real dataset when reporting results.

## Known Limitations (Real Dataset)

- PCA-anonymized features limit direct interpretability of *why* a specific feature matters, beyond relative importance ranking
- Only 2 days of transactions — seasonal/longer-term fraud patterns aren't captured
- European-only cardholder data — geographic generalizability isn't established
