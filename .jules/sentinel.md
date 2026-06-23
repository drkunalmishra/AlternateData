## 2025-02-24 - [CRITICAL] Remove Hardcoded API Key
**Vulnerability:** A hardcoded FRED API key (`10602e72ca70e4712235c4007cf7b072`) was found in `Code/00_SETUP.ipynb`.
**Learning:** Hardcoding API keys exposes sensitive credentials to the public. If the repository is public, anyone can use the key, which might lead to quota exhaustion, financial loss, or unauthorized access to data. This likely happened due to mistakenly committing the development API key.
**Prevention:** Always use environment variables or external configuration files to manage secrets. Ensure that keys are properly excluded from version control systems (e.g., using `.gitignore`). Replace hardcoded keys with placeholders (e.g., `YOUR_KEY_HERE`) or access them via secure mechanisms like `os.environ.get`.
