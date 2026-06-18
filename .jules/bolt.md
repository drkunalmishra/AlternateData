## 2024-05-18 - Missing n_jobs in XGBoost
**Learning:** XGBoost instances were missing n_jobs=-1, running single threaded
**Action:** Add n_jobs=-1 to all XGBClassifier instantiations to improve performance
