1. **Analyze and Modify `Code/04_FEATURE_SELECTION_v2 (1).ipynb`**
   - Read the notebook to identify instantiations of `XGBClassifier` and `RandomForestClassifier`.
   - Add `n_jobs=-1` to these instantiations to utilize all CPU cores, improving execution time. Use `sed` or Python scripts for precise replacements.
2. **Analyze and Modify `Code/05_MODELING_v3.ipynb`**
   - Read the notebook to identify instantiations of `XGBClassifier` and `RandomForestClassifier`.
   - Add `n_jobs=-1` to these instantiations.
3. **Analyze and Modify `Code/06_SHAP_AND_TRANSFER_v2.ipynb`**
   - Read the notebook to identify instantiations of `XGBClassifier` and `RandomForestClassifier`.
   - Add `n_jobs=-1` to these instantiations.
4. **Static Verification of Notebooks**
   - Since these are Jupyter Notebooks without traditional tests, I will verify the changes statically by converting them to Python scripts and compiling them.
   - For each modified notebook: `jupyter nbconvert --to script <notebook.ipynb>`.
   - Comment out magic commands (e.g., `!pip`, `%matplotlib`) using `sed` in the generated script.
   - Run `python -m py_compile <script.py>` to ensure there are no syntax errors introduced by the replacements.
   - Clean up generated `.txt`, `.py`, and `__pycache__` files.
5. **Update `.jules/bolt.md`**
   - Create or update `.jules/bolt.md` to document the critical learning: "The repository's machine learning workflows rely on XGBoost and scikit-learn. Models must explicitly set multiprocessing parameters (e.g., `n_jobs=-1`) to utilize all cores, as environment defaults may restrict them to a single thread during execution."
6. **Pre-commit step**
   - Complete pre-commit steps to ensure proper testing, verification, review, and reflection are done.
