## 2024-06-14 - Explicit Multiprocessing for ML Models
**Learning:** The repository's machine learning workflows rely on XGBoost and scikit-learn. Models must explicitly set multiprocessing parameters (e.g., `n_jobs=-1`) to utilize all cores, as environment defaults may restrict them to a single thread during execution.
**Action:** Always check `XGBClassifier` and `RandomForestClassifier` (and similar models) for missing `n_jobs` arguments. If absent, add `n_jobs=-1` to ensure they run optimally on all available cores.
