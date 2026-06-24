## 2024-05-24 - [Remove Hardcoded Secret]
**Vulnerability:** Hardcoded FRED API key found in Code/00_SETUP.ipynb
**Learning:** API keys should not be hardcoded in notebooks or source code, as they can be easily leaked and abused. The original code had the key in an `if` condition which essentially leaked it.
**Prevention:** Remove the key, use environment variables or a separate config file that is gitignored.
