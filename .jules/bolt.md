## 2024-05-18 - [Missing n_jobs limits multiprocessing in Notebook environments]
**Learning:** In this notebook-based environment, `XGBClassifier` models default to running in a single thread unless `n_jobs=-1` is explicitly provided, leading to slow training loops. While `RandomForestClassifier` correctly sets `n_jobs=-1`, XGBoost instantiation across the codebase omitted it.
**Action:** Always verify that compute-heavy models, especially ensemble models like XGBoost and Random Forest, explicitly use all available CPU cores (`n_jobs=-1` or equivalent) regardless of defaults.
