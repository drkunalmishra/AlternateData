## 2024-05-19 - XGBoost Missing Multiprocessing
**Learning:** The XGBoost model instances in `05_MODELING_v3.ipynb` and `06_SHAP_AND_TRANSFER_v2.ipynb` are missing the `n_jobs=-1` parameter. In environments with multiple cores, XGBoost will run single-threaded by default, causing performance bottlenecks during training. The Random Forest instances correctly define `n_jobs=-1`, but XGBoost lacked it.
**Action:** When working with ML models like XGBoost, always verify that multi-threading parameters are explicitly set where supported to fully utilize the available CPU cores.
