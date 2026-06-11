# Bolt Journal

## 2024-05-18 - Missing Multiprocessing for XGBoost in ML Workflows
**Learning:** Found multiple instances of `xgb.XGBClassifier` initialized without `n_jobs=-1`. This is a classic backend/ML performance bottleneck where model training will be restricted to a single core, dramatically slowing down feature selection and model evaluation across folds. Memory specifically notes that `XGBoost and scikit-learn. Models must explicitly set multiprocessing parameters (e.g., n_jobs=-1) to utilize all cores`.
**Action:** Always check `XGBClassifier` parameters when optimizing ML workflows. Add `n_jobs=-1` to ensure parallel training where appropriate.
