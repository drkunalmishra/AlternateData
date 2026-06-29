## 2024-06-29 - Hardcoded API Key in Jupyter Notebook
**Vulnerability:** A hardcoded FRED API key ([REDACTED]) was found directly inside Code/00_SETUP.ipynb.
**Learning:** Config files or setup scripts sometimes have developer API keys left in during the final submission or when testing.
**Prevention:** Always use environment variables or a `.env` file to handle secrets, and never commit API keys to version control.
