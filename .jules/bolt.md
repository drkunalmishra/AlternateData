## 2024-06-21 - XGBoost Multiprocessing Defaults
**Learning:** By default, XGBoost and scikit-learn models may not fully utilize available CPU cores depending on environment defaults, leading to slower training and evaluation.
**Action:** Always explicitly set `n_jobs=-1` (or equivalent parameter) when initializing these models to ensure full parallelization and maximum performance.
