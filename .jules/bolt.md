# Bolt's Journal\n
## 2025-06-07 - Explicit Multiprocessing for XGBoost
**Learning:** XGBoost and scikit-learn models in this environment may fall back to single-threaded execution during evaluation and hyperparameter tuning unless the multiprocessing parameter `n_jobs=-1` is explicitly provided.
**Action:** Always ensure that `n_jobs=-1` is explicitly set when instantiating `xgb.XGBClassifier` (and similar models) to fully utilize available cores and avoid performance bottlenecks.
