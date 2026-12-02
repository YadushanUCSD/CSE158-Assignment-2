# Steam Recommender — CSE 158/258 Assignment 2

![Can your Steam library predict your next game?](assets/cover.png)

Top-10 game recommendation on the McAuley Lab Steam dataset: given a user's library, rank every game they don't own. We hide one owned game per user and check whether it lands in the top 10, then test whether playtime, bundles or reviews add anything beyond ownership.

## Results (5,000 test users, full ranking)

| Model | Recall@10 | AUC |
|---|---|---|
| Random | .001 | .495 |
| Popularity | .188 | .961 |
| BPR-MF | .224 | .978 |
| Item cosine | .272 | .967 |
| Item Jaccard | .347 | .954 |
| **LR ranker (library + bundles)** | **.385** | **.981** |

- The ranker roughly doubles popularity's Recall@10.
- Only bundles give a reliable gain (+.004, paired bootstrap). Playtime and reviews add nothing; hard negatives hurt.
- Gains hold without near-duplicate games, across all library sizes, and vanish under a user-shuffle test, so they are personal.

## Contents

| File | What it is |
|---|---|
| [`steam_recommender updated.ipynb`](steam_recommender%20updated.ipynb) | Full notebook: task, data, modeling, evaluation, related work |
| [`CSE 158 A2 — Steam Recommender.pdf`](CSE%20158%20A2%20%E2%80%94%20Steam%20Recommender.pdf) | Presentation slides (same section order as the notebook) |

## Running it

1. Download `australian_users_items.json`, `australian_user_reviews.json` and `bundle_data.json` from the [McAuley Lab Steam datasets](https://cseweb.ucsd.edu/~jmcauley/datasets.html#steam_data) into one folder.
2. Set `DATA_DIR` in the notebook's setup cell.
3. Run All. Needs `numpy`, `scipy`, `pandas`, `scikit-learn`, `matplotlib`; takes ~10 min and <3 GB RAM. Lower `N_EVAL_USERS` or `BPR_EPOCHS` for a faster run.

## Data sources

- Wan & McAuley, *Item Recommendation on Monotonic Behavior Chains*, RecSys 2018 (libraries, reviews)
- Pathak, Gupta & McAuley, *Generating and Personalizing Bundle Recommendations on Steam*, SIGIR 2017 (bundles)
