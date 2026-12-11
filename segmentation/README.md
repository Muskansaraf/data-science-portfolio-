# Customer segmentation

Grouping 1,500 customers by who they are and how they spend, using unsupervised clustering.

**Data:** synthetic. The notebook generates it (`data/customers.csv`) with three planted groups on income and spending: high income and high spend, high income and low spend, and low income and high spend. The other 40% are spread at random. Knowing the right answer let me check whether the method actually finds it.

## First attempt: all seven features

I scaled age, gender, income, spending score, annual spend, purchase frequency and loyalty, then ran K-Means, hierarchical clustering and DBSCAN.

It didn't work. The silhouette score picked **k = 2**, which simply split customers into high and low spenders. DBSCAN put **all 1,500 customers in its noise group**. Age, gender and purchase frequency have no segment structure, and after scaling they count as much as the features that do.

## Second attempt: income and spending only

| k | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| Silhouette | 0.397 | **0.497** | 0.487 | 0.452 | 0.432 |

I chose k = 4. It scores almost as well as k = 3 and recovers all three planted groups, plus a fourth group that's distinct enough to market to on its own:

| Segment | Customers | Avg income | Spending score | Read |
|---|---|---|---|---|
| Affluent, big spenders | 349 | $114.6k | 78 | Premium offers, loyalty perks |
| Affluent, careful | 347 | $107.1k | 22 | The biggest upsell gap |
| Stretching budgets | 500 | $44.0k | 77 | Spend a lot relative to income. Watch credit risk |
| Modest, low spend | 304 | $58.6k | 29 | Low priority |

## The lesson

Feature choice mattered more than the algorithm. On real data I wouldn't know the answer ahead of time, so the next step is checking how stable the segments are (rerun on bootstrapped samples) and whether they predict anything useful, such as churn.
