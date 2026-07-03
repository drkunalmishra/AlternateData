## 2024-05-20 - Add missing n_jobs=-1 to XGBoost
**Learning:** XGBoost and scikit-learn models must explicitly set multiprocessing parameters (e.g., n_jobs=-1) to utilize all cores, as environment defaults may restrict them to a single thread during execution.
**Action:** Add n_jobs=-1 to XGBClassifier and RandomForestClassifier instantiations where it's missing to improve training performance.
