## 2024-05-18 - [CRITICAL] Fix hardcoded credential in Jupyter Notebook
**Vulnerability:** A hardcoded FRED API key was left in `Code/00_SETUP.ipynb` during a logic check to prompt the user if they hadn't entered their key.
**Learning:** Hardcoded credentials can easily slip into Jupyter Notebooks, especially in conditional logic intended for setup instructions or helper checks.
**Prevention:** Always use safe placeholders (like `'YOUR_KEY_HERE'`) or check for empty/missing values instead of matching against a real developer API key. When modifying `.ipynb` files, employ precision text replacement (e.g., using `sed` or regex) instead of re-serializing the JSON to maintain formatting.
