# Bank GoodCredit: credit-risk model

Predicts whether a credit-card customer will fall 30+ days past due (`Bad_label`) and converts the prediction into a 300-900 credit score. Internship client project PRCL-0015 (DataMites).

## Results (untouched test set, 4,780 customers, 201 bad)
- Gini x100: 38.3 (95% bootstrap interval 31.2 to 45.1); AUC 0.692; KS x100 31.6
- Development cross-validation Gini x100: 36.5 to 37.0; bank benchmark: 37.9
- Bad rate rises from about 1.5% (safest decile) to about 8.8% (riskiest decile)

## How it works
1. Three MySQL tables (accounts, enquiries, demographics) are combined at customer level: 23,896 customers, 4.2% bad.
2. Features: payment-history summaries (up to 36 months), balances and limits, enquiry recency and purpose, cleaned demographics (207 features).
3. Gradient boosting (XGBoost); the final model uses the 60 features with the most gain.
4. 80/20 development/test split; cross-validation on the development set only; the test set is scored once.

## Repository
- `notebooks/01_bank_goodcredit_risk.ipynb`: the full analysis with insights and a decision log
- `reports/`: feature gain tables, final feature matrix, test rank ordering, score bands
- `requirements.txt`: package versions
- `data/` is not included (confidential, ignored by git)

## Run it
The data comes from a private MySQL database. The notebook asks for the host, user and password when it runs; nothing is stored. Install the packages from `requirements.txt` and run the notebook top to bottom. The tables are saved to `data/` on the first run.

## Limitations
Only about 1,000 bad customers, so results carry a wide margin (test interval 31 to 45). 41% of the model's gain comes from anonymised demographic features whose meaning is unknown. The order of the payment-history string could not be verified.
