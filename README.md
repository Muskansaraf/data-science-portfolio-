# Churn and segmentation

Two customer-analytics notebooks from when I was learning the fundamentals. I've kept them because they show how I work through a problem, including where the first attempt went wrong.

| Folder | Question | Short answer |
|---|---|---|
| [`churn/`](churn) | Which bank customers are about to leave? | A tuned random forest catches 41% of leavers at 82% precision. Accuracy (87%) flatters it. |
| [`segmentation/`](segmentation) | What kinds of customers are there? | Four segments, but only after I dropped five of the seven features I started with. |

```bash
pip install -r requirements.txt
jupyter lab
```
