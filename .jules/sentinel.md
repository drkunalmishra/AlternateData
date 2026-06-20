## 2025-06-20 - [Hardcoded Secret]
**Vulnerability:** Found a hardcoded FRED API key in the `Code/00_SETUP.ipynb` notebook.
**Learning:** This is a critical security vulnerability as it exposes a secret API key that can be used maliciously.
**Prevention:** Avoid hardcoding any secrets or API keys in the codebase. Use environment variables or secure credential management systems.
