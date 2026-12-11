# Bank customer churn

10,000 customers of a European bank: credit score, country, age, tenure, balance, number of products, card ownership, activity, salary, and whether they left (`Exited`). About 20% left.

**Data:** [Churn for Bank Customers on Kaggle](https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers). Download it and save it as `churn/churn.csv` before running `churn.ipynb`.

## What I did

- Dropped the ID columns (row number, customer ID, surname), label-encoded country and gender, and scaled credit score, balance and salary.
- Looked at churn against each feature. The clearest patterns: older customers, inactive members, customers in Germany, and people holding 3–4 products left far more often. Salary showed no clear pattern.
- Tuned a decision tree and a random forest with `GridSearchCV` (5-fold), then tested on a 30% hold-out.

## Results (3,000 test customers, 584 of whom left)

| Model | Accuracy | Precision (left) | Recall (left) | F1 (left) |
|---|---|---|---|---|
| Decision tree | 0.861 | 0.80 | 0.39 | 0.52 |
| Random forest | 0.868 | 0.82 | 0.41 | 0.55 |

The random forest edges it, but the more useful number is recall. **Both models miss about 6 in 10 customers who actually leave.** Accuracy looks good mainly because always guessing "stays" already gets about 80%.

## What I'd do differently now

- Optimise for recall on churners (class weights or a lower threshold), since missing a leaver costs more than an unnecessary retention call.
- Report ROC AUC and a precision–recall curve instead of accuracy, and drop the MAE and R² cells, which don't mean much for a yes/no target.
- Stratify the train/test split, and try gradient boosting.
