## 2024-05-24 - [Fix hardcoded FRED API key in setup logic]
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found directly in `Code/00_SETUP.ipynb` inside a conditional check, and it was also assigned to the `FRED_API_KEY` configuration property instead of the expected default `YOUR_KEY_HERE`.
**Learning:** Hardcoded credentials can easily sneak into setup logic or tutorial-style notebooks, especially in configuration checks meant to warn the user, or if a user accidentally saves their key before committing the notebook.
**Prevention:** Always scan configuration files, setup notebooks, and string literal comparisons for sensitive information before committing. Ensure default placeholder values like `YOUR_KEY_HERE` are maintained in source control.
