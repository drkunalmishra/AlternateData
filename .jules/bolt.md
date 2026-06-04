## 2024-05-24 - Explicit Multiprocessing for Models
**Learning:** In this environment, scikit-learn and XGBoost models may restrict themselves to a single thread by default, failing to utilize available CPU cores.
**Action:** Always explicitly set `n_jobs=-1` (or equivalent parameter) when instantiating `RandomForestClassifier` or `XGBClassifier` to maximize performance by utilizing all available cores.
