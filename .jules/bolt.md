## 2024-05-21 - XGBoost parallelization
**Learning:** XGBClassifier uses `n_jobs=1` by default, which trains trees using a single core. In hyperparameter tuning loops over cross-validation folds, this creates a massive performance bottleneck.
**Action:** Always add `n_jobs=-1` to XGBoost model instantiations (like `xgb.XGBClassifier` or `xgb.XGBRegressor`) when running on machines with multiple cores, especially inside loops or grid searches, to fully utilize CPU resources and drastically reduce training time.
