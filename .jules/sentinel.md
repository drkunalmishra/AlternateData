## 2024-07-01 - Hardcoded API Key in Jupyter Notebook
**Vulnerability:** A hardcoded `FRED_API_KEY` was found in `Code/00_SETUP.ipynb`. The key was present in the logic of the code `if CONFIG['FRED_API_KEY'] == '[REDACTED]':`.
**Learning:** Hardcoded credentials within configuration files or notebooks are common when authors attempt to test out code themselves and forget to remove the key prior to committing their changes. This poses a significant security risk, as any user with access to the file could view and extract the credential.
**Prevention:** Avoid writing plaintext keys into source files. Ensure placeholder values are used during development instead (e.g. `YOUR_KEY_HERE`) or source keys securely from environment variables.
