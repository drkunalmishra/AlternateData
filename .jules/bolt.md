## 2024-07-07 - Add n_jobs=-1 to XGBoost
**Learning:** XGBoost initialization defaults to a single thread in some environments, creating a major performance bottleneck for model training and grid searches.
**Action:** Always explicitly pass `n_jobs=-1` to `xgb.XGBClassifier` to utilize all available CPU cores.
