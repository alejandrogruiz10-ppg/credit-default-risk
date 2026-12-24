# Credit default risk

**Business question:** Which applications should be approved, reviewed or rejected?

**Tools:** Python, scikit-learn, XGBoost

## Key findings
- XGBoost test AUC 0.89 without using lender-assigned grade or interest rate.
- Approving scores below 0.15 covers 61% of applications with 5.6% default.
- Scores above 0.5 (12% of applications) default 95% of the time.

## Recommendation
Use a three-band policy: auto-approve, manual review, reject.

## Limitations
Simulated data; thresholds are illustrative and a real lender needs fairness and regulatory review.

## How to run
1. Download the data from [Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) into `data/`.
2. `pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter`
3. Open `riesgo_credito.ipynb` and run all cells.
