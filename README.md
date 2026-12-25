# Approve, review or reject?

A default model on simulated loan applications, turned into a simple decision rule.

| Band | Share of applications | Default rate |
|---|---|---|
| Approve (score below 0.15) | 61% | 5.6% |
| Review | 27% | 27% |
| Reject (score above 0.5) | 12% | 95% |

XGBoost reached a test AUC of 0.89 without the lender's own grade or interest rate, which would give away the answer.

The thresholds are illustrative. Real use would need cost-based cut-offs and a fairness review.

Put the [Kaggle file](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) in `data/` and run `riesgo_credito.ipynb` (pandas, scikit-learn, xgboost, seaborn).
