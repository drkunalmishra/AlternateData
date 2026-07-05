## 2026-07-05 - Hardcoded FRED API Key
**Vulnerability:** A hardcoded FRED API Key ('[REDACTED]') was found in the `CONFIG` dictionary within `Code/00_SETUP.ipynb`.
**Learning:** Hardcoded secrets in configuration files or notebooks pose a critical security risk as they can be easily leaked through version control systems.
**Prevention:** Always use environment variables or secure vault services to manage API keys and sensitive credentials. Replace hardcoded keys with a placeholder (e.g., '[REDACTED]' or 'YOUR_KEY_HERE') in source code.
